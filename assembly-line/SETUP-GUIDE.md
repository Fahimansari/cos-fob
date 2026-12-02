# Assembly Line — Local Setup Guide

This guide walks through setting up every repo in the `assemblyline-sh` GitHub org on a local Mac development machine.

## Prerequisites

- **Node.js >= 20** (`node -v`)
- **Rust toolchain** (`rustc --version`) — needed for control-room only
- **PostgreSQL** — needed if running the Orchestrator against a local DB (optional if using prod DB)
- **pm2** — `npm install -g pm2` (needed for factory process management)
- **System tools** (for customer factories): `qpdf`, `ffmpeg`, `yt-dlp`, `rclone`, poppler (`pdftotext`, `pdfinfo`, `pdftoppm`), `unzip`

---

## 1. assemblyline.sh (Marketing Site)

**Type:** Next.js static site | **Port:** 4020 | **External deps:** None

```bash
cd repos/assemblyline.sh
npm install
npm run dev    # http://localhost:4020
```

Optional env vars (analytics only — leave blank to disable):
- `NEXT_PUBLIC_UMAMI_HOST_URL`
- `NEXT_PUBLIC_UMAMI_WEBSITE_ID`

---

## 2. orchestrator.assemblyline.sh (Central Server)

**Type:** Next.js web app + pg-boss jobs | **Port:** 4022 | **External deps:** PostgreSQL

```bash
cd repos/orchestrator.assemblyline.sh
npm install
cp .env.example .env.local    # already done during initial setup
```

**Edit `.env.local`** with credentials from Alex:

```env
DB_APP=postgresql://<user>:<pass>@<host>:5432/<dbname>
BETTER_AUTH_SECRET=<32+ random chars>
NEXT_PUBLIC_APP_URL=http://localhost:4022

# Optional — enable as needed:
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
ZEPTOMAIL_API_KEY=
EMAIL_FROM_ADDRESS=noreply@assemblyline.sh
EMAIL_FROM_NAME=Assembly Line
ADMIN_EMAILS=your@email.com
```

**Run:**
```bash
npm run dev                  # web + jobs (default MODE=both)
# or
MODE=server npm run dev      # web only
MODE=jobs npm run dev        # jobs only
```

**If using a local DB**, run migrations first:
```bash
npm run db:migrate
```

**Other commands:**
```bash
npm test
npm run typecheck
npm run lint
npm run storybook:dev        # Storybook on port 6006
```

---

## 3. al-orc CLI

**Type:** Globally installed CLI

```bash
cd repos/al-orc
npm install
npm link       # makes `al-orc` available globally
```

**Configure credentials:**
```bash
al-orc login                 # browser-based device-code flow
# or manually:
al-orc config profiles add <name> --api-key <key> --api-secret <secret>

al-orc status                # verify connection
```

**Common commands:**
```bash
al-orc lines push --all
al-orc stations push --all
al-orc stations run <CODE>
al-orc work-records list --station <CODE>
```

---

## 4. al-control CLI

**Type:** Globally installed CLI

```bash
cd repos/al-control
npm install
npm link       # makes `al-control` available globally
```

**Create config file** at `~/.assemblyline/al-control/config.yml`:
```yaml
current_host: local
hosts:
  local:
    factories:
      factory-template: /Users/fahimansari/space/assembly-line/repos/factory-template
      factory-alex: /Users/fahimansari/space/assembly-line/repos/factory-alex
      factory-alex-mac: /Users/fahimansari/space/assembly-line/repos/factory-alex-mac
      factory-chisel: /Users/fahimansari/space/assembly-line/repos/factory-chisel
      factory-vrudhijain: /Users/fahimansari/space/assembly-line/repos/factory-vrudhijain
      factory-actual: /Users/fahimansari/space/assembly-line/repos/factory-actual
```

**Common commands:**
```bash
al-control lines list
al-control lines status <LINE> -f .     # from inside a factory dir
al-control workpieces show <id> -f .
al-control procs list
```

---

## 5. control-room (Desktop App)

**Type:** Tauri 2 desktop app (Rust + Next.js) | **Requires:** Rust toolchain

```bash
cd repos/control-room
npm install
# Rust deps are fetched automatically on first build
```

**Run in development:**
```bash
npm run tauri:dev             # Next.js dev + native Tauri window
```

**Build installer:**
```bash
npm run tauri:build           # output in src-tauri/target/release/bundle/
```

**Other commands:**
```bash
npm run dev                   # Next.js only (browser; invoke() will throw)
npm run typecheck
npm run lint
npm run check:probe           # verify probe parity with al-control
cd src-tauri && cargo test    # Rust unit tests
```

**Configuration:** Uses the same `~/.assemblyline/al-control/config.yml` as the al-control CLI (see step 4).

---

## 6. factory-template (Example Factory)

**Type:** Node.js process | **Requires:** Orchestrator running + credentials

```bash
cd repos/factory-template
npm install
cp .env.example .env          # already done
```

