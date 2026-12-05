# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2870**
- Today's entries: **1**
- Today's note: `notes/2026-12-05.md`

### Latest Entry

- Timestamp: `2026-12-05T09:57:06+08:00`
- Title: **Use exponential backoff with jitter**
- Category: `Reliability`
- Source: https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- Summary: Backoff plus jitter avoids retry storms and improves recovery behavior when downstream systems are degraded.

### Top Categories

- `APIs`: 144
- `Architecture`: 144
- `Backend`: 144
- `Code Quality`: 144
- `Databases`: 144

### Recent Timeline

- `2026-12-05T09:57:06+08:00` | **Use exponential backoff with jitter** (Reliability)
- `2026-12-04T18:15:15+08:00` | **Name intent, not mechanics** (Code Quality)
- `2026-12-02T07:48:18+08:00` | **Automate rollback paths** (DevOps)
- `2026-12-01T13:10:45+08:00` | **Set realistic timeouts everywhere** (Backend)
- `2026-11-30T22:44:51+08:00` | **Optimize first contentful view** (Frontend)
- `2026-11-30T11:52:22+08:00` | **Keep boundaries explicit** (Architecture)
- `2026-11-30T06:53:37+08:00` | **Log with stable keys** (Observability)
- `2026-11-29T15:56:49+08:00` | **Design for idempotency** (APIs)
- `2026-11-29T08:33:23+08:00` | **Add indexes for real query patterns** (Databases)
- `2026-11-28T19:19:26+08:00` | **Rotate credentials on schedule** (Security)
