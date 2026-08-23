# flows-marketplace

A personal Claude Code marketplace for various workflow skills.

This marketplace currently ships one plugin:

- **`flows`** — general-purpose skills collection:
  - [`spring-boot-analyzer`](skills/spring-boot-analyzer/SKILL.md) — analyzes
    a Java Spring Boot codebase for anti-patterns and design problems,
    recording severity-ranked findings in the shared `arch-review.db`
    SQLite database.
  - [`spring-boot-resolver`](skills/spring-boot-resolver/SKILL.md) —
    picks the highest-risk unresolved finding from the shared
    `arch-review.db` SQLite database and autonomously proposes a fix as a
    draft PR, using the
    [Superpowers](https://github.com/obra/superpowers) development
    lifecycle.

  See [`skills/README.md`](skills/README.md) for how to add another one.

## Install

```
# Add this marketplace
/plugin marketplace add jwickard/flows-marketplace
/plugin install flows@flows-marketplace

# Copilot CLI equivalent
copilot plugin marketplace add jwickard/flows-marketplace
copilot plugin install flows@flows-marketplace
```