**Edit `.env`:**
```env
ORCHESTRATOR_API_KEY=<from Alex>
ORCHESTRATOR_API_SECRET=<from Alex>
FACTORY_LOCATION=<your location name>
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
```

**Replace template placeholders:**
```bash
grep -rl '{{ORG_NAME}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{ORG_NAME}}/<org>/g'
grep -rl '{{LOCATION}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{LOCATION}}/<location>/g'
grep -rl '{{FACTORY_NAME}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{FACTORY_NAME}}/factory-template/g'
grep -rl '{{FACTORY_DESCRIPTION}}' . --exclude-dir=node_modules | xargs sed -i '' 's/{{FACTORY_DESCRIPTION}}/Template factory/g'
```

**Run:**
```bash
npm run dev                   # development with --watch
npm start                     # production

# Push definitions and trigger
al-orc lines push --all
al-orc stations push --all
al-orc stations run EX0       # seed workpieces
al-control lines status EX -f .
```

**Test and verify steps locally (no Orchestrator needed):**
```bash
npx factory steps list
npx factory steps run EX0_01_intake --station EX0
```

---

## 7. factory-alex (Personal Finance)

**Type:** Node.js process | **Location:** `alex-linux-pc`

```bash
cd repos/factory-alex
npm install
cp .env.example .env          # already done
```

**Edit `.env`** — get these from Alex:
```env
ORCHESTRATOR_API_KEY=<key>
ORCHESTRATOR_API_SECRET=<secret>
FACTORY_LOCATION=alex-linux-pc
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
FOB_STM_API_URL=<statements API URL>
FOB_STM_API_KEY=<key>
FOB_STM_API_SECRET=<secret>
ZEPTOMAIL_API_KEY=<key>
GOOGLE_SERVICE_ACCOUNT_KEY=<base64 service account JSON>
OPENROUTER_API_KEY=<key>
```

**Run:**
```bash
npm run dev
```

**Note:** Some lines require external CLIs (`fob-email`, `fob-stm`/`fobs`) to be installed separately.

---

## 8. factory-alex-mac (Mac-Bound Automation)

**Type:** Node.js process | **Location:** `alexs-mbp-16` | **Must run on macOS directly (not SSH)**

**System dependencies:**
```bash
brew install ffmpeg
# yt-dlp at ~/.local/bin/yt-dlp
# rclone configured with b2 remote
# gh CLI authenticated
# Grant pm2's node binary Full Disk Access in System Settings (for Voice Memo access)
```

```bash
cd repos/factory-alex-mac
npm install
cp .env.example .env          # already done
```

**Edit `.env`** — get from Alex:
```env
ORCHESTRATOR_API_KEY=<key>
ORCHESTRATOR_API_SECRET=<secret>
FACTORY_LOCATION=alexs-mbp-16
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
OPENROUTER_API_KEY=<key>
```

**Run:**
```bash
npm run dev
```

---

## 9. factory-chisel (Bookkeeping — Chisel Labs)

**Type:** Node.js process | **Location:** `alex-linux-pc`

**System dependencies:** `qpdf`, poppler (`pdftotext`, `pdfinfo`, `pdftoppm`), `unzip`
```bash
brew install qpdf poppler unzip
```

```bash
cd repos/factory-chisel
npm install
cp .env.example .env          # already done
```

**Edit `.env`** — get from Alex:
```env
ORCHESTRATOR_API_KEY=<key>
ORCHESTRATOR_API_SECRET=<secret>
FACTORY_LOCATION=alex-linux-pc
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
OPENROUTER_API_KEY=<key>
FOB_ZB_CLIENT_ID=<zoho client id>
FOB_ZB_CLIENT_SECRET=<zoho secret>
FOB_ZB_REFRESH_TOKEN=<zoho refresh token>
FOB_ZB_ORGANIZATION_ID=<zoho org id>
LEDGER_API_KEY=<key>
LEDGER_API_SECRET=<secret>
SNAPSHOTS_API_KEY=<key>
SNAPSHOTS_API_SECRET=<secret>
FOB_STM_API_KEY=<key>
FOB_STM_API_SECRET=<secret>
```

**Run:**
```bash
npm run dev
```

---

## 10. factory-vrudhijain (Bookkeeping — Vrudhijain)

**Type:** Node.js process | **Location:** `alex-linux-pc`

**System dependencies:** Same as factory-chisel (`qpdf`, poppler, `unzip`)

```bash
cd repos/factory-vrudhijain
npm install
cp .env.example .env          # already done
```

**Edit `.env`** — get from Alex (similar to chisel but different Zoho org + ledger org):
```env
ORCHESTRATOR_API_KEY=<key>
ORCHESTRATOR_API_SECRET=<secret>
FACTORY_LOCATION=alex-linux-pc
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
OPENROUTER_API_KEY=<key>
FOB_ZB_CLIENT_ID=<zoho client id>
FOB_ZB_CLIENT_SECRET=<zoho secret>
FOB_ZB_REFRESH_TOKEN=<zoho refresh token>
FOB_ZB_ORGANIZATION_ID=943828642
LEDGER_API_URL=<url>
LEDGER_API_KEY=<key>
LEDGER_API_SECRET=<secret>
SNAPSHOTS_API_URL=<url>
SNAPSHOTS_API_KEY=<key>
SNAPSHOTS_API_SECRET=<secret>
FOB_EMAIL_ACCOUNTS=<JSON IMAP/SMTP credentials>
```

