# console.internalops.ai

## Overview

`console.internalops.ai` is the **centralized authentication and organization management service** for all Internal Ops applications. It provides shared sign-in, user identity, and multi-tenant organization management across the `*.internalops.ai` domain.

Users sign up or log in at console, create or join organizations with role-based access (superadmin, admin, viewer), and are automatically authenticated across sibling apps (timelog, tne) via cross-subdomain cookies. The service also exposes REST APIs for org and member management that other apps consume server-side.

## Tech Stack

- **Framework:** Next.js 15 (React 19), App Router, JSX
- **Language:** JavaScript with JSDoc type hints, validated by TypeScript (`tsc --noEmit`)
- **Database:** PostgreSQL via Sequelize 6 ORM (`auth` schema)
- **Authentication:** BetterAuth 1.4 with custom Sequelize adapter, cookie-based sessions
- **UI:** Tailwind CSS v4, Radix UI primitives, `@fob/lib-ui` shared component library
- **Email:** ZeptoMail (verification, password reset)
- **Testing:** Jest 29, Storybook 9 with Playwright interaction tests
- **Deployment:** GitHub Actions CI/CD to EC2, served by pm2 on port 4026

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `timelog.internalops.ai` | Consumes console auth via shared cookie; calls org/member APIs |
| `tne.internalops.ai` | Consumes console auth via shared cookie; calls org/member APIs |
| `cli-timelog` | Authenticates via API keys issued by timelog (not directly by console) |

This is the **auth hub** — every other Internal Ops app depends on it for user identity and org membership.

## Key Directory Structure

```
console.internalops.ai/
├── src/
│   ├── app/
│   │   ├── (auth)/                # Public auth pages: login, signup, forgot/reset password, verify email
│   │   ├── (portal)/              # Protected pages: dashboard, settings
│   │   ├── api/
│   │   │   ├── auth/[...all]/     # BetterAuth catch-all handler
│   │   │   ├── v1/orgs/           # Org CRUD + member management API
│   │   │   ├── internal/          # Service-to-service APIs (INTERNAL_API_SECRET)
│   │   │   └── invitations/       # Email invitation management
│   │   └── layout.js
│   ├── database/
│   │   ├── sequelize.js           # Sequelize config
│   │   ├── better-auth-sequelize-adapter.js
│   │   └── models/                # Users, Sessions, Accounts, Verifications, Orgs, Members, Roles, Invitations
│   ├── lib/
│   │   ├── auth/                  # BetterAuth config, server helpers (getServerSession, requireAuth), client hooks
│   │   ├── api/                   # CORS middleware, response helpers, formatters
│   │   └── config/constants.js    # Origins, session durations, cookie prefix
│   ├── components/                # LoginForm, SignupForm, NavUser, OrgSwitcher
│   └── middleware.js              # Protected route checks & redirects
├── migrations/                    # SQL migration files
├── scripts/db-sync.js             # Sequelize schema sync
├── docs/
│   ├── architecture/              # 32+ atomic architecture notes
│   ├── guides/integrate-nextjs-app.md  # How to integrate a new app with console auth
│   └── decisions/                 # ADRs
├── .github/workflows/
│   ├── ci.yml                     # Lint, typecheck, Jest, Storybook tests
│   └── deploy.yml                 # Build, rsync to EC2, pm2 restart
└── package.json
```

## Setup and Run Instructions

**Prerequisites:** Node.js >= 20, PostgreSQL

**Local development:**
```bash
npm install
cp .env.local.example .env.local
# Edit .env.local (see Environment Variables below)
npm run db:sync                   # sync Sequelize models to DB
npm run dev                       # http://localhost:4026
```

**Other scripts:**
```bash
npm run build && npm start        # production
npm test                          # Jest unit tests
npm run typecheck                 # JSDoc type checking
npm run lint                      # ESLint
npm run storybook:dev             # Storybook on port 6006
npm run storybook:test:ci         # Storybook interaction tests (headless)
```

**Environment variables:**

| Variable | Purpose | Required |
|---|---|---|
| `AUTH_DATABASE_URL` | PostgreSQL connection string | Yes |
| `BETTER_AUTH_SECRET` | Session signing secret (32+ chars) | Yes |
| `BETTER_AUTH_URL` | Public URL of this service | Yes |
| `AUTH_SERVICE_URL` | Server-side URL (same as BETTER_AUTH_URL) | Yes |
| `NEXT_PUBLIC_AUTH_SERVICE_URL` | Client-side URL | Yes |
| `NEXT_PUBLIC_APP_URL` | App URL for redirects | Yes |
| `INTERNAL_API_SECRET` | Shared secret for service-to-service calls | Yes |
| `COOKIE_DOMAIN` | `.internalops.ai` in prod, omit locally | Prod only |
| `ZEPTOMAIL_API_KEY` | Transactional email | Optional |
| `EMAIL_FROM_ADDRESS` / `EMAIL_FROM_NAME` | Sender identity | Optional |
| `NEXT_PUBLIC_UMAMI_HOST_URL` / `WEBSITE_ID` | Analytics | Optional |
