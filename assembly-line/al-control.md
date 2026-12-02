# al-control

## Overview

`@assemblyline/al-control` (v0.3.1) is the **control room CLI** for the Assembly Line platform. Its business purpose is to let operators **watch and operate assembly-line factories** — either on the local machine or on remote hosts reached over SSH — without installing anything on those remote hosts.

The domain model: factories are repos that process "workpieces" through stations arranged in lines. Each station has bins (`input`, `doing`, `output`, `failed`, `done`). `al-control` surfaces this model: it shows live bin counts, lets you trace a workpiece's journey, surfaces failure reasons, clears or requeues stuck workpieces, and controls factory processes via pm2. It is explicitly read-and-operate only — no step execution, no arbitrary deletes.

The architectural centrepiece is the **probe/transport split**: `src/probe.js` does all filesystem and process I/O and returns plain JSON; `src/transport.js` decides whether to run it in-process (local) or pipe it over SSH (remote). The probe is intentionally dependency-free (Node built-ins only) so it can be piped verbatim over SSH and executed with `node --input-type=module -` on any host with Node installed.

## Tech Stack

- **Language/Runtime:** Node.js 18+ (ESM, no transpilation)
- **CLI framework:** Yargs 17
- **Config parsing:** js-yaml 4
- **Process management:** pm2 (must be installed on each host)
- **Testing:** Jest 30 with `--experimental-vm-modules`
- **No database, no HTTP server, no build step**

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `al-factory` | Predecessor — bins/workpieces/procs commands migrated from there |
| `lib-factory` | Probe detects factories by checking for `@assemblyline/lib-factory` in `package.json`; guards `move_files` conveyor bins from deletion |
| `al-orc` | Complementary CLI — al-control covers factory floor; al-orc covers orchestration |
| `control-room` | Desktop app that bundles this repo's probe byte-for-byte |
| `factory-*` repos | The factories this tool monitors |

## Key Directory Structure

```
al-control/
├── bin/al-control.js           # CLI entry point
├── src/
│   ├── cli/
│   │   ├── index.js            # Yargs command tree
│   │   ├── hosts.js            # hosts list/use/current, config show
│   │   ├── factories/list.js
│   │   ├── lines/{list,show,status}.js
│   │   ├── stations/status.js
│   │   ├── workpieces/         # list, show, watch, count, errors, cat, open, clear, requeue
│   │   └── procs/{list,actions}.js   # pm2 start/stop/restart/logs/monit
│   ├── config.js               # Config load/save, host/factory resolution
│   ├── probe.js                # Self-contained I/O engine (piped to remote hosts)
│   ├── transport.js            # Local vs SSH dispatch
│   └── utils/                  # line-state, conveyors, failures, format, watch-render
├── tests/                      # Jest unit tests
└── docs/                       # Architecture notes and ADRs
```

## Setup and Run Instructions

This is a **globally-installed CLI tool**, not a server.

```bash
npm install -g @assemblyline/al-control
```

**Config file** at `~/.assemblyline/al-control/config.yml` (overridable via `AL_CONTROL_CONFIG_DIR`):

```yaml
current_host: local
hosts:
  local:
    factories:
      factory-acme: ~/factories/factory-acme
  build-box:
    ssh: build-box
    node: /home/me/.nvm/versions/node/v22.21.0/bin/node
    factories:
      factory-globex: ~/factories/factory-globex
```

**Usage examples:**
```bash
al-control lines list
al-control lines status EX -f .
al-control workpieces show <id> -f .
al-control workpieces clear done -f .
al-control procs start -f .
al-control procs logs -f .
```

**Development:**
```bash
npm test              # jest with --experimental-vm-modules
npm run test:watch
```

**Environment:** `AL_CONTROL_CONFIG_DIR` (config dir override), `DEBUG` (enables stack traces). Remote hosts need only `node` and `pm2`. SSH multiplexing via `ControlMaster`/`ControlPersist` sockets stored in `~/.assemblyline/al-control/ssh-*`.
