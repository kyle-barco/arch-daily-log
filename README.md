# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2885**
- Today's entries: **1**
- Today's note: `notes/2026-12-15.md`

### Latest Entry

- Timestamp: `2026-12-15T15:57:28+08:00`
- Title: **Keep boundaries explicit**
- Category: `Architecture`
- Source: https://12factor.net/
- Summary: Defining module boundaries early reduces accidental coupling and keeps refactors local instead of system-wide.

### Top Categories

- `APIs`: 145
- `Architecture`: 145
- `Databases`: 145
- `Observability`: 145
- `Security`: 145

### Recent Timeline

- `2026-12-15T15:57:28+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-14T18:41:17+08:00` | **Log with stable keys** (Observability)
- `2026-12-14T07:09:47+08:00` | **Design for idempotency** (APIs)
- `2026-12-13T15:44:02+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-12T11:22:53+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-11T18:14:09+08:00` | **Write one behavior per test** (Testing)
- `2026-12-10T12:34:37+08:00` | **Use virtual environments by default** (Python)
- `2026-12-09T21:39:37+08:00` | **Prefer small focused commits** (Git)
- `2026-12-09T09:42:00+08:00` | **Write decisions down** (Leadership)
- `2026-12-08T12:44:05+08:00` | **Keyboard support is a baseline** (Accessibility)
