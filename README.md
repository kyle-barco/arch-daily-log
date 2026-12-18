# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2893**
- Today's entries: **3**
- Today's note: `notes/2026-12-18.md`

### Latest Entry

- Timestamp: `2026-12-18T16:45:47+08:00`
- Title: **Retry only safe operations**
- Category: `Networking`
- Source: https://www.rfc-editor.org/rfc/rfc9110
- Summary: Not all requests should be retried blindly; non-idempotent calls need safeguards or idempotency keys.

### Top Categories

- `APIs`: 145
- `Architecture`: 145
- `Backend`: 145
- `Code Quality`: 145
- `Databases`: 145

### Recent Timeline

- `2026-12-18T16:45:47+08:00` | **Retry only safe operations** (Networking)
- `2026-12-18T10:32:49+08:00` | **Batch similar tasks** (Productivity)
- `2026-12-18T07:21:04+08:00` | **Keep runbooks close to code** (Documentation)
- `2026-12-17T16:52:22+08:00` | **Use exponential backoff with jitter** (Reliability)
- `2026-12-17T10:38:11+08:00` | **Name intent, not mechanics** (Code Quality)
- `2026-12-17T06:22:39+08:00` | **Automate rollback paths** (DevOps)
- `2026-12-16T22:44:14+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-12-16T11:28:33+08:00` | **Optimize first contentful view** (Frontend)
- `2026-12-15T15:57:28+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-14T18:41:17+08:00` | **Log with stable keys** (Observability)
