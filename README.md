# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2927**
- Today's entries: **1**
- Today's note: `notes/2026-12-31.md`

### Latest Entry

- Timestamp: `2026-12-31T06:28:40+08:00`
- Title: **Set realistic timeouts everywhere**
- Category: `Backend`
- Source: https://sre.google/sre-book/addressing-cascading-failures/
- Summary: Explicit timeouts on outbound calls prevent thread exhaustion and keep cascading failures contained.

### Top Categories

- `APIs`: 147
- `Architecture`: 147
- `Backend`: 147
- `Databases`: 147
- `Frontend`: 147

### Recent Timeline

- `2026-12-31T06:28:40+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-12-30T16:40:54+08:00` | **Optimize first contentful view** (Frontend)
- `2026-12-30T09:44:04+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-29T21:03:45+08:00` | **Log with stable keys** (Observability)
- `2026-12-29T12:38:44+08:00` | **Design for idempotency** (APIs)
- `2026-12-29T07:13:25+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-28T20:59:01+08:00` | **Rotate credentials on schedule** (Security)
- `2026-12-28T12:03:03+08:00` | **Write one behavior per test** (Testing)
- `2026-12-28T07:46:55+08:00` | **Use virtual environments by default** (Python)
- `2026-12-27T16:44:29+08:00` | **Prefer small focused commits** (Git)