**Run:**
```bash
npm run dev
```

---

## 11. factory-actual (Actual Budget Sync)

**Type:** Node.js process | **Location:** `alex-linux-pc-actual`

```bash
cd repos/factory-actual
npm install
cp .env.example .env          # already done
```

**Edit `.env`** — get from Alex:
```env
ORCHESTRATOR_API_KEY=<key>
ORCHESTRATOR_API_SECRET=<secret>
FACTORY_LOCATION=alex-linux-pc-actual
ORCHESTRATOR_URL=https://orchestrator.assemblyline.sh
FOB_TXN_API_KEY=<key>
FOB_TXN_API_SECRET=<secret>
ACTUAL_SESSION_TOKEN=<token>
# or ACTUAL_PASSWORD=<password> for password-auth servers
```

**Pre-run:** Ensure `sync_id` and `account_map` are filled in `.orchestrator/stations/TA1__push_to_actual.json`.

**Run:**
```bash
npm run dev
```

---

## Non-Runnable Repos (No Setup Needed)

### lib-factory (Library)
```bash
cd repos/lib-factory
npm install                   # for development/testing only
npm test                      # run tests
```

### lib-factory-archive (Archive)
```bash
cd repos/lib-factory-archive
npm install                   # for reference only
```

### skills (Claude Code Plugin)
No install needed. To use:
```bash
claude --plugin-dir /Users/fahimansari/space/assembly-line/repos/skills
```

### al-factory (Deprecated CLI)
```bash
cd repos/al-factory
npm install                   # for reference only
# Replaced by lib-factory (npx factory) + al-control
```

---

## Quick Reference: Ports and Locations

| App | Port | URL |
|---|---|---|
| assemblyline.sh | 4020 | http://localhost:4020 |
| orchestrator.assemblyline.sh | 4022 | http://localhost:4022 |
| Storybook (orchestrator) | 6006 | http://localhost:6006 |

| Factory | Location | Notes |
|---|---|---|
| factory-template | (user-defined) | Example/test factory |
| factory-alex | `alex-linux-pc` | Personal finance |
| factory-alex-mac | `alexs-mbp-16` | Mac-only, must run locally |
| factory-chisel | `alex-linux-pc` | Chisel Labs bookkeeping |
| factory-vrudhijain | `alex-linux-pc` | Vrudhijain bookkeeping |
| factory-actual | `alex-linux-pc-actual` | Actual Budget sync |

---

## Credentials Checklist (Get from Alex)

### Orchestrator
- [ ] `DB_APP` — PostgreSQL connection string
- [ ] `BETTER_AUTH_SECRET` — session signing secret

### al-orc CLI
- [ ] API key + secret (via `al-orc login` or `al-orc config profiles add`)

### Per-Factory (each factory needs its own set)
- [ ] `ORCHESTRATOR_API_KEY` / `ORCHESTRATOR_API_SECRET`

### External Services (shared across factories that use them)
- [ ] `OPENROUTER_API_KEY` — LLM inference
- [ ] `FOB_STM_API_URL` / `KEY` / `SECRET` — statements app
- [ ] `FOB_ZB_CLIENT_ID` / `SECRET` / `REFRESH_TOKEN` / `ORGANIZATION_ID` — Zoho Books (per org)
- [ ] `LEDGER_API_URL` / `KEY` / `SECRET` — ledger app
- [ ] `SNAPSHOTS_API_URL` / `KEY` / `SECRET` — snapshots/dashboards app
- [ ] `ZEPTOMAIL_API_KEY` — transactional email
- [ ] `GOOGLE_SERVICE_ACCOUNT_KEY` — Google Sheets (base64)
- [ ] `FOB_TXN_API_KEY` / `SECRET` — txn app (factory-actual)
- [ ] `ACTUAL_SESSION_TOKEN` — Actual Budget (factory-actual)
- [ ] `FOB_EMAIL_ACCOUNTS` — IMAP/SMTP JSON (factory-vrudhijain)

---

## Common Development Commands (All Repos)

| Command | Purpose |
|---|---|
| `npm run dev` | Start in development mode (with --watch where applicable) |
| `npm start` | Start in production mode |
| `npm test` | Run test suite |
| `npm run typecheck` | JSDoc type-check via tsc |
| `npx factory steps list` | List discovered steps (inside a factory repo) |
| `npx factory steps run <slug>` | Run a step locally |
| `al-orc stations run <CODE>` | Trigger a station run via Orchestrator |
| `al-control lines status <LINE> -f .` | Watch workpieces flow through a line |
