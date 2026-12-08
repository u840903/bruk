# The `readme` skill: one README structure for the u840903 repos

- **Author:** u840903
- **Status:** Approved
- **Date:** 2026-12-09

--------------------------------------------------------------------------------

## Overview

This design adds a skill to the bruk Claude Code plugin, called `readme`. It holds one README layout and the rules for filling it, and it gives Claude two ways to use them:

- **Edit mode:** keep a README in shape whenever it is edited.
- **Full mode:** write a README from scratch when asked.

The `tagline` skill already owns the dictionary entry and tagline at the top, and `readme` hands that part to it.

The design also covers a one-off rollout:

- `readme` rewrites the READMEs of bruk, snarlik, rapp and tegel.
- tegel and bruk get an MIT LICENSE.
- A copied copyright line is removed from snarlik's LICENSE.
- snarlik's package summary is aligned with its tagline.

## The Problem

The four public repos with code (bruk, snarlik, rapp, tegel) have READMEs that grew one at a time:

- **They share an opening and little else.** All four start with the dictionary entry and `<hr />`. snarlik and rapp then follow nearly the same order. tegel puts Build in the middle and has no Development or License section. bruk is 27 lines with its own headings.
- **The same idea has different names:** "Usage", "Use" and "How to play".
- **Claims aren't held to one standard.** Some bold claims carry numbers and a link to proof, and others ("Podcast-aware", "Typed", "One binary") don't. Some of those turn out to have proof in the repo, but the README doesn't point to it.
- **Contributor-only material sits next to user documentation:** a file tree in snarlik's and tegel's READMEs, and descriptions of internals in snarlik's and rapp's. It goes out of date whenever the code changes, and users don't need it.
- **Licensing is inconsistent.** snarlik and rapp are MIT. tegel and bruk have no license, so others have no right to copy, change or redistribute them. snarlik's LICENSE also names Kagi Search as a copyright holder, a line copied from rapp, where it belongs.
- **Nothing written down keeps this from drifting.** Each new README, and each edit Claude makes, starts from whatever the last one looked like.

The owner wants READMEs that readers can predict ("Install is the first section") and that read as one family. A skill in bruk gives Claude the layout in every session where the plugin is installed. Today that means the owner's sessions.

## Goals

**The skill:**

- **One written layout.** It is in `plugins/bruk/skills/readme/SKILL.md` and is under 100 lines, close to the size of `name` (about 42 lines) and `tagline` (about 65 lines). The layout table there is the normative rule.
- **One owner per rule.** `readme` has no rules for the entry, IPA, tagline, GitHub description or package description. Those stay in `tagline`.
- **Two modes:**
  - **Edit mode.** Any README edit keeps the layout, claim and audience rules for the part it changes, and runs the checklist.
  - **Full mode.** A full rewrite happens only when the owner asks for one, and for repos without a README.
- **Every claim points to proof in the repo.** A claim with no proof is reworded or dropped, and the owner is told.
- **Every number comes from a recorded result.** The skill never runs benchmarks. A number is shown only if it is already in the repo, with its source.
- **The README is for users.** Contributor-only material is left out: file trees, module maps and descriptions of internals. User documentation stays even though it changes with the code: the public interface, behaviour, game rules, and sections that claims link to. Keeping it current is the separate freshness issue.
- **The skill stays in scope.** It applies only to repos owned by u840903. Anywhere else it asks first.

**The rollout:**

- bruk, snarlik, rapp and tegel follow the layout and pass the checklist.
- tegel and bruk have an MIT LICENSE.
- snarlik's LICENSE no longer names Kagi.
- snarlik's wheel Summary and bruk's manifest descriptions equal their taglines.

## Non-Goals

