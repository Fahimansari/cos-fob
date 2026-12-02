---
description: Evaluate WIP files against the Fahim-ready three-question test. Optional topic filter as argument.
---

Evaluate WIP design docs across all four orgs for Fahim-readiness and write results to `fahim-ready.md` in the root of this repo.

**Optional argument:** `$ARGUMENTS` — a free-text topic keyword (e.g. "bookkeeping", "parsers", "auth", "billing"). If provided, only evaluate WIPs whose filename or content matches this topic. If empty, evaluate all WIPs.

## The Fahim-ready three-question test

A WIP is Fahim-ready only if ALL three answers are YES:

1. **Does a reference exist?**
   The WIP file contains enough design detail, context, or links to work from — it is not a stub, placeholder, or bare title. It could be a full design doc, a linked reference, a clear problem statement with an approach, or any form of actionable specification. If the file is essentially empty, just a title, or just a TODO list with no context, it fails this test.

2. **Can it be done without Alex?**
   The task does NOT require:
   - Architectural decisions that haven't been made yet (the WIP says "TBD", "needs discussion", "waiting for decision", or describes open design questions without answers)
   - Access, credentials, or permissions that only Alex can provide
   - Coordination with Alex or dependencies on work Alex hasn't finished
   - Knowledge that only Alex has and hasn't documented
   If any of these blockers exist, it fails this test.

3. **Is being wrong cheap?**
   The task is low-risk if implemented incorrectly:
   - Small scope / limited blast radius
   - No irreversible production impact (not a database migration on live data, not deleting production resources)
   - Easy to redo or revert
   - Not a foundational architectural choice that everything else depends on
   If the task is high-stakes, hard to reverse, or would be very expensive to get wrong, it fails this test.

## Steps

1. **Discover WIP files:**
   Run `find ~/space/fob -path "*/docs/wip/*.md" -not -path "*/node_modules/*" -not -path "*/.git/*"` to find all WIP files.

2. **Apply topic filter (if provided):**
   If `$ARGUMENTS` is not empty, filter the list to only files whose path or filename contains the topic keyword (case-insensitive). Then also do a content grep for the topic keyword across all WIP files and include any additional matches. Deduplicate the combined list.
   If `$ARGUMENTS` is empty, use the full list.

3. **Evaluate each WIP file:**
   - Use agents to read files in parallel batches for efficiency.
   - For each file, read its full content.
   - Apply the three-question test above.
   - Record: pass/fail for each question, and a one-line reason for any failure.

4. **Write `fahim-ready.md`:**
   Overwrite the file at the root of this repo with the following structure:

   ```
   # Fahim-ready WIPs — YYYY-MM-DD

   Topic filter: <topic or "none">

   Scanned: <N> WIP files | Fahim-ready: <M> | Not ready: <N-M>

   ## Fahim-ready

   | # | Org | Repo | WIP | Link |
   |---|-----|------|-----|------|
   | 1 | assembly-line | factory-alex | doing-bin | [docs/wip/doing-bin.md](../assembly-line/repos/factory-alex/docs/wip/doing-bin.md) |
   | ... | | | | |

   ## Not ready

   | # | Org | Repo | WIP | Failing question(s) | Reason |
   |---|-----|------|-----|---------------------|--------|
   | 1 | finopsbricks | lib-ui | dark-mode | Reference, Without Alex | Stub file; mentions "needs Alex's design tokens decision" |
   | ... | | | | | |
   ```

   - The Link column should be a relative path from `cos-fob/` to the actual WIP file: `~/space/fob/<org>/repos/<repo>/docs/wip/<file>.md` expressed as `../../<org>/repos/<repo>/docs/wip/<file>.md`
   - Sort Fahim-ready items by org, then repo, then filename.
   - Sort not-ready items the same way.
   - In the "Failing question(s)" column, use short labels: "Reference", "Without Alex", "Cheap to fail".
   - In the "Reason" column, write a brief one-line explanation of WHY it failed.

5. **Report results** in the conversation:
   - Total scanned, total Fahim-ready, total not ready
   - Top repos with the most Fahim-ready items
   - Any notable observations

Do NOT commit the changes — just write the file and report.
