# factory-template

## Overview

`factory-template` is a **GitHub template repository** for the Assembly Line platform. It gives developers a ready-to-clone starting point for building a factory: a Node.js process that connects to the Orchestrator, polls for work, executes processing steps, and reports results back.

The template ships with a fully working example line (`EX`) that ingests `.txt` files from a `samples/` directory, turns each into a workpiece, and counts its words. An intentionally empty file (`samples/empty.txt`) demonstrates the failure/error path. The template is designed to be cloned, customized with org-specific placeholders (`{{ORG_NAME}}`, `{{LOCATION}}`, `{{FACTORY_NAME}}`, `{{FACTORY_DESCRIPTION}}`), and then extended with the user's own lines and step handlers.

Assembly Line models business processes as sequences of stations. Work items ("workpieces") flow through filesystem bins: `input → doing → output/done/failed`. A factory repo is where the actual step-handler code lives — the logic that reads, transforms, and writes workpieces. This template demonstrates the canonical structure.

## Tech Stack

- **Runtime:** Node.js >= 18, ES Modules
- **Core dependency:** `@assemblyline/lib-factory` (^0.36.3) — factory runtime with `defineStep()`, `discoverSteps()`, `startFactory()`, `startBinWatcher()`, and the `factory` CLI
- **Schema validation:** Zod (^4.3.6)
- **Environment:** dotenv
- **Testing:** Jest (^30.2.0) with ESM support; 80% coverage threshold
- **Type checking:** TypeScript (JSDoc `@ts-check`, `jsconfig.json`, check-only)
- **Templating:** EJS for per-run markdown reports
- **No database, no Docker** — filesystem-based state

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `lib-factory` | The single runtime dependency — provides all factory primitives |
| `orchestrator.assemblyline.sh` | The Orchestrator service the factory connects to |
| `al-orc` | CLI for pushing line/station definitions and triggering runs |
| `al-control` | CLI for monitoring line status and workpieces |

## Key Directory Structure

```
factory-template/
├── src/
│   ├── index.js                          # Entry point: discoverSteps, startFactory, startBinWatcher
│   └── steps/
│       ├── EX0__intake/
│       │   ├── EX0_01_intake.js          # Intake step: seeds workpieces from samples/
│       │   └── report.md                 # EJS report template
│       └── EX1__count_words/
│           ├── EX1_01_count_words.js     # Word-count step with failure on empty
│           └── report.md
├── .orchestrator/
│   ├── lines/EX.json                     # Example line definition
│   └── stations/EX0__intake.json, EX1__count_words.json
├── tests/example-line.test.js            # End-to-end test
├── samples/                              # Sample .txt files for the example line
├── .env.example
├── CLAUDE.md
└── README.md
```

## Setup and Run Instructions

```bash
# 1. Clone and reinitialize
git clone https://github.com/assemblyline-sh/factory-template.git factory-<name>
cd factory-<name>
rm -rf .git && git init

# 2. Replace placeholders (macOS)
grep -rl '{{ORG_NAME}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{ORG_NAME}}/acme/g'
grep -rl '{{LOCATION}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{LOCATION}}/acme-office/g'
grep -rl '{{FACTORY_NAME}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{FACTORY_NAME}}/factory-acme/g'
grep -rl '{{FACTORY_DESCRIPTION}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{FACTORY_DESCRIPTION}}/Factory for acme/g'

# 3. Install
npm install
npx factory steps list          # verify steps load

# 4. Configure credentials
cp .env.example .env            # fill in API key/secret

# 5. Install CLIs
npm install -g @assemblyline/al-orc @assemblyline/al-control
al-orc config profiles add acme --api-key <key> --api-secret <secret>

# 6. Push definitions and run
al-orc lines push --all && al-orc stations push --all
npm run dev                     # factory session (terminal 1)
al-orc stations run EX0        # seed workpieces (terminal 2)
al-control lines status EX -f . # watch progress
```

**npm scripts:**

| Script | Command |
|---|---|
| `npm start` | `node src/index.js` (production) |
| `npm run dev` | `NODE_ENV=development node --watch src/index.js` |
| `npm test` | Jest (ESM mode) |
| `npm run typecheck` | `tsc -p jsconfig.json` (no emit) |

**Environment variables** (from `.env.example`):

| Variable | Required | Purpose |
|---|---|---|
| `ORCHESTRATOR_API_KEY` | Yes | Orchestrator auth |
| `ORCHESTRATOR_API_SECRET` | Yes | Paired secret |
| `FACTORY_LOCATION` | Yes | Must match line definitions |
| `ORCHESTRATOR_URL` | No | Default: `https://orchestrator.assemblyline.sh` |
| `POLL_INTERVAL_MS` | No | Default: `2000` |
| `OPENROUTER_API_KEY` | No | For AI-powered step handlers |
