# factory-chisel

## Overview

`factory-chisel` is a **customer-specific automation factory** for Chisel Labs Private Limited (GSTIN `27AAKCC0153H1ZU`), an Indian company. It automates the full document-to-books workflow for bookkeeping under GST and Indian income-tax rules: ingesting financial documents, classifying and extracting fields via LLM, validating against GST law and arithmetic rules, filing into structured folders, posting to Zoho Books, syncing the general ledger, feeding bank statements, and publishing operations dashboards.

### Lines (Pipelines)

- **BK-DI (Document Intake & Extraction):** 6-station pipeline. Inbox files are unzipped, deduplicated by SHA-256, classified via LLM vision (invoice, debit/credit note, PO, receipt, GST certificate, etc.), field-extracted, checked against ~20 rules (GST, arithmetic, duplication), filed into FY/month/register folders, and posted to Zoho Books as bills or expenses.
- **BK-LS (Ledger Sync):** 2-station hourly pipeline. Reads Zoho Books GL (changed accounts only, full refresh every 24h), mirrors every transaction into `ledger.finopsbricks.com` as balanced double-entry transactions.
- **BK-BF (Bank Feed):** 2-station pipeline feeding bank statements from a statements app into Zoho bank feeds.
- **BK-BR (Bank Reconciliation):** Multi-step pipeline reconciling uncategorized bank feed lines against bills and expenses.
- **BK-OD (Operations Dashboards):** Daily pipeline reading ~14 Zoho API calls to build and publish the **Chisel Close Desk** (accountant view) and **Chisel Controller Pulse** (RAG-status health checks) dashboards.

## Tech Stack

- **Runtime:** Node.js >= 18, ES Modules, JSDoc + `@ts-check`
- **Core:** `@assemblyline/lib-factory` v0.36.3
- **LLM:** `@fob/lib-worker-ai` (OpenRouter, default `anthropic/claude-sonnet-4-6`) for classification and extraction
- **Zoho Books:** `@finopsbricks/fob-zb` v0.7.0
- **Ledger:** `@finopsbricks/fob-lgr` v0.2.0
- **Dashboards:** `@finopsbricks/fob-snap` v0.1.1
- **Statements:** `@finopsbricks/fob-stm` v0.7.0
- **PDF tools:** `qpdf`, `pdftotext`, `pdfinfo`, `pdftoppm` (poppler), `unzip` via `execa`
- **Testing:** Jest 30 (306 tests)

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `lib-factory` | Core runtime dependency |
| `orchestrator.assemblyline.sh` | Orchestrator (org id `04s6hym2wk4g`) |
| `al-control` / `al-orc` | Monitoring and management CLIs |
| `factory-vrudhijain` | Sibling factory — BK-DI, BK-LS, BK-OD were ported from chisel; fixes cherry-picked between them |
| `finopsbricks/worker-chisel` | Predecessor repo (archived) |

## Key Directory Structure

```
factory-chisel/
├── src/
│   ├── index.js                         # Entry: startFactory + startBinWatcher
│   ├── steps/
│   │   ├── BK-DI{0-5}__*/              # Document Intake (6 stations)
│   │   ├── BK-LS{0-1}__*/              # Ledger Sync (2 stations)
│   │   ├── BK-BF{0-1}__*/              # Bank Feed (2 stations)
│   │   ├── BK-BR0__reconcile_feed/     # Bank Reconciliation
│   │   └── BK-OD0__publish_dashboards/ # Operations Dashboards
│   └── utils/                           # checks/, extract/, ledger/, zoho/, bank/, ops-dashboard/
├── .orchestrator/                       # Line/station definitions + scenarios
├── tests/                               # 306 Jest tests
├── docs/lines/                          # Functional reference docs
└── .env.example
```

## Setup and Run Instructions

**System dependencies:** `qpdf`, `pdftotext`, `pdfinfo`, `pdftoppm` (poppler), `unzip`

```bash
npm install
cp .env.example .env                     # fill in credentials

npm start              # production: node src/index.js
npm run dev            # development with --watch
npm test               # Jest (306 tests)
npm run typecheck

npx factory steps list
npx factory steps run <slug> --station <CODE>
al-control lines status BK-DI -f .
al-orc stations push --all
```

No Dockerfile — bare Node.js process on `alex-linux-pc`, managed by pm2.

**Key environment variables:** `ORCHESTRATOR_API_KEY/SECRET`, `FACTORY_LOCATION` (`alex-linux-pc`), `OPENROUTER_API_KEY`, `FOB_ZB_CLIENT_ID/SECRET/REFRESH_TOKEN/ORGANIZATION_ID`, `LEDGER_API_KEY/SECRET`, `SNAPSHOTS_API_KEY/SECRET`, `FOB_STM_API_KEY/SECRET`. Station-specific config (inbox paths, batch sizes, org GSTINs, account maps) lives in `.orchestrator/stations/*.json`.
