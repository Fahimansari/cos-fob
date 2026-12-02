# assemblyline.sh

## Overview

`assemblyline.sh` is the **public marketing website and documentation site** for Assembly Line, live at [https://assemblyline.sh](https://assemblyline.sh). This repo contains no engine code — it is purely marketing copy, documentation content, and web infrastructure.

The product it promotes is a methodology and platform for running **SOP (Standard Operating Procedure) driven work** as literal assembly lines. The core concept: instead of handing repeatable procedural work (invoice intake, email capture, bank reconciliation, transcription) to an AI agent on every run, an AI agent designs the line once, and then a system of "stations" — mostly plain Node.js code — runs the procedure automatically with no human at any station. The manufacturing analogy is central: workpieces (documents, files) travel through stations via `input → doing → output → failed` bin folders. Every run is recorded and failures land in a visible `failed` bin rather than being silently discarded.

The platform's commercial side uses the hosted Orchestrator at `orchestrator.assemblyline.sh`, with usage-based pricing and no per-seat plans. CLI tools and the factory library are open source. Two related products — InternalOps (internalops.ai) and FinOpsBricks (finopsbricks.com) — are noted as being built on Assembly Line.

## Tech Stack

- **Framework:** Next.js 15 (React 19), App Router, JSX
- **Language:** Plain JavaScript with JSDoc and `// @ts-check` (no TypeScript compilation)
- **Styling:** Tailwind CSS v4, `clsx`, `tailwind-merge`
- **Docs:** `next-mdx-remote` with `remark-gfm` for MDX content in `content/docs/`
- **Analytics:** Optional self-hosted Umami (toggled via env vars)
- **Testing:** Node.js built-in test runner
- **Deployment:** GitHub Actions CI/CD to EC2, served by **pm2** on port 4020

## Relationship to Other Repos

This is the **front door** of the ecosystem. It documents and links to all sibling repos:

| Repo | Role |
|---|---|
| `lib-factory` | Core factory library (`defineStep()`, polling loop, `npx factory` runner) |
| `al-orc` | CLI to push line/station definitions to the Orchestrator, trigger runs, read records |
| `al-control` | CLI for monitoring local factory floor: bin status, workpiece tracking, pm2 management |
| `factory-template` | Template repo for bootstrapping a user's factory |
| `orchestrator.assemblyline.sh` | Hosted Orchestrator service (scheduling, work records, API keys) |
| `control-room` | Desktop GUI (Tauri/Rust+JS) for fleet-level factory monitoring |
| `lib-factory-archive` / `al-factory` | Archived predecessors |

Internal docs (`docs/wip/cli-architecture.md`) detail the three-plane architecture: **Record** (al-orc), **Build** (lib-factory's `npx factory`), **Floor** (al-control + control-room).

## Key Directory Structure

```
assemblyline.sh/
├── src/
│   ├── app/           # Next.js App Router pages (landing, docs, sitemap, robots, llms.txt)
│   ├── components/    # Header, Footer, CopyCommand, MDXComponents, UmamiAnalytics
│   ├── data/          # Landing page copy as structured JS constants
│   └── lib/           # site.js (single source of truth for URLs), docs.js, llms.js, structured-data.js
├── content/docs/      # MDX documentation (index, quickstart, concepts, ai-agents)
├── docs/              # Internal strategy docs and WIP architecture notes
├── public/media/      # Explainer video, poster, keyframe images
├── tests/             # crawl.test.js, docs.test.js
└── .github/workflows/ # ci.yml, deploy-main.yml
```

## Setup and Run Instructions

**Prerequisites:** Node.js >= 20

**Local development:**
```bash
npm install
npm run dev          # starts on http://localhost:4020
```

**Other scripts:**
```bash
npm run build        # production static build
npm start            # run the built app
npm test             # Node test runner over tests/*.test.js
npm run typecheck    # tsc --noEmit over @ts-check files
```

**Environment variables** (all optional — see `.env.example`):

| Variable | Purpose | Required |
|---|---|---|
| `NEXT_PUBLIC_UMAMI_HOST_URL` | Umami analytics self-hosted endpoint | No |
| `NEXT_PUBLIC_UMAMI_WEBSITE_ID` | Umami website identifier | No |

Leaving both unset simply disables analytics.

**Production deployment** (via `.github/workflows/deploy-main.yml`):
1. CI runs tests, typecheck, and build on every push to `main`
2. On success, rsync `.next/` build and `public/` to EC2 via SSH
3. On EC2: `git pull`, `npm ci --omit=dev`, write `.env.local` from GitHub secret `ENV_VARIABLES`
4. `pm2 restart assemblyline.sh` (or start at `PORT=4020`)

No Dockerfile or docker-compose — deployment is bare-metal EC2 + pm2.
