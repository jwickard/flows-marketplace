---
name: spring-boot-resolver
description: Use this skill to pick the single highest-risk unresolved finding recorded in the shared `arch-review.db` SQLite database (populated by spring-boot-analyzer) and autonomously attempt a fix for it using the Superpowers development lifecycle (brainstorming, isolated worktree, plan, subagent-driven implementation, TDD, code review), finishing in a draft PR for a human to review. Trigger it when the user asks to "work the next finding", "try to fix the top issue from the analysis findings", "propose a fix for the highest-risk problem", or when this is invoked by a scheduled task following up on a spring-boot-analyzer run. Always resolves exactly one finding per invocation, keeps at most one resolver-created PR open per repo at a time, and never merges automatically — the draft PR is a proposal, not a completed change.
---

# Spring Boot Resolver

Turns one finding recorded by `spring-boot-analyzer` into a real, reviewed
code change proposal — without a human steering the coding session. It picks
the work, runs the Superpowers lifecycle to build it, and stops at a draft
PR. It never touches more than one finding per run, never has more than one
of its own PRs open per repo at a time, and never merges, force-pushes, or
discards anything on its own.

## Requirements — stop early if these aren't met

- **The `mcp-sqlite` MCP tools.** This skill reads and updates findings by
  calling the `mcp-sqlite` MCP server's tools (`sqlite_get_catalog`,
  `sqlite_execute`, and the canned `findings_without_pr` query tool).
  Confirm you can call `sqlite_get_catalog` before doing anything else. If
  it's not available, stop and tell the user to configure it per
  `~/Documents/mcp-sqlite/SCHEMA.md` — don't fall back to a markdown report
  or invent findings from a fresh ad-hoc review; that's a different skill's
  job.
- **At least one recorded finding for this repo.** Derive `repo` from `git
  remote get-url origin` (normalized to `owner/repo`). If querying turns up
  no open findings for this repo (see step 2 below), say so and stop —
  don't invent findings or fall back to a fresh ad-hoc review.
- **The Superpowers plugin.** This skill deliberately does not reimplement
  worktree setup, planning, TDD, or code review — it hands off to
  Superpowers' own skills (`brainstorming`, `using-git-worktrees`,
  `writing-plans`, `subagent-driven-development`/`executing-plans`,
  `test-driven-development`, `requesting-code-review`,
  `finishing-a-development-branch`) for all of that. If Superpowers isn't
  installed, stop and say so rather than approximating its process by hand —
  a half-implementation of TDD/review discipline is worse than none.
- **An authenticated `gh` CLI** against the repo's remote, used both to check
  for prior attempts and to open the final PR.

## Workflow

### 1. Check for an already-open resolver PR in this repo

This skill keeps at most one of its own PRs open per repo at a time. Before
looking at findings at all, derive `repo` from `git remote get-url origin`
(normalized to `owner/repo`), then check whether an open PR from a previous
run already exists:

```bash
gh pr list --state open --json title,number,url,headRefName \
  --jq '.[] | select((.headRefName | test("^analysis-fix/")) or (.title | test("^\\[F\\d+\\]")))'
```

This matches on the resolver's own branch/title convention (see step 3), not
on every open PR in the repo — an unrelated human PR shouldn't block this
skill from working. If this returns any row, stop immediately: don't query
findings, don't pick anything, don't touch git. Report which PR is still
open (number and URL) and that this run is skipping work until it's merged
or closed. Only continue to step 2 if no such PR is open.

### 2. Query open findings

Call the `findings_without_pr` tool. It returns open/in-progress findings
with no PR yet, across **all** repos, in this shape:

```sql
select id, code, repo, severity, category, title, status, created_at
from findings
where status in ('open', 'in_progress')
  and pr_url is null
order by
  case severity when 'Critical' then 0 when 'High' then 1 when 'Medium' then 2 else 3 end,
  created_at asc
```

Derive this repo's identifier from `git remote get-url origin` (normalized
to `owner/repo`), then filter the returned rows to only those whose `repo`
column matches — the tool itself does not filter by repo. Keep the
remaining rows in the order returned (severity, then oldest first); that
ordering already reflects which finding to work on first. For the `issue`,
`why_it_matters`, `recommendation`, and `service` fields not included in
this tool's output, look them up with `sqlite_execute`:

```sql
select service, issue, why_it_matters, recommendation
from findings
where id = 42;
```

(Replace `42` with the finding's `id` from the filtered `findings_without_pr`
results.) Also fetch its locations:

```sql
select file_path, line_number from finding_locations where finding_id = 42;
```

### 3. Rule out findings already in flight or already decided

Before picking anything, find out what's already been tried so the same
finding doesn't get proposed twice. Use the finding's DB `id` — not
`code` — as the shared tag across branch names and PR titles. `code` (e.g.
`H-2`) is only unique *within one review*: `spring-boot-analyzer` restarts
numbering at 1 per severity on every run, so two unrelated findings in the
same repo from different analyzer runs can share the same `code`. `id` is
the numeric primary key and is unique across the entire database, so it's
safe to use for detecting prior attempts.

