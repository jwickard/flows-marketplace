# Architecture & Layering Anti-Patterns

What to look for when reading through controllers, services, repositories,
and domain classes. Default severity is a starting point — adjust based on
how central the affected code path is.

## Fat / God controllers and services

**What it looks like:** A controller method with business logic (validation
rules, calculations, orchestration across multiple repositories) instead of
delegating to a service. Or a single service class that has grown to handle
an entire domain area (often named generically — `UserService`,
`OrderManager` — with 20+ methods and little cohesion).

**Why it matters:** Concentrates change risk, makes the class hard to test in
isolation, and usually signals no one has revisited the design as the
codebase grew.

**Default severity:** High if it's on a core/hot path; Medium otherwise.

## Controllers or services bypassing layers

**What it looks like:** A `@RestController` calling a `Repository` directly,
skipping the service layer entirely — or a service reaching into another
domain's repository instead of calling that domain's service.

**Why it matters:** Erodes the layering contract the rest of the codebase
relies on; transaction boundaries and validation logic living in the service
layer get silently skipped for these call paths.

**Default severity:** Medium, High if it skips validation/authorization logic
that the service layer would otherwise enforce.

## Anemic domain model

**What it looks like:** Entity/domain classes are pure data bags (getters and
setters only), with all behavior living in service classes that manipulate
entity fields directly.

**Why it matters:** Not automatically wrong (many teams choose this
deliberately), but worth flagging if it's inconsistent — some entities have
rich behavior and others don't, suggesting no shared convention.

**Default severity:** Low, unless the inconsistency itself is causing bugs
(e.g. invariants enforced in one place but not another).

## Circular dependencies

**What it looks like:** Two services or components depend on each other
directly, often "solved" with `@Lazy` on one side to work around a circular
bean creation error.

**Why it matters:** `@Lazy` here is a workaround for a design problem, not a
fix — it usually means two responsibilities should be split differently or
merged into one component.

**Default severity:** High — this tends to make the dependency graph hard to
reason about and often gets worse over time, not better.

## Leaking entities across the API boundary

**What it looks like:** JPA `@Entity` classes returned directly from REST
controllers instead of mapping to DTOs.

**Why it matters:** Couples the public API contract to the database schema —
a column rename becomes a breaking API change. Can also leak lazy-loaded
associations or internal fields (audit columns, password hashes) into
responses unintentionally.

**Default severity:** Medium, High if it leaks sensitive fields (bump this
into the security checklist too if so).

## Missing separation between config and code

**What it looks like:** Environment-specific values (URLs, thresholds,
feature flags) hardcoded in Java rather than externalized via
`application.yml`/`@ConfigurationProperties`.

**Why it matters:** Forces a rebuild/redeploy for what should be a config
change, and makes it easy to accidentally ship dev values to production.

**Default severity:** Medium.

## Package-by-layer instead of package-by-feature (note, don't over-index)

**What it looks like:** Top-level packages named `controller`, `service`,
`repository` rather than by domain/feature area.

**Why it matters:** Worth a mention if the codebase is large enough that this
is actively hurting navigability, but this is a matter of taste more than a
hard anti-pattern — don't rank it above Low/Medium on its own.

**Default severity:** Low.
