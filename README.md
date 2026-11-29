<p align="center">
  <img src="assets/logo.png" alt="Pepper" width="200" height="200">
</p>

<p align="center"><b>Pepper your agent's replies with the language you're learning</b></p>

<p align="center">
  <a href="https://github.com/dimkol-dm/pepper"><img src="https://skills.sh/b/dimkol-dm/pepper" alt="skills.sh"></a>
  <a href="https://github.com/dimkol-dm/pepper/actions/workflows/validate.yml"><img src="https://github.com/dimkol-dm/pepper/actions/workflows/validate.yml/badge.svg" alt="Validate"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
</p>

An [Agent Skills](https://agentskills.io/) skill that makes your AI agent *pepper* its own replies: it answers in the language you understand, but swaps a few everyday phrases per paragraph (two or three by default) into the language you're learning — each linked to its [Reverso Context](https://context.reverso.net/) translation, so a click shows the meaning. Immersion, not translation: the sentence stays in your language, only a few chunks flip. Inspired by the [Toucan browser extension](https://jointoucan.com/), but for AI conversations.

## Why it works

*Pepper* leans on the same ideas as [Toucan's science](https://jointoucan.com/the-science-of-toucan), which rest on Stephen Krashen's theory of **language acquisition** — you absorb a language by using it in context, not by studying it:

- **Learn like a toddler.** Babies don't study grammar; they pick up patterns from people talking to them. *Pepper* has the agent talk *to you* with a few words of the language you're learning in every reply, so the patterns sink in naturally.
- **Read what you like.** You acquire more from content you chose than from assigned exercises. *Pepper* rides on conversations you're already having.
- **Keep stress low.** The *affective filter* — anxiety — blocks acquisition. No tests, no grades: just your normal chat, lightly *peppered*.

## What it does

Say you're learning Spanish. The AI agent answers in English and *peppers* the reply with everyday Spanish:

```
You: why is the build failing?

AI agent: Because [te saltaste un paso](https://context.reverso.net/translation/spanish-english/te+saltaste+un+paso) —
           [resulta que](https://context.reverso.net/translation/spanish-english/resulta+que) the config is missing a variable.
```

Code, paths, and commands are never swapped — only everyday speech.

## Screenshots

<img src="assets/screenshots/claude.png" alt="Pepper in Claude Code" width="700">

<img src="assets/screenshots/opencode.png" alt="Pepper in OpenCode" width="700">

## Install

The skill follows the open standard, so one `SKILL.md` works across agents — only the folder differs.

### Via skills.sh (auto-detects your agents)

```bash
npx skills@latest add dimkol-dm/pepper
```

Pick one agent with `-a <agent>` (`claude-code`, `opencode`, `codex`, `cursor`, …).

### Via Claude Code plugin

Pepper is also packaged as a [Claude Code plugin](https://code.claude.com/docs/en/plugins/overview), bundled in this repo's `.claude-plugin/marketplace.json`. Install it in one step (Claude Code 2.1.275+):

```
/plugin install pepper --marketplace dimkol-dm/pepper
```

or from the shell:

```bash
claude plugin install pepper --marketplace dimkol-dm/pepper
```

The plugin adds the `pepper` skill — it auto-loads by description match, and you can run it directly as `/pepper:pepper <target> <base> <level> <density>` (plugin prefix + skill name). Version is pinned to `1.0.0`, so you get updates when it changes.

### Manual

Clone anywhere, symlink the skill directory (not the repo root, so `references/` comes along):

```bash
git clone https://github.com/dimkol-dm/pepper ~/pepper
ln -s ~/pepper/skills/pepper ~/.claude/skills/pepper   # or your agent's dir
```

Per-agent directories:

| Agent | Skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex / ChatGPT | `~/.agents/skills/` |
| Gemini CLI | `~/.agents/skills/` or `~/.gemini/skills/` |
| Cursor | `~/.agents/skills/` or `~/.cursor/skills/` |
| VS Code / Copilot | `~/.copilot/skills/` (or project `.github/skills/`) |
| OpenCode | `~/.config/opencode/skills/` |

## Usage

```text
/pepper es            # learn Spanish — replies in the language you write (base auto)
/pepper es en b2      # learn Spanish, from English, at level b2
/pepper es en b2 spicy  # same, spicy density
/pepper               # activate with defaults (learn English)
/pepper off           # stop for this session
```

On agents without slash commands, ask in plain language — "pepper your replies with Spanish" — and name the language you're learning. The agent matches it against the skill's description.

## Settings

Defaults: `target en` (the language you're learning), `base auto` (the language you understand), `level b2`, `density medium`. Change them three ways:

1. **Command** — `/pepper <target> [base] [level] [density]`.
2. **In-session** — "this session, Spanish" (lasts the session).
3. **Always-on** — add the line below to your `AGENTS.md` / `CLAUDE.md` (see Activation modes).

`level` is a [CEFR level](https://en.wikipedia.org/wiki/Common_European_Framework_of_Reference_for_Languages) — how advanced the swapped phrases are:

| level | what it means |
| --- | --- |
| `a1` | beginner |
| `a2` | elementary |
| `b1` | intermediate |
| `b2` | upper-intermediate (default) |
| `c1` | advanced |
| `c2` | proficient |

`density` controls how many phrases get swapped per paragraph:

| density | swaps per paragraph |
| --- | --- |
| `mild` | ~1 |
| `medium` | 2–3 (default) |
| `spicy` | 4–5 |

Change it with the command (`/pepper es en b2 spicy`) or in-session ("this session, spicy").

## Activation modes

1. **By description** — the skill auto-invokes when the conversation is about learning a language, or when you ask to be *peppered*.
2. **By command** — `/pepper <target>` (Claude Code) or the `/` menu (Cursor/VS Code).
3. **Always-on** — add this line to your `AGENTS.md` / `CLAUDE.md` so every reply is *peppered* without invoking anything:

   ```text
   Load the `pepper` skill at session start and apply it to every reply, with parameters `/pepper <target> <base> <level> <density>`.
   ```

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Pull requests are welcome. Spotted a bug, or have an idea to make *Pepper* better? [Open an issue](https://github.com/dimkol-dm/pepper/issues) or send a PR.

## Support

Enjoy how *Pepper* works? [Buy me a coffee](https://www.buymeacoffee.com/dimkol.dm) ☕ — it keeps the skill maintained.