- **Running benchmarks**, whether in the skill or in the rollout. Fresh numbers come from the owner running a benchmark and recording the result.
- **Keeping READMEs current as code lands on main** ("README freshness", a separate issue).
- **A shared structure for the repos themselves**, such as folders, CLAUDE.md and CI ("repo structure", a separate issue). This design adds `docs/designs/` to bruk only to hold itself.
- **flod.** It has no code yet. It gets a README through `readme` once it does.
- **Changing code or benchmarks** to make a claim true.
- **Choosing licenses.** The owner decided on MIT for every repo.

## Open Questions

- **Quality words in a tagline.** rapp's tagline starts "Fast, forgiving…". Should every quality word in a tagline need a proven claim in the claims slot, with the owner told when one is dropped? Or are taglines exempt from the proof rule, as a summary of the claims below them? Until this is decided, `readme` reports a tagline quality word that has no proven claim, and changes nothing.

## Critical User Journeys (CUJs)

### CUJ 1: A new project gets its first README

- **Given**: a u840903 repo with code and no README, and bruk installed.
- **When**: the owner asks Claude to write the README.
- **Then**: Claude runs full mode.
  - It gets the entry and tagline from `tagline`, which may ask the owner to confirm the IPA.
  - It writes the README in the layout, taking numbers only from recorded results.
  - It shows the README, plus the GitHub and package description changes, before anything is pushed.

### CUJ 2: A row is added to an existing section

- **Given**: rapp's README already follows the layout.
- **When**: Claude adds a row to "What it copes with" after a fix, as rapp's CLAUDE.md asks.
- **Then**: Claude runs edit mode.
  - Only that table changes, and the checklist still passes.
  - No rewrite and no call to `tagline`.

### CUJ 3: An existing README is rewritten

- **Given**: tegel's README doesn't follow the layout.
- **When**: the owner asks Claude to redo it.
- **Then**: Claude runs full mode. It reads the old README for facts and wording and writes the new one. It lists:
  - what moved;
  - what was removed and why;
  - which claims were reworded or dropped and why.

  It shows the full diff before committing.

### CUJ 4: A visitor reads two of the repos

- **Given**: a developer has read rapp's README.
- **When**: they open snarlik.
- **Then**: the layout is the same:
  - the tagline sits under the entry;
  - Install is the first heading;
  - the README ends with Development, Credits when present, and License;
  - each claim is a bold sentence with a link to its proof.

## Technical Plan (Architecture)

`readme` is a set of instructions that Claude follows. It runs no code of its own.

### The two modes

```text
 README edit (any) ──────────────► EDIT MODE
                                   keep layout + claim + audience rules
                                   for the changed part → run checklist
                                   (tagline only if the opening is
                                    missing or doesn't match)

 "write / rewrite / redo the
  README", or repo has none ─────► FULL MODE
   1. Scope   u840903's repo? otherwise ask
   2. Read    manifests, CI workflows, tests, bench logs, screenshots,
              LICENSE, CLAUDE.md / CONVENTIONS.md, docs/, CHANGELOG,
              the old README
   3. Opening `tagline`: entry, IPA, tagline, GitHub + package description
   4. Write   fill the layout from scratch; old README = source of
              facts and wording
   5. Check   run the checklist
   6. Show    full diff; removed or moved sections; reworded or dropped
              claims; description changes. Wait for the owner's OK.
   7. Commit  one commit for the README change
```

### The layout (normative)

Every slot is either "always" or "if <condition>". A slot whose condition doesn't hold is left out.

