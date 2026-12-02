# factory-vrudhijain

## Overview

`factory-vrudhijain` is the Assembly Line automation factory for **Vrudhijain Trade Center Pvt Ltd** (GSTIN `29AAHCR0029C1ZP`, Karnataka), a grocery trading business. Its core job is to eliminate manual data-entry in monthly accounting: the client mails or drops scanned invoices into an inbox, and the factory reads, classifies, validates, files, and posts them to Zoho Books automatically.

### Lines (Pipelines)

- **BK-DI (Document Intake & Extraction):** The primary pipeline. Files dropped into an inbox are unzipped, deduplicated by SHA-256, classified (invoice, debit/credit note, PO, receipt, GST certificate, etc.) via LLM, field-extracted per type, checked against ~20 rules (GST, arithmetic, duplication), filed into FY/month/register folders, and posted to Zoho Books — purchase invoices become open bills, sales invoices become sent invoices, receipts become expenses. Unlike `factory-chisel`, this factory posts sales as well as purchases.
- **BK-EM (Email Intake):** Polls `albert@finopsbricks.com` every minute via IMAP. Attachments from approved senders are fed into BK-DI inbox, the sender gets an acknowledgement, and a follow-up reply with each document's outcome and Zoho link.
- **BK-LS (Ledger Sync):** Hourly — reads Zoho Books GL (changed accounts, full refresh every 24h), mirrors transactions into `ledger.finopsbricks.com` as balanced double-entry records.
- **BK-OD (Operations Dashboards):** Daily at 06:00 IST — reads ~14 Zoho API calls, builds widget data, publishes the **Vrudhijain Close Desk** and **Vrudhijain Controller Pulse** dashboards to `snapshots.finopsbricks.com`.

## Tech Stack

- **Runtime:** Node.js >= 18, ES Modules, JSDoc + `@ts-check`
- **Core:** `@assemblyline/lib-factory` ^0.36.3
- **LLM:** `@fob/lib-worker-ai` (OpenRouter) for classification and extraction
- **Zoho Books:** `@finopsbricks/fob-zb` ^0.7.0
- **Ledger:** `@finopsbricks/fob-lgr` ^0.2.0
- **Dashboards:** `@finopsbricks/fob-snap` ^0.1.1
- **Email:** `@finopsbricks/fob-email` ^0.2.0 (Forward Email IMAP/SMTP)
- **PDF tools:** `qpdf`, poppler utilities, `unzip` via `execa`
- **Testing:** Jest 30, 26 test files
- **Validation:** Zod 4

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `lib-factory` | Core runtime dependency |
| `orchestrator.assemblyline.sh` | Orchestrator (org `kA6USh5ob6Fj`) |
| `al-orc` / `al-control` | CLIs for pushing definitions and monitoring |
| `factory-chisel` | Sibling factory — BK-DI, BK-LS, BK-OD ported from it; fixes cherry-picked between them |

## Key Directory Structure

```
factory-vrudhijain/
├── src/
│   ├── index.js                         # Entry: discoverSteps, startFactory, startBinWatcher
│   ├── steps/
│   │   ├── BK-DI{0-5}__*/              # Document Intake (6 stations)
│   │   ├── BK-EM{0-1}__*/              # Email Intake (2 stations)
│   │   ├── BK-LS{0-1}__*/              # Ledger Sync (2 stations)
│   │   └── BK-OD0__publish_dashboards/ # Operations Dashboards
│   └── utils/                           # Shared: checks, extract, zoho, ledger, ops-dashboard
├── .orchestrator/                       # Line/station definitions + scenarios
├── tests/                               # Jest tests for steps and utils
├── docs/lines/                          # BK-DI.md, BK-EM.md, BK-LS.md, BK-OD.md
└── .env.example
```

## Setup and Run Instructions

**System dependencies:** `qpdf`, poppler utilities (`pdftotext`, `pdfinfo`, `pdftoppm`), `unzip`

```bash
npm install
cp .env.example .env                     # fill in credentials

npm run dev            # development: NODE_ENV=development + --watch
npm start              # production: node src/index.js
npm test               # Jest
npm run typecheck

npx factory steps list
npx factory steps run <slug>
al-control lines status BK-DI -f .
al-orc stations push --all
```

**Deployment** (to `alex-linux-pc` via Unison file sync):
```bash
# On Mac:
unison ec2code -path assemblyline/factories/factory-vrudhijain -batch
# On server:
ssh alex@alex-linux-pc 'bash -ic "cd ~/ec2code/assemblyline/factories/factory-vrudhijain && npm install && pm2 restart factory-vrudhijain"'
```

No Dockerfile — bare Node.js process managed by pm2.

**Key environment variables:** `ORCHESTRATOR_API_KEY/SECRET`, `FACTORY_LOCATION` (`alex-linux-pc`), `OPENROUTER_API_KEY`, `FOB_ZB_CLIENT_ID/SECRET/REFRESH_TOKEN/ORGANIZATION_ID`, `LEDGER_API_URL/KEY/SECRET`, `SNAPSHOTS_API_URL/KEY/SECRET`, `FOB_EMAIL_ACCOUNTS` (JSON IMAP/SMTP credentials). Station-specific config lives in `.orchestrator/stations/*.json`.
