---
name: readme
description: Use whenever you write, rewrite, redo or edit a README in one of u840903's repos, and when creating a repo there. Holds the README layout and its rules. Full mode writes the README from scratch, only when asked or when the repo has none. Edit mode keeps the layout for any other README edit.
---

# README

One layout for every README, so readers know where things are and the repos read as one family.

## Scope

Only for repos owned by u840903. Anywhere else, ask before using this skill.

## Modes

- **Edit mode**, for any README edit: apply the rules below to the part you change, then run the checklist. Don't rewrite anything else. Call `tagline` only if the opening is missing or doesn't match the GitHub description.
- **Full mode**, only when the owner asks to write, rewrite or redo the README, or the repo has none:
  1. **Read the project:** manifests, CI workflows, tests, bench logs, screenshots, LICENSE, CLAUDE.md, CONVENTIONS.md, `docs/`, CHANGELOG, and the old README.
  2. **Get the opening from the `tagline` skill:** entry, IPA, tagline, GitHub and package description.
  3. **Write the README from scratch** in the layout. Use the old README as a source of facts and wording.
  4. **Run the checklist.**
  5. **Show the owner, then wait for their OK before committing:**
     - the full diff;
     - sections removed or moved, and why;
     - claims reworded or dropped, and why;
     - any description changes.

## Layout

Leave out a slot whose condition doesn't hold. Never fill a slot just to have it.

| # | Slot | When | Rule |
|---|---|---|---|
| 1 | Dictionary entry, `<hr />` | always | From `tagline`. No `#` heading. |
| 2 | Tagline | always | From `tagline`, on its own line. |
| 3 | Badges | if there is CI, a published package, or runtime versions on the registry | CI status, registry version, runtime versions. No license badge. |
| 4 | Exhibit | if about 10 lines of input and output, or a screenshot, show what it does | One code example, command with output, or screenshots. Skip it if it would only repeat Install. |
| 5 | Positioning | if the tagline doesn't say where the project fits | At most three sentences. |
| 6 | Claims | if a claim has proof | 0–4 bullets: `- **Claim.** One or two sentences ([proof](link)).` |
| 7 | `## Install` | if there is something to install | Shortest way to use it: prebuilt download or package manager first, build from source only when nothing else exists. |
| 8 | Free zone | as needed | Project-specific `##` sections. Usage (or the project's word for it) first, Benchmark last. H3 at most. |
| 9 | `## Development` | if there is code or a contributor workflow | Local commands for each CI check (build, test, lint, format), as a developer types them, linking the CI workflow as the source of truth. No CI: use the Makefile or manifest. Then, if present: bench command, how to release, debug tools (one line each), where to report issues and security problems. |
| 10 | `## Credits` | if anything is borrowed | Third-party code, data, assets and origins. |
| 11 | `## License` | always | `MIT. See [LICENSE](…).` |

Keep an existing heading when its content stays. Before renaming one, search the repo for references to it and tell the owner.

## Claims and proof

A claim links to proof in the repo:

- **A recorded result:** a Benchmark table or a result file. Quote a number only if it appears there. Data that isn't in the repo is allowed only when the README says it isn't published.
- **A section of the README** that shows it.
- **A test, CI job or file that shows the behaviour.** A file proves only its own existence (type stubs for "Typed").
- **A screenshot**, for what can be seen.

If the proof doesn't support a claim, reword the claim to what the proof shows, or drop it, and tell the owner. If a quality word in the tagline ("fast", "forgiving") has no proven claim, report it and change nothing.

## Numbers

Never run benchmarks. Take numbers only from results already recorded in the repo. State the source next to the table: machine, OS, date, and version or commit, as far as the record gives them. With no recorded result, leave out the Benchmark section and any claim that needs it.

## What stays out

The README is for users. Leave out file trees, module maps, descriptions of internals and multi-step debugging procedures. Keep the public interface, behaviour, rules, and any section a claim links to.

Before removing a section, name it to the owner, say whether CLAUDE.md or `docs/` already covers it, and wait for their OK.

## Links in packaged READMEs

A README is packaged if `pyproject.toml` has `readme = "README.md"` or a build script reads README.md. In a packaged README, every relative link becomes a full GitHub URL, including `#anchor` links and the License link: `https://github.com/u840903/<repo>/blob/main/<path>` or `https://github.com/u840903/<repo>#<anchor>`. Tell the owner that PyPI shows the change only after the next release.

## License

Always MIT. If LICENSE is missing, propose the MIT text. Take the copyright holder from an existing u840903 LICENSE and use the current year. Commit it only after the owner's OK.

## Checklist

- [ ] Line 1 is the dictionary entry, line 3 is `<hr />`, the next text line is the tagline.
- [ ] No `#` heading. Install, if present, is the first `##`.
- [ ] The last `##` headings are Development (if present), Credits (if present), License, in that order.
- [ ] 0–4 claims, each in the claim format with a link.
- [ ] Every `#anchor` matches a heading.
- [ ] No file trees.
- [ ] No license badge.
- [ ] Packaged README: no relative links.
