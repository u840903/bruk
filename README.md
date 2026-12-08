**bruk** [brʉːk] *noun* (Swedish): 1. custom, practice, use. 2. a mill or works.

<hr />

Personal conventions for every project, as a Claude Code plugin marketplace

Each convention is either a skill, which Claude uses when the situation it describes comes up, or a line in `core.md`, which every session starts with.

## Install

```
/plugin marketplace add u840903/bruk
/plugin install bruk@bruk
```

To get a newer version: `/plugin marketplace update bruk`, then `/reload-plugins`.

## What's in it

| Path | Kind | What it does |
|---|---|---|
| `plugins/bruk/core.md` | always on | Added to every session by a SessionStart hook. Keep it short. |
| `plugins/bruk/skills/name` | skill | Naming: Swedish words, no å/ä/ö, preferably non-compound words. |
| `plugins/bruk/skills/tagline` | skill | The one-line pitch: the GitHub description as `[ipa] · tagline` (at most 100 characters), the README's dictionary entry and tagline, and the package description. |
| `plugins/bruk/skills/readme` | skill | The README layout for u840903's repos: an edit mode for everyday changes and a full mode that writes a README from scratch on request. |

## Development

- **Applies to a specific task** (naming, scaffolding, releasing…): add `plugins/bruk/skills/<word>/SKILL.md`. The `description` decides when it triggers, so describe the situations it covers.
- **Applies all the time:** add a line to `core.md`.

After changing anything, bump `version` in `plugins/bruk/.claude-plugin/plugin.json` and push to `main`. There is no CI. Designs live in `docs/designs/`.

## License

MIT. See [LICENSE](LICENSE).
