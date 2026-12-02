# control-room

## Overview

Control Room is a **Tauri 2 desktop application** — the graphical counterpart to the `al-control` CLI. It gives operators a native window onto one or more Assembly Line factory floors, both on the local machine and on remote machines reached over SSH. The app is in active beta, distributed as a macOS universal binary and Windows installer.

Operators can browse lines, stations, bins, and workpieces; see why workpieces failed (grouped by error key); retry failed or done workpieces; safely clear finished work; start, stop, and restart factory processes under pm2; tail live logs; and open an integrated terminal in any factory or workpiece folder.

The app shares the same config file (`~/.assemblyline/al-control/config.yml`) and runs the exact same probe script as `al-control` (byte-for-byte, enforced in CI via `npm run check:probe`), guaranteeing identical results for bin counts, station order, clear guards, and error groupings.

## Tech Stack

- **Frontend:** React 19 + Next.js (statically exported via `output: 'export'` — no SSR), Tailwind CSS 4, xterm.js (integrated terminal), JSDoc with `@ts-check`
- **Backend:** Tauri 2 (Rust) — desktop frame, IPC layer, all privileged operations
- **Rust deps:** `serde`, `portable-pty`, `base64`, Tauri plugins for dialog/fs/shell
- **Runtime deps on user machine:** Node.js (runs the probe), pm2, ssh (for remote hosts)
- **No database** — all state lives in factory directory trees read through the probe

## Relationship to Other Repos

| Repo | Role |
|---|---|
| `al-control` | Shares config, SSH sockets, and the probe script (byte-for-byte). Error-key logic in `failures.rs` mirrors `al-control`'s `failures.js` |
| `factory-*` repos | What users point Control Room at — read entirely through the probe |
| `lib-factory` | Referenced in clear logic — never deletes a bin that `lib-factory:move_files` drains |
| `orchestrator.assemblyline.sh` | Linked only via `.orchestrator/factory.json` (provides org URL in UI) |

## Key Directory Structure

```
control-room/
├── src/                        # Next.js frontend (React, JSDoc)
│   ├── app/                    # App Router (page.jsx, onboarding/, layout.jsx)
│   ├── components/             # Shell, Rail (tree nav), TabStrip, ClearDialog, etc.
│   ├── views/                  # Per-resource views: line, station, bin, workpiece, failures, terminal
│   ├── state/                  # React context providers (config, tabs, tree, ssh, clear)
│   └── lib/                    # tauri-api.js (IPC wrappers), use-fetcher.js, retry.js
├── src-tauri/                  # Rust backend
│   ├── src/                    # central_config, commands, monitor, failures, housekeeping, requeue, terminal, pm2, probe, ssh
│   └── resources/probe.js     # al-control's probe.js, bundled verbatim
├── scripts/check-probe.mjs    # CI probe parity check
├── install.sh                  # macOS one-liner installer
└── .github/workflows/          # ci.yml, release.yml (macOS universal + Windows builds)
```

## Setup and Run Instructions

**Prerequisites:** Node.js 20+, Rust toolchain, Tauri 2 system prerequisites.

**Development:**
```bash
npm install
npm run tauri:dev        # Next.js dev server + native Tauri window
npm run tauri:build      # produces installers in src-tauri/target/release/bundle/
npm run dev              # Next.js only (browser-only; invoke() will throw)
npm run typecheck
npm run lint
npm run check:probe      # verify bundled probe matches al-control's
cd src-tauri && cargo test
```

**End-user install (macOS):**
```bash
curl -fsSL https://raw.githubusercontent.com/assemblyline-sh/control-room/main/install.sh | bash
```

Windows users download the `.exe` or `.msi` from GitHub Releases.

**Release CI:** Triggered on `v*` tags; builds macOS universal binary (`--target universal-apple-darwin`) and Windows binary via `tauri-apps/tauri-action`, publishing a draft GitHub Release.

**Configuration:** Sole config file at `~/.assemblyline/al-control/config.yml` (shared with the CLI, overridable via `$AL_CONTROL_CONFIG_DIR`). YAML format with `hosts:` → `local:` and named SSH hosts, each with `factories:` (name → path). No `.env` file needed.
