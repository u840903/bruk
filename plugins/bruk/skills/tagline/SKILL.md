---
name: tagline
description: Use when writing or changing a project's one-line pitch: the GitHub repo description (the "About" box), the README's opening dictionary entry and tagline, or a package's short description. Also when creating a repo, publishing one, or when the user asks "what should the description say", "write a repo description", "improve the tagline", "update the About".
---

# Taglines

A project has one short pitch, and it shows up in three places. Keep all three in step:

1. **GitHub description:** `[ipa] · tagline`
2. **README opening:** a dictionary entry for the name, then `<hr />`, then the tagline on its own line, not bold. Badges and everything after them belong to the `readme` skill.
3. **Package description** (PyPI, crates.io, npm), if it has one: the tagline on its own, without the phonetics

People usually read the description in a list (pinned cards, search results, link previews) and decide in a couple of seconds whether to click. Write for that reader.

## Rules for the tagline

1. **Start with what it is.** Use a noun phrase that names the kind of thing ("feed parser", "brick-breaker", "plugin marketplace") and what it is for or runs on ("for Python", "for Playdate"). Don't write "A tool that…", and don't repeat the project's name.
2. **Don't start with "A" or "An".** Write "Crank-controlled brick-breaker…", not "A crank-controlled brick-breaker…".
3. **Give one claim that sets it apart, two at most.** Make it concrete and checkable: "same scores as PostgreSQL" rather than "blazing fast". No hype words (blazing, powerful, modern, simple, elegant).
4. **Mention the language only where it matters to the user.** "Written in Rust" matters for a Python package because it explains the speed. Leave it out when nobody who uses the project would care.
5. **Keep it to 100 characters or less**, not counting the `[ipa] · ` prefix. Count them. If it's longer, cut the second claim first.
6. **Write one phrase, with no full stop at the end.** Don't use em dashes, because the `·` is already the divider. Use sentence case.

## Phonetics

The phonetics are the IPA for the Swedish word the project is named after (see the `name` skill), in square brackets.

- **Use broad IPA for Standard Swedish**, in the style of a dictionary. Mark long vowels and long consonants with `ː`, and put stress on the first syllable with `ˈ` when the word has more than one syllable.
- **Use the Swedish sounds that dictionaries write:** `ʉ` for long u (`bruk` [brʉːk]), and retroflex sounds for r + consonant (`rl` → `ɭ`, `rn` → `ɳ`, `rt` → `ʈ`, `rd` → `ɖ`, `rs` → `ʂ`). In a compound, mark the second part with `ˌ`.
- **Mark it as unverified when you are unsure.** Give the user the IPA you chose and ask them to check it before you publish.
- **Use the same IPA everywhere.** The README entry and the GitHub description must match.

Examples: `tegel` [ˈteːɡɛl], `snarlik` [ˈsnɑːˌɭiːk], `bruk` [brʉːk], `rapp` [rapː], `flod` [fluːd].

## README opening

The first lines of the README are the dictionary entry, which replaces the `# name` heading, followed by a divider:

```markdown
**tegel** [ˈteːɡɛl] *noun* (Swedish): brick; roof tile.

<hr />

Crank-controlled brick-breaker for Playdate, written in C
```

Give the part of speech in full (*noun*, *adjective*, *verb*). Number the meanings when a word has more than one: `1. custom, practice, use. 2. a mill or works.` Don't explain the name again further down the README.

## Setting the GitHub description

```sh
gh repo edit u840903/<repo> --description "[<ipa>] · <tagline>"
```

Read it back with `gh repo view u840903/<repo> --json description -q .description`. Changing the description of a public repo is visible to everyone, so show the user the new text and get their OK before you set it.

## Examples

| Repo | Description |
|---|---|
| tegel | `[ˈteːɡɛl] · Crank-controlled brick-breaker for Playdate, written in C` |
| rapp | `[rapː] · Fast, forgiving RSS, Atom, RDF and JSON Feed parser for Python, written in Rust` |
| bruk | `[brʉːk] · Personal conventions for every project, as a Claude Code plugin marketplace` |

Too long, and two sentences: `Find every pair of strings with pg_trgm similarity above a threshold: the same pairs and scores as PostgreSQL, in a fraction of a second. CLI and Zig library.`
