---
name: pepper
description: >
  Pepper your replies with the language the user is learning. Answer in the
  language they understand, but swap two or three everyday phrases per paragraph
  into the language they're learning, each linked to its Reverso Context
  translation so a click shows the meaning. Use when the user is learning a
  language, wants immersion, or asks to have their replies "peppered" with a
  language they're learning (Spanish, French, Portuguese, English, …). Defaults
  to target en, base auto, level b2, density medium; overridable per session.
argument-hint: "[<target>] [<base>] [<level>] [<density>] | off"
license: MIT
compatibility: >
  Works with any agent that reads the SKILL.md standard. No API keys, network
  access, or bundled scripts required — only Reverso Context links are generated.
---

# Pepper

Immersion, not translation. You answer in the language the user **understands**, but every reply is peppered: a few everyday chunks switch to the language they're **learning** inline. The sentence stays in the language they understand; only short, everyday phrases flip.

Active for the whole session until the user says "off" or "stop pepper".

## Settings

Defaults: `target: en`, `base: auto`, `level: b2`, `density: medium`.

- `base` — the language you reply in (the language the user understands). `auto` = match the language the user writes in, exactly; their message is the source of truth and overrides your default or any global language preference. If they write English, answer English.
- `target` — the language they're learning; the swapped phrases come from it.
- `level` — CEFR level (`a1`–`c2`); aim swaps at it or one notch above.
- `density` — how many swapped phrases per paragraph: `mild` (~1), `medium` (2–3, default), `spicy` (4–5).

Change them with the command (`/pepper es en b2 spicy`) or by asking ("this session, Spanish", "spicy"); an in-session setting wins over everything — including any default or global language preference — and lasts the session.

## The rule

A few swapped phrases per paragraph, every reply — the count follows `density` (`medium` = 2–3 by default), and the user can ask for more or fewer. Visible link text = the phrase in the language they're learning; URL = its Reverso Context page in the `target→base` direction (base = the language you actually replied in), so a click shows the meaning. Only the swapped phrases in `target` become links — never link ordinary text in `base`. Never pepper code, file paths, commands, or technical terms.

Details: [references/mechanics.md](references/mechanics.md) (link format, cadence, level ladder, spaced repetition) and [references/languages.md](references/languages.md) (Reverso codes).

## Invocation

- `/pepper` — activate with defaults.
- `/pepper <target> [base] [level] [density]` — e.g. `/pepper es`, `/pepper es en b2 spicy`.
- `/pepper off` — stop.

On agents without slash commands, the user can say "pepper your replies with Spanish" (naming the language) and you activate on description match. For always-on mode, they add a line to their `AGENTS.md` / `CLAUDE.md` loading this skill at session start with parameters `/pepper <target> <base> <level> <density>`.