| # | Slot | When | Rule |
|---|---|---|---|
| 1 | Dictionary entry, then `<hr />` | always | From `tagline`. Replaces the `# name` heading. |
| 2 | Tagline | always | From `tagline`, on its own line. |
| 3 | Badges | if the repo has CI, a published package, or supported runtime versions on the registry | CI status, registry version, runtime versions (e.g. Python versions on PyPI). No license badge; License covers it. |
| 4 | Exhibit | if a short input and output (about 10 lines) or a screenshot shows what it does | One item: a code example, a command with its output, or screenshots (apps and games). Left out if it would only repeat Install. |
| 5 | Positioning | if the tagline doesn't say where the project fits | At most three sentences. |
| 6 | Claims | if a claim has proof | 0–4 bullets: `- **Claim.** One or two sentences ([proof](link)).` |
| 7 | `## Install` | if there is something to install | The shortest way from nothing to using it: a prebuilt download or package manager first, building from source only when nothing else exists. For a plugin, its install commands. |
| 8 | Free zone | as the project needs | Project-specific `##` sections. Usage, or the project's own word for it ("How to play"), comes first. Benchmark, if present, comes last. H3 is the deepest level. |
| 9 | `## Development` | if there is code or a contributor workflow | The local commands for each check CI runs (build, test, lint, format), in the form a developer types them, with a link to the CI workflow as the source of truth. Without CI, take them from the Makefile or manifest. Then, if they exist: the bench command, how to release, debug tools (one line each), and where to report issues and security problems. |
| 10 | `## Credits` | if anything is borrowed | Third-party code, data and assets, and the project's origins. |
| 11 | `## License` | always | `MIT. See [LICENSE](…).` |

