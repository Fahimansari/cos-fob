# orchestrator.assemblyline.sh

## Overview

This is the **central coordination server** for the Assembly Line platform — a multi-tenant workflow automation system. The orchestrator defines, dispatches, and tracks the execution of automated "stations" (workflow steps) across an org's data pipelines.

Critically, the orchestrator **does not execute any step code itself**. It acts as a conductor: it holds each org's Lines (sequences of stations) and Stations (ordered steps within a line). When a station is triggered — manually via UI/CLI, on a cron schedule, or by completion of a prior station — the orchestrator freezes step definitions into an immutable WorkRecord, enqueues steps into the StepQueue, and waits. Separately running factory sessions (Node.js processes built on `lib-factory`) poll `/api/factory/poll`, claim tasks filtered by `location`, execute step logic, and report back via `/api/factory/complete` or `/api/factory/failed`. The orchestrator then advances the chain, keeping a permanent work record of every run with status, outputs, reports, and attachments.

Key business concepts: **Lines** own a deployment location; **Stations** are triggered on demand, by schedule, or by push-chain; **WorkRecords** freeze step snapshots at trigger time; **Factory sessions** enforce one active session per (org, location).

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router, React 19, Server Actions) |
| Language | JavaScript (JSDoc types, no TypeScript compilation) |
| Database | PostgreSQL via Sequelize 6 + raw SQL for polling |
| Background jobs | pg-boss 10 (Postgres-backed job queue) |
| Auth | BetterAuth 1.4 — email+password, GitHub OAuth, Google OAuth |
| Email | ZeptoMail (transactional) |
| Monitoring | Sentry |
| UI | Radix UI, Tailwind CSS 4, `@fob/lib-ui`, ECharts, Reactflow, TanStack Table |
| Testing | Jest 29, React Testing Library, Storybook 9, Playwright |
| Deployment | GitHub Actions → rsync to EC2, PM2 on port 4022 |

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `lib-factory` | Factory runtime that implements the polling protocol against this app's `/api/factory/*` endpoints |
| `al-orc` | CLI and JS client for this app's `/api/v1` REST API |
| `factory-*` repos | Factory processes that poll this orchestrator |
| `@fob/lib-ui` | Shared UI component library (GitHub package) |

Forked from `finopsbricks/apps/orchestrator.finopsbricks.com`.

## Key Directory Structure

```
orchestrator.assemblyline.sh/
├── src/
│   ├── app/                     # Next.js App Router
│   │   ├── (auth)/              # Login, signup, password reset
│   │   ├── api/factory/         # Factory session API (poll, complete, failed, attach-*, disconnect)
│   │   ├── api/v1/              # Public REST API (lines, stations, work-records, tags, factory-sessions)
│   │   ├── api/cli/             # al-orc login flow
│   │   ├── orgs/[o_id]/         # Org-scoped UI (lines, stations, work records, settings)
│   │   └── admin/               # Staff admin pages
│   ├── database/
│   │   ├── index.js             # DB singleton — assembles all Sequelize models
│   │   └── models/              # core/ (Lines, Stations, WorkRecords, StepQueue, FactorySessions, etc.), supporting/ (Orgs, Members, ApiKeys, Tags), auth/
│   ├── jobs/                    # pg-boss handlers: executeStation, stationStepComplete, checkScheduledStations, reapStuckStations, expireFactorySessions, notifyStationWatchers
│   ├── lib/                     # Server-side business logic (auth, orgs, apiKeys, cliLogin)
│   ├── components/              # React UI components
│   └── utils/                   # Queue, templates, cron, API auth, event log
├── scripts/db/
│   ├── schema.sql               # Full baseline schema
│   ├── migrate.mjs              # Migration runner
│   └── migrations/              # Dated .sql files
├── content/docs/                # MDX source for in-app API docs
└── .github/workflows/           # CI and deploy pipelines
```

## Setup and Run Instructions

**Prerequisites:** Node.js, PostgreSQL

**Local development:**
```bash
cp .env.example .env.local       # fill in values
npm install
npm run db:migrate               # apply SQL migrations
npm run dev                      # starts on port 4022 (web + job runner)
```

**Run mode control (`MODE` env var):**
```bash
MODE=both npm run dev            # web server + pg-boss jobs (default)
MODE=server npm run dev          # web server only
MODE=jobs npm run dev            # job runner only
```

**Other scripts:**
```bash
npm run build                    # production build
npm start                        # production start
npm test                         # Jest unit tests
npm run typecheck                # JSDoc type-check via tsc
npm run lint                     # ESLint
npm run storybook:dev            # Storybook on port 6006
```

**Required environment variables:**
| Variable | Purpose |
|---|---|
| `DB_APP` | PostgreSQL connection string |
| `NEXT_PUBLIC_APP_URL` | Public URL (e.g., `http://localhost:4022`) |
| `BETTER_AUTH_SECRET` | 32+ char secret for session cookie signing |

**Optional:**
| Variable | Purpose |
|---|---|
| `GITHUB_CLIENT_ID/SECRET` | GitHub OAuth |
| `GOOGLE_CLIENT_ID/SECRET` | Google OAuth |
| `ZEPTOMAIL_API_KEY` | Transactional email |
| `ADMIN_EMAILS` | Comma-separated staff admin emails |
| `SENTRY_AUTH_TOKEN` | Source map upload (build-time) |
| `MODE` | `both` (default), `server`, or `jobs` |

**Production deployment:** GitHub Actions builds, rsyncs to EC2, runs `npm ci && npm run db:migrate && pm2 restart orchestrator.assemblyline.sh` on port 4022. No Dockerfile — bare-metal EC2 + pm2.
