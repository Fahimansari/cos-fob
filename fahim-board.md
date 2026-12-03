# Fahim Task Board -- 2026-12-03

Filter: assembly-line org + SRGA repos

SRGA deadline: 2026-12-23 | In progress: 1 | Ready: 100 | Blocked: 0 | Done: 3

## How to use this board

- `/fahim-board` -- regenerate the full board from fahim-ready.md
- `/fahim-board in-progress <wip-name>` -- mark a task as in-progress
- `/fahim-board done <wip-name>` -- mark a task as done
- `/fahim-board blocked <wip-name> <reason>` -- mark a task as blocked
- `/fahim-board ready <wip-name>` -- move a task back to ready
- `/fahim-board area <wip-name> <1-7>` -- manually tag an area
- `/fahim-board srga <wip-name> yes|no` -- manually tag SRGA

Area legend: 1=ci-deploy, 2=lib-ui-template, 3=tests-parsers, 4=docs-discoverability, 5=stranger-tests, 6=paper-cuts, 7=verification

## In Progress

| Org | Repo | Task | Area | Size | SRGA | WIP Status | First step |
|-----|------|------|------|------|------|------------|------------|
| assembly-line | orchestrator.assemblyline.sh | widgets-in-markdown |  | S | yes | IN PROGRESS (~60%) | `summary-card` — key-value pairs in a styled card |

## Ready

