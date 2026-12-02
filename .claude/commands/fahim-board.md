---
description: Generate or update the Fahim task board from fahim-ready.md output. Optional argument to set board-status on a task (e.g. "in-progress parser-coverage-audit").
---

Generate or update `fahim-board.md` in the root of this repo — Fahim's working task board.

**Optional argument:** `$ARGUMENTS`
- If empty: regenerate the full board
- If a status update like `in-progress <wip-name>` or `blocked <wip-name> <reason>`: update that single task's board-status and regenerate

## Inputs

1. **`fahim-ready.md`** (in repo root) — the output of `/fahim-ready`. This is the source of which WIPs are Fahim-ready. If this file doesn't exist, tell the user to run `/fahim-ready` first and stop.
2. **`fahim-board.md`** (in repo root, if it exists) — the previous board state. Preserve area tags, SRGA flags, board-status, and done history from it.

## Area auto-tagging rules

Try to auto-tag each task into one of the 7 areas using the repo name and WIP filename. If no rule matches, leave the area column blank for the user to fill in.

| Area | Label | Auto-tag when repo or WIP filename matches (case-insensitive) |
|------|-------|--------------------------------------------------------------|
| 1 | ci-deploy | WIP contains: `ci`, `deploy`, `github-actions`, `node-20`, `node20`, `skip-ci`, `workflow`. Repo: `devops` |
| 2 | lib-ui-template | Repo: `lib-ui`, `app-template`, `gst-india`. WIP contains: `design-gap`, `lib-ui`, `phone-layout`, `service-worker`, `sm-phone`, `template-refresh`, `amplitude`, `umami` (in app-template or gst-india context) |
| 3 | tests-parsers | WIP contains: `parser`, `test-coverage`, `dead-code`, `codebase-cleanup`, `coverage-audit`, `remove-sorting`, `org-rollup`. Repo: `fob-stm` |
| 4 | docs-discoverability | WIP contains: `sitemap`, `seo`, `llms`, `marketing`, `docs-discoverability`, `api-docs`, `robots`, `crawl`, `launch-playbook`. Repo: `fde-handbook` |
| 5 | stranger-tests | WIP contains: `stranger`, `cli-launch`, `try-it-in-five`. Located under a `launch/` or `stranger/` path |
| 6 | paper-cuts | WIP contains: `delete-an-empty-line`, `boolean-prefix`, `deny-button`, `cli-login`, `profile`, `whoami`, `logout`, `fob-orc`. Small single-file fixes in CLIs: `al-orc`, `fob-txn`, `fob-orc`, `lib-factory` (when WIP is a small rename or fix) |
| 7 | verification | WIP contains: `verify`, `real-window`, `list-filters`, `webhooks`, `phone-fixes`, `mobile-shell` |

If a WIP could match multiple areas, pick the first match in the table order above.

## SRGA auto-tagging rules

Auto-tag `srga: yes` when the repo is on SRGA's path. These repos are SRGA:
- `statements.finopsbricks.com`
- `snapshots.finopsbricks.com`
- `ledger.finopsbricks.com`
- `mdm.finopsbricks.com`
- `orchestrator.assemblyline.sh`
- `bookkeeping`
- `factory-chisel`
- `factory-alex` (only WIPs also tagged in factory-chisel or cross-referenced)
- `devops` (only deploy-related WIPs touching SRGA apps: ledger, mdm, snapshots)
- `lib-factory` (when the WIP is referenced by an SRGA repo)
- `fob-stm`
- `srga`
- `factory-srga`

If unsure, leave SRGA blank.

## Steps

### 1. Parse `fahim-ready.md`

Read `fahim-ready.md`. Extract the **Fahim-ready** table rows. Each row has: Org, Repo, WIP name, and Link (relative path to the actual file).

### 2. Load existing board state

