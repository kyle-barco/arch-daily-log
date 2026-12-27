# Daily Knowledge Repo MVP

Automated knowledge maintenance repository. It appends practical daily notes and keeps metadata fresh.

## AI Trend Source

- Optional daily live trend fetch uses Gemini API with Google Search grounding.
- Set `GEMINI_API_KEY` as a GitHub Actions secret to enable one daily `Tech Trends` entry.
- Without API key, the repo falls back to local `data/knowledge_pool.json` entries.

## Dashboard

- Total archive entries: **2919**
- Today's entries: **1**
- Today's note: `notes/2026-12-28.md`

### Latest Entry

- Timestamp: `2026-12-28T07:46:55+08:00`
- Title: **Use virtual environments by default**
- Category: `Python`
- Source: https://docs.python.org/3/library/venv.html
- Summary: Project-specific virtual environments prevent dependency leaks across projects and make builds more reproducible on CI.

### Top Categories

- `APIs`: 146
- `Accessibility`: 146
- `Architecture`: 146
- `Backend`: 146
- `CI/CD`: 146

### Recent Timeline

- `2026-12-28T07:46:55+08:00` | **Use virtual environments by default** (Python)
- `2026-12-27T16:44:29+08:00` | **Prefer small focused commits** (Git)
- `2026-12-27T10:08:48+08:00` | **Write decisions down** (Leadership)
- `2026-12-26T22:52:19+08:00` | **Keyboard support is a baseline** (Accessibility)
- `2026-12-26T16:05:53+08:00` | **Measure before tuning** (Performance)
- `2026-12-25T17:43:05+08:00` | **Fail fast on lint and tests** (CI/CD)
- `2026-12-25T10:51:24+08:00` | **Retry only safe operations** (Networking)
- `2026-12-25T06:47:41+08:00` | **Batch similar tasks** (Productivity)
- `2026-12-24T19:47:28+08:00` | **Keep runbooks close to code** (Documentation)
- `2026-12-24T12:20:03+08:00` | **Use exponential backoff with jitter** (Reliability)
