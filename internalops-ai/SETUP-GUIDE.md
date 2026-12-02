# Internal Ops — Local Setup Guide

This guide walks through setting up every repo in the `internalops-ai` GitHub org on a local Mac development machine.

## Prerequisites

- **Node.js >= 20** (`node -v`)
- **PostgreSQL** — needed for console, timelog, and tne

---

## 1. console.internalops.ai (Auth Service)

**Type:** Next.js web app | **Port:** 4026 | **External deps:** PostgreSQL

**Start here** — all other apps depend on console for authentication.

```bash
cd repos/console.internalops.ai
npm install
cp .env.local.example .env.local
```

**Edit `.env.local`:**
```env
AUTH_DATABASE_URL=postgresql://localhost:5432/internalops_console_dev
BETTER_AUTH_SECRET=dev-secret-change-me-32-chars-min
BETTER_AUTH_URL=http://localhost:4026
AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_APP_URL=http://localhost:4026
INTERNAL_API_SECRET=dev-internal-secret-change-me

# Optional — email verification won't work without these:
# ZEPTOMAIL_API_KEY=
# EMAIL_FROM_ADDRESS=noreply@internalops.ai
# EMAIL_FROM_NAME=Internal Ops
```

**Run:**
```bash
npm run db:sync              # sync schema to PostgreSQL
npm run dev                  # http://localhost:4026
```

**Other commands:**
```bash
npm test                     # Jest unit tests
npm run typecheck            # JSDoc type checking
npm run lint                 # ESLint
npm run storybook:dev        # Storybook on port 6006
```

---

## 2. timelog.internalops.ai (Time Tracking)

**Type:** Next.js web app + pg-boss worker | **Port:** 4027 | **External deps:** PostgreSQL, console running

```bash
cd repos/timelog.internalops.ai
npm ci
cp .env.example .env.local
```

**Edit `.env.local`:**
```env
DB_APP=postgresql://localhost:5432/timelog_dev

AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_APP_URL=http://localhost:4027
INTERNAL_API_SECRET=dev-internal-secret-change-me

# Optional:
# ADMIN_EMAILS=your@email.com
# NEXT_PUBLIC_UMAMI_HOST_URL=
# NEXT_PUBLIC_UMAMI_WEBSITE_ID=
```

**Run:**
```bash
npm run dev                  # http://localhost:4027 (server + worker)

# or run modes separately:
MODE=server npm run dev      # web only
MODE=worker npm run dev      # worker only
```

**Other commands:**
```bash
npm test                     # Jest unit tests
npm run test:coverage        # coverage report
npm run typecheck            # JSDoc type checking
npm run lint                 # ESLint
npm run format               # Prettier
npm run storybook:dev        # Storybook on port 6006
```

---

## 3. tne.internalops.ai (Travel & Expense)

**Type:** Next.js web app + pg-boss worker | **Port:** 4028 | **External deps:** PostgreSQL, console running

```bash
cd repos/tne.internalops.ai
npm install
cp .env.example .env.local
```

**Edit `.env.local`:**
```env
DB_APP=postgresql://localhost:5432/tne_dev

AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_AUTH_SERVICE_URL=http://localhost:4026
NEXT_PUBLIC_APP_URL=http://localhost:4028
INTERNAL_API_SECRET=dev-internal-secret-change-me

# Optional:
# ADMIN_EMAILS=your@email.com
# NEXT_PUBLIC_UMAMI_HOST_URL=
# NEXT_PUBLIC_UMAMI_WEBSITE_ID=
```

**Setup database and run:**
```bash
psql -d tne_dev < scripts/db-setup.sql   # setup schema
npm run dev                               # http://localhost:4028

# or run modes separately:
MODE=server npm run dev      # web only
MODE=worker npm run dev      # worker only
```

**Other commands:**
```bash
npm test                     # Jest unit tests
npm run typecheck            # JSDoc type checking
npm run lint                 # ESLint
npm run storybook:dev        # Storybook on port 6006
```

---

## 4. cli-timelog (CLI Tool)

**Type:** Globally installed CLI | **External deps:** timelog.internalops.ai running (for API calls)

```bash
cd repos/cli-timelog
npm install
npm link                     # makes `timelog` available globally
```

**Configure credentials:**
```bash
# Create an API key in the timelog web app first (Settings > API keys)
timelog config profiles add <name> --api-key tl_... --api-secret ...
```

**Common commands:**
```bash
timelog session start -i "deep work" -c "Engineering" -p 45m
timelog session current
timelog session pause
timelog session stop
timelog session list --today
timelog stats --today
timelog category list
```

**Development:**
```bash
npm start                    # run CLI from source
npm test                     # Jest tests
```

---

## Quick Reference: Ports

| App | Port | URL |
|---|---|---|
| console.internalops.ai | 4026 | http://localhost:4026 |
| timelog.internalops.ai | 4027 | http://localhost:4027 |
| tne.internalops.ai | 4028 | http://localhost:4028 |
| Storybook (any app) | 6006 | http://localhost:6006 |

---

## Credentials Checklist

### Console (Auth Service)
- [ ] `AUTH_DATABASE_URL` — PostgreSQL connection string
- [ ] `BETTER_AUTH_SECRET` — session signing secret

### Per-App (timelog, tne)
- [ ] `DB_APP` — PostgreSQL connection string (separate DB per app)
- [ ] `INTERNAL_API_SECRET` — must match console's value

### CLI (cli-timelog)
- [ ] API key + secret (created in timelog web app UI)

### Optional External Services
- [ ] `ZEPTOMAIL_API_KEY` — transactional email (for console email verification)
- [ ] `SENTRY_AUTH_TOKEN` — error tracking source maps (CI only)
- [ ] Umami host + website ID — product analytics

---

## Common Development Commands (All Repos)

| Command | Purpose |
|---|---|
| `npm run dev` | Start in development mode |
| `npm start` | Start in production mode |
| `npm test` | Run test suite |
| `npm run typecheck` | JSDoc type-check via tsc |
| `npm run lint` | ESLint |
| `npm run storybook:dev` | Component development (port 6006) |

---

## Startup Order

1. **PostgreSQL** — must be running first
2. **console.internalops.ai** — auth service, all apps depend on it
3. **timelog.internalops.ai** and/or **tne.internalops.ai** — in any order
4. **cli-timelog** — only after timelog is running (needs API)
