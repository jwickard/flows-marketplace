---
name: spring-boot-fix-proposer
description: Use this skill to pick the single highest-risk unresolved finding from a spring-boot-analyzer report and autonomously attempt a fix for it using the Superpowers development lifecycle (brainstorming, isolated worktree, plan, subagent-driven implementation, TDD, code review), finishing in a draft PR for a human to review. Trigger it when the user asks to "work the next finding", "try to fix the top issue from the analysis report", "propose a fix for the highest-risk problem", or when this is invoked by a scheduled task following up on a spring-boot-analyzer run. Always resolves exactly one finding per invocation and never merges automatically — the draft PR is a proposal, not a completed change.
---

# Spring Boot Fix Proposer

Turns one finding from a `spring-boot-analyzer` report into a real, reviewed
code change proposal — without a human steering the coding session. It picks
the work, runs the Superpowers lifecycle to build it, and stops at a draft
PR. It never touches more than one finding per run, and it never merges,
force-pushes, or discards anything on its own.

## Requirements — stop early if these aren't met

- **A report to read from.** Expects
  `docs/flows/analysis/spring-boot-analysis-report.md` (the default location
  `spring-boot-analyzer` writes to) to already exist. If it's missing or
  looks stale relative to recent commits, say so and stop — don't invent
  findings or fall back to a fresh ad-hoc review; that's a different skill's
  job.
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

### 1. Parse the report into findings

Read the report and extract each finding's ID (`[C-1]`, `[H-2]`, etc.),
severity section, title, location(s), issue, why-it-matters, and
recommendation. Keep them in report order within each severity — that order
already reflects the analyzer's judgment about which instance of a pattern is
most representative.

### 2. Rule out findings already in flight or already decided

Before picking anything, find out what's already been tried so the same
finding doesn't get proposed twice. Use the finding ID as the shared tag
across branch names and PR titles:

- **Branch convention:** `analysis-fix/<id-lowercase>-<kebab-slug>`, e.g.
  `analysis-fix/h-2-stop-swallowing-transition-failures`.
- **PR title convention:** `[<ID>] <short description>`, e.g.
  `[H-2] Stop swallowing runtime transition failures in BhnWebhookService`.

Check both, across *all* states, not just open ones:

```bash
git fetch --all --prune
git branch -a | grep -i "analysis-fix/<id-lowercase>-"
gh pr list --state all --json title,number,state \
  --jq '.[] | select(.title | test("\\[<ID>\\]"; "i"))'
```

A match in either place — open, closed, or merged — means a human has
already seen this finding proposed. Skip it regardless of the outcome: a
closed/rejected PR means a human decided against this fix, and re-proposing
it silently overrides that decision. If someone wants a specific finding
retried, that should be a deliberate ask, not something this skill infers.

### 3. Pick the next finding

Walk severity order Critical → High → Medium → Low, taking the first finding
in report order at each level that isn't ruled out by step 2. If every
finding already has a branch or PR, or the report has zero findings, stop
and report that clearly instead of inventing something to do.

### 4. Hand the finding to Superpowers as a pre-scoped brief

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
  isn't inferable from the code or the report (e.g. "should this retry 3
  times or 5?" with no precedent either way), pick the smallest, safest
  option and call it out explicitly in the PR description as something a
  reviewer should confirm — rather than silently committing to a guess.

### 5. Run the rest of the lifecycle normally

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

### 6. Finish with a draft PR — never a merge

`finishing-a-development-branch` normally offers a human a choice between
merge / PR / keep / discard. Override that here: this skill's only valid
outcome is opening a **draft PR**. Never merge, never discard the work.

- Push the branch and open the PR with `gh pr create --draft`.
- Title it with the `[<ID>] ...` convention from step 2, so future runs can
  detect it.
- In the PR body, quote the finding's Issue and Why it matters from the
  report, summarize what the change does, link back to the analysis report
  path, and note explicitly that this is an automated proposal generated
  from that finding and needs human review before merging — plus call out
  any conservative judgment calls made per step 4.

### 7. Report back

Tell the user which finding was picked (ID, severity, title), the branch
name, and the resulting PR URL — or, if step 3 or step 5 stopped early,
exactly why (nothing left to work on, or what needs a human decision).

## Why only one finding per run

Bundling multiple unrelated fixes into one PR makes it harder to review and
harder to revert independently if one part turns out wrong. Since this runs
unattended and repeatedly (e.g. on a schedule), the natural way to eventually
work through the whole backlog is many small, separately-reviewable PRs over
many runs — not one large one per run.