If `fahim-board.md` exists, parse it to recover:
- Previously assigned `area` values (keep user overrides — if a user manually wrote an area, don't overwrite it)
- Previously assigned `srga` flags
- `board-status` for each task (ready, in-progress, blocked, done)
- `blocked-on` reasons
- `done-date` entries
- Any `first-step` or `done-when` text the user added

Match tasks by the composite key: `org/repo/wip-name`.

### 3. Handle the optional argument

If `$ARGUMENTS` is not empty, parse it:
- `in-progress <wip-name>`: find the task whose WIP name contains `<wip-name>` and set its board-status to `in-progress`
- `done <wip-name>`: set board-status to `done` with today's date
- `blocked <wip-name> <reason>`: set board-status to `blocked` with the reason
- `ready <wip-name>`: reset board-status back to `ready`
- `area <wip-name> <area-number>`: manually set the area (1-7)
- `srga <wip-name> yes|no`: manually set the SRGA flag

### 4. Detect completed WIPs

For every task currently on the board that is NOT already in the `## Done` section:
- Check if the WIP file still exists at its path (use the Link from fahim-ready.md, resolved to an absolute path under `~/space/fob/`)
- If the file is **gone** (deleted from the repo): move the task to `## Done` with today's date. This means the work was shipped and the WIP was cleared.

### 5. Merge new Fahim-ready items

For each item in `fahim-ready.md` that is NOT already on the board:
- Add it to `## Ready` with board-status `ready`
- Auto-tag area using the rules above. If no rule matches, leave area blank
- Auto-tag SRGA using the rules above. If unsure, leave blank
- Read the WIP file to extract `first-step` and `done-when` hints:
  - Look for headings like `## First step`, `## Next step`, `## How to start`, or the first action item / checkbox
  - Look for headings like `## Done when`, `## Definition of done`, `## What done looks like`, or acceptance criteria
  - If found, include a one-line summary. If not found, leave blank

### 6. Read WIP status from source files

For every task in `## In Progress` and `## Ready`, read the actual WIP file and extract the `## Status:` line if present. Show it in a `WIP Status` column so Fahim can see the repo-side progress (e.g. `~90%`, `NOT STARTED`).

### 7. Write `fahim-board.md`

Overwrite the file with this structure:

```markdown
# Fahim Task Board — YYYY-MM-DD

SRGA deadline: 2026-12-23 | In progress: N | Ready: N | Blocked: N | Done: N

## How to use this board

- `/fahim-board` — regenerate the full board from fahim-ready.md
- `/fahim-board in-progress <wip-name>` — mark a task as in-progress
- `/fahim-board done <wip-name>` — mark a task as done
- `/fahim-board blocked <wip-name> <reason>` — mark a task as blocked
- `/fahim-board ready <wip-name>` — move a task back to ready
- `/fahim-board area <wip-name> <1-7>` — manually tag an area
- `/fahim-board srga <wip-name> yes|no` — manually tag SRGA

Area legend: 1=ci-deploy, 2=lib-ui-template, 3=tests-parsers, 4=docs-discoverability, 5=stranger-tests, 6=paper-cuts, 7=verification

## In Progress

| Org | Repo | Task | Area | Size | SRGA | WIP Status | First step |
|-----|------|------|------|------|------|------------|------------|
(rows sorted: SRGA first, then by area number, then alphabetically)

## Ready

| Org | Repo | Task | Area | Size | SRGA | WIP Status | First step | Done when |
|-----|------|------|------|------|------|------------|------------|-----------|
(rows sorted: SRGA first, then by area number, then alphabetically)
(tasks with blank area sort last)

## Blocked

| Org | Repo | Task | Area | SRGA | Blocked on |
|-----|------|------|------|------|------------|

## Done

| Org | Repo | Task | Area | SRGA | Done date |
|-----|------|------|------|------|-----------|
(most recent first)
```

**Size column:** Read the WIP file content length and complexity:
- S: under 80 lines, single-file change, straightforward
- M: 80-200 lines or multi-file but scoped
- L: 200+ lines or cross-repo / architectural
If unclear, leave blank.

### 8. Report summary

After writing, report to the user:
- Counts: in-progress, ready, blocked, done
- How many tasks are SRGA-tagged
- How many tasks have blank area (need manual tagging)
- If any tasks moved to Done (detected as deleted from repo)
- Suggested next pick: the first SRGA + smallest ready task, or if no SRGA tasks, the smallest ready task

Do NOT commit the changes — just write the file and report.
