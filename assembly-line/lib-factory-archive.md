# lib-factory-archive

## Overview

`lib-factory-archive` is a **private archive** of the pre-1.0 history of `@assemblyline/lib-factory` (v0.1.0). It preserves the early codebase that was forked from FinOpsBricks' `@fob/lib-worker`. This is not the active version of the library — the canonical, actively developed version lives in the `lib-factory` repo.

The library's business purpose is identical to the current `lib-factory`: it is the shared runtime engine that every Assembly Line factory repo depends on. It runs the poll-run-report loop, provides the step definition API (`defineStep()`), manages local file-based workpiece queues ("bins"), and handles all communication back to the Orchestrator.

Core mechanics preserved in this archive:
- Factory sessions register with the Orchestrator under a `FACTORY_LOCATION` identifier (one session per org/location).
- The session polls `/api/factory/poll` every 2 seconds for new tasks.
- Workpieces flow through a 5-bin lifecycle: `input → doing → output → done / failed`.
- Two watchers drive event-based triggering: bin-watcher (conveyor stations) and intake-watcher (line-head stations).
- Steps are defined with Zod schemas and a config template system (`{{env.VAR}}`, `{{step_slug.field}}`).

## Tech Stack

- **Language/Runtime:** JavaScript (ES Modules), Node.js >= 18
- **Dependencies:** `dotenv`, `ejs`, `zod`, `zod-to-json-schema`
- **Testing:** Node's built-in test runner
- **No database, no server, no Docker**

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `lib-factory` | The active successor — this archive preserves the pre-1.0 history |
| `orchestrator.assemblyline.sh` | The hosted service this library communicates with |
| `factory-*` repos | Consumed this version before upgrading to current lib-factory |
| `al-factory` | Deprecated CLI that worked alongside this library |
| `finopsbricks/lib-worker` | The upstream this was forked from |

## Key Directory Structure

```
lib-factory-archive/
├── src/
│   ├── index.js                 # All public exports
│   ├── factory.js               # startFactory() — polling loop
│   ├── orchestrator.js          # HTTP calls to orchestrator
│   ├── define-step.js           # defineStep(), createHandler()
│   ├── discover-steps.js        # discoverSteps(), createGetHandler()
│   ├── bin-watcher.js           # Conveyor event loop
│   ├── intake-watcher.js        # Line-head inbox loop
│   ├── files.js                 # moveWorkpieces(), listWorkpieces()
│   ├── renderLocal.js           # EJS template rendering
│   ├── steps/move_files.js      # Built-in conveyor step
│   └── utils/                   # config-resolver, template-renderer, watched-stations, workpiece-station
├── docs/architecture/           # 10 architecture decision docs
├── test/                        # Test files
├── .claude/commands/            # Claude Code slash commands
└── CHANGELOG.md                 # Full version history from fork
```

## Setup and Run Instructions

**This is an archived library — not a standalone application.** It has no entry point binary, no Dockerfile, and no server.

**Running tests:**
```bash
npm test    # node --experimental-test-module-mocks --test 'test/**/*.test.js'
```

**Environment variables** (same as current lib-factory):

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `ORCHESTRATOR_API_KEY` | Yes | — | Per-org API key |
| `ORCHESTRATOR_API_SECRET` | Yes | — | Per-org API secret |
| `FACTORY_LOCATION` | Yes | — | Location identifier |
| `ORCHESTRATOR_URL` | No | `http://localhost:3000` | Orchestrator URL |
| `POLL_INTERVAL_MS` | No | `2000` | Polling frequency |
| `NODE_ENV` | No | — | `development` skips clearTemp() |

Note: the default `ORCHESTRATOR_URL` in this archive is `http://localhost:3000`, whereas the current `lib-factory` defaults to `https://orchestrator.assemblyline.sh`.
