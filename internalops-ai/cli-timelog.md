# cli-timelog

## Overview

`@internalops/timelog` (v0.1.0) is a **dual-purpose Node.js package** — both a JavaScript API client library and a CLI tool (`timelog`) for the timelog.internalops.ai time-tracking service.

**As a CLI (`timelog`):** Users configure API credentials (`timelog config profiles add`), then start/pause/resume/stop sessions, append notes, classify time into categories, log past time, and pull statistics — all from the terminal. Output defaults to human-readable tables; `--json` flag outputs raw API data for piping.

**As a library:** It provides async functions (`startSession`, `listSessions`, `getStats`, etc.) that accept credentials and return API responses directly. Designed for use by workers and Assembly Line automations.

The CLI marks all sessions with `source: 'cli'` for audit trail purposes, distinguishing terminal entries from web app entries.

## Tech Stack

- **Language:** JavaScript (ESM, Node.js >= 18), JSDoc types
- **CLI framework:** Commander.js 15
- **Config:** `js-yaml` 4 — profiles stored at `~/.internalops/timelog/config.yml` (mode 0600)
- **HTTP:** Native `fetch` (Node 18+ built-in)
- **Testing:** Jest 29
- **No database, no server, no Docker**

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `timelog.internalops.ai` | The backend API this package is the client for (`/api/v1/` endpoints) |
| `console.internalops.ai` | Provides user identity — CLI authenticates via API keys, not browser sessions |
| `tne.internalops.ai` | Sibling app — no direct integration with this CLI |

## Key Directory Structure

```
cli-timelog/
├── bin/cli.js                     # Shebang entry point
├── src/
│   ├── index.js                   # Library export: async API client functions (pure, no console output)
│   └── cli/
│       ├── index.js               # Commander.js command tree
│       ├── session.js             # Handlers: start, current, pause, resume, stop, break, note, list, show, log, edit, delete
│       ├── category.js            # Handlers: list, create, edit, delete
│       ├── stats.js               # Handler: stats with date filters
│       ├── config-store.js        # Profile YAML store (~/.internalops/timelog/config.yml)
│       ├── format.js              # Output formatting (tables, durations, JSON)
│       └── dates.js               # Date/duration parsing (--from, --to, --planned)
├── tests/cli.test.js              # Unit tests (fetch mocking, credential resolution)
└── package.json
```

## Setup and Run Instructions

This is a CLI tool / library — not a server.

**As a CLI tool:**
```bash
npm install -g @internalops/timelog   # or npm link from this directory

timelog config profiles add alex --api-key tl_... --api-secret ...
timelog session start -i "working on feature" -c "Business/FOB" -p 45m
timelog session current
timelog session pause
timelog session resume
timelog session stop
timelog session list --today
timelog session log --start 2026-11-09T14:00 --end 2026-11-09T15:00 -i "call with team"
timelog stats --today --json
timelog category list
```

**As a library:**
```js
import { startSession, listSessions, getStats } from '@internalops/timelog';

const session = await startSession(
  { intention: 'deep work', category: 'Engineering' },
  { api_key: 'tl_...', api_secret: '...', api_url: 'https://timelog.internalops.ai' }
);
```

**Development:**
```bash
npm start             # node bin/cli.js
npm test              # Jest tests
```

**Configuration:** CLI profiles at `~/.internalops/timelog/config.yml` (override via `TIMELOG_CONFIG_DIR`). Debug: `TIMELOG_DEBUG=1` for full stack traces.

**Credential precedence:** `--profile` flag > `TIMELOG_API_KEY` / `TIMELOG_API_SECRET` env vars > current profile in config file.
