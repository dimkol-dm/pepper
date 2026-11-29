# Languages

Reverso Context URL paths use full English language names. The direction is always `target-base`, where `target` = the language you're learning and `base` = the language you understand: the swapped phrase is in `target`, and the link translates it back into `base`.

| language | Reverso code |
| --- | --- |
| English | `english` |
| Spanish | `spanish` |
| French | `french` |
| German | `german` |
| Italian | `italian` |
| Portuguese | `portuguese` |
| Russian | `russian` |
| Japanese | `japanese` |
| Korean | `korean` |
| Chinese | `chinese` |
| Arabic | `arabic` |
| Hebrew | `hebrew` |
| Hindi | `hindi` |

Examples:

- learning Spanish from English → `https://context.reverso.net/translation/spanish-english/...`
- learning English from Spanish → `https://context.reverso.net/translation/english-spanish/...`

`base: auto` means "use the language the user writes in" (the language they understand).

## Per-language notes

- **Spanish** — mind the `tú`/`usted` register and regional `vosotros` (Spain) vs `ustedes` (Latin America) when choosing phrases; `spanish-english` covers all variants.
- **English** — the default language to learn for most people; `english-spanish` is the reverse direction for Spanish speakers.

If a language isn't listed, use its English name in the path (`swahili-english`, `finnish-english`, ...). Prefer phrases you're confident Reverso has an entry for.
