# timelog.internalops.ai

## Overview

`timelog.internalops.ai` is a **notes-first time logging application** designed for people with ADHD and time blindness. The core idea: start with one tap, write notes first, classify later.

Key features include a timer dial with visual feedback, Pomodoro-style sessions (focus/break), hierarchical categories (like a chart of accounts), a calendar view, analytics dashboard, and a full activity audit trail. It runs as a Progressive Web App (PWA) with offline-first architecture and exposes a REST API (`/api/v1/`) for programmatic access via the companion CLI.

The business domain revolves around **sessions** (time entries with start/end, pauses, intention, notes, and category), **categories** (tree-structured labels for classifying time), and **organizations** (multi-tenant data isolation).

## Tech Stack

- **Framework:** Next.js 15 (React 19), App Router, JSX
- **Language:** JavaScript with JSDoc type hints, validated by TypeScript (`tsc --noEmit`)
- **Database:** PostgreSQL via Sequelize 6 ORM
- **Background jobs:** pg-boss 10 (PostgreSQL-based queue)
- **Authentication:** BetterAuth via console.internalops.ai (shared cookie on `.internalops.ai`)
- **UI:** Tailwind CSS v4, Radix UI, Framer Motion, `@fob/lib-ui` shared component library
- **Forms:** React Hook Form + Zod 4
- **Monitoring:** Sentry (error tracking), Umami (analytics)
- **Testing:** Jest 29, Storybook 9 with Playwright
- **Deployment:** GitHub Actions CI/CD to EC2, served by pm2 on port 4027

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `console.internalops.ai` | Provides authentication — timelog redirects here for login; session cookies shared across `.internalops.ai` |
| `cli-timelog` | CLI client that calls timelog's `/api/v1/` endpoints for terminal-based time tracking |
| `tne.internalops.ai` | Sibling app — same architecture patterns, same auth flow, different domain |

## Key Directory Structure

```
timelog.internalops.ai/
├── src/
│   ├── app/
│   │   ├── (marketing)/           # Public landing/pricing pages
│   │   ├── (auth)/                # Auth callback pages
│   │   ├── orgs/[o_id]/           # Org-scoped authenticated routes
│   │   │   ├── sessions/          # Session list/view
│   │   │   ├── timer/             # Active timer UI
│   │   │   ├── categories/        # Category management
│   │   │   ├── calendar/          # Calendar view
│   │   │   ├── analytics/         # Time analytics dashboard
│   │   │   └── activity/          # Audit log
│   │   ├── api/v1/                # Public REST API (sessions, categories, health)
│   │   ├── docs/                  # MDX documentation pages
│   │   └── manifest.js            # PWA manifest
│   ├── database/models/
│   │   ├── core/                  # Sessions, Categories
│   │   └── supporting/            # Api_keys, EventLogs, Tags, EntityTags, OrgSetting, UserSetting
│   ├── services/                  # Business logic (sessions.js, categories.js)
│   ├── components/                # timer/, categories/, navigation/, pwa/
│   ├── utils/
│   │   ├── sessions/timing.js     # Elapsed time computed from pauses (never stored)
│   │   ├── categories/tree.js     # Category tree helpers, cycle detection
│   │   ├── queue/                 # pg-boss worker, job submission, handler registration
│   │   └── activity/              # Event logging, change tracking, display map
│   ├── middleware.js              # Auth + org routing
│   └── instrumentation.js        # Startup: Sentry init, worker init
├── content/docs/                  # MDX docs (guide, API reference)
├── docs/wip/                      # Design docs (timelog-v1.md, timer-dial.md, api-and-cli.md, etc.)
├── stories/                       # Storybook stories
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
npm ci
cp .env.example .env.local
# Edit .env.local (see Environment Variables below)
npm run dev                       # http://localhost:4027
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
npm run test:coverage             # coverage report
npm run typecheck                 # JSDoc type checking
npm run lint                      # ESLint
npm run format                    # Prettier
npm run storybook:dev             # Storybook on port 6006
npm run storybook:test:ci         # Storybook interaction tests
```

**Environment variables:**

| Variable | Purpose | Required |
|---|---|---|
| `DB_APP` | PostgreSQL connection string | Yes |
| `AUTH_SERVICE_URL` | console.internalops.ai URL (server-side) | Yes |
| `NEXT_PUBLIC_AUTH_SERVICE_URL` | console.internalops.ai URL (client-side) | Yes |
| `NEXT_PUBLIC_APP_URL` | This app's URL (e.g. `http://localhost:4027`) | Yes |
| `INTERNAL_API_SECRET` | Shared secret for service-to-service calls | Yes |
| `ADMIN_EMAILS` | Comma-separated admin emails | Optional |
| `NEXT_PUBLIC_UMAMI_HOST_URL` / `WEBSITE_ID` | Analytics | Optional |
| `SENTRY_AUTH_TOKEN` | Source map uploads (CI only) | Optional |
