# lib-factory

## Overview

`@assemblyline/lib-factory` (v0.36.3) is the **runtime library that every Assembly Line factory repo depends on**. It is the engine that powers each factory: it runs the poll-run-report loop, provides the step definition API, manages local file-based workpiece queues ("bins"), and handles all communication back to the Orchestrator.

The core business logic it encapsulates:
- A factory "session" registers with the Orchestrator under a `FACTORY_LOCATION` identifier. Only one session per org/location is allowed at a time.
- The session polls `GET /api/factory/poll` every 2 seconds for new tasks. Tasks of different steps run concurrently; the same step never runs twice simultaneously.
- When a step completes, it reports success or failure and can attach documents, files, and reports to the work record.
- Workpieces (folders with a `pointer.json`) flow through a 5-bin lifecycle: `input → doing → output → done / failed`.

Two watchers drive event-based triggering: a **bin-watcher** (checks station bins every 10s and triggers conveyor stations when upstream bins have work) and an **intake-watcher** (triggers line-head stations when their inbox folder/file is non-empty).

## Tech Stack

- **Language/Runtime:** JavaScript (ES Modules), Node.js >= 18
- **Dependencies:** `dotenv`, `ejs` (template rendering), `zod` + `zod-to-json-schema` (step schema validation)
- **No database:** All workpiece state is local filesystem (`temp/stations/{station}/{bin}/`)
- **Protocol:** REST/HTTP to the Orchestrator (native `fetch`)
- **Testing:** Node's built-in test runner (`node --experimental-test-module-mocks --test`)

## Relationship to Other Repos

This library is the **central shared dependency** across the org's factory ecosystem:

| Repo | Role |
|---|---|
| `orchestrator.assemblyline.sh` | The hosted service this library talks to (poll, complete, failed, attach-*, disconnect) |
| `factory-*` repos | All consume this package via `npm install @assemblyline/lib-factory` |
| `al-control` | Control room CLI; reads factory directory structures this library creates |
| `al-orc` | Orchestrator CLI; shares the same default `ORCHESTRATOR_URL` |
| `al-factory` | Deprecated; this package's `factory` CLI replaced it |
| `lib-factory-archive` | Private archive of the pre-1.0 history (forked from FinOpsBricks' `lib-worker`) |

## Key Directory Structure

```
lib-factory/
├── bin/factory.js               # Executable `factory` CLI entry point
├── src/
│   ├── index.js                 # All public exports
│   ├── factory.js               # startFactory() — polling loop and session management
│   ├── define-step.js           # defineStep(), createHandler(), isStepDefinition()
│   ├── discover-steps.js        # discoverSteps(), createGetHandler()
│   ├── orchestrator.js          # attachDocument/File/Report/Workpieces, clearTemp
│   ├── bin-watcher.js           # startBinWatcher() — triggers conveyor stations
│   ├── intake-watcher.js        # startIntakeWatcher() — triggers line-head stations
│   ├── files.js                 # moveWorkpieces(), listWorkpieces(), isWorkpieceDir()
│   ├── renderLocal.js           # Co-located EJS template rendering
│   ├── steps/move_files.js      # Built-in conveyor step (lib-factory:move_files)
│   ├── cli/                     # factory CLI: args parsing, step list/run, stations
│   └── utils/                   # config-resolver, template-renderer, workpiece-station, etc.
├── docs/architecture/           # Design docs: polling, task structure, attach flows
└── test/                        # Test files + fixtures
```

## Setup and Run Instructions

**This is a library, not a standalone application.** It is published to npm and installed by factory repos. No Dockerfile, docker-compose, or Makefile.

**The CLI it ships** (`npx factory`) is invoked inside a factory repo:
```bash
npx factory steps list
npx factory steps run <slug> --station <CODE>
npx factory steps run <slug> --scenario <name>
npx factory steps run <slug> --empty
npx factory stations update-step-metadata
```

**Running tests:**
```bash
npm test    # node --experimental-test-module-mocks --test 'test/**/*.test.js'
```

**Environment variables** (consumed by factory processes using this library):

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `ORCHESTRATOR_API_KEY` | Yes | — | Per-org API key for orchestrator auth |
| `ORCHESTRATOR_API_SECRET` | Yes | — | Per-org API secret |
| `FACTORY_LOCATION` | Yes | — | Location identifier; one session per org/location |
| `ORCHESTRATOR_URL` | No | `https://orchestrator.assemblyline.sh` | Orchestrator base URL |
| `POLL_INTERVAL_MS` | No | `2000` | Polling frequency in ms |
| `NODE_ENV` | No | — | `development` skips `clearTemp()` so temp files persist |
