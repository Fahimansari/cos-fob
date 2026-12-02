# al-factory

## Overview

`@assemblyline/al-factory` (v0.1.1) is a **deprecated developer CLI tool** for the Assembly Line platform. Its purpose was to let developers run and debug factory steps locally, inspect bin state across production-style lines and stations, and manage factory sessions running under pm2.

**It is now archived.** Its `steps` commands migrated into `@assemblyline/lib-factory` (via `npx factory steps run`), and its bins/workpieces/procs commands migrated into `@assemblyline/al-control`. The README declares the repo deprecated in favor of those tools.

The CLI followed a `al-factory <resource> <action>` pattern across six resource groups: `steps`, `lines`, `stations`, `workpieces`, `procs`, and `config`. Key workflows included running a step handler locally with station config or a saved scenario, watching live bin counts across lines, tailing workpiece journeys in real time, and managing pm2-supervised factory processes.

The codebase originated as a fork of `@finopsbricks/fob-worker` v2.1.0.

## Tech Stack

- **Language:** JavaScript (ES Modules), Node.js >= 18
- **CLI framework:** Yargs v17
- **Environment:** dotenv v16
- **Interactive prompts:** `@inquirer/prompts` v7
- **Testing:** Jest v30 (ESM mode)
- **No database, no server, no Docker**

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `lib-factory` | Critical runtime dependency (loaded dynamically from factory repo's `node_modules/`). Steps commands now live in lib-factory |
| `al-control` | Replacement for bins/workpieces/procs commands |
| `al-orc` | Sibling CLI for Orchestrator (canonical station defs, work records) |
| `factory-template` | Starter template for factory repos that al-factory operated inside |
| `orchestrator.assemblyline.sh` | Reads env vars pointing to it but makes no API calls |

## Key Directory Structure

```
al-factory/
├── bin/al-factory.js           # Entry point
├── src/
│   ├── cli/
│   │   ├── index.js            # Full yargs command tree
│   │   ├── steps/              # list.js, run.js
│   │   ├── lines/              # list.js, show.js, status.js, empty-bins.js
│   │   ├── stations/           # status.js, empty-bins.js, update-step-metadata.js
│   │   ├── workpieces/         # list.js, show.js, watch.js
│   │   ├── procs/              # list.js, start.js, stop.js, restart.js, logs.js, monit.js
│   │   └── config/show.js
│   └── utils/                  # config, lib-factory-loader, station-files, line-state, factory-processes
├── tests/                      # Mirrors src/cli/ structure
├── docs/architecture/
└── package.json
```

## Setup and Run Instructions

This is a CLI tool — not a server. **Deprecated in favor of `lib-factory` + `al-control`.**

```bash
# Install (for historical reference)
git clone https://github.com/assemblyline-sh/al-factory.git
cd al-factory && npm install && npm link

al-factory --version
al-factory steps list
al-factory steps run <slug> --empty
al-factory lines status EX
al-factory workpieces show stations
al-factory config show

# Development
npm test
npm run test:coverage
```

**Environment variables** (read from factory repo's `.env` via dotenv): `ORCHESTRATOR_URL`, `ORCHESTRATOR_API_KEY`, `ORCHESTRATOR_API_SECRET`, `FACTORY_LOCATION`, `DEBUG`.
