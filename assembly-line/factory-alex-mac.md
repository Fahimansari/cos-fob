# factory-alex-mac

## Overview

`factory-alex-mac` is a **customer factory** for the "alex" org, deployed exclusively on a personal MacBook Pro (`alexs-mbp-16`). It automates Mac-bound personal productivity workflows that cannot run on a Linux server because they require macOS-protected data, local files, or Mac-only binaries.

### Lines (Pipelines)

- **VM (Voice Memo):** 5-station pipeline that discovers Apple Voice Memos from `CloudRecordings.db`, extracts Apple on-device transcripts (`tsrp` atom), transcribes audio via OpenRouter Whisper, LLM-cleans the transcript, and generates key points.
- **CAR (Car Listing Archive):** 2-station pipeline that watches an `inbox.txt` for used-car URLs (Carwale/OLX), fetches and parses listings, downloads images, and publishes structured folders.
- **M (Offline Music):** 2-station pipeline that drains YouTube URLs from `input.txt`, extracts audio as MP3 via yt-dlp.
- **Y (Offline YouTube):** 2-station pipeline that downloads YouTube video at 720p H.264+AAC (Apple-compatible codecs).
- **AR (B2 Archive):** 3-station pipeline that reads file paths, classifies by type, and moves to Backblaze B2 via rclone.
- **RR (Repo Registry):** 1-station weekly job scanning `~/ec2code/` for git repos.
- **BL (Backlog):** 3-station daily job collecting WIP docs and GitHub issues, asking an LLM for next steps.

## Tech Stack

- **Runtime:** Node.js >= 18, ES Modules
- **Core:** `@assemblyline/lib-factory` — polling, step discovery, bin-watch
- **LLM/AI:** `@fob/lib-worker-ai` (OpenRouter) — Whisper transcription + LLM steps
- **System tools:** `sqlite3` (macOS built-in), `ffmpeg`, `yt-dlp`, `rclone`, `gh` CLI
- **Testing:** Jest 30, 80% coverage threshold
- **Validation:** Zod, EJS templating

## Relationship to Other Repos

| Repo | Relationship |
|---|---|
| `orchestrator.assemblyline.sh` | Orchestrator this factory polls |
| `lib-factory` | Core runtime dependency |
| `factory-alex` | Sibling factory (Linux, same org) — Mac-bound lines split per ADR |
| `al-orc` / `al-control` | CLIs for station management and monitoring |
| `finopsbricks/lib-worker-ai` | LLM wrapper |

## Key Directory Structure

```
factory-alex-mac/
├── src/
│   ├── index.js                         # Entry: startFactory + startBinWatcher + startTempPruner
│   ├── steps/
│   │   ├── VM0-VM5__*/                  # Voice Memo pipeline (6 stations)
│   │   ├── CAR0-CAR1__*/               # Car Listing Archive
│   │   ├── M0-M1__*/                   # Offline Music
│   │   ├── Y0-Y1__*/                   # Offline YouTube
│   │   ├── AR0-AR2__*/                 # B2 Archive
│   │   ├── BL0-BL2__*/                 # Backlog
│   │   └── RR0__scan_repos/            # Repo Registry
│   └── utils/                           # voice-memo-db, tsrp-parser, audio-chunker, youtube-*, rclone, etc.
├── .orchestrator/                       # Line and station JSON definitions
├── tests/                               # Jest tests + HTML fixtures
├── docs/voice-memo/                     # DB schema, storage layout docs
└── .env.example
```

## Setup and Run Instructions

**Prerequisites:**
```bash
brew install ffmpeg
# yt-dlp at /Users/alex/.local/bin/yt-dlp
# rclone configured with b2-alexjv89 remote
# gh CLI authenticated
# macOS: grant pm2 node binary Full Disk Access (for VM line)
```

**Install and run:**
```bash
npm install
cp .env.example .env          # fill in ORCHESTRATOR_* and OPENROUTER_API_KEY

npm start                     # production: node src/index.js
npm run dev                   # development with --watch
npm test
npm run typecheck
```

Must be launched from a terminal **on the MacBook itself** (not over SSH — wrong macOS privacy permissions cause `EPERM` on Voice Memos).

No Dockerfile — intentionally a native macOS process.

**Key environment variables:** `FACTORY_LOCATION` (`alexs-mbp-16`), `ORCHESTRATOR_API_KEY/SECRET`, `ORCHESTRATOR_URL`, `OPENROUTER_API_KEY`, `VOICE_MEMOS_DB_PATH` (optional), `FFMPEG_PATH`, `YT_DLP_PATH`, `RCLONE_PATH`, and `TEMP_TTL_*` retention vars.
