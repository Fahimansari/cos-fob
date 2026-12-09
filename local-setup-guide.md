# Local Setup Guide: finopsbricks.com repos

## Prerequisites

- Node.js 20+ (you have v22.22.0)
- npm 10+ (you have v10.9.4)
- PostgreSQL running locally OR access to the remote dev DB
- GitHub CLI authenticated (`gh auth status` should show logged in)

## Architecture

```
Browser
  |
  +--> statements.local.finopsbricks.com:4002  (statements app)
  +--> ledger.local.finopsbricks.com:4003      (ledger app)
  +--> snapshots.local.finopsbricks.com:4004    (snapshots app)
  |
  +--> console.local.finopsbricks.com:5001      (console - auth + settings)
         |
         +--> PostgreSQL (auth DB)

Each app:
  +--> PostgreSQL (its own DB)
  +--> console service (for login/session)
  +--> @fob/lib-ui (GitHub-hosted npm package)
```

**Key point:** Every app depends on the console service (`console.finopsbricks.com` on port 5001). If console is not running, login won't work. You can still access public/unauthenticated pages without it.

---

## Step 0: /etc/hosts (one-time)

Your `/etc/hosts` already has these entries. Verify:

```bash
cat /etc/hosts | grep finopsbricks
```

You should see:
```
127.0.0.1       console.local.finopsbricks.com
127.0.0.1       statements.local.finopsbricks.com
127.0.0.1       ledger.local.finopsbricks.com
127.0.0.1       snapshots.local.finopsbricks.com
127.0.0.1       txn.local.finopsbricks.com
127.0.0.1       orchestrator.local.finopsbricks.com
```

If any are missing, add them:
```bash
sudo sh -c 'echo "127.0.0.1       <missing-domain>" >> /etc/hosts'
```

---

## Step 1: GitHub auth for private packages (one-time)

`@fob/lib-ui` is installed from `github:finopsbricks/lib-ui`. npm uses git under the hood, so GitHub auth must work for git operations.

**Test it:**
```bash
git ls-remote https://github.com/finopsbricks/lib-ui.git HEAD
```

If this fails with 401/403:
```bash
# Option A: Use gh CLI to configure git credentials
gh auth setup-git

# Option B: If that doesn't work, configure git to use gh as credential helper
git config --global credential.https://github.com.helper '!gh auth git-credential'
```

**Verify fix:**
```bash
git ls-remote https://github.com/finopsbricks/lib-ui.git HEAD
# Should print a commit hash
```

---

## Step 2: Set up console service (one-time, then keep running)

The console service handles auth and must run for login to work in any app.

```bash
cd ~/space/fob/finopsbricks/repos/console.finopsbricks.com
```

### 2a. Install dependencies
```bash
npm ci
```
If `npm ci` fails on `@fob/lib-ui`, go back to Step 1.

### 2b. Check .env.local exists
```bash
cat .env.local | head -5
```
It should have at least `AUTH_DATABASE_URL=postgresql://...`. If the file is missing, ask Alex for the env vars.

### 2c. Start the console service
```bash
npm run dev
```
It runs on **port 5001**. Verify: open `http://console.local.finopsbricks.com:5001` in browser.

**Keep this terminal running.** Open a new terminal for the next steps.

---

## Step 3: Set up statements.finopsbricks.com

```bash
cd ~/space/fob/finopsbricks/repos/statements.finopsbricks.com
```

### 3a. Install dependencies
```bash
npm ci
```

**Common failure:** `@fob/lib-ui` download fails.
- Fix: Go back to Step 1 (GitHub auth)
- If it still fails, try: `npm cache clean --force && npm ci`

### 3b. Check .env.local
```bash
cat .env.local | head -10
```

Required vars:
| Variable | What it is | Example |
|----------|-----------|---------|
| `DB_APP` | PostgreSQL connection string | `postgresql://user:pass@localhost:5432/statements` |
| `DB_PROVIDER` | Always `postgres` | `postgres` |
| `NEXT_PUBLIC_AUTH_SERVICE_URL` | Auth service URL | `http://console.local.finopsbricks.com:5001` |
| `AUTH_SERVICE_URL` | Same, for server-side | `http://console.local.finopsbricks.com:5001` |
| `NEXT_PUBLIC_APP_URL` | This app's URL | `http://statements.local.finopsbricks.com:4002` |
| `BASE_URL` | Same as APP_URL | `http://statements.local.finopsbricks.com:4002` |

**Database options:**
- **Remote dev DB** (easiest): Use the connection string pointing to `49.13.77.83:5432`. Already in `.env.local` if you have it.
- **Local PostgreSQL**: Create a local DB and update `DB_APP`:
  ```bash
  createdb statements
  # Then set: DB_APP="postgresql://fahimansari@localhost:5432/statements?sslmode=disable"
  ```
  Note: Local DB will be empty. You'd need to run migrations or get a dump.

### 3c. Start the dev server
```bash
npm run dev
```
Runs on **port 4002** with Turbopack.

### 3d. Verify
1. Open `http://statements.local.finopsbricks.com:4002`
2. Public pages should load without auth
3. Click login -> should redirect to console service on port 5001
4. After login -> should redirect back to statements

---

## Troubleshooting

### "npm ci" hangs or fails on @fob/lib-ui
```bash
# Check git can reach the repo
git ls-remote https://github.com/finopsbricks/lib-ui.git HEAD

# If that fails, re-auth
gh auth setup-git

# Clear npm cache and retry
npm cache clean --force
rm -rf node_modules
npm ci
```

### "ECONNREFUSED" on port 5001
Console service isn't running. Start it (Step 2c).

### Login redirects but cookie doesn't stick
The cookie domain might not match. Ensure:
- You're accessing via `*.local.finopsbricks.com` (not localhost)
- `/etc/hosts` has the entry
- Auth service is accessible at `console.local.finopsbricks.com:5001`

### Database connection refused
- Check `DB_APP` in `.env.local` is correct
- If using remote DB: check if your IP is whitelisted
- If using local DB: check PostgreSQL is running (`pg_isready`)

### Port already in use
```bash
lsof -i :4002  # Find what's using the port
kill <PID>      # Kill it
```

---

## Port Map (reference)

| App | Port | Local domain |
|-----|------|-------------|
| console | 5001 | console.local.finopsbricks.com |
| statements | 4002 | statements.local.finopsbricks.com |
| ledger | 4003* | ledger.local.finopsbricks.com |
| snapshots | 4004* | snapshots.local.finopsbricks.com |
| mdm | 4005* | mdm.local.finopsbricks.com |
| orchestrator | 4006* | orchestrator.local.finopsbricks.com |

*Ports for other apps - verify in their `package.json` `dev` script.

---

## Setting up other repos

Each finopsbricks app follows the same pattern:
1. `cd ~/space/fob/finopsbricks/repos/<app-name>`
2. `npm ci`
3. Check `.env.local` has DB connection + auth URLs
4. `npm run dev`

The console service (Step 2) only needs to run once — all apps share it.
