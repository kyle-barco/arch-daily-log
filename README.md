# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2910**
- Today's entries: **2**
- Today's note: `notes/2026-12-24.md`

### Latest Entry

- Timestamp: `2026-12-24T12:20:03+08:00`
- Title: **Use exponential backoff with jitter**
- Category: `Reliability`
- Source: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- Summary: Backoff plus jitter avoids retry storms and improves recovery behavior when downstream systems are degraded.

### Top Categories

- `APIs`: 146
- `Architecture`: 146
- `Backend`: 146
- `Code Quality`: 146
- `Databases`: 146

### Recent Timeline

- `2026-12-24T12:20:03+08:00` | **Use exponential backoff with jitter** (Reliability)
- `2026-12-24T07:47:23+08:00` | **Name intent, not mechanics** (Code Quality)
- `2026-12-23T20:55:31+08:00` | **Automate rollback paths** (DevOps)
- `2026-12-23T13:53:22+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-12-23T08:04:39+08:00` | **Optimize first contentful view** (Frontend)
- `2026-12-22T20:52:39+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-12-22T13:17:01+08:00` | **Log with stable keys** (Observability)
- `2026-12-22T07:56:18+08:00` | **Design for idempotency** (APIs)
- `2026-12-21T16:10:55+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-12-21T09:52:51+08:00` | **Rotate credentials on schedule** (Security)
