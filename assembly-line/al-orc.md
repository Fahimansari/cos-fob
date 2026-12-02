# al-orc

## Overview

`@assemblyline/al-orc` (v0.3.1) is a **dual-purpose Node.js package** for the Assembly Line platform — both a JavaScript client library and a CLI tool for the Orchestrator API.

**As a library:** It provides a credential-bound client via `alOrc({ api_key, api_secret })` with namespaced resource methods for lines, stations, work records, tags, supporting docs, and factory sessions. The library is deliberately pure — it never reads `process.env` or config files, making it safe for multi-tenant code managing multiple orgs.

**As a CLI (`al-orc`):** Operators authenticate (`al-orc login` → browser-based device-code flow), then push/pull line and station definitions, trigger station runs, and inspect work records. The core workflow is managing the canonical orchestrator entities that define an org's automation.

The business domain revolves around **lines** (sequences of stations that implement one SOP), **stations** (task definitions with ordered steps and config), **work records** (immutable execution records), **factory sessions** (heartbeats from running factory processes), and **tags** (labels for filtering).

## Tech Stack

- **Language:** JavaScript (ESM, Node.js >= 18), JSDoc types validated by TypeScript (`tsc --noEmit`)
- **CLI framework:** Yargs v17 — three-level command tree (`al-orc <resource> <action> [target]`)
- **Interactive prompts:** `@inquirer/prompts` v7
- **Config:** `js-yaml` v4 — profiles stored at `~/.assemblyline/al-orc/config.yml` (mode 0600)
- **HTTP:** Native `fetch` (Node 18+ built-in)
- **Testing:** Jest v29 with `--experimental-vm-modules`
- **No database, no server, no Docker**

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `orchestrator.assemblyline.sh` | The remote API this package is the client for |
| `al-control` | Complementary CLI — `al-orc` handles orchestrator definitions; `al-control` handles the factory floor |
| `lib-factory` | Referenced for step execution context — running steps is lib-factory's job, not al-orc's |
| `factory-*` repos | Use `.orchestrator/` directory convention (lines, stations, scenarios) that al-orc reads/writes |

Forked from `@finopsbricks/fob-orc` v0.2.0.

## Key Directory Structure

```
al-orc/
├── bin/cli.js                   # Shebang entry point
├── src/
│   ├── index.js                 # Library export: alOrc() factory + transport primitives
│   ├── http.js                  # Transport: fetch wrapper, apiGet/Post/Put/Patch/Delete, auto-pagination
│   ├── resources/               # lines.js, stations.js, work-records.js, tags.js, supporting-docs.js, factory-sessions.js
│   ├── cli/
│   │   ├── index.js             # Yargs root with all commands
│   │   ├── config-store.js      # Profile YAML store
│   │   ├── login.js             # Device-code browser auth flow
│   │   ├── lines/stations/work-records/tags/  # CLI handlers
│   │   └── utils/               # format.js, station-files.js, line-files.js
│   └── types/                   # JSDoc typedefs for API and general types
├── tests/                       # Unit tests (mocked fetch)
└── package.json
```

## Setup and Run Instructions

This is a CLI tool / library — not a server.

**As a CLI tool:**
```bash
npm install -g @assemblyline/al-orc

al-orc login                            # opens browser for device-code auth
al-orc status                           # verify credentials
al-orc lines push --all                 # push line definitions from .orchestrator/lines/
al-orc stations push --all              # push station definitions from .orchestrator/stations/
al-orc stations run EX0                 # trigger a station run
al-orc work-records list --station EX0  # inspect results
```

**As a library:**
```js
import { alOrc } from '@assemblyline/al-orc';
const orc = alOrc({ api_key, api_secret });
const { data: stations } = await orc.stations.list({ tag: 'daily' });
```

**Development:**
```bash
npm test              # jest with --experimental-vm-modules
npm run typecheck     # tsc (zero-emit type check)
npm start             # node bin/cli.js
```

**Configuration:** CLI profiles at `~/.assemblyline/al-orc/config.yml` (override via `AL_ORC_CONFIG_DIR`). Debug: `AL_DEBUG=1` for full stack traces. API auth uses `api-key` and `api-secret` custom headers.
