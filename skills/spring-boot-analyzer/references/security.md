# Security Anti-Patterns

These generally deserve the highest severities among recorded findings, since the
"why it matters" is usually a direct path to a breach rather than a slow
accumulation of tech debt. Still calibrate: a hardcoded secret in a
`@Profile("test")`/test-fixture class pointed at a local sandbox is not the
same as one reachable in a production config path.

## Hardcoded secrets and credentials

**What it looks like:** API keys, passwords, connection strings, or signing
keys as string literals in Java source or checked into
`application.properties`/`application.yml` (rather than pulled from env vars,
a secrets manager, or `application-local.yml` excluded from version control).

**Why it matters:** Anyone with repo access (or anyone the repo is ever
leaked to) has the credential, and rotating it requires a code change.

**Default severity:** Critical if it's a real/production-looking credential;
Medium if it's clearly a local-dev placeholder — but still worth
recommending externalization either way.

## SQL/JPQL injection via string concatenation

**What it looks like:** A query built with `+` string concatenation or
`String.format` using untrusted input, via `JdbcTemplate`, `EntityManager`,
or a native query — instead of parameterized queries (`?`/named parameters)
or Spring Data derived/`@Query` methods.

**Why it matters:** Classic injection vector; if any of the concatenated
input is user-controlled, it's directly exploitable.

**Default severity:** Critical.

## Missing authorization checks

**What it looks like:** An endpoint that mutates or returns sensitive data
with no `@PreAuthorize`/`@Secured`/manual permission check, especially when
sibling endpoints in the same controller do have one — suggesting an
oversight rather than an intentional public endpoint.

**Why it matters:** Directly exploitable by anyone who can reach the
endpoint.

**Default severity:** Critical.

## Overly permissive CORS or disabled CSRF without justification

**What it looks like:** `@CrossOrigin(origins = "*")` on endpoints that
accept credentials/cookies, or `.csrf().disable()` in a `SecurityConfig` for
a session-cookie-based app without a documented reason (a stateless JWT API
disabling CSRF is normal and fine — flag only when the reasoning doesn't fit
the app's auth model).

**Why it matters:** Wildcard CORS with credentials enables cross-site
requests to ride the user's session; CSRF protection exists specifically to
prevent that class of attack for cookie-based auth.

**Default severity:** High.

## Sensitive data in logs

**What it looks like:** `log.info`/`log.debug` statements that include
passwords, tokens, full card numbers, or other PII in plaintext.

**Why it matters:** Logs are often shipped to less-restricted systems
(aggregators, third-party tools) than the primary data store, widening the
blast radius of a leak.

**Default severity:** High.

## Exposed Actuator endpoints

**What it looks like:** Spring Boot Actuator enabled with sensitive
endpoints (`/actuator/env`, `/actuator/heapdump`, `/actuator/beans`) reachable
without authentication, often because
`management.endpoints.web.exposure.include` is set to `*`.

**Why it matters:** `/env` and `/heapdump` can leak secrets and application
state directly; this is a well-known, frequently-exploited misconfiguration.

**Default severity:** Critical if reachable without auth in what looks like a
production profile; Medium if it's dev-only.

## Outdated / vulnerable dependency versions

**What it looks like:** A Spring Boot / Spring Framework / Jackson / Log4j
version in the build file with known CVEs (e.g. pre-2.17.1 Log4j2, very old
Spring Boot 1.x lines).

**Why it matters:** Known, often actively-exploited vulnerabilities with
public exploit code.

**Default severity:** Critical for versions with well-known RCE-class CVEs;
High otherwise. Note the specific version and, if you know the CVE, name it —
otherwise just flag "outdated, verify against current CVE databases" rather
than guessing at a CVE ID.

## Insecure deserialization

**What it looks like:** Deserializing untrusted input via Java's native
`ObjectInputStream`, or Jackson configured with polymorphic typing
(`@JsonTypeInfo` / default typing) accepting arbitrary class names from
request bodies.

**Why it matters:** A well-known RCE vector when the input is attacker
controlled.

**Default severity:** Critical.
