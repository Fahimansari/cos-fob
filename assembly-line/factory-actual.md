# factory-actual

## Overview

`factory-actual` is a **personal finance automation factory** for the "alex" org, deployed on `alex-linux-pc`. Its sole purpose is to keep alex's self-hosted [Actual Budget](https://budget.echoalex.com) instance automatically up to date with bank transactions — without any manual entry.

The data pipeline: bank and credit-card notification emails land in an inbox; a separate service (`txn.finopsbricks.com`) polls that mailbox over IMAP, parses each alert into a structured transaction, and exposes results through a REST API. `factory-actual` polls that API hourly, maps each transaction to the correct Actual Budget account, and imports it using Actual's official `@actual-app/api`. The process is fully deterministic — no LLM involved.

### Lines (Pipelines)

- **TA (Txn → Actual):** Discovers new transactions hourly (TA0) and pushes them into Actual Budget (TA1, bin-watch triggered). Two dedup layers prevent double-posting: a local JSONL intake registry in TA0, and Actual's `imported_id` dedup in TA1.
- **TU (Txn Updates → Actual):** Reconciles edits made to transactions after import. TU0 discovers rows changed since a watermark cursor; TU1 finds the matching Actual row by `imported_id` and calls `updateTransaction()`.

Notable: the txn app stores amounts as integers x1000 (e.g., 1,234.50 → `1234500`); Actual wants integer minor units (→ `123450`), so amounts are divided by 10, with outflows negated.

## Tech Stack

- **Runtime:** Node.js >= 20, ES Modules
- **Core:** `@assemblyline/lib-factory` ^0.36.3
- **Budget API:** `@actual-app/api` ^26.9.0 (pulls native `better-sqlite3`)
- **Txn client:** `@finopsbricks/fob-txn` (GitHub package)
- **Validation:** Zod 4
- **Testing:** Jest 30, 80% coverage threshold
- **No database** — JSONL registry, JSON watermark, and workpiece bins on filesystem

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `orchestrator.assemblyline.sh` | Orchestrator this factory polls |
| `lib-factory` | Core runtime dependency |
| `factory-alex` | Sibling factory (same org, different location: `alex-linux-pc-actual` vs `alex-linux-pc`) |
| `finopsbricks/fob-txn` | Txn app client library |
| `finopsbricks/worker-actual` | Predecessor repo (archived) |

## Key Directory Structure

```
factory-actual/
├── src/
│   ├── index.js                          # Entry: startFactory + startBinWatcher
│   ├── steps/
│   │   ├── TA0__discover_transactions/   # Hourly feeder: query txn API, dedup, seed workpieces
│   │   ├── TA1__push_to_actual/          # Open Actual session, importTransactions()
│   │   ├── TU0__discover_updates/        # Watermark-based change detection
│   │   └── TU1__apply_update/            # Find by imported_id, updateTransaction()
│   └── utils/
│       ├── actual-client.js              # Dual-mode auth session wrapper
│       ├── actual-lookup.js              # Query Actual by imported_id
│       ├── actual-mapping.js             # Amount conversion, account resolution
│       ├── credentials.js                # Reads process.env for secrets
│       ├── intake-registry.js            # JSONL dedup registry for TA0
│       └── watermark.js                  # JSON cursor for TU0
├── .orchestrator/                        # Line/station definitions (TA, TU)
├── tests/                                # Jest unit tests
├── docs/wip/                             # Design docs, migration log
└── .env.example
```

## Setup and Run Instructions

```bash
npm install
cp .env.example .env                      # fill in credentials

npm run dev              # development with --watch
npm start                # production: node src/index.js
npm test                 # Jest
npm run typecheck

# Push stations and trigger
al-orc stations push --all
al-orc stations run TA0
al-control lines status TA -f .
```

**Pre-run checklist:**
1. Obtain txn API credentials
2. Obtain Actual session token: `npx @finopsbricks/fob-actual auth login --server-url https://your-actual-server`
3. Ensure `sync_id` and `account_map` in `.orchestrator/stations/TA1__push_to_actual.json` are filled

No Dockerfile — bare Node.js process, managed by pm2.

**Key environment variables:** `ORCHESTRATOR_API_KEY/SECRET`, `FACTORY_LOCATION` (`alex-linux-pc-actual`), `FOB_TXN_API_KEY/SECRET`, `ACTUAL_SESSION_TOKEN` or `ACTUAL_PASSWORD`, `ACTUAL_BUDGET_PASSWORD` (optional, for E2E encrypted budgets). Station-level config (server URL, sync_id, account_map, batch sizes) lives in `.orchestrator/stations/*.json`.
