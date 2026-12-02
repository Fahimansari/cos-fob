# tne.internalops.ai

## Overview

`tne.internalops.ai` is a **Travel & Expense (T&E) system of record** — a comprehensive platform for expense management, travel claim submissions, multi-step approval workflows, and reimbursement tracking. It is designed as a building block: teams can use it as-is or extend it for their own T&E processes.

The business domain revolves around **expenses** (individual spending transactions with merchant, date, amount, category), **claims** (groups of expenses submitted for approval), **documents** (receipts, invoices, tickets with OCR extraction), and **people** (employees, managers, roles, grades). The approval workflow follows a two-step process: manager approval then finance approval, with draft/submitted/approved/sent-back/rejected states.

**Current status:** ~20% complete. The first slice (expense -> claim -> approval -> paid) is live. Masters, settlement, policies, tax, trips, and card feeds are on the roadmap.

## Tech Stack

- **Framework:** Next.js 15 (React 19), App Router, JSX
- **Language:** JavaScript with JSDoc type hints, validated by TypeScript (`tsc --noEmit`)
- **Database:** PostgreSQL via Sequelize 6 ORM (core + supporting schemas)
- **Background jobs:** pg-boss (PostgreSQL-based queue)
- **Authentication:** BetterAuth via console.internalops.ai (shared cookie on `.internalops.ai`)
- **UI:** Tailwind CSS v4, Radix UI, `@fob/lib-ui` shared component library
- **Forms:** React Hook Form + Zod validation
- **Monitoring:** Sentry (error tracking), Umami (analytics)
- **Testing:** Jest 29, Storybook 9 with Playwright
- **Deployment:** GitHub Actions CI/CD to EC2, served by pm2 on port 4028

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `console.internalops.ai` | Provides authentication — tne redirects here for login; session cookies shared across `.internalops.ai` |
| `timelog.internalops.ai` | Sibling app — same architecture patterns, same auth flow, different domain (time tracking) |
| `cli-timelog` | No direct relationship — CLI for timelog, not tne |

## Key Directory Structure

```
tne.internalops.ai/
├── src/
│   ├── app/
│   │   ├── (marketing)/           # Public landing pages
│   │   ├── (auth)/                # Auth callback pages
│   │   ├── orgs/[o_id]/           # Org-scoped authenticated routes
│   │   │   ├── expenses/          # Expense list/detail
│   │   │   ├── claims/            # Claim list/detail/approval
│   │   │   ├── approvals/         # Approval workflow pages
│   │   │   ├── receipts/          # Receipt management
│   │   │   ├── activity/          # Audit log
│   │   │   └── settings/          # Org settings
│   │   ├── api/v1/                # REST API (claims, expenses, people, receipts, health)
│   │   ├── admin/                 # Admin interface
│   │   └── docs/                  # MDX documentation
│   ├── database/models/
│   │   ├── core/                  # Claims, Expenses, Documents, People
│   │   └── supporting/            # Api_keys, EventLogs, Tags, EntityTags, OrgSetting, UserSetting
│   ├── services/                  # Business logic (claims.js, expenses.js, people.js, documents.js)
│   ├── components/                # claims/, expenses/, receipts/, navigation/, forms/
│   ├── utils/
│   │   ├── claims/                # Claim state machine
│   │   ├── money/                 # Currency/amount utilities (always minor units)
│   │   ├── queue/                 # pg-boss worker setup
│   │   └── activity/              # Event logging, change tracking
│   ├── middleware.js              # Auth + org routing
│   └── instrumentation.js        # Startup: Sentry init, worker init
├── docs/
│   ├── data-models/               # Domain model specs (spend, people, travel, workflow, money, rules)
│   ├── wip/                       # Design docs (tne-v1.md, domain-model.md, first-slice.md, etc.)
│   ├── research/                  # Competitive analysis (t-and-e-landscape.md)
│   └── architecture/              # Technical architecture notes
├── scripts/db-setup.sql           # Database schema setup
├── tests/                         # Jest tests
├── .github/workflows/
│   ├── ci.yml                     # Lint, typecheck, Jest, Storybook tests
│   └── deploy-main.yml            # Build, rsync to EC2, pm2 restart
└── package.json
```

## Setup and Run Instructions

**Prerequisites:** Node.js >= 20, PostgreSQL, console.internalops.ai running (for auth)

**Local development:**
```bash
npm install
cp .env.example .env.local
# Edit .env.local (see Environment Variables below)
psql -d tne_dev < scripts/db-setup.sql   # setup DB schema
npm run dev                               # http://localhost:4028
```

**Run modes** (controlled by `MODE` env var):
```bash
MODE=server npm run dev           # web server only
MODE=worker npm run dev           # background worker only
MODE=both npm run dev             # both (default)
```

**Other scripts:**
```bash
npm run build && npm start        # production
npm test                          # Jest unit tests
npm run typecheck                 # JSDoc type checking
npm run lint                      # ESLint
npm run storybook:dev             # Storybook on port 6006
```

**Environment variables:**

| Variable | Purpose | Required |
|---|---|---|
| `DB_APP` | PostgreSQL connection string | Yes |
| `AUTH_SERVICE_URL` | console.internalops.ai URL (server-side) | Yes |
| `NEXT_PUBLIC_AUTH_SERVICE_URL` | console.internalops.ai URL (client-side) | Yes |
| `NEXT_PUBLIC_APP_URL` | This app's URL (e.g. `http://localhost:4028`) | Yes |
| `INTERNAL_API_SECRET` | Shared secret for service-to-service calls | Yes |
| `ADMIN_EMAILS` | Comma-separated admin emails | Optional |
| `NEXT_PUBLIC_UMAMI_HOST_URL` / `WEBSITE_ID` | Analytics | Optional |
| `SENTRY_AUTH_TOKEN` | Source map uploads (CI only) | Optional |
