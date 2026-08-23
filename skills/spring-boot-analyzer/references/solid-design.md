# SOLID Principles, GoF Pattern Misuse & OCP at the Service Level

SOLID violations and GoF anti-patterns are the *design*-level counterpart to
the structural issues in `architecture.md` — look here for problems in how
individual classes and service boundaries are shaped, not just how layers
are wired together. Evaluate each entry at whichever level it actually
appears: a single class, or an entire microservice boundary. When a finding
spans both (e.g. a type-switch inside a service that is also the reason new
integrations require touching a shared orchestrator), say so and use the
higher of the two severities.

## Open/Closed Principle (OCP) — class level

**What it looks like:** A method with a `switch`/`if-else if` chain
dispatching on a type code, enum, or `instanceof` chain, where adding a new
case means editing the method (e.g. `if (type == PAYPAL) ... else if (type ==
STRIPE) ...`). Growth of the business over time means this method has
accreted cases and keeps growing.

**Why it matters:** Every new variant requires modifying and re-testing
existing, working code instead of adding new code — regression risk grows
with each addition, and the class violates "closed for modification."

**Recommendation:** Extract a `Strategy`/`Handler` interface with one
implementation per case, selected via a `Map<Type, Strategy>` bean or
`@Autowired List<Strategy>` collected by Spring, instead of editing the
conditional. For behavior added *around* an existing type without changing
it, prefer `Decorator`. For construction logic that grows, prefer a
`Factory`/`Builder` over an expanding constructor or static `create()` method.

**Default severity:** Medium; High if the switch sits on a frequently-changed
business rule path (pricing, discounts, payment routing) where modification
risk is realized often, not theoretical.

## Open/Closed Principle (OCP) — service/architecture level

**What it looks like:** Adding a new integration, consumer, or business
variant requires modifying an existing, already-deployed service rather than
deploying something new alongside it. Common shapes: a central "orchestrator"
or "router" service with a hardcoded list of downstream services it calls: a
shared library that every consumer must upgrade in lockstep to pick up a
change; a REST endpoint whose response shape changes (rather than adds
fields) whenever a new consumer has different needs.

**Why it matters:** The same modification-risk problem as the class-level
case, but at deploy scale — a change meant for one new consumer forces a
redeploy (and re-test, re-approval) of a shared service that every other
consumer also depends on, and a bad change can take down unrelated
functionality.

**Recommendation:** Prefer additive extension points: publish domain events
and let new consumers subscribe (pub/sub) instead of the producer calling
them directly; add new API versions/fields rather than changing existing
response shapes; use a plugin/sidecar model (e.g. Envoy filters, Spring
`ApplicationListener` beans discovered via component scan) so new behavior
is registered, not wired into the core path. For a large service being
carved apart, `Strangler Fig` (route a subset of traffic to a new
implementation, leave the old path untouched until fully migrated) is the
architectural OCP pattern.

**Default severity:** High — this pattern tends to make every future change
progressively riskier and is expensive to unwind once several teams depend
on the shared modification point.

## Single Responsibility Principle (SRP)

**What it looks like:** A class or service whose reason to change spans
multiple unrelated concerns — e.g. a `UserService` that also formats emails,
computes billing totals, and validates addresses. Overlaps with "God
service" in `architecture.md`; note it here specifically when the fix is a
class split along responsibility lines rather than a layering fix.

**Why it matters:** Unrelated features become coupled through a shared
class — a change for one concern risks breaking another that happens to
live in the same file.

**Default severity:** Medium, High if unrelated concerns have already caused
a regression (check commit history/tests if available).

## Liskov Substitution Principle (LSP)

**What it looks like:** A subclass that overrides a method to throw
`UnsupportedOperationException`, return a sentinel/null the base class never
would, or otherwise narrows/breaks a contract the base type promises —
forcing callers to `instanceof`-check before invoking a method the base type
declares.

**Why it matters:** Defeats the point of polymorphism: code written against
the base type breaks for specific subtypes, and those checks tend to spread
throughout the calling code.

**Default severity:** Medium; High if the violation is discovered via a
production exception rather than by reading the code.

## Interface Segregation Principle (ISP)

**What it looks like:** A "fat" interface with many unrelated methods, where
most implementers only need a subset and stub or throw on the rest (e.g. a
`Repository` interface with both read and admin/destructive operations that
most callers shouldn't have access to).

**Why it matters:** Forces implementers and callers to depend on methods
they don't use, and makes it easy to accidentally invoke something
dangerous (e.g. a bulk-delete method) that leaked into an interface a
read-only consumer holds a reference to.

**Default severity:** Low, Medium if the unused surface includes a
destructive or security-sensitive operation reachable through a role that
shouldn't have it (bump into Security category if so).

## Dependency Inversion Principle (DIP)

**What it looks like:** A service class directly instantiating a concrete
dependency with `new` (a specific HTTP client, a JDBC connection, a specific
payment SDK class) instead of depending on an interface injected via Spring
DI — especially when that concern (money, external calls) later needs a
test double and can't get one without touching production code.

**Why it matters:** Makes the class untestable in isolation and couples
business logic to a specific implementation, defeating the purpose of
Spring's DI container.

**Recommendation:** Introduce an interface for the collaborator (e.g.
`PaymentGateway`), implement it with the concrete SDK client, and inject the
interface via constructor injection instead of instantiating the concrete
type with `new` inside business logic.

**Default severity:** Medium, Low if it's a stable JDK/stdlib type
(`new ArrayList<>()` is fine — this is about swappable collaborators, not
every object construction).

## GoF pattern misuse (beyond missing-OCP-pattern above)

**What it looks like:** A pattern used in name but not in substance — e.g. a
class named `*Singleton` that isn't actually thread-safe, a `*Factory` that
just calls `new` once with no branching logic (adds indirection with no
benefit), or a `*Builder` used for an object with only two fields (over-
engineering rather than under-engineering).

**Why it matters:** Adds indirection and cognitive overhead without the
benefit the pattern is supposed to provide — worth flagging as over-design
just as under-design is.

**Default severity:** Low — usually a maintainability/readability concern,
not a correctness risk, unless the mis-implemented `*Singleton` has an
actual thread-safety bug (then treat as a concurrency bug, High).
