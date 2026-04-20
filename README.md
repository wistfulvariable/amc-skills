# amc-skills

Claude Skills catalog consumed by Agent Mission Control (AMC).

## Layout

- `index.json` — catalog manifest listing every available skill.
- `skills/<name>/` — one directory per skill, containing `SKILL.md` (plus any optional resources the skill needs).

## index.json schema

```json
{
  "version": 1,
  "updatedAt": "2026-04-20T00:00:00Z",
  "skills": [
    {
      "name": "hello-skill",
      "description": "Minimal example skill for catalog wiring",
      "version": "1.0.0",
      "path": "skills/hello-skill",
      "tags": ["example"]
    }
  ]
}
```

Fields: `version` (int), `updatedAt` (ISO 8601 UTC), `skills[]` with `name`, `description`, `version`, `path`, `tags`.

## Contributing

PRs welcome. To add a skill:

1. Create `skills/<name>/SKILL.md` with YAML frontmatter containing `name` and `description`.
2. Add a matching entry to `index.json` and bump `updatedAt`.

## Raw URL pattern

AMC fetches the catalog over raw URLs, e.g.:

```
https://raw.githubusercontent.com/wistfulvariable/amc-skills/main/index.json
```
