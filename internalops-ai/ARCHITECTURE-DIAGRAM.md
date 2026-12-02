# Internal Ops — Architecture & How Repos Connect

## The Big Picture

Internal Ops is a suite of business productivity tools sharing centralized authentication and a common tech stack. Each app is a standalone Next.js service with its own database, connected through shared cookies on the `.internalops.ai` domain.

```
┌─────────────────────────────────────────────────────────────────────┐
│                     THE INTERNAL OPS ECOSYSTEM                      │
│                                                                     │
│   User signs in once at console.internalops.ai                     │
│   Cookie is shared across *.internalops.ai                         │
│   Each app has its own PostgreSQL database                         │
│   Each app calls console for auth + org membership                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## How the Repos Map Together

```
                    ┌──────────────────────────────────┐
                    │   console.internalops.ai         │
                    │   (Auth & Org Management)        │
                    │   Port 4026                      │
                    │   "The identity hub"             │
                    │                                  │
                    │   • User signup/login            │
                    │   • Org creation & membership    │
                    │   • Role-based access (RBAC)     │
                    │   • Cross-subdomain cookies      │
                    │   • Service-to-service APIs      │
                    └──────────┬───────────────────────┘
                               │
                               │ shared cookie (.internalops.ai)
                               │ + /api/v1/orgs, /api/internal/*
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│                  │ │                  │ │                  │
│  timelog         │ │  tne             │ │  (future apps)   │
│  .internalops.ai │ │  .internalops.ai │ │                  │
│  Port 4027       │ │  Port 4028       │ │                  │
│                  │ │                  │ │                  │
│  "Time tracking" │ │  "Travel &       │ │                  │
│                  │ │   Expense"       │ │                  │
│  • Sessions      │ │                  │ │                  │
│  • Timer dial    │ │  • Expenses      │ │                  │
│  • Categories    │ │  • Claims        │ │                  │
│  • Analytics     │ │  • Approvals     │ │                  │
│  • REST API      │ │  • Receipts      │ │                  │
│  • PWA           │ │  • REST API      │ │                  │
│                  │ │                  │ │                  │
└────────┬─────────┘ └──────────────────┘ └──────────────────┘
         │
         │ /api/v1/ (sessions, categories, stats)
         │
         ▼
┌──────────────────┐
│  cli-timelog     │
│  (CLI + Library) │
│                  │
│  Terminal client │
│  for timelog     │
│  • start/stop   │
│  • notes & cats  │
│  • stats         │
│  • API key auth  │
└──────────────────┘
```

---

## Authentication Flow

```
 1. User visits timelog.internalops.ai (or tne.internalops.ai)
         │
         ▼
 2. Middleware checks for session cookie
    (internalops.session_token on .internalops.ai)
         │
         ├── Cookie found → validate against console's /api/auth/get-session
         │                   → grant access
         │
         └── No cookie → redirect to console.internalops.ai/login
                          │
                          ▼
 3. User logs in at console (email/password)
         │
         ▼
 4. Console sets cookie on .internalops.ai domain
         │
         ▼
 5. Redirect back to original app
    (all *.internalops.ai apps now see the session)
```

---

## Shared Architecture Patterns

All three web apps (console, timelog, tne) share these patterns:

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  COMMON STACK                                           │
│  ┌─────────────────────────────────────────────┐       │
│  │  Next.js 15 + React 19 + App Router         │       │
│  │  JavaScript + JSDoc (no TypeScript build)    │       │
│  │  PostgreSQL + Sequelize 6 ORM               │       │
│  │  Tailwind CSS v4 + Radix UI + @fob/lib-ui   │       │
│  │  Jest + Storybook + Playwright              │       │
│  │  Sentry + Umami                             │       │
│  │  GitHub Actions → EC2 + pm2                 │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
│  COMMON PATTERNS                                        │
│  ┌─────────────────────────────────────────────┐       │
│  │  Multi-tenant: org field on all models       │       │
│  │  snake_case variables, camelCase functions    │       │
│  │  Services layer for business logic           │       │
│  │  EventLogs audit trail on every write        │       │
│  │  pg-boss for background jobs                 │       │
│  │  MODE env var: server / worker / both        │       │
│  │  nanoid (12-char) for entity IDs             │       │
│  │  async.auto for workflow orchestration       │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Repo Categories at a Glance

```
AUTH & IDENTITY              APPLICATIONS               TOOLING
──────────────               ────────────               ───────
console.internalops.ai       timelog.internalops.ai     cli-timelog (CLI + library)
                             tne.internalops.ai
```

---

## Port Assignments

| App | Port | URL |
|---|---|---|
| console.internalops.ai | 4026 | http://localhost:4026 |
| timelog.internalops.ai | 4027 | http://localhost:4027 |
| tne.internalops.ai | 4028 | http://localhost:4028 |
| Storybook (any app) | 6006 | http://localhost:6006 |

---

## Database Isolation

Each app owns its own PostgreSQL database (or schema). There is no shared database:

```
PostgreSQL
├── internalops_console_dev    ← console (auth schema: users, sessions, orgs, members, roles)
├── timelog_dev                 ← timelog (core: sessions, categories; supporting: api_keys, event_logs, etc.)
└── tne_dev                    ← tne (core: claims, expenses, documents, people; supporting: same infrastructure)
```

Apps communicate through HTTP APIs, never through shared database access.
