# Static Analysis Tooling & Grep Fallbacks

## Detecting configured tools

Check the build file for these plugins before assuming nothing is
configured:

**Maven (`pom.xml`)** — look inside `<build><plugins>` for:
- `maven-pmd-plugin` → run with `mvn pmd:check` or `mvn pmd:pmd` (report-only)
- `maven-checkstyle-plugin` → run with `mvn checkstyle:check`
- `spotbugs-maven-plugin` → run with `mvn spotbugs:check`
- ArchUnit is a test dependency, not a plugin — look for
  `com.tngtech.archunit` in `<dependencies>` and for test classes under
  `src/test/**` importing `com.tngtech.archunit.*`; run via the normal test
  command (`mvn test -Dtest=*ArchTest`) if such tests exist.

**Gradle (`build.gradle`/`build.gradle.kts`)** — look for these plugin IDs:
- `pmd` → run with `./gradlew pmdMain`
- `checkstyle` → run with `./gradlew checkstyleMain`
- `com.github.spotbugs` → run with `./gradlew spotbugsMain`
- ArchUnit as a `testImplementation` dependency → run via `./gradlew test`
  and look at the relevant test report.

If a run fails because of an unrelated build error (missing dependency,
compile error unrelated to this analysis), don't try to fix the build —
note in the review's `limitations` field that the tool couldn't be run and
fall back to manual review.

## When nothing is configured: grep-based fallback checks

These are starting points to locate candidates fast — always read the
surrounding code before calling something a finding; grep tells you where
to look, not whether it's actually a problem.

```bash
# Field injection
grep -rn "@Autowired" --include="*.java" -A1 | grep -B1 "private"

# Broad exception handling
grep -rn "catch (Exception" --include="*.java"
grep -rn "catch (Throwable" --include="*.java"

# Empty catch blocks (needs manual follow-up — this just flags candidates)
grep -rn -A2 "catch (" --include="*.java" | grep -B2 "^\s*}\s*$"

# Transactional self-invocation candidates: look at classes with multiple
# @Transactional methods, then manually check for same-class calls between them
grep -rln "@Transactional" --include="*.java"

# Hardcoded secrets (review matches manually — many will be false positives)
grep -rniE "(password|secret|api[_-]?key|token)\s*=\s*\"[^\"]{4,}\"" --include="*.java"
grep -rniE "(password|secret|api[_-]?key)\s*[:=]" --include="*.properties" --include="*.yml" --include="*.yaml"

# SQL built via concatenation
grep -rn "createQuery(\|createNativeQuery(\|jdbcTemplate\." --include="*.java" -B1 -A1 | grep "+ "

# Wildcard CORS
grep -rn "@CrossOrigin" --include="*.java"
grep -rn "allowedOrigins.*\*" --include="*.java"

# CSRF disabled
grep -rn "csrf()\s*\.disable" --include="*.java"

# Exposed actuator config
grep -rn "management.endpoints.web.exposure" --include="*.properties" --include="*.yml" --include="*.yaml"

# Static mutable fields
grep -rn "static [^f].*;" --include="*.java" | grep -v "static final"

# Missing tests: for each *Service.java, check whether a matching *ServiceTest.java exists
find . -name "*Service.java" -not -path "*/test/*"
find . -name "*ServiceTest.java" -o -name "*ServiceTests.java"

# OCP candidates: type-switches/if-else chains dispatching on an enum or type code
grep -rn "switch\s*(" --include="*.java" -A1 | grep -B1 "case "
grep -rln "instanceof" --include="*.java"

# DIP candidates: concrete instantiation of collaborators inside business logic
# (filter out plain collections/DTOs manually — this is a coarse starting point)
grep -rn "new \(Http\|Rest\|Jdbc\|.*Client\|.*Sdk\)" --include="*.java"

# ISP candidates: interfaces with a large method count (read manually, no hard threshold)
grep -rln "^interface \|^public interface " --include="*.java"

# LSP candidates: overrides that narrow the contract instead of fulfilling it
grep -rn "UnsupportedOperationException" --include="*.java"
```

Adjust patterns to the project's actual naming conventions (e.g. `Impl`
suffixes, non-`Service`-suffixed class names) rather than treating these as
exhaustive.
