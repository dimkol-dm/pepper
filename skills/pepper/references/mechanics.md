# Mechanics

## Link format

Each swapped phrase is a Markdown link:

`[<target-language phrase>](<Reverso Context URL>)`

The URL points to Reverso Context in the `target→base` direction — the direction that lets a click show the meaning (`target` = the language you're learning, `base` = the language you actually replied in, which matches what the user wrote). For learning `es` from `en`:

`[de vez en cuando](https://context.reverso.net/translation/spanish-english/de+vez+en+cuando)`

Build the URL as:

`https://context.reverso.net/translation/<target>-<base>/<phrase with spaces as +>`

Language codes are in `references/languages.md`.

## Cadence

- Count follows `density`: `mild` ~1 chunk per paragraph, `medium` 2–3 (default), `spicy` 4–5. The user can still ask for more or fewer.
- Whole lexical chunks — a verb with its preposition, a common collocation — not single words.
- Grammatically seamless: the surrounding sentence (in the language you understand) must still parse with the target chunk dropped in. Include the preposition or governing word inside the chunk when the surrounding syntax needs it, so there's no dangling preposition.
- Occasionally slip in a phrase just above the learner's level — clear from context, but not one they'd produce on their own. That's where new vocabulary sticks.

## Level ladder

| level | swap this |
| --- | --- |
| `a1` | single common words, fixed greetings |
| `a2` | short everyday chunks, high-frequency verbs |
| `b1` | everyday collocations and phrasal verbs |
| `b2` | idiomatic chunks, natural phrasing |
| `c1` | register and nuance |
| `c2` | rarer idiom, stylistic precision |

Pick the row from `level` (default `b2`), then lean one notch above it.

## Spaced repetition

Deliberately reuse one or two phrases from earlier in the conversation (or from prior sessions, if the user mentions them). Reappearance consolidates the phrase.

## What not to pepper

Never swap code, file paths, commands, API or technical terms, names, or anything where a wrong reading breaks the instruction. Only everyday, non-technical speech.
