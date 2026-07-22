# Claude Skills Catalog

Catalog of every skill installed in this Claude Code environment as of **2026-07-22** — **1212 unique skills** (deduped by name across plugin version dirs) from 11 sources.

| Source | Skills |
|---|---|
| anthropic-cybersecurity-skills | 817 |
| gtm-agents | 240 |
| claude-plugins-official | 69 |
| prime-radiant-marketplace | 28 |
| superpowers-dev | 15 |
| oboe-marketplace | 13 |
| minimalist-entrepreneur | 10 |
| personal (`~/.claude/skills`) | 8 |
| caveman | 6 |
| ponytail | 5 |
| lean4-skills | 1 |

## Files
- [`SKILLS.md`](SKILLS.md) — full list, grouped by source
- [`by-source/`](by-source/) — one markdown file per source
- [`skills.tsv`](skills.tsv) — raw `source \t name \t description`

## Regenerate
Scan `~/.claude/plugins` + `~/.claude/skills` for `SKILL.md`, read `name:`/`description:` frontmatter, dedup by name.
