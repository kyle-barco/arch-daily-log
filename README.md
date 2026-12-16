# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2887**
- Today's entries: **2**
- Today's note: `notes/2026-12-16.md`

### Latest Entry

- Timestamp: `2026-12-16T22:44:14+08:00`
- Title: **Set realistic timeouts everywhere**
- Category: `Backend`
- Source: https://sre.google/sre-book/addressing-cascading-failures/
- Summary: Explicit timeouts on outbound calls prevent thread exhaustion and keep cascading failures contained.

### Top Categories

- `APIs`: 145
- `Architecture`: 145
- `Backend`: 145
- `Databases`: 145
- `Frontend`: 145

### Recent Timeline

- `2026-12-16T22:44:14+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-12-16T11:28:33+08:00` | **Optimize first contentful view** (Frontend)
- `2026-12-15T15:57:28+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-14T18:41:17+08:00` | **Log with stable keys** (Observability)
- `2026-12-14T07:09:47+08:00` | **Design for idempotency** (APIs)
- `2026-12-13T15:44:02+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-12T11:22:53+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-11T18:14:09+08:00` | **Write one behavior per test** (Testing)
- `2026-12-10T12:34:37+08:00` | **Use virtual environments by default** (Python)
- `2026-12-09T21:39:37+08:00` | **Prefer small focused commits** (Git)
