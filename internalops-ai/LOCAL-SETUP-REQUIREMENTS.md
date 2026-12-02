# Local Setup Requirements — Fahim's Mac

Everything is cloned. Need the following to run all servers locally.

## What I need from you

### 1. Database connection strings (3 databases)

| App | Env var | Example |
|---|---|---|
| console.internalops.ai | `AUTH_DATABASE_URL` | `postgresql://user:pass@host:5432/internalops_console_dev` |
| timelog.internalops.ai | `DB_APP` | `postgresql://user:pass@host:5432/timelog_dev` |
| tne.internalops.ai | `DB_APP` | `postgresql://user:pass@host:5432/tne_dev` |

Can be local or remote — just need the connection strings.

### 2. Shared secrets

| Variable | Used by | Notes |
|---|---|---|
| `BETTER_AUTH_SECRET` | console | 32+ char random string for session signing |
| `INTERNAL_API_SECRET` | console, timelog, tne | Must be the **same value** across all three apps |

### 3. Optional (but nice to have)

| Variable | Purpose | Needed? |
|---|---|---|
| `ZEPTOMAIL_API_KEY` | Email verification & password reset (console) | Only if testing email flows |
| `EMAIL_FROM_ADDRESS` / `EMAIL_FROM_NAME` | Sender identity for emails | Only if testing email flows |

## What I'll do once I have the above

1. Create `.env.local` in each repo (all other values are localhost defaults)
2. `npm install` in all 4 repos
3. Run DB schema sync (`npm run db:sync` for console, `scripts/db-setup.sql` for tne)
4. Start servers: console (4026) → timelog (4027) → tne (4028)

## Port map

| App | Port |
|---|---|
| console.internalops.ai | 4026 |
| timelog.internalops.ai | 4027 |
| tne.internalops.ai | 4028 |

## Note

All 3 web apps depend on `@fob/lib-ui` from `github:finopsbricks/lib-ui`. My GitHub CLI has access to the finopsbricks org so `npm install` should just work. If it doesn't, I'll need a GitHub PAT with `read:packages` scope for finopsbricks.
