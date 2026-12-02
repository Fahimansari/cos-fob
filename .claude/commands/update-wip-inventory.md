---
description: Scan all orgs under ~/space/fob for docs/wip/*.md files and regenerate wip-inventory.md
---

Regenerate the WIP inventory file at `wip-inventory.md` in the root of this repo.

## Steps

1. Run `find ~/space/fob -path "*/docs/wip/*.md" -not -path "*/node_modules/*" -not -path "*/.git/*"` to discover all WIP files across the four orgs: `assembly-line`, `cashflowy`, `finopsbricks` (folder name: `interalops-ai` for InternalOps AI).

2. For each file path, extract:
   - **Org**: the directory immediately under `~/space/fob/` (e.g. `assembly-line`, `finopsbricks`, `interalops-ai`, `cashflowy`)
   - **Repo**: the directory under `<org>/repos/`
   - **File**: the filename under `docs/wip/`, without the `.md` extension (preserve subdirectory paths like `parsers/foo`)

3. Compute counts: total, per-org, per-repo.

4. Overwrite `wip-inventory.md` in this repo with the following structure:
   - Header with snapshot date (today's date) and total count
   - Summary table: Org | Count | %
   - For each org (in order: Assembly Line, FinOpsBricks, InternalOps AI, Cashflowy):
     - Org heading with total count
     - Table of repos sorted by count descending
     - Under each repo, a bulleted list of all WIP file names (sorted alphabetically)
   - Notes section at the bottom with any notable observations (largest repos, % distribution, comparison to previous snapshot if the old data is visible in the file)

5. After writing, report:
   - Total WIP count
   - Per-org counts
   - Any notable changes from the previous snapshot (if visible in git diff or the old file content)

Do NOT commit the changes — just write the file and report the results.
