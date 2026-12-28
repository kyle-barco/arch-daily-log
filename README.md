# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2922**
- Today's entries: **1**
- Today's note: `notes/2026-12-29.md`

### Latest Entry

- Timestamp: `2026-12-29T07:13:25+08:00`
- Title: **Add indexes for real query patterns**
- Category: `Databases`
- Source: https://use-the-index-luke.com/
- Summary: Measure slow queries first, then index based on predicates and sort order. Over-indexing harms write performance.

### Top Categories

- `Databases`: 147
- `Security`: 147
- `Testing`: 147
- `APIs`: 146
- `Accessibility`: 146

### Recent Timeline

- `2026-12-29T07:13:25+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-28T20:59:01+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-28T12:03:03+08:00` | **Write one behavior per test** (Testing)
- `2026-12-28T07:46:55+08:00` | **Use virtual environments by default** (Python)
- `2026-12-27T16:44:29+08:00` | **Prefer small focused commits** (Git)
- `2026-12-27T10:08:48+08:00` | **Write decisions down** (Leadership)
- `2026-12-26T22:52:19+08:00` | **Keyboard support is a baseline** (Accessibility)
- `2026-12-26T16:05:53+08:00` | **Measure before tuning** (Performance)
- `2026-12-25T17:43:05+08:00` | **Fail fast on lint and tests** (CI/CD)
- `2026-12-25T10:51:24+08:00` | **Retry only safe operations** (Networking)
