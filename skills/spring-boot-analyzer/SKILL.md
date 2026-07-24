---
name: spring-boot-analyzer
description: Use this skill to analyze a Java Spring Boot codebase for anti-patterns, architecture problems, and design smells, producing a severity-ranked markdown report. Trigger it whenever the user asks to review, audit, assess, or "analyze" a Spring Boot (or general Java/Spring) application's code quality, architecture, or design — phrases like "review this Spring Boot service for issues", "what's wrong with this codebase", "audit our architecture", "check for anti-patterns/code smells", "give me a code quality report", or "second opinion on this module before we merge". Also use it whenever the user wants Java/Spring findings ranked by severity (Critical/High/Medium/Low), not just a free-form list.
---

# Spring Boot Anti-Pattern & Design Analysis

Produce a written report, not just a conversational summary. The value of this
skill is a durable markdown artifact someone can attach to a ticket, paste into
a PR description, or hand to a team lead — so always end by writing the report
file, even if you also explain highlights in the chat.

## Workflow

### 1. Scope the analysis

Confirm what's being analyzed before diving in — a single module, a specific
package, or the whole repo. Find the build file(s) (`pom.xml` /
`build.gradle[.kts]`) to confirm this is actually a Spring Boot project and to
see what module structure exists (multi-module Maven/Gradle builds should be
noted, since layering issues often hide at module boundaries).

If the user didn't say where to look, default to the whole repository but
mention in the report's Methodology section exactly what was in scope.

### 2. Check for existing static analysis tooling

Look at the build file for PMD, Checkstyle, SpotBugs, or ArchUnit
configuration. If one or more are already wired into the build:

- Run it (e.g. `mvn pmd:check`, `./gradlew checkstyleMain`, `mvn spotbugs:check`)
  and fold real findings into your report alongside your own review — a
  finding backed by an actual tool run is stronger evidence than manual
  reading alone.
- Don't add new analyzer plugins or config to the project just to run this
  analysis. If nothing is configured, that's fine — proceed with the
  checklist-driven manual review below and note in Methodology that no
  static analyzer was available.

See [references/tools.md](references/tools.md) for exact commands per build
tool and for grep-based fallback patterns you can use when no analyzer is
configured.

### 3. Read the code against the checklists

Work through the codebase systematically — controllers, services,
repositories/DAOs, config classes, domain/entity classes — rather than
skimming randomly. Four reference files hold the detailed checklists; read
whichever apply to what you find:

- [references/architecture.md](references/architecture.md) — layering
  violations, God classes, anemic domain models, tight coupling, fat
  controllers, missing separation of concerns.
- [references/spring-misuse.md](references/spring-misuse.md) — Spring/JPA
  specific misuse: field injection, `@Transactional` mistakes, N+1 queries,
  bean scope bugs, blocking calls in reactive code.
- [references/security.md](references/security.md) — hardcoded secrets,
  injection risks, missing authZ, permissive CORS/CSRF, exposed actuator
  endpoints, vulnerable dependency versions.
- [references/code-smells.md](references/code-smells.md) — exception
  swallowing, oversized methods/classes, duplication, mutable static state,
  weak test coverage signals.

Each reference file lists concrete things to grep or read for, why each one
matters, and which severity it typically warrants — use that as a default,
but adjust up or down based on actual context (a hardcoded secret in a
`@Profile("test")` fixture is not Critical the way one in production config
is).

### 4. Consolidate, don't enumerate every instance

If the same anti-pattern shows up in 30 files (e.g. field injection is used
everywhere), report it **once** as a single finding listing representative
locations and the total count, with a recommendation that addresses the
pattern systemically. A report that lists the same issue 30 times is less
useful than one that says "found in 30 classes, e.g. X, Y, Z — recommend a
lint rule to prevent recurrence." Reserve individual findings for issues that
are genuinely distinct or uniquely severe.

### 5. Assign severity

Use this rubric consistently across the report:

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | Actively exposes the app to a security breach, data loss/corruption, or production outage | Hardcoded production credentials, SQL built via string concatenation, missing authorization on a sensitive endpoint, unbounded resource leak that crashes under load |
| **High** | Not currently being exploited, but a serious correctness or architecture problem | Missing transactional boundaries around multi-step writes, N+1 queries on a hot path, business logic embedded directly in controllers bypassing the service layer, circular dependencies between core modules |
| **Medium** | Maintainability/design smell that raises risk over time without threatening correctness today | Field injection, God classes/services, inconsistent exception handling, missing tests on core business logic, config/magic-number sprawl |
| **Low** | Style or minor consistency issue | Naming inconsistencies, minor duplication, non-idiomatic but functionally fine Spring usage |

When a finding could plausibly sit at two levels, let *blast radius* decide:
something touching auth, money, or data integrity rounds up; something purely
cosmetic rounds down.

### 6. Write the report

Write the report to `docs/flows/analysis/spring-boot-analysis-report.md`,
relative to the root of whatever was analyzed (a single module's root if
scope was a module) — creating the `docs/flows/analysis/` directory if it
doesn't exist yet — unless the user names a different path. Use this exact
structure:

```markdown
# Spring Boot Analysis Report — <project/module name>

**Generated:** <date>
**Scope:** <paths/modules analyzed>

## Executive Summary

- Total findings: N (Critical: a, High: b, Medium: c, Low: d)
- 2-4 sentences on overall architectural health and the single biggest risk

## Findings

### Critical

#### [C-1] <short title>
- **Category:** Architecture | Spring Misuse | Security | Code Smell
- **Location(s):** `path/to/File.java:42` (+ N more, if consolidated)
- **Issue:** what's wrong, concretely
- **Why it matters:** the real-world consequence if left unaddressed
- **Recommendation:** the specific fix or pattern to adopt

(repeat for each Critical finding, then ### High, ### Medium, ### Low with the
same [C-#]/[H-#]/[M-#]/[L-#] numbering per section)

## Methodology

- What was in scope and what was excluded
- Static analysis tools run (if any), or note that none were configured
- Known limitations (e.g. static review only — code was not executed/profiled)
```

Keep findings specific and cite real file paths and line numbers you actually
observed — never fabricate a location. If you're not certain a suspected
issue is real (e.g. you can't confirm a query actually runs in a loop without
tracing call sites), say so under that finding rather than stating it as fact.

After writing the file, give the user a short summary in chat (counts by
severity and the 2-3 most important findings) and point them at the report
file rather than repeating its full contents inline.
