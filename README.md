# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2933**
- Today's entries: **1**
- Today's note: `notes/2027-01-02.md`

### Latest Entry

- Timestamp: `2027-01-02T15:24:11+08:00`
- Title: **Retry only safe operations**
- Category: `Networking`
- Source: https://www.rfc-editor.org/rfc/rfc9110
- Summary: Not all requests should be retried blindly; non-idempotent calls need safeguards or idempotency keys.

### Top Categories

- `APIs`: 147
- `Architecture`: 147
- `Backend`: 147
- `Code Quality`: 147
- `Databases`: 147

### Recent Timeline

- `2027-01-02T15:24:11+08:00` | **Retry only safe operations** (Networking)
- `2027-01-01T19:50:45+08:00` | **Batch similar tasks** (Productivity)
- `2027-01-01T11:36:40+08:00` | **Keep runbooks close to code** (Documentation)
- `2027-01-01T06:59:42+08:00` | **Use exponential backoff with jitter** (Reliability)
- `2026-12-31T18:02:23+08:00` | **Name intent, not mechanics** (Code Quality)
- `2026-12-31T10:55:46+08:00` | **Automate rollback paths** (DevOps)
- `2026-12-31T06:28:40+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-12-30T16:40:54+08:00` | **Optimize first contentful view** (Frontend)
- `2026-12-30T09:44:04+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-29T21:03:45+08:00` | **Log with stable keys** (Observability)