| Org | Repo | Task | Area | Size | SRGA | WIP Status | First step | Done when |
|-----|------|------|------|------|------|------------|------------|-----------|
| assembly-line | factory-chisel | bk-di4-line-quantities |  | L | yes | BILLS DONE; RECONCILIATION PARKED (2026-10-07). Th | User approves the 15 drafts |  |
| assembly-line | factory-chisel | document-checks-station |  | L | yes | PHASE 1 DONE (2026-10-07): BK-DI3 runs report-only | Per-check `hold` on, from config |  |
| assembly-line | factory-chisel | migrate-from-worker-chisel |  | S | yes | IN PROGRESS (~95%) | BK-DI0 (00:00 UTC) and BK-OD0 (00:30 UTC) at their next slot |  |
| assembly-line | factory-chisel | operations-dashboard-line |  | L | yes | LIVE (~90%): first live publish 2026-10-05 (15 wid | **Restart the worker-chisel processes** so they load the BK- |  |
| assembly-line | orchestrator.assemblyline.sh | recreate-an-existing-line |  | S | yes |  |  |  |
| finopsbricks | bookkeeping | migrate-fobs-to-fob-stm-cli |  | M | yes | IN PROGRESS (~90%) — source fully migrated; only | Worksheets age out to `fob-stm` per account as reconciliatio |  |
| finopsbricks | mdm.finopsbricks.com | mdm-field-type-validation |  | S | yes | NOT STARTED | `setValues` checks `type` (number, date, boolean, text), `re |  |
| finopsbricks | mdm.finopsbricks.com | mdm-lookup-pulled-time |  | S | yes | NOT STARTED | Choose the meaning (recommended: last pulled), change `pullA |  |
| finopsbricks | mdm.finopsbricks.com | mdm-multi-source-intake |  | S | yes | NOT STARTED | Run the first two-source import (needs [mdm-source-adapters. |  |
| finopsbricks | mdm.finopsbricks.com | mdm-org-scoped-integrations-conformance |  | S | yes | NOT STARTED | Integrations list: register, edit, delete, Pull button with  |  |
| finopsbricks | snapshots.finopsbricks.com | dashboard-as-of-scrubber |  | S | yes | NOT STARTED — relevance unproven; build over tim | Read `?as_of=` on `dashboards/[dashboard_id]/page.jsx` and ` |  |
| finopsbricks | snapshots.finopsbricks.com | demo-seed-data |  | S | yes | IN PROGRESS — line/kpi/table seeded in prod; bar | Remaining types **bar / area / pie**: create the widgets in  |  |
| finopsbricks | snapshots.finopsbricks.com | rest-api-expansion |  | S | yes | IN PROGRESS — widget + dashboard REST shipped (P | Per [decision 0002](../decisions/0002-snapshots-are-insert-o |  |
| finopsbricks | snapshots.finopsbricks.com | snapshot-diff-view |  | S | yes | SHELVED — see [decision 0003](../decisions/0003- | Charts: overlay A vs B (ghost/second series) in `WidgetChart |  |
| finopsbricks | snapshots.finopsbricks.com | status-and-worklist-widgets |  | M | yes | BUILT, NOT DEPLOYED (~85%): Phases 1–3 done 2026 | **Prod DB first:** `ALTER TABLE core.widgets DROP CONSTRAINT |  |
| finopsbricks | statements.finopsbricks.com | account-opened-closed-dates |  | M | yes | EVALUATION | Add `opened_on` / `closed_on` DATEONLY columns to `Accounts. |  |
| finopsbricks | statements.finopsbricks.com | app-vs-components-separation |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | backward-compatibility-removal-plan |  | L | yes | IN PROGRESS (~60%) | Create feature branch |  |
| finopsbricks | statements.finopsbricks.com | centralized-date-utilities |  | L | yes | IN PROGRESS (~20%) | `parseTimestamp()` correctly interprets database timestamps  |  |
| finopsbricks | statements.finopsbricks.com | claude-code-agents-skills-commands-study |  | L | yes | NOT STARTED | 1. **Discuss this architecture** - Does the three-layer mode |  |
| finopsbricks | statements.finopsbricks.com | cli-api-ui-feature-parity |  | L | yes | ANALYSIS (no code changes) |  |  |
| finopsbricks | statements.finopsbricks.com | config-based-discovery |  | L | yes |  | 1. Review this document with team |  |
| finopsbricks | statements.finopsbricks.com | confirm-account-status-migration |  | S | yes | NOT STARTED | Check that `accounts.status` exists in prod and `accounts.is |  |
| finopsbricks | statements.finopsbricks.com | consolidate-statement-upload-api |  | L | yes | IN PROGRESS (~90% — code complete; runtime + WAF | **Runtime check**: confirm events now arrive (no more 429 on |  |
| finopsbricks | statements.finopsbricks.com | coverage-tracking-architecture |  | M | yes | IN PROGRESS (~65%) | Remove `has_parser` from `bankCoverage.js` |  |
| finopsbricks | statements.finopsbricks.com | decouple-ocr-identification-from-extraction |  | L | yes | IN PROGRESS (~95%) — implementation done & valid | Decide the mock layout: keep the extracted `.txt` (fast, det |  |
| finopsbricks | statements.finopsbricks.com | fix-balance-paths-disagree-before-opening-date |  | S | yes | NOT STARTED | Tests first: an account with rows before its opening date gi |  |
| finopsbricks | statements.finopsbricks.com | fix-invalid-regex-pattern-in-rules |  | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | fragile-currency-extractors |  | S | yes | EVALUATION |  |  |
| finopsbricks | statements.finopsbricks.com | global-coverage-country-dimension |  | M | yes | NOT STARTED | Add `country` to `BankCoverageEntry` typedef + all rows (bac |  |
| finopsbricks | statements.finopsbricks.com | jpm_curr__pdf |  | M | yes | IN PROGRESS (~90%) — Aug + Sep live on `chisel`; |  |  |
| finopsbricks | statements.finopsbricks.com | listrules-redesign-to-match-liststatements |  | L | yes | IN PROGRESS (~90%) |  |  |
| finopsbricks | statements.finopsbricks.com | migrate-server-actions-to-api |  | L | yes | NOT STARTED | Delivered by [consolidate-statement-upload-api.md](consolida |  |
| finopsbricks | statements.finopsbricks.com | model-standards-cleanup |  | L | yes | IN PROGRESS (~30%) | Update Members.model.js — rename `createdAt`/`updatedAt` t |  |
| finopsbricks | statements.finopsbricks.com | multi-account-statements |  | L | yes | EVALUATION | Agree on `statement_accounts` vs. overloading existing table |  |
| finopsbricks | statements.finopsbricks.com | multi-currency-support |  | L | yes | IN PROGRESS (~90%) | **Remaining gap:** the standalone `/categories` and `/entiti |  |
| finopsbricks | statements.finopsbricks.com | org-consolidation-migration |  | M | yes | IN PROGRESS (~14%) | Full per-account transaction dump (`dump_txns.js`) — run o |  |
| finopsbricks | statements.finopsbricks.com | parity-account-coverage |  | M | yes | IN PROGRESS (~90%) — code, tests and docs commit | Alex pushes and deploys the app (CI/CD), then live-checks `f |  |
| finopsbricks | statements.finopsbricks.com | parity-reports |  | S | yes | NOT STARTED | Currency filter on the report endpoints, matching the UI |  |
| finopsbricks | statements.finopsbricks.com | parity-transactions |  | M | yes | IN PROGRESS — CLI `transactions delete` shipped  | `POST /api/v1/transactions/:id/apply-rules` — perm `transa |  |
| finopsbricks | statements.finopsbricks.com | prevent-refetch-on-tab-change |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | raw-parsed-data-migration |  | L | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | sbi_save_v2__xlsx-summary-row |  | S | yes | IN PROGRESS (~90%) — shipped and org `alex` repr | Find other `sbi_save_v2__xlsx` statements with 0 / 0 balance |  |
| finopsbricks | statements.finopsbricks.com | statement-period-filter |  | L | yes | IN PROGRESS (~75%) | Create `PATCH /api/v1/statements/:id/period` endpoint |  |
| finopsbricks | statements.finopsbricks.com | tab-implementation-comparison |  | L | yes | NOT STARTED | Create layout.jsx with shared header and tab navigation |  |
| finopsbricks | statements.finopsbricks.com | transfer-pairs |  | S | yes | NOT STARTED | Data model and how a pair survives a statement retry (rows a |  |
| finopsbricks | statements.finopsbricks.com | why-tests-were-committed-failing |  | L | yes | IN PROGRESS (~50%) | Fix TD parser (10 tests) |  |
| assembly-line | factory-chisel | bank-reconciliation-lines | 1 | L | yes | Phase 3 started (2026-10-05): salaries, SPSG payme |  |  |
| finopsbricks | statements.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S | yes | IN PROGRESS (~30%) |  |  |
| finopsbricks | statements.finopsbricks.com | icici_cc__csv | 1 | M | yes | IN PROGRESS (~50%) | Fix `opening_balance` calculation |  |
| finopsbricks | statements.finopsbricks.com | icici_curr__txt-period-from-bf | 1 | S | yes | IN PROGRESS (~90%) — shipped and org `alex` repr | Check other orgs for `icici_curr__txt` statements with the s |  |
| finopsbricks | statements.finopsbricks.com | icici_save__pdf-monthly-estatement | 1 | M | yes | IN PROGRESS (~80%) — fix shipped (a7de5179); ret | Balance check fails the statement when rows don't tie. Not a |  |
| finopsbricks | statements.finopsbricks.com | icici_save__xlsx-reparse-keeps-transaction-date-copies | 1 | S | yes | EVALUATION — root cause found; data cleanup and  | Before/after list of the 526 rows, approved by Alex (account |  |
| finopsbricks | statements.finopsbricks.com | sample-statement-sourcing | 1 | L | yes | IN PROGRESS — expanding parser coverage (10 pars | Replace real identifiers in the U.S. Bank / TD / Westpac moc |  |
| finopsbricks | statements.finopsbricks.com | lib-ui-parameterized-components | 2 | L | yes | NOT STARTED | Refactor AdminSidebar to accept links as props |  |
| finopsbricks | fob-stm | commander-prototype | 3 | L | yes |  |  |  |
| finopsbricks | snapshots.finopsbricks.com | test-coverage | 3 | S | yes | NOT STARTED | Diff engine (`computeSnapshotDiff`) once built — see [snap |  |
| finopsbricks | statements.finopsbricks.com | codebase-cleanup-dead-code | 3 | L | yes | NOT STARTED | `src/jobs/deleteOrganization.js` — stub that never deletes |  |
| finopsbricks | statements.finopsbricks.com | multiline-and-date-test-coverage-audit | 3 | M | yes | IN PROGRESS (~40%) — audit complete (46 parsers) | `bob_save__pdf` — 28-04 NETSALARY credit (txn14) absorbs t |  |
| finopsbricks | statements.finopsbricks.com | parser-conflict-analysis-results | 3 | M | yes | IN PROGRESS (~50%) | 1. Fix `icici_curr__csv` isValid() to be more restrictive |  |
| finopsbricks | statements.finopsbricks.com | parser-matrix-results | 3 | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | parsers-maggi-statements | 3 | L | yes | IN PROGRESS (~95%) — 31/32 uploaded `complete`;  | Investigate PNB `read_file_failed` (`2npZoEMZkZ7s`) in the q |  |
| finopsbricks | statements.finopsbricks.com | remove-sorting-from-parsers | 3 | M | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | test-coverage-gaps | 3 | M | yes | IN PROGRESS (~30%) | `tests/utils/server/export/transformTransactionData.test.js` |  |
| finopsbricks | mdm.finopsbricks.com | mdm-docs-discoverability | 4 | S | yes | NOT STARTED | Decide with Alex: keep `razorpayx` (MDM is meant to connect  |  |
| finopsbricks | snapshots.finopsbricks.com | api-docs-link-fob-snap | 4 | S | yes | NOT STARTED | Add a `fob-snap` example and link to `content/docs/guide/qui |  |
| finopsbricks | statements.finopsbricks.com | marketing-standards-gaps | 4 | S | yes | NOT STARTED | `/convert/[bank]`: show the bank's support status from the c |  |
| finopsbricks | ledger.finopsbricks.com | list-filters-multi-select | 7 | M | yes | CODE COMPLETE — awaiting browser confirmation | `/transactions`: type list alphabetical, two types selected  |  |
| assembly-line | assemblyline.sh | accounts-to-create |  | S |  | NOT STARTED (0 of 6) | In ZeptoMail, add a Mail Agent "Assembly Line" and the domai |  |
| assembly-line | assemblyline.sh | cli-architecture |  | L |  | IN PROGRESS (~65%) | **`~/.fob/fob-factory/config.yml` is invalid since 2026-10-1 |  |
| assembly-line | assemblyline.sh | port-and-naming |  | L |  | IN PROGRESS (~85%) | The rest recorded where they govern: auth built in (orchestr |  |
| assembly-line | assemblyline.sh | worker-migrations |  | M |  | IN PROGRESS (~85%): all four alex/chisel workers m | factory-alex: SI1–2 and EM2–4 seen firing on real input; |  |
| assembly-line | control-room | fork-and-reshape |  | M |  | IN PROGRESS (~95%) | Alex in the native window: every view on this machine and al |  |
| assembly-line | factory-actual | txn-to-actual-line |  | M |  | IN PROGRESS (~85%) | `fob orc stations run TA0` with a small `since_days`; inspec |  |
| assembly-line | factory-alex | classify-transactions-process |  | L |  |  | Create `src/utils/period-parser.js` |  |
| assembly-line | factory-alex | doing-bin |  | M |  | PHASE 2 IN PROGRESS (~80%) | Should `output/` and `done/` stay byte-identical for the par |  |
| assembly-line | factory-alex | em-file-processed-email |  | L |  | IN PROGRESS (~95%) | Next real transaction alert → `moved` and it leaves the in |  |
| assembly-line | factory-alex | fix-supporting-docs |  | M |  |  | Add `links` parameter to options: `{ account_url, statement_ |  |
| assembly-line | factory-alex | lib-worker-jsdoc-cleanup |  | M |  |  | Enable `checkJs: true` in `lib/lib-worker/jsconfig.json` (or |  |
| assembly-line | factory-alex | pending-from-completed-wips |  | S |  | NOT STARTED | Orchestrator updated to provide `step_outputs` map |  |
| assembly-line | factory-alex | promote-send-email-to-core |  | M |  |  |  |  |
| assembly-line | factory-alex | temp-retention-cleanup |  | M |  | IN PROGRESS (~70%) — Stage 1 prototype built, te | Validate dry-run output for a period (days, via `TEMP_PRUNER |  |
| assembly-line | factory-alex | utils-cleanup |  | M |  | IN PROGRESS (~95%) | Confirm the first real upload (only a live upload proves the |  |
| assembly-line | factory-alex | worker-log-cleanup-current |  | M |  |  |  |  |
| assembly-line | factory-alex | worker-log-cleanup-target |  | M |  |  |  |  |
| assembly-line | factory-alex-mac | vm3-remux-all-audio |  | M |  | NOT STARTED | Rename / refactor `src/utils/audio-chunker.js` (current `chu |  |
| assembly-line | factory-alex-mac | vm3-scratch-in-wp-doing |  | L |  | NOT STARTED | Update `src/utils/audio-chunker.js`: take `scratch_dir` as a |  |
| assembly-line | factory-alex-mac | voice-memo-line-rearchitecture |  | L |  | IMPLEMENTED — VERIFICATION DEFERRED | Change `VM0_01_discover_voice_memos.js` to write `VM0/output |  |
| assembly-line | factory-alex-mac | voice-memo-processing |  | L |  |  | Test with 5 oldest memos |  |
| assembly-line | factory-vrudhijain | bkdi-30-no-json |  | S |  | BLOCKED - parked 2026-10-23 so the other stations  | Full raw reply captured for bkdi-30 (in `error.txt` or as a  |  |
| assembly-line | factory-vrudhijain | setup-vrudhijain-factory |  | L |  | IN PROGRESS (~85%): Phases 0–4 done 2026-10-23:  | Fix what the run shows, one finding at a time. Expected from |  |
| assembly-line | lib-factory | ai-sdk-adoption |  | M |  | IN PROGRESS (~25%) — Phase 1 proof-of-concept co | Add `ai`, `@openrouter/ai-sdk-provider` as dependencies in l |  |
| assembly-line | lib-factory | config-based-step-discovery |  | L |  | IN PROGRESS (~40%) | Verify all steps discovered correctly at startup |  |
| assembly-line | lib-factory | local-step-runner |  | M |  | IN PROGRESS (~98%) — only the site docs are left | assemblyline.sh docs (`quickstart.mdx`, `ai-agents.mdx`, `in |  |
| assembly-line | lib-factory | multi-step-workpiece |  | M |  | NOT STARTED |  |  |
| assembly-line | lib-factory-archive | ai-sdk-adoption |  | M |  | IN PROGRESS (~25%) — Phase 1 proof-of-concept co | Add `ai`, `@openrouter/ai-sdk-provider` as dependencies in l |  |
| assembly-line | lib-factory-archive | config-based-step-discovery |  | L |  | IN PROGRESS (~40%) | Verify all steps discovered correctly at startup |  |
| assembly-line | lib-factory-archive | multi-step-workpiece |  | M |  | NOT STARTED |  |  |
| assembly-line | assemblyline.sh | marketing-audit | 4 | S |  | IN PROGRESS (~85%) | Rich Results Test on `https://assemblyline.sh/` |  |
| assembly-line | assemblyline.sh | try-it-in-five-minutes | 5 | M |  | IN PROGRESS - CLI login done (Phases 1–2); Phase | Which CLI hosts `init`, `login`, `start`: `al-factory` (it o |  |

## Blocked

| Org | Repo | Task | Area | SRGA | Blocked on |
|-----|------|------|------|------|------------|

(none)

## Done

| Org | Repo | Task | Area | SRGA | Done date |
|-----|------|------|------|------|-----------|

| finopsbricks | snapshots.finopsbricks.com | presentation-polish |  | yes | 2026-12-03 |
| finopsbricks | snapshots.finopsbricks.com | widget-configuration |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | decoupling-auth-service |  | yes | 2026-12-03 |