- **Branch convention:** `analysis-fix/<id>-<kebab-slug>`, e.g.
  `analysis-fix/137-stop-swallowing-transition-failures`.
- **PR title convention:** `[F<id>] <short description>`, e.g.
  `[F137] Stop swallowing runtime transition failures in BhnWebhookService`.
  Mention the finding's `code` and severity in the PR body for human
  readability (e.g. "originally flagged as H-2"), but never rely on `code`
  for matching.

Check both, across *all* states, not just open ones:

```bash
git fetch --all --prune
git branch -a | grep -i "analysis-fix/<id>-"
gh pr list --state all --json title,number,state \
  --jq '.[] | select(.title | test("\\[F<id>\\]"; "i"))'
```

A match in either place — open, closed, or merged — means a human has
already seen this finding proposed. Skip it regardless of the outcome: a
closed/rejected PR means a human decided against this fix, and re-proposing
it silently overrides that decision. If someone wants a specific finding
retried, that should be a deliberate ask, not something this skill infers.

### 4. Pick the next finding

Walk the filtered, ordered rows from step 2, taking the first finding that
isn't ruled out by step 3. If every finding already has a branch or PR, or
step 2 returned zero findings for this repo, stop and report that clearly
instead of inventing something to do.

### 5. Hand the finding to Superpowers as a pre-scoped brief

Superpowers normally opens with `brainstorming` — an interactive,
back-and-forth design conversation with a human. There's no human here, so
run it in self-answer mode instead of skipping it: give it the finding's
Issue / Why it matters / Recommendation / Location(s) as the starting brief,
let it ask its normal clarifying questions, and answer them yourself by
reading the referenced files and applying the same judgment a careful
engineer would — not by guessing blindly.

Two things matter more than usual here because no one will catch scope creep
mid-session:

- **Keep it to this one finding.** If the investigation turns up related
  problems, note them in the PR description as follow-up suggestions —
  don't fold them into this change.
- **Bias conservative when genuinely ambiguous.** If answering a
  brainstorming question would require a business-rule judgment call that
  isn't inferable from the code or the recorded finding (e.g. "should this
  retry 3 times or 5?" with no precedent either way), pick the smallest,
  safest option and call it out explicitly in the PR description as
  something a reviewer should confirm — rather than silently committing to
  a guess.

### 6. Run the rest of the lifecycle normally

`using-git-worktrees` → `writing-plans` →
`subagent-driven-development`/`executing-plans` →
`test-driven-development` → `requesting-code-review` proceed the same way
Superpowers always runs them — none of those steps need a live human in the
loop, since they're structured around subagents reviewing subagents and
tests passing or failing objectively.

If `requesting-code-review` (or anything else in the process) surfaces a
problem that genuinely needs a human decision to resolve safely — a
destructive migration, an unclear security tradeoff, a design question with
no clear right answer — stop there. Leave the worktree and branch in place,
and report what's blocking it rather than forcing the process through to a
PR on a guess.

### 7. Finish with a draft PR — never a merge

`finishing-a-development-branch` normally offers a human a choice between
merge / PR / keep / discard. Override that here: this skill's only valid
outcome is opening a **draft PR**. Never merge, never discard the work.

- Push the branch and open the PR with `gh pr create --draft`, capturing its
  number and URL from the command's output.
- Title it with the `[F<id>] ...` convention from step 3, so future runs can
  detect it (both here and in step 1's already-open-PR check).
- In the PR body, quote the finding's `issue` and `why_it_matters` values
  looked up in step 2, summarize what the change does, and note explicitly
  that this is an automated proposal generated from that finding and needs
  human review before merging — plus call out any conservative judgment
  calls made per step 5.
- Record the PR against the finding via `sqlite_execute`:

  ```sql
  UPDATE findings
  SET pr_number = 123,
      pr_url = 'https://github.com/owner/repo/pull/123',
      status = 'in_progress',
      updated_at = datetime('now')
  WHERE id = 42;
  ```

  (Replace `123`/the URL with the values from `gh pr create --draft`'s
  output, and `42` with the finding's `id` from step 2.) Marking the finding
  `resolved` after merge is a separate, manual step for whoever merges the
  PR — out of scope for this skill.

### 8. Report back

Tell the user which finding was picked (`id`, `code`, severity, title), the
branch name, and the resulting PR URL — or, if step 1 skipped the whole run
because a resolver PR was already open, or step 4 or step 6 stopped early,
exactly why (an existing PR is still open, nothing left to work on, or what
needs a human decision).

## Why only one finding per run

Bundling multiple unrelated fixes into one PR makes it harder to review and
harder to revert independently if one part turns out wrong. Since this runs
unattended and repeatedly (e.g. on a schedule), the natural way to eventually
work through the whole backlog is many small, separately-reviewable PRs over
many runs — not one large one per run.

## Why only one open PR per repo at a time

If this skill kept opening new PRs on every scheduled run regardless of
what's still outstanding, a slow reviewer would end up facing a growing pile
of unreviewed automated PRs, and reverting or re-running becomes harder to
reason about. Capping it at one open resolver PR per repo means the backlog
drains at the pace humans actually review it, and there's never more than
one automated proposal competing for attention at once.
