# Skills

Each skill lives in its own directory here, e.g. `skills/my-skill/SKILL.md`.

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md` with frontmatter:

   ```markdown
   ---
   name: skill-name
   description: Use when <trigger condition for when Claude should invoke this skill>
   ---

   # Skill Title

   ...guidance...
   ```

2. If the skill needs a per-project override file (like `AGENTS.md`), add a
   `skills/<skill-name>/AGENTS-template.md` alongside it.
3. No further registration is needed — `plugin.json` at the repo root already
   points to this `skills/` directory.
