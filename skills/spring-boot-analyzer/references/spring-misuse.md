# Spring & JPA-Specific Misuse

Framework-specific mistakes that generic "clean code" review wouldn't catch —
these require knowing how Spring's DI container, transaction proxies, and JPA
session actually behave.

## Field injection instead of constructor injection

**What it looks like:** `@Autowired` on a field rather than passing
dependencies through the constructor.

**Why it matters:** Makes the class impossible to construct without the
Spring container (hurts unit testing), hides required dependencies (no
compiler error for a missing one), and allows circular dependencies to exist
that constructor injection would surface immediately at startup.

**Default severity:** Medium. If it's pervasive across the codebase,
consolidate into a single finding per Workflow step 4 rather than listing
every occurrence.

## `@Transactional` self-invocation

**What it looks like:** A `@Transactional` method calling another
`@Transactional` method on `this` (same class) rather than through an
injected bean reference.

**Why it matters:** Spring's proxy-based AOP means the transactional advice
never fires for the inner call — the transaction "boundary" the code appears
to have doesn't actually exist. This is a correctness bug, not just a smell.

**Default severity:** High — usually Critical if the methods involved perform
multi-step writes that need to roll back together (e.g. payment + ledger
update).

## `@Transactional` on private methods, or the class isn't a Spring bean

**What it looks like:** `@Transactional` applied to a `private` method, or to
a class instantiated with `new` rather than obtained from the container.

**Why it matters:** Same root cause as self-invocation — Spring's default
proxying can't intercept calls to private methods, so the annotation is
silently ignored.

**Default severity:** High.

## N+1 query patterns

**What it looks like:** A loop that iterates over a collection fetched from
one query, then triggers a separate query per iteration — often via a lazy
`@OneToMany`/`@ManyToOne` association accessed inside the loop, or a
repository method called per-item instead of batched.

**Why it matters:** Scales linearly with data size and is one of the most
common causes of production slowdowns in Spring Data JPA apps. Look
especially at any loop that touches a lazy-loaded association.

**Default severity:** High if on a hot/user-facing path; Medium if in a
background/batch job where latency matters less (but still flag it — batch
jobs often become hot paths later).

**How to check:** Look for `@OneToMany`/`@ManyToMany` without `fetch =
FetchType.EAGER` or an explicit `@EntityGraph`/`JOIN FETCH`, combined with
code that iterates the parent collection and accesses the association.

## Mutable state in singleton-scoped beans

**What it looks like:** A `@Service`/`@Component` (default singleton scope)
with a non-final, mutable instance field that gets written to per-request
(e.g. a field used to accumulate or cache per-call data).

**Why it matters:** The bean is shared across every concurrent request —
mutable instance state here is a race condition waiting to happen under load,
even if it "works" in manual testing with one user.

**Default severity:** Critical if it can cause cross-request data leakage
(e.g. one user's data ending up in another's response); High otherwise.

## Blocking calls inside reactive code

**What it looks like:** In a WebFlux (`Mono`/`Flux`) codebase, a call to a
blocking JDBC repository, `RestTemplate`, or `Thread.sleep` inside a reactive
chain without offloading it to a bounded elastic scheduler.

**Why it matters:** Blocks one of the small number of event-loop threads,
which can stall unrelated requests under load — a subtle way to tank
throughput that won't show up until traffic increases.

**Default severity:** High.

## Overly broad component scanning / classpath scanning surprises

**What it looks like:** `@ComponentScan` on a very high-level package (or the
default base package covering unrelated modules), or `@SpringBootApplication`
placed somewhere that pulls in more beans than intended.

**Why it matters:** Slower startup, and beans from unrelated modules getting
wired in unexpectedly — usually only surfaces as a bug when someone adds a
same-named/same-typed bean in a different package.

**Default severity:** Low, Medium if it has already caused a duplicate-bean
or wrong-bean-wired issue.

## Missing or misconfigured `@Async` executor

**What it looks like:** `@Async` used without a configured `Executor` bean,
silently falling back to Spring's default `SimpleAsyncTaskExecutor`, which
creates a new (unbounded) thread per call rather than pooling.

**Why it matters:** Unbounded thread creation under load is a resource
exhaustion risk.

**Default severity:** High.
