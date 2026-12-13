# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2882**
- Today's entries: **1**
- Today's note: `notes/2026-12-13.md`

### Latest Entry

- Timestamp: `2026-12-13T15:44:02+08:00`
- Title: **Add indexes for real query patterns**
- Category: `Databases`
- Source: https://use-the-index-luke.com/
- Summary: Measure slow queries first, then index based on predicates and sort order. Over-indexing harms write performance.

### Top Categories

- `Databases`: 145
- `Security`: 145
- `Testing`: 145
- `APIs`: 144
- `Accessibility`: 144

### Recent Timeline

- `2026-12-13T15:44:02+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-12T11:22:53+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-11T18:14:09+08:00` | **Write one behavior per test** (Testing)
- `2026-12-10T12:34:37+08:00` | **Use virtual environments by default** (Python)
- `2026-12-09T21:39:37+08:00` | **Prefer small focused commits** (Git)
- `2026-12-09T09:42:00+08:00` | **Write decisions down** (Leadership)
- `2026-12-08T12:44:05+08:00` | **Keyboard support is a baseline** (Accessibility)
- `2026-12-07T12:23:21+08:00` | **Measure before tuning** (Performance)
- `2026-12-07T07:18:28+08:00` | **Fail fast on lint and tests** (CI/CD)
- `2026-12-06T16:11:43+08:00` | **Retry only safe operations** (Networking)
