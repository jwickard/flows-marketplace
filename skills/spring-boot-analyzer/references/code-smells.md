# General Code Smells

Not Spring-specific, but still worth checking — these compound with the
architecture and framework-specific issues to make a codebase harder to
change safely.

## Exception swallowing

**What it looks like:** An empty `catch` block, or a `catch` that only logs
and continues when the caller has no way to know the operation failed.

**Why it matters:** Failures disappear silently instead of surfacing —
often discovered only when a downstream symptom shows up much later, far
from the actual cause.

**Default severity:** High if it's on a path involving data writes or
external calls (the operation could have partially failed); Medium
otherwise.

## Overly broad catch clauses

**What it looks like:** `catch (Exception e)` or `catch (Throwable t)` where
a specific exception type would do, especially when it's used to keep a loop
or batch job running past errors that should stop it.

**Why it matters:** Catches and masks bugs (like `NullPointerException`) that
have nothing to do with the failure the code was written to handle,
prolonging debugging.

**Default severity:** Medium.

## Oversized classes and methods

**What it looks like:** Classes well over ~300-400 lines, or methods over
~50-75 lines, especially with deep nesting (4+ levels of indentation).

**Why it matters:** Hard to hold in your head, hard to test in isolated
chunks, and usually a sign multiple responsibilities got merged into one
place over time.

**Default severity:** Medium, note it but don't treat length alone as
severe — pair it with a specific readability/testability consequence you
actually observed.

## Duplicated logic

**What it looks like:** The same validation, mapping, or calculation logic
copy-pasted across multiple classes rather than extracted to a shared
location.

**Why it matters:** Bug fixes and behavior changes have to be applied in
every copy, and they usually aren't — leading to subtle divergence over
time.

**Default severity:** Medium, consolidate into one finding per Workflow step
4 if it's the same duplicated block repeated many times.

## Mutable static state

**What it looks like:** `static` non-final fields used to hold mutable
data (caches, counters, "current user" style context) shared across the JVM.

**Why it matters:** Same concurrency risk as mutable singleton beans, but
harder to spot since it bypasses Spring's DI entirely — global state anyone
can reach from anywhere.

**Default severity:** High.

## Optional/null handling inconsistency

**What it looks like:** Some methods return `Optional<T>` for "may be
absent" results while structurally similar methods return `null`, with
callers not consistently checking either way.

**Why it matters:** Inconsistent contracts are what cause
`NullPointerException`s — callers can't tell from the method signature
whether they need to guard against absence.

**Default severity:** Medium if it has a documented history of NPEs; Low
otherwise (worth a mention, not a top-line risk on its own).

## Long parameter lists / primitive obsession

**What it looks like:** Constructors or methods taking 6+ parameters,
especially several of the same primitive type in a row (e.g. multiple
`String` or `boolean` parameters), making call sites error-prone (easy to
transpose two arguments of the same type without a compiler error).

**Why it matters:** Signals missing domain objects (a `Money` or
`DateRange` type instead of a raw `BigDecimal, String` pair) and makes call
sites fragile to reorder.

**Default severity:** Low.

## Weak test coverage on core business logic

**What it looks like:** No test files at all for a service class that
contains real business rules (as opposed to thin pass-through code), or
tests that only exercise the happy path with no edge cases.

**Why it matters:** Not a code smell in the class itself, but a strong
predictor that changes to that logic will regress silently. Check for a
corresponding test class/file, not full coverage percentages (you likely
don't have a coverage tool running).

**Default severity:** Medium, High if the untested logic is on a
payment/security/data-integrity path.