**Existing headings are kept** when the content stays. Before renaming a heading, `readme` searches the repo for references to it (for example rapp's CLAUDE.md names "What it copes with") and tells the owner.

### Claims and proof

Each claim links to one of these, in the repo:

- **A recorded result.** That's a Benchmark table in the README or a result file, such as tegel's `bench/*.txt`. A claim may quote a number only if that number appears in the result it links to. Results from data that isn't in the repo are allowed only if the README says the data isn't published.
- **A section of the README** that shows it, e.g. "What it copes with".
- **A test, CI job or file that shows the behaviour**, e.g. a test that checks the podcast fields. A file can be proof only of its own existence, e.g. type stubs for "Typed".
- **A screenshot**, for what can be seen.

If the proof doesn't support a claim, `readme` rewords the claim to what the proof shows, or drops it, and tells the owner.

### Numbers

`readme` never runs a benchmark. A number comes only from a result already recorded in the repo, and the README states its source next to the table: machine, OS, date and version or commit, as far as the recorded result gives them. If there's no recorded result, the Benchmark section and any claim that depends on it are left out.

### What stays out

These are left out: file trees, module maps, descriptions of internals, and multi-step debugging procedures. Debug tools stay as one line each under Development. Before removing a section, `readme` names it to the owner, says whether CLAUDE.md or `docs/` already covers it, and waits for an OK.

### Links in packaged READMEs

`readme` checks whether the README is packaged: `readme = "README.md"` in `pyproject.toml`, or a build script that reads README.md. If it is, every relative link becomes a full GitHub URL, including `#anchor` links and the License link. For example, `https://github.com/u840903/<repo>/blob/main/<path>` or `https://github.com/u840903/<repo>#benchmark`. PyPI may not render heading anchors, and full URLs work either way. The owner is told that PyPI shows the change only after the next release.

### License

The README always ends with `## License` and `MIT. See [LICENSE](…).` If LICENSE is missing, `readme` proposes one: the MIT text, with the copyright holder line taken from an existing u840903 LICENSE and the current year. It commits the file only after the owner's OK.

### Checklist

Mechanical checks, run in both modes:

- Line 1 is the dictionary entry, line 3 is `<hr />`, and the next text line is the tagline.
- There is no `#` heading.
- `## Install`, when present, is the first `##`. The last `##` headings are Development (if present), Credits (if present) and License, in that order.
- Claims number 0–4, each in the claim format, each with a link.
- Every `#anchor` link matches a heading (a full URL with `#anchor` counts).
- There are no file trees.
- In packaged READMEs, there are no relative links.
- There is no license badge.

### Changes to bruk

- **`tagline` skill:** its README opening now puts the tagline directly after `<hr />`, with badges after it. Everything below the tagline belongs to `readme`.
- **`core.md`:** one new line pointing to `readme` for u840903's repos.
- **The README table:** a `readme` row.
- **Plugin version:** 0.3.0.

## Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| A full rewrite drops a fact or invents one | The README says something false or loses useful text | Full mode only on request. The full diff, the list of removals and the list of reworded or dropped claims are shown before every commit. |
| Public changes that a `git revert` doesn't undo: GitHub description, PyPI page (fixed per release), a LICENSE grant once published | Wrong text stays visible. A license grant can't be withdrawn for copies already taken | The owner approves each one first. The description is fixed with `gh repo edit`, and the PyPI page with the next release. The license grant is deliberate (MIT was decided). |
| The skill fires in a repo that isn't u840903's (work, clients) | MIT, Swedish entries and u840903 URLs proposed where they don't belong | The scope rule in the skill and in the `core.md` line: u840903's repos only, otherwise ask. |
| `tagline` and `readme` disagree about the opening | Two answers to the same question | `readme` holds no opening rules. It calls `tagline` and checks only position. |

## Alternatives Considered

### Alternative A: Every README has every section

- **Pros**: The most predictable option.
- **Cons**: bruk and tegel would get empty or padded sections.
- **Reason for Rejection**: Fixed edges with a free zone between them give most of the recognisable look. The slots are conditional.

### Alternative B: Restructure existing READMEs instead of rewriting them

- **Pros**: Hand-written text survives word for word, and diffs stay small.
- **Cons**: Old structure and unsupported claims carry over.
- **Reason for Rejection**: The owner prefers a fresh rewrite when asked. Edit mode keeps everyday edits small, and the old README is read as a source.

### Alternative C: Put the layout inside the `tagline` skill

- **Pros**: One skill fewer.
- **Cons**: `tagline` would trigger on every README edit and mix one line's rules with a whole document's.
- **Reason for Rejection**: One owner per rule.

### Alternative D: A fill-in template file

- **Pros**: The target shape is easy to see.
- **Cons**: The free zone differs too much between a game, a parser and a plugin.
- **Reason for Rejection**: A table of conditional slots describes the layout without forcing content.

### Alternative E: Leave out everything that changes with the code

- **Pros**: Nothing in the README can go out of date.
- **Cons**: It would remove the API, CLI flags, game rules and the sections claims link to.
- **Reason for Rejection**: The line is drawn by audience. Freshness is a separate issue.

### Alternative F: A required code block near the top

- **Pros**: Developers see what using it looks like right away.
- **Cons**: tegel has nothing to type, and in bruk the install commands are the demo.
- **Reason for Rejection**: It became the optional exhibit slot.

### Alternative G: The skill runs benchmarks

- **Pros**: The numbers are fresh at every rewrite.
- **Cons**:
  - It needs dependencies, databases or devices.
  - It runs repo code.
  - Tables would mix fresh and old numbers.
  - Results depend on the machine, so two runs never match.
  - Some data isn't in the repo.
- **Reason for Rejection**: The owner chose recorded results only. Running benchmarks is the owner's job.

### Alternative H: A checker script, run by the skill or by CI

- **Pros**: Mechanical checks become deterministic and also catch edits made outside Claude.
- **Cons**: Code to maintain in four repos, plus CI wiring, for checks the skill already lists.
- **Reason for Rejection**: Not needed yet. Worth revisiting if READMEs drift through edits made outside Claude.

### Alternative I: Another license

- **Reason for Rejection**: No license, PolyForm Noncommercial and AGPL-3.0 were considered, and the owner decided on MIT.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

Paths are relative to `/Users/u/p`. Every commit ends with the trailer `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` and is pushed only after the owner has seen its diff.

### Rollout steps

1. **Prepare.**
   - **bruk, snarlik and tegel:** each must be clean apart from this design doc and fast-forward with `git -C <repo> pull --ff-only`. If not, stop and ask the owner.
   - **rapp:** run `git -C rapp fetch`, then `git -C rapp worktree add --detach ../rapp-readme origin/main`. The local branch `feat/itunes-episode-markers` is left alone.
2. **bruk, commit 1:** items 1–7 below. Push.
3. **The owner runs** `/plugin marketplace update bruk` and `/reload-plugins`. `bruk:readme` must appear in the skills list.
4. **bruk, commit 2:** item 8, written by `readme` in full mode. Push.
5. **snarlik:** items 9–11, one commit. Push.
6. **rapp:** item 12, one commit, in `rapp-readme`. Push with `git -C rapp-readme push origin HEAD:main`, then run `git -C rapp worktree remove ../rapp-readme`.
7. **tegel:** items 13–14, one commit. Push.

For each README, `readme` reports any difference between its output and the notes below. The notes record decisions only the owner can make.

### Target Files to Create/Modify

#### 1. `bruk/plugins/bruk/skills/readme/SKILL.md` (Create)

- **Type / Scope**: Claude Code skill (instructions only).
- **Proposed Changes**:
  - **Frontmatter:** `name: readme`. The description triggers on writing, rewriting or redoing a README, on creating a repo, and on any README edit (edit mode). It says the skill applies only to u840903's repos.
  - **Sections:**
    - Scope
    - Modes (edit, full)
    - Layout table
    - Claims and proof
    - Numbers
    - What stays out
    - Links in packaged READMEs
    - License
    - Show before commit
    - Checklist
  - The content is the Technical Plan's rules, under 100 lines, in the short imperative style of `name` and `tagline`.

#### 2. `bruk/plugins/bruk/skills/tagline/SKILL.md` (Modify)

- **Type / Scope**: Claude Code skill.
- **Proposed Changes**:
  - **Item 2 of the opening list** becomes: "**README opening:** a dictionary entry for the name, then `<hr />`, then the tagline on its own line, not bold. Badges and everything after them belong to the `readme` skill."
  - **The "README opening" example** gets a tagline line after `<hr />`, e.g. `Crank-controlled brick-breaker for Playdate, written in C`.

#### 3. `bruk/plugins/bruk/core.md` (Modify)

- **Type / Scope**: always-on instructions.
- **Proposed Changes**: add a third bullet: "- In u840903's repos, use the `readme` skill whenever you write or edit a README."

#### 4. `bruk/plugins/bruk/.claude-plugin/plugin.json` (Modify)

- **Type / Scope**: plugin manifest.
- **Proposed Changes**:
  - `"version": "0.3.0"`.
  - `"description": "Personal conventions for every project, as a Claude Code plugin marketplace"`, the tagline, per `tagline`.

#### 5. `bruk/.claude-plugin/marketplace.json` (Modify)

- **Type / Scope**: marketplace manifest.
- **Proposed Changes**: both `description` fields become the same tagline.

#### 6. `bruk/LICENSE` (Create)

- **Type / Scope**: license.
- **Proposed Changes**: the text of `snarlik/LICENSE` without its Kagi line: MIT, `Copyright (c) 2026 Jan K. Griffioen-Järfalk`.

#### 7. `bruk/docs/designs/readme.md` (Add)

- **Type / Scope**: this design.
- **Proposed Changes**: committed in bruk commit 1, with status "Approved".

#### 8. `bruk/README.md` (Modify, written by `readme` in commit 2)

- **Type / Scope**: README.
- **Notes**:
  - Line 5 becomes the tagline line.
  - "What's in it" stays, with a `readme` row.
  - "Adding a convention" becomes `## Development`.
  - Install gains `/plugin marketplace update bruk`.

#### 9. `snarlik/README.md` (Modify, written by `readme`)

- **Type / Scope**: README, packaged (`tools/build_wheel.py` embeds it), so it uses full URLs.
- **Notes**:
  - **Badges:** CI and PyPI version. The MIT badge is removed.
  - **"One binary" stays,** linked to `.github/workflows/release.yml`, without the word "static".
  - **"Fast" keeps its recorded real-data figure,** with the existing source and "(not published)".
  - **"How it's fast" is internals:** propose removal, and ask.
  - **Development:**
    - the file tree is removed;
    - the commands are the local forms of the CI checks, and CI is linked;
    - a release line is added: push a `v*` tag.
  - **"Use" becomes "Usage":** rename the heading after checking for references to it.

#### 10. `snarlik/LICENSE` (Modify)

- **Type / Scope**: license.
- **Proposed Changes**: remove `Copyright (c) 2024 Kagi Search`. Nothing in snarlik refers to Kagi or fastfeedparser.

#### 11. `snarlik/tools/build_wheel.py` (Modify)

- **Type / Scope**: release tooling, one string.
- **Proposed Changes**: `"Summary: Near-duplicate string finder with PostgreSQL's pg_trgm scores, no database needed\n"`. No CHANGELOG entry now; the next release's notes mention it.

#### 12. `rapp-readme/README.md` (Modify, written by `readme`)

- **Type / Scope**: README, packaged (`readme = "README.md"`), so it uses full URLs.
- **Notes**:
  - **Badges:** the MIT badge is removed.
  - **"Typed"** links to `src/rapp/_rapp.pyi`.
  - **"Podcast-aware"** links to `tests/test_behaviour.py`, where `test_itunes_fields_and_enclosures` checks the fields.
  - **"What it copes with" keeps its heading,** because rapp's CLAUDE.md names it.
  - **"Background" becomes `## Credits`.**
  - **Development:**
    - the commands are the local forms of the CI checks, including `ruff check`;
    - the internals paragraph is removed (CLAUDE.md covers it);
    - the release and security lines stay.
  - **Benchmark keeps its recorded numbers.** The label "fastest of five runs" is corrected: feedparser runs once.
  - `pyproject.toml` already equals the tagline, and `LICENSE` keeps Kagi (its feeds come from fastfeedparser, as Credits says).

#### 13. `tegel/README.md` (Modify, written by `readme`)

- **Type / Scope**: README, game. No CI and no badges.
- **Notes**:
  - **Exhibit:** the two device screenshots.
  - **Performance claim:** "No dropped frames (over 25 ms) in the Stress test", linked to `bench/2026-11-29-2009.txt`.
  - **Install:** building from source with the current prerequisite list, because there is no release `.pdx`.
  - **Free zone:** `## How to play`, then `## Features` for the other feature bullets, without bold leads.
  - **Development:**
    - `make test`, `make bench` (needs a device), and the debug and "More tools" commands, one line each;
    - "Recording a game for debugging" is a multi-step procedure: propose moving it, and ask.
  - **"Project layout" is removed:** `docs/designs/` and CLAUDE.md cover it.

#### 14. `tegel/LICENSE` (Create)

- **Type / Scope**: license.
- **Proposed Changes**: the same text as item 6. The CC0 font and music stay in Credits.

### Verification Plan

- **Manifests**:
  - `python3 -m json.tool bruk/plugins/bruk/.claude-plugin/plugin.json`
  - `python3 -m json.tool bruk/.claude-plugin/marketplace.json`
- **Skill loads**: after step 3, `bruk:readme` is listed.
- **Checklist review**: the skill's checklist passes on all four READMEs.
- **Render**: `gh api markdown -f mode=gfm -f context=u840903/<repo> -F text=@<repo>/README.md`. The HTML must start with the entry paragraph, then `<hr>`, then the tagline paragraph.
- **Edit mode**: adding a row to rapp's "What it copes with" in a test edit changes only that table, and the checklist still passes.
- **Packaging**: after the snarlik push, CI's "Python wheel" step passes. That step builds the wheel from `tools/build_wheel.py` and the new README.

--------------------------------------------------------------------------------

*Drafted with EGM*
