# factory-alex

## Overview

`factory-alex` is a **personal financial automation factory** — a long-running Node.js worker process that continuously polls the Orchestrator for work, executing assembly-line pipelines for personal and small-business financial operations. It runs on a Linux machine (`alex-linux-pc`) under pm2.

### Lines (Pipelines)

- **SV (Statement Verification):** 4-station pipeline that reconciles bank/financial statements — checks metadata, daily balances, the opening+credits-debits=closing equation — then uses an LLM to analyze discrepancies and pushes results to a statements API.
- **AV (Account Balance Verification):** 2-station pipeline that reconciles an account's entire statement timeline against running balances across multiple organizations.
- **SI (Statement Intake from Email):** 3-station pipeline that watches Gmail hourly, grabs PDF attachments from allowlisted bank senders, and uploads them for parsing. Fully deterministic, no LLM.
- **EM (Email Transaction Capture):** 5-station pipeline that drains inbox hourly, classifies emails via LLM, extracts transaction data, appends rows to a Google Sheet, and files emails under Gmail labels.
- **BK-SR (Bookkeeping Statement Rename):** 4-station pipeline using LLM to infer missing period dates from filenames, propose renames for human approval, and rename statement files.
- **P11 (Data Freshness Report):** Monitors account data staleness and sends email summaries.
- **P3 (Classification Rule Discovery):** Clusters unclassified transactions by description similarity and uses LLM to propose categorization rules.

## Tech Stack

- **Runtime:** Node.js >= 18, ES Modules
- **Core:** `@assemblyline/lib-factory` — polling, step discovery, bin-watch, conveyor
- **LLM:** `@fob/lib-worker-ai` via OpenRouter (Claude Sonnet, Claude Haiku, Whisper)
- **Email:** `@fob/lib-worker-email` + ZeptoMail + external `fob-email` CLI (IMAP/Gmail)
- **Google Sheets:** `@fob/lib-worker-google` with base64-encoded service account key
- **Statements:** `@fob/stm` + external `fob-stm`/`fobs` CLIs
- **Testing:** Jest 30, 80% coverage threshold
- **Validation:** Zod 4

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `orchestrator.assemblyline.sh` | The Orchestrator this factory polls |
| `lib-factory` | Core runtime dependency |
| `al-control` | CLI for monitoring bins, lines, workpieces |
| `al-orc` | CLI for pushing station configs and running steps |
| `factory-alex-mac` | Sibling factory for Mac-bound lines (VM, CAR, M, Y) — same org, different location |
| `finopsbricks/fob-stm` | Statements API client |
| `finopsbricks/lib-worker-ai` | LLM wrapper via OpenRouter |

## Key Directory Structure

```
factory-alex/
├── src/
│   ├── index.js                         # Entry: startFactory + startBinWatcher + startTempPruner
│   ├── steps/                           # One folder per station
│   │   ├── EM{0-4}__*/                  # Email Transaction Capture (5 stations)
│   │   ├── SI{0-2}__*/                  # Statement Intake (3 stations)
│   │   ├── SV{0-3}__*/                  # Statement Verification (4 stations)
│   │   ├── AV{0-1}__*/                  # Account Balance Verification (2 stations)
│   │   ├── BK-SR{0-3}__*/              # Bookkeeping Statement Rename (4 stations)
│   │   ├── P11__data_freshness_report/  # Data freshness
│   │   └── P3__discover_classification_rules/  # Rule discovery
│   └── utils/                           # Shared utilities
├── .orchestrator/                       # Line and station JSON definitions
├── tests/                               # Jest tests mirroring src/ structure
├── docs/                                # Architecture decisions, WIP design docs
└── .env.example
```

## Setup and Run Instructions

```bash
npm install
cp .env.example .env                     # fill in credentials

npm start              # production: node src/index.js
npm run dev            # development with --watch
npm test               # Jest test suite
npm run typecheck      # JSDoc type-check via tsc

# Debug individual steps
npx factory steps list
npx factory steps run SV0_01_discover_statements --station SV0

# Monitor
al-control lines status -f .
```

No Dockerfile — bare Node.js process, managed with pm2 in production.

**Key environment variables:** `ORCHESTRATOR_API_KEY/SECRET`, `FACTORY_LOCATION` (`alex-linux-pc`), `FOB_STM_API_URL/KEY/SECRET`, `ZEPTOMAIL_API_KEY`, `GOOGLE_SERVICE_ACCOUNT_KEY`, `OPENROUTER_API_KEY`, and per-org `FOB_STM_API_*_<ORG>` triples for the multi-org AV line.
