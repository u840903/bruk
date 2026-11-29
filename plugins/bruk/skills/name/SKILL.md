---
name: name
description: Use when naming something new (a project, repo, package, service, CLI or tool), or when the user proposes or asks about a name, e.g. "I want to name it X", "what should I call this", "suggest a name", "is X a good name".
---

# Naming

Names are **Swedish words** with **no å, ä or ö**. Prefer **simple, non-compound words**.

## Rules

1. **Use a real Swedish word.** Don't invent words, mix in English, or use abbreviations.
2. **Don't use å, ä or ö.** Pick a word that has none of them. Don't transliterate: `bat` for `båt` or `hast` for `häst` changes the meaning or reads as a different word. If the best word contains å/ä/ö, find another word.
3. **Prefer non-compound words.** Use `bruk`, not `namnbruk`. Use a compound only when no single word fits, and say so when you do.
4. **Write it in lowercase** everywhere it's an identifier (repo, package, directory, CLI).
5. **Short is better.** One or two syllables is ideal, and it should be easy to type and say.
6. **The meaning should fit.** It can be literal or a metaphor, but the person should be able to see why the word fits the thing. A word with two fitting meanings is a bonus. Example: `bruk` means both "custom/practice" and "works/mill".

## When suggesting names

Give 3–5 candidates. For each one, show:

- the word
- what it means in Swedish (and an English translation)
- why it fits this project

Recommend one of them.

## When the user proposes a name ("I want to name it X")

Check X against the rules above. If it passes, confirm it in one line with its meaning. If it breaks a rule, say which rule and offer 2–3 alternatives that pass.

## Collision check

Before settling on a name, check whether the user already has a repo with that name:

```sh
gh repo view u840903/<name> >/dev/null 2>&1 && echo "taken" || echo "free"
```

If the project will be published to a registry (npm, PyPI, crates.io), mention whether the name is taken there as well.
