# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2902**
- Today's entries: **3**
- Today's note: `notes/2026-12-21.md`

### Latest Entry

- Timestamp: `2026-12-21T16:10:55+08:00`
- Title: **Add indexes for real query patterns**
- Category: `Databases`
- Source: https://use-the-index-luke.com/
- Summary: Measure slow queries first, then index based on predicates and sort order. Over-indexing harms write performance.

### Top Categories

- `Databases`: 146
- `Security`: 146
- `Testing`: 146
- `APIs`: 145
- `Accessibility`: 145

### Recent Timeline

- `2026-12-21T16:10:55+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-21T09:52:51+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-21T06:58:38+08:00` | **Write one behavior per test** (Testing)
- `2026-12-20T18:59:34+08:00` | **Use virtual environments by default** (Python)
- `2026-12-20T13:26:29+08:00` | **Prefer small focused commits** (Git)
- `2026-12-20T08:19:15+08:00` | **Write decisions down** (Leadership)
- `2026-12-19T22:38:06+08:00` | **Keyboard support is a baseline** (Accessibility)
- `2026-12-19T10:38:58+08:00` | **Measure before tuning** (Performance)
- `2026-12-19T07:39:40+08:00` | **Fail fast on lint and tests** (CI/CD)
- `2026-12-18T16:45:47+08:00` | **Retry only safe operations** (Networking)
