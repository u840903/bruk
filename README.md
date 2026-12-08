**bruk** [brʉːk] *noun* (Swedish): 1. custom, practice, use. 2. a mill or works.

<hr />

Personal conventions that span all projects, packaged as a Claude Code plugin marketplace.

## Install

```
/plugin marketplace add u840903/bruk
/plugin install bruk@bruk
```

## What's in it

| Path | Kind | What it does |
|---|---|---|
| `plugins/bruk/core.md` | always on | Added to every session by a SessionStart hook. Keep it short. |
| `plugins/bruk/skills/name` | skill | Naming: Swedish words, no å/ä/ö, preferably non-compound words. |
| `plugins/bruk/skills/tagline` | skill | Repo descriptions and README openings: `[ipa] · tagline`, at most 100 characters. |

## Adding a convention

- **Applies to a specific task** (naming, scaffolding, releasing…): add `plugins/bruk/skills/<word>/SKILL.md`. The `description` decides when it triggers, so describe the situations it covers.
- **Applies all the time:** add a line to `core.md`.

After changing anything, bump `version` in `plugins/bruk/.claude-plugin/plugin.json`.
