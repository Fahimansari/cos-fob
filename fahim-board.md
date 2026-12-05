# Fahim Task Board -- 2026-12-05

SRGA deadline: 2026-12-23 | In progress: 0 | Ready: 540 | Blocked: 2 | Done: 56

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

(none)

## Ready

| Org | Repo | Task | Area | Size | SRGA | WIP Status | First step | Done when |
|-----|------|------|------|------|------|------------|------------|-----------|
| assembly-line | factory-chisel | bank-reconciliation-lines | 1 | L | yes | Phase 3 started (2026-10-05): salaries, SPSG payments and th |  |  |
| assembly-line | orchestrator.assemblyline.sh | cleanup-ci-deploy-workflows | 1 | S | yes | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | ledger.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S | yes | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | mdm.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S | yes | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | snapshots.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S | yes | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | statements.finopsbricks.com | icici_cc__csv | 1 | M | yes |  | Fix `opening_balance` calculation |  |
| finopsbricks | statements.finopsbricks.com | icici_save__pdf-monthly-estatement | 1 |  | yes |  |  |  |
| finopsbricks | statements.finopsbricks.com | icici_save__xlsx-reparse-keeps-transaction-date-copies | 1 |  | yes |  |  |  |
| finopsbricks | statements.finopsbricks.com | sample-statement-sourcing | 1 | L | yes | IN PROGRESS — expanding parser coverage (10 parsers built 20 | Replace real identifiers in the U.S. Bank / TD / Westpac moc |  |
| finopsbricks | statements.finopsbricks.com | lib-ui-parameterized-components | 2 | L | yes | NOT STARTED |  |  |
| finopsbricks | fob-stm | commander-prototype | 3 | L | yes |  |  |  |
| finopsbricks | snapshots.finopsbricks.com | test-coverage | 3 | S | yes | NOT STARTED | Diff engine (`computeSnapshotDiff`) once built — see [snap |  |
| finopsbricks | statements.finopsbricks.com | multiline-and-date-test-coverage-audit | 3 |  | yes |  |  |  |
| finopsbricks | statements.finopsbricks.com | parser-conflict-analysis-results | 3 | M | yes | IN PROGRESS (~50%) | 1. Fix `icici_curr__csv` isValid() to be more restrictive |  |
| finopsbricks | statements.finopsbricks.com | parser-matrix-results | 3 | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | parsers-maggi-statements | 3 | L | yes | IN PROGRESS (~95%) — 31/32 uploaded `complete`; only Sapphir |  |  |
| finopsbricks | statements.finopsbricks.com | remove-sorting-from-parsers | 3 | M | yes |  |  |  |
| finopsbricks | statements.finopsbricks.com | test-coverage-gaps | 3 | M | yes | IN PROGRESS (~30%) | `tests/utils/server/export/transformTransactionData.test.js` |  |
| finopsbricks | mdm.finopsbricks.com | mdm-docs-discoverability | 4 | S | yes | NOT STARTED |  |  |
| finopsbricks | snapshots.finopsbricks.com | api-docs-link-fob-snap | 4 | S | yes | NOT STARTED | Add a `fob-snap` example and link to `content/docs/guide/qui |  |
| finopsbricks | statements.finopsbricks.com | fix-seo-crawlability-blocker | 4 | M | yes | IN PROGRESS (~95%) |  |  |
| finopsbricks | statements.finopsbricks.com | marketing-standards-gaps | 4 | S | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | webhooks | 7 | L | yes | IN PROGRESS (~95%, blocked on live UI/e2e verification — see |  |  |
| assembly-line | factory-chisel | bk-di4-line-quantities |  | L | yes | BILLS DONE; RECONCILIATION PARKED (2026-10-07). The 15 bills |  |  |
| assembly-line | factory-chisel | document-checks-station |  | L | yes | PHASE 1 DONE (2026-10-07): BK-DI3 runs report-only. Raised 2 |  |  |
| assembly-line | factory-chisel | operations-dashboard-line |  | L | yes | LIVE (~90%): first live publish 2026-10-05 (15 widgets, 2 da |  |  |
| assembly-line | factory-chisel | zoho-books-posting |  | L | yes | IN PROGRESS (~95%): posting and orchestrated cascade verifie |  |  |
| assembly-line | orchestrator.assemblyline.sh | line-visualisation |  | M | yes | NOT STARTED |  |  |
| assembly-line | orchestrator.assemblyline.sh | recreate-an-existing-line |  | S | yes |  |  |  |
| assembly-line | orchestrator.assemblyline.sh | worker-session-observability |  | L | yes | IN PROGRESS — Phase 1 (UI) + Phase 2 (API & CLI) shipped 202 |  |  |
| finopsbricks | bookkeeping | docs-vs-reports-boundary |  | M | yes | COMPLETE |  |  |
| finopsbricks | bookkeeping | migrate-fobs-to-fob-stm-cli |  | M | yes | IN PROGRESS (~90%) — source fully migrated; only deferred wo |  |  |
| finopsbricks | bookkeeping | redefine-job-model |  | M | yes | COMPLETE — model fixed, relocated to fde-handbook, stubs cle |  |  |
| finopsbricks | bookkeeping | working-docs-restructure |  | M | yes | COMPLETE (Phases 1–7; optional case-study generator remains) |  |  |
| finopsbricks | factory-srga | ap-document-lines |  | L | yes | IN PROGRESS (~90%) |  |  |
| finopsbricks | mdm.finopsbricks.com | mdm-field-type-validation |  | S | yes | IN PROGRESS (~50%): Phase 1 built without `required` (2026-1 | `setValues` checks `type` (number, date, boolean, text), `re |  |
| finopsbricks | mdm.finopsbricks.com | mdm-lookup-pulled-time |  | S | yes | NOT STARTED |  |  |
| finopsbricks | mdm.finopsbricks.com | mdm-multi-source-intake |  | S | yes | NOT STARTED |  |  |
| finopsbricks | mdm.finopsbricks.com | mdm-org-scoped-integrations-conformance |  | S | yes | NOT STARTED |  |  |
| finopsbricks | snapshots.finopsbricks.com | dashboard-as-of-scrubber |  | S | yes | NOT STARTED — relevance unproven; build over time only if th |  |  |
| finopsbricks | snapshots.finopsbricks.com | rest-api-expansion |  | S | yes | IN PROGRESS — widget + dashboard REST shipped (Phases 1–3);  |  |  |
| finopsbricks | snapshots.finopsbricks.com | snapshot-diff-view |  | S | yes | SHELVED — see [decision 0003](../decisions/0003-no-diff-view |  |  |
| finopsbricks | snapshots.finopsbricks.com | status-and-worklist-widgets |  | M | yes | BUILT, NOT DEPLOYED (~85%): Phases 1–3 done 2026-10-05 (lint |  |  |
| finopsbricks | srga | tally-ledger-sync-line |  | L | yes | EVALUATION: versions drafted and v1 decisions made 2026-11-1 |  |  |
| finopsbricks | statements.finopsbricks.com | app-vs-components-separation |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | backward-compatibility-removal-plan |  | L | yes |  | Create feature branch |  |
| finopsbricks | statements.finopsbricks.com | centralized-date-utilities |  | L | yes | IN PROGRESS (~20%) | `parseTimestamp()` correctly interprets database timestamps |  |
| finopsbricks | statements.finopsbricks.com | claude-code-agents-skills-commands-study |  | L | yes | NOT STARTED | 1. **Discuss this architecture** - Does the three-layer mode |  |
| finopsbricks | statements.finopsbricks.com | cli-api-ui-feature-parity |  | L | yes | ANALYSIS (no code changes) |  |  |
| finopsbricks | statements.finopsbricks.com | consolidate-statement-upload-api |  | L | yes | IN PROGRESS (~90% — code complete; runtime + WAF-extend pend |  |  |
| finopsbricks | statements.finopsbricks.com | coverage-tracking-architecture |  | M | yes | IN PROGRESS (~65%) |  |  |
| finopsbricks | statements.finopsbricks.com | decouple-ocr-identification-from-extraction |  | L | yes | IN PROGRESS (~95%) — implementation done & validated; only P |  |  |
| finopsbricks | statements.finopsbricks.com | fix-balance-paths-disagree-before-opening-date |  | S | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | fix-invalid-regex-pattern-in-rules |  | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | fragile-currency-extractors |  | S | yes | EVALUATION |  |  |
| finopsbricks | statements.finopsbricks.com | global-coverage-country-dimension |  | M | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | listrules-redesign-to-match-liststatements |  | L | yes | IN PROGRESS (~90%) |  |  |
| finopsbricks | statements.finopsbricks.com | migrate-server-actions-to-api |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | multi-account-statements |  | L | yes | EVALUATION |  |  |
| finopsbricks | statements.finopsbricks.com | org-consolidation-migration |  | M | yes | IN PROGRESS (~14%) |  |  |
| finopsbricks | statements.finopsbricks.com | parity-account-coverage |  | M | yes | IN PROGRESS (~90%) — code, tests and docs committed in both  |  |  |
| finopsbricks | statements.finopsbricks.com | parity-reports |  | S | yes | NOT STARTED | Currency filter on the report endpoints, matching the UI |  |
| finopsbricks | statements.finopsbricks.com | parity-transactions |  | M | yes | IN PROGRESS — CLI `transactions delete` shipped (fob-stm 0.1 |  |  |
| finopsbricks | statements.finopsbricks.com | prevent-refetch-on-tab-change |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | tab-implementation-comparison |  | L | yes | NOT STARTED | Create layout.jsx with shared header and tab navigation |  |
| finopsbricks | statements.finopsbricks.com | transfer-pairs |  | S | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | why-tests-were-committed-failing |  | L | yes | IN PROGRESS (~50%) | Fix TD parser (10 tests) |  |
| assembly-line | assemblyline.sh | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| assembly-line | control-room | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| cashflowy | microlight.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| cashflowy | por-next | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| cashflowy | switchless | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | app-template | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | assistant.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | auth.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | billing.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | chat.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | console.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | devops | cloudflare-dns-and-env-drift | 1 | S |  | NOT STARTED |  |  |
| finopsbricks | devops | deploy-reset-instead-of-pull | 1 | S |  | NOT STARTED |  |  |
| finopsbricks | devops | free-disk-space-prod | 1 | M |  | IN PROGRESS (~30%) |  |  |
| finopsbricks | devops | pin-ci-runners-ubuntu-24-04 | 1 | M |  | IN PROGRESS (~90%) - every app pinned; only Phase 3 (unpin w |  |  |
| finopsbricks | devops | publish-fob-cli-family | 1 | M |  | IN PROGRESS (~15%) — pilot shipped (`@finopsbricks/fob-stm@0 |  |  |
| finopsbricks | devops | rollout-ga4-gtm-all-apps | 1 | M |  | IN PROGRESS (~8%) — reference implementation shipped in stat |  |  |
| finopsbricks | devops | rotate-production-ssh-key | 1 | M |  | NOT STARTED |  |  |
| finopsbricks | devops | skip-ci-and-deploy-on-docs-only-pushes | 1 | M |  | NOT STARTED |  |  |
| finopsbricks | devops | track-disk-usage-weekly | 1 | S |  | IN PROGRESS (~40%) |  |  |
| finopsbricks | devops | umami-replay-masking-hardening | 1 | S |  | NOT STARTED |  |  |
| finopsbricks | devops | upgrade-github-actions-off-deprecated-node20 | 1 | M |  | NOT STARTED |  |  |
| finopsbricks | documents.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | internalops.ai | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | lib-ui | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | mail.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | orchestrator.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | recordings.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | tally.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | transactions-cashflowy-io | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | transactions-cashflowy-io | icici-cc-time-confidence | 1 | S |  | NOT STARTED |  |  |
| finopsbricks | txn.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | txn.finopsbricks.com | icici-cc-time-confidence | 1 | S |  | NOT STARTED |  |  |
| finopsbricks | vendors.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | worker-FOB | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| finopsbricks | worker-chisel | bank-reconciliation-lines | 1 | L |  | Phase 3 started (2026-10-05): salaries, SPSG payments and th |  |  |
| finopsbricks | worker-emiritus | emeritus-payment-reconciliation-proposal | 1 | S |  | IN PROGRESS (~70%) |  |  |
| finopsbricks | worker-o2c | genericize-classification-and-invoices | 1 | M |  | COMPLETE |  |  |
| finopsbricks | worker_ather | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| interalops-ai | console.internalops.ai | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Bump GitHub Actions to latest versions: | All checked items above are applied, committed, pushed, and CI passes. |
| interalops-ai | console.internalops.ai | typecheck-in-ci | 1 | S |  | NOT STARTED |  |  |
| interalops-ai | timelog.internalops.ai | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| interalops-ai | tne.internalops.ai | cleanup-ci-deploy-workflows | 1 | S |  | NOT STARTED | - [ ] Remove `check-types` job from ci.yml | All checked items above are applied, committed, pushed, and CI passes. |
| interalops-ai | tne.internalops.ai | policies-and-rates | 1 | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | workflow-engine | 1 | M |  | NOT STARTED |  |  |
| finopsbricks | app-template | db-setup-dollar-quoting | 2 | S |  | NOT STARTED |  |  |
| finopsbricks | app-template | phone-layout-and-service-worker | 2 | S |  | NOT STARTED |  |  |
| finopsbricks | app-template | sm-phone-desktop-line-rollout | 2 | M |  | NOT STARTED |  |  |
| finopsbricks | app-template | template-refresh-middleware-and-lib-ui | 2 | M |  | PHASES 1–2 COMPLETE — release (Phase 3) open |  |  |
| finopsbricks | assistant.finopsbricks.com | replace-amplitude-with-umami | 2 | S |  | IN PROGRESS: code committed, ship waits on the app's Umami w |  |  |
| finopsbricks | auth.finopsbricks.com | consolidate-components-to-lib-ui | 2 | S |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | settings-lib-ui-extraction | 2 | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | sortable-header-to-lib-ui | 2 | M |  | COMPLETE |  |  |
| finopsbricks | console.finopsbricks.com | add-umami | 2 | S |  | IN PROGRESS: code committed, ship pending |  |  |
| finopsbricks | console.finopsbricks.com | consolidate-components-to-lib-ui | 2 | S |  |  |  |  |
| finopsbricks | lib-ui | breadcrumb-link-full-reload | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | button-aschild-icon-wrap | 2 | M |  |  |  |  |
| finopsbricks | lib-ui | checkbox-indeterminate-icon | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | checkbox-radio-focus-ring | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | combobox-id-for-label | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | component-migration | 2 | L |  | IN PROGRESS (~60%) |  |  |
| finopsbricks | lib-ui | custom-tab-hardcoded-background | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | custom-tab-props | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | custom-tab-tab-list-name | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | data-table-caption | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | dialog-long-content-scroll | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | dropdown-subtrigger-icon | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | engine-migration | 2 | M |  |  |  |  |
| finopsbricks | lib-ui | engine-migration-phase2 | 2 | L |  | NOT STARTED |  |  |
| finopsbricks | lib-ui | export-confirm-dialog-props-and-copy | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | filter-trigger-accessible-name | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | input-border-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | lib-ui-imports-its-own-barrel | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | link-text-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | logo-dark-mode | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | multiselect-accessible-name | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | multiselect-height | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | multiselect-panel-width | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | nav-aria-current | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | optional-props-typed-required | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | outline-toggle-group-equal-widths | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | outline-toggle-group-name | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | page-title-heading-level | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | primary-button-contrast | 2 | S |  | NOT STARTED |  |  |
| finopsbricks | lib-ui | primary-foreground-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | progress-aria-valuenow | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | public-navbar | 2 | M |  | NOT STARTED |  |  |
| finopsbricks | lib-ui | radio-group-prop-types | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-container-phone-layout | 2 | S |  | IN PROGRESS (~60%) |  |  |
| finopsbricks | lib-ui | settings-container-phone-stacking | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-navigation-dark-bar-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-navigation-hardcoded-colours | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | standard-tables-rollout | 2 | L |  | IN PROGRESS (~95%): lib-ui 0.9.1 tagged; Phase 2 built in st |  |  |
| finopsbricks | lib-ui | stats-bar-container-rounding | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | timeline-connector-gap | 2 |  |  |  |  |  |
| interalops-ai | console.internalops.ai | add-umami | 2 | S |  | IN PROGRESS: code committed, ship pending |  |  |
| interalops-ai | timelog.internalops.ai | lib-ui-upgrade | 2 | S |  | NOT STARTED |  |  |
| assembly-line | assemblyline.sh | marketing-audit | 4 | S |  | IN PROGRESS (~85%) | Rich Results Test on `https://assemblyline.sh/` |  |
| finopsbricks | fde-handbook | BRIEF | 4 |  |  |  |  |  |
| finopsbricks | fde-handbook | analysis | 4 |  |  |  |  |  |
| finopsbricks | fde-handbook | handbook-content-inventory | 4 | M |  | IN PROGRESS (~75%): the Assembly Line part is done; G stays; |  |  |
| finopsbricks | fde-handbook | placement-strategy | 4 |  |  |  |  |  |
| finopsbricks | internalops.ai | marketing-audit | 4 | S |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | orchestrator.finopsbricks.com | api-docs | 4 |  |  |  |  |  |
| assembly-line | assemblyline.sh | try-it-in-five-minutes | 5 | M |  | IN PROGRESS - CLI login done (Phases 1–2); Phase 0 decisions |  |  |
| finopsbricks | fob-cli | profiles-and-switching | 6 |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 05-webhooks | 7 | S |  | NOT STARTED |  |  |
| assembly-line | assemblyline.sh | a1-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | accounts-to-create |  | S |  | NOT STARTED (0 of 6) | In ZeptoMail, add a Mail Agent "Assembly Line" and the domai |  |
| assembly-line | assemblyline.sh | b-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | c-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | cli-architecture |  | L |  | IN PROGRESS (~65%) |  |  |
| assembly-line | assemblyline.sh | d1a-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | d1b-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | d2-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | engine-fork |  | L |  | IN PROGRESS (~95%) |  |  |
| assembly-line | assemblyline.sh | pilot-claims |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | port-and-naming |  | L |  | IN PROGRESS (~85%) | The rest recorded where they govern: auth built in (orchestr |  |
| assembly-line | assemblyline.sh | regular-user-blockers |  | L |  | NOT STARTED — findings recorded 2026-10-27, no fixes begun |  |  |
| assembly-line | assemblyline.sh | small-tasks |  | M |  | IN PROGRESS (~20%) |  |  |
| assembly-line | assemblyline.sh | worker-migrations |  | M |  | IN PROGRESS (~85%): all four alex/chisel workers migrated an |  |  |
| assembly-line | control-room | add-flow-reuses-saved-hosts |  | M |  | IN PROGRESS (~75%) |  |  |
| assembly-line | control-room | first-run-onboarding |  | L |  | IN PROGRESS (~95%) |  |  |
| assembly-line | control-room | fork-and-reshape |  | M |  | IN PROGRESS (~95%) | Alex in the native window: every view on this machine and al |  |
| assembly-line | control-room | macos-signing-notarization |  | M |  | NOT STARTED — waiting on Apple Developer Program enrolment |  |  |
| assembly-line | control-room | ssh-socket-path-too-long |  | M |  | IN PROGRESS (~70%) |  |  |
| assembly-line | factory-actual | migrate-from-worker-actual |  | S |  | COMPLETE |  |  |
| assembly-line | factory-actual | txn-to-actual-line |  | M |  | IN PROGRESS (~85%) |  |  |
| assembly-line | factory-actual | txn-updates-to-actual |  | L |  | COMPLETE — 2026-09-04 |  |  |
| assembly-line | factory-alex | bin-watch-platform-generalization |  | M |  | IN PROGRESS (~98%) — orchestrator + lib-worker shipped, all  |  |  |
| assembly-line | factory-alex | bookkeeping-statement-rename-line |  | M |  | IN PROGRESS (~90%) — BK-SR0/BK-SR1/BK-SR2 built and verified |  |  |
| assembly-line | factory-alex | classify-transactions-process |  | L |  |  |  |  |
| assembly-line | factory-alex | doing-bin |  | M |  | PHASE 2 IN PROGRESS (~80%) |  |  |
| assembly-line | factory-alex | em-file-processed-email |  | L |  | IN PROGRESS (~95%) | Next real transaction alert → `moved` and it leaves the in |  |
| assembly-line | factory-alex | email-transaction-capture-line |  | L |  |  |  |  |
| assembly-line | factory-alex | fix-supporting-docs |  | M |  |  | Add `links` parameter to options: `{ account_url, statement_ |  |
| assembly-line | factory-alex | lib-worker-jsdoc-cleanup |  | M |  |  |  |  |
| assembly-line | factory-alex | migrate-fin-ops-alex-business-logic |  | L |  |  | - [ ] Confirm process definitions exist in orchestrator (or need to be created) |  |
| assembly-line | factory-alex | pending-from-completed-wips |  | S |  | NOT STARTED |  |  |
| assembly-line | factory-alex | promote-send-email-to-core |  | M |  |  |  |  |
| assembly-line | factory-alex | si-file-processed-email |  | M |  | IN PROGRESS (~95%) |  |  |
| assembly-line | factory-alex | statement-intake-line |  | M |  | IN PROGRESS (~90%) |  |  |
| assembly-line | factory-alex | temp-retention-cleanup |  | M |  | IN PROGRESS (~70%) — Stage 1 prototype built, tested, and sm |  |  |
| assembly-line | factory-alex | utils-cleanup |  | M |  | IN PROGRESS (~95%) | Confirm the first real upload (only a live upload proves the |  |
| assembly-line | factory-alex | worker-alex-mac-split |  | S |  | IN PROGRESS (~90%) |  |  |
| assembly-line | factory-alex | worker-log-cleanup |  | M |  | EVALUATION |  |  |
| assembly-line | factory-alex | worker-log-cleanup-current |  | M |  |  |  |  |
| assembly-line | factory-alex | worker-log-cleanup-target |  | M |  |  |  |  |
| assembly-line | factory-alex-mac | b2-archive-line |  | M |  | IN PROGRESS (~70%) |  |  |
| assembly-line | factory-alex-mac | backlog-lines |  | M |  | IN PROGRESS (~90%): both lines pushed and run end to end loc |  |  |
| assembly-line | factory-alex-mac | car-line-olx-adapter |  | S |  | COMPLETE |  |  |
| assembly-line | factory-alex-mac | car-replace-sheet-with-inbox-file |  | M |  | IN PROGRESS (~92%) |  |  |
| assembly-line | factory-alex-mac | mac-worker-file-access |  | S |  | IN PROGRESS - CAR/M/Y fixed by relocation; VM still blocked |  |  |
| assembly-line | factory-alex-mac | migrate-from-worker-alex-mac |  | S |  | IN PROGRESS (~95%) |  |  |
| assembly-line | factory-alex-mac | offline-youtube-line |  | M |  | COMPLETE (Phases 1-7) — 2026-06-27 |  |  |
| assembly-line | factory-alex-mac | vm3-remux-all-audio |  | M |  | NOT STARTED |  |  |
| assembly-line | factory-alex-mac | vm3-scratch-in-wp-doing |  | L |  | NOT STARTED |  |  |
| assembly-line | factory-alex-mac | vm3-whisper-chunking |  | L |  | COMPLETE |  |  |
| assembly-line | factory-alex-mac | voice-memo-line-rearchitecture |  | L |  | IMPLEMENTED — VERIFICATION DEFERRED |  |  |
| assembly-line | factory-alex-mac | voice-memo-processing |  | L |  |  |  |  |
| assembly-line | factory-alex-mac | voice-memo-vm0-redesign |  | M |  | COMPLETE |  |  |
| assembly-line | factory-vrudhijain | bkdi-30-no-json |  | S |  | BLOCKED - parked 2026-10-23 so the other stations and lines  | Full raw reply captured for bkdi-30 (in `error.txt` or as a |  |
| assembly-line | factory-vrudhijain | setup-vrudhijain-factory |  | L |  | IN PROGRESS (~85%): Phases 0–4 done 2026-10-23: BK-DI5 live; |  |  |
| assembly-line | lib-factory | ai-sdk-adoption |  | M |  | IN PROGRESS (~25%) — Phase 1 proof-of-concept complete |  |  |
| assembly-line | lib-factory | config-based-step-discovery |  | L |  | IN PROGRESS (~40%) |  |  |
| assembly-line | lib-factory | local-step-runner |  | M |  | IN PROGRESS (~98%) — only the site docs are left | assemblyline.sh docs (`quickstart.mdx`, `ai-agents.mdx`, `in |  |
| assembly-line | lib-factory | multi-step-workpiece |  | M |  | NOT STARTED |  |  |
| assembly-line | lib-factory-archive | ai-sdk-adoption |  | M |  | IN PROGRESS (~25%) — Phase 1 proof-of-concept complete |  |  |
| assembly-line | lib-factory-archive | config-based-step-discovery |  | L |  | IN PROGRESS (~40%) |  |  |
| assembly-line | lib-factory-archive | multi-step-workpiece |  | M |  | NOT STARTED |  |  |
| finopsbricks | accounting-process-standards | fix-docs-pattern-violations |  | S |  |  |  |  |
| finopsbricks | accounting-process-standards | lib-worker-capability-migration |  | S |  | COMPLETE |  |  |
| finopsbricks | accounting-process-standards | step-capabilities-documentation |  | S |  | COMPLETE |  |  |
| finopsbricks | accounting-process-standards | template-over-inline-migration |  | M |  | COMPLETE (Phases 1-6, except Phase 3 skipped) |  |  |
| finopsbricks | assistant.finopsbricks.com | assistant-next-steps |  | S |  | NOT STARTED (roadmap / planning) | ### Phase A: Capability surface — wire REAL statements data ❌  ← recommended nex |  |
| finopsbricks | auth.finopsbricks.com | add-api-route-tests |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-centralized-jsdoc-types |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-hook-and-service-tests |  | M |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | adopt-conventional-commits |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | api-versioning-v0-v1 |  | M |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | delete-returns-deleted-object |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | enable-ts-check-incrementally |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | engineering-standards-deviations |  | L |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | engineering-standards-deviations-round2 |  | M |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | expand-jsdoc-coverage |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | extract-service-layer |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | fix-boolean-naming-to-be-deleted |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | format-entity-pattern |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | member-invitations |  | L |  | IN PROGRESS (~95%) — Phases 0–3 complete; deploy + deferred  |  |  |
| finopsbricks | auth.finopsbricks.com | rbac-design |  | L |  | NOT STARTED |  |  |
| finopsbricks | auth.finopsbricks.com | rename-members-columns |  | S |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | return-all-validation-errors |  | S |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 01-passthrough-modeling |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 03-one-time-rebill |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 04-rate-card-uniqueness |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 05-usage-record-conflict-error |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 06-conditional-and-formula-execution |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 07-tiered-graduated-unit-amount |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | 08-billing-period-text-vs-date |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | README |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | api-endpoints-and-docs |  | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | basic-ui-scaffold |  | M |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | crud-page-naming-pattern |  | M |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | improve-app-template |  | M |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | llm-docs-endpoints |  | S |  | IN PROGRESS (~80%) |  |  |
| finopsbricks | billing.finopsbricks.com | metric-code-optional-flat-fee |  | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | rate-card-model-cleanup |  | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | settings-pages |  | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | shared-entity-tables |  | M |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | billing.finopsbricks.com | sortable-tables |  | M |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | tiered-billable-presentation |  | L |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | url-filter-state |  | L |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | view-customer-tabs |  | S |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | view-rate-card-tabs |  | M |  | COMPLETE |  |  |
| finopsbricks | billing.finopsbricks.com | viewmsa-tabbed-ui |  | S |  | COMPLETE |  |  |
| finopsbricks | bookkeeping-alex | atomic-jobs-catalog |  | L |  | IN PROGRESS (~10%) — catalog drafted, no atomic job picked u |  |  |
| finopsbricks | cli-fobs | cli-account-balance-on-date |  | M |  | COMPLETE |  |  |
| finopsbricks | cli-fobs | transactions-edit |  | M |  | COMPLETE |  |  |
| finopsbricks | console.finopsbricks.com | add-api-route-tests |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | add-centralized-jsdoc-types |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | add-hook-and-service-tests |  | M |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | delete-returns-deleted-object |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | enable-ts-check-incrementally |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | engineering-standards-deviations |  | L |  |  |  |  |
| finopsbricks | console.finopsbricks.com | expand-jsdoc-coverage |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | extract-service-layer |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | fix-boolean-naming-to-be-deleted |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | format-entity-pattern |  | M |  |  |  |  |
| finopsbricks | console.finopsbricks.com | member-invitations |  | L |  | IN PROGRESS (~95%) — Phases 0–3 complete; deploy + deferred  |  |  |
| finopsbricks | console.finopsbricks.com | rbac-design |  | L |  | IN PROGRESS |  |  |
| finopsbricks | console.finopsbricks.com | rename-members-columns |  | S |  | NOT STARTED |  |  |
| finopsbricks | console.finopsbricks.com | return-all-validation-errors |  | S |  | NOT STARTED |  |  |
| finopsbricks | controller.finopsbricks.com | opencode-chat-interface |  | S |  | EVALUATION |  |  |
| finopsbricks | device-setup | convert-repos-to-inlinemd-format |  | M |  | BLOCKED - trying InLineMd in srga first |  |  |
| finopsbricks | device-setup | git-on-either-machine |  | M |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | device-setup | markdown-editing-in-vscode |  | M |  | IN PROGRESS (~80%) |  |  |
| finopsbricks | device-setup | review-commands-consistency |  |  |  |  |  |  |
| finopsbricks | documents.finopsbricks.com | document-types |  | M |  | IN PROGRESS (~45%) |  |  |
| finopsbricks | documents.finopsbricks.com | object-number-dedup |  | S |  | NOT STARTED |  |  |
| finopsbricks | fob-cli | README |  |  |  |  |  |  |
| finopsbricks | fob-cli | cli-install-rollout |  | M |  | IN PROGRESS (~75%) — Phase 1 curl install **VALIDATED END-TO |  |  |
| finopsbricks | fob-cli | cli-secrets-advanced-layers |  | M |  | NOT STARTED (deferred — no current pull) |  |  |
| finopsbricks | fob-cli | cli-standards-and-wrappers |  | L |  | IN PROGRESS (~80%) — Phase 3 closed (fob-stm unification + w |  |  |
| finopsbricks | fob-cli | code-signing-and-trust |  |  |  |  |  |  |
| finopsbricks | fob-cli | config-location |  |  |  |  |  |  |
| finopsbricks | fob-cli | distribution-channels |  |  |  |  |  |  |
| finopsbricks | fob-cli | family-install-model |  |  |  |  |  |  |
| finopsbricks | fob-cli | global-vs-project-config |  |  |  |  |  |  |
| finopsbricks | fob-cli | onboarding-and-discovery |  |  |  |  |  |  |
| finopsbricks | fob-cli | open-vs-closed-source |  |  |  |  |  |  |
| finopsbricks | fob-cli | release-v1.1.0 |  | S |  | BLOCKED — release commit is ready (`chore: release v1.1.0`,  |  |  |
| finopsbricks | fob-cli | remote-mcp-accountant-agent |  | M |  | NOT STARTED |  |  |
| finopsbricks | fob-cli | runtime-and-packaging |  |  |  |  |  |  |
| finopsbricks | fob-cli | secret-storage |  |  |  |  |  |  |
| finopsbricks | fob-cli | token-types-and-lifecycle |  |  |  |  |  |  |
| finopsbricks | fob-cli | tool-matrix |  |  |  |  |  |  |
| finopsbricks | fob-cli | updates-and-self-upgrade |  |  |  |  |  |  |
| finopsbricks | fob-cli | yargs-alternatives |  | L |  |  | 1. **Prototype one small CLI on commander** — `fob-orc` is the right guinea pig: |  |
| finopsbricks | fob-factory | workpiece-triage-and-clearing |  | M |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | fob-lgr | release-0.2.1-cleanup |  | M |  | IN PROGRESS (~60%): written 2026-10-05, after 0.2.0 shipped  |  |  |
| finopsbricks | fob-watch | drill-down-resource-browser |  | M |  | IN PROGRESS (~95%) — awaiting smoke test |  |  |
| finopsbricks | fob-watch | failure-triage-and-housekeeping |  | L |  | IN PROGRESS (~95%) — all built; native-app pass by Alex left |  |  |
| finopsbricks | fob-watch | initial-scaffold |  | M |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | fob-watch | integrated-terminal |  | M |  | IN PROGRESS (~85%) — needs a real-window check (local + SSH, |  |  |
| finopsbricks | fob-watch | macos-signing-notarization |  | M |  | NOT STARTED — waiting on Apple Developer Program enrolment |  |  |
| finopsbricks | fob-watch | nextjs-16-migration |  | M |  | IN PROGRESS (~90%) — needs a real-window check, and Phase 2b |  |  |
| finopsbricks | fob-watch | pm2-process-controls |  | M |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | fob-watch | retry-workpieces |  | M |  | IN PROGRESS (~90%) — needs a real-window check (local + SSH) |  |  |
| finopsbricks | fob-watch | tab-data-cache |  | M |  | IN PROGRESS (~90%) — needs a real-window check on an SSH hos |  |  |
| finopsbricks | lib-worker | ai-sdk-adoption |  | M |  | IN PROGRESS (~25%) — Phase 1 proof-of-concept complete |  |  |
| finopsbricks | lib-worker | config-based-step-discovery |  | L |  | IN PROGRESS (~40%) |  |  |
| finopsbricks | lib-worker | consolidate-claude-cli |  | S |  | SUPERSEDED by [ai-sdk-adoption.md](ai-sdk-adoption.md) |  |  |
| finopsbricks | lib-worker | intake-watch |  | M |  | IN PROGRESS (~90%) — code done and released; only the worker |  |  |
| finopsbricks | lib-worker | multi-step-workpiece |  | M |  | NOT STARTED |  |  |
| finopsbricks | lib-worker | openrouter-llm-client |  | M |  | SUPERSEDED by [ai-sdk-adoption.md](ai-sdk-adoption.md) |  |  |
| finopsbricks | lib-worker | worker-auth-migration |  | M |  | COMPLETE (SUPERSEDED) |  |  |
| finopsbricks | mail.finopsbricks.com | 03-microsoft-connections |  | S |  | NOT STARTED |  |  |
| finopsbricks | mail.finopsbricks.com | 06-google-verification |  | S |  | IN PROGRESS (~15%) |  |  |
| finopsbricks | mail.finopsbricks.com | 07-mailbox-reconnect |  | S |  | IN PROGRESS (~50%) — open: sidebar state, admin alert |  |  |
| finopsbricks | mail.finopsbricks.com | 08-roles-and-mailbox-access |  | S |  | NOT STARTED |  |  |
| finopsbricks | mail.finopsbricks.com | 09-phone-and-navigation-fixes |  | S |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | mail.finopsbricks.com | 12-thread-aware-trimming |  | M |  | NOT STARTED |  |  |
| finopsbricks | mail.finopsbricks.com | 13-load-message-bodies-on-expand |  | M |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | audit-log |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | bulk-actions |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | conditional-steps |  | L |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | crud-api |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | deprecate-renderTemplate |  | S |  | PLANNED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | developer-guide-adding-steps |  | L |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | dry-run-mode |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | execution-metrics |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | fob-widgets-in-markdown |  | S |  | IN PROGRESS (~60%) |  |  |
| finopsbricks | orchestrator.finopsbricks.com | markdown-to-pdf-attachments |  | M |  | IN PROGRESS (~60%) |  |  |
| finopsbricks | orchestrator.finopsbricks.com | markdown-to-pdf-stirling-migration |  | M |  | BLOCKED - parked for future revisit |  |  |
| finopsbricks | orchestrator.finopsbricks.com | notifications |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | org-scoped-processes |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | pdf-pipeline-upgrade |  | M |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | pdf-styling-improvements |  | M |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | performance-cpu-spike-analysis |  | M |  | IN-PROGRESS |  |  |
| finopsbricks | orchestrator.finopsbricks.com | process-dependency-graph |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | process-versioning |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | process-watch-notifications |  | M |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | programmatic-tagging |  | M |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | retry-configuration |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | reusable-steps-strategy |  | M |  | PHASES 1-2 COMPLETE + FIRST SHARED STEP SHIPPED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | schedule-history-tracking |  | S |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | scheduled-triggers |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | split-view-pattern |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | step-config-schemas |  | L |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | step-timeout |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | task-structure-redesign |  | L |  | In Progress |  |  |
| finopsbricks | orchestrator.finopsbricks.com | template-validation-ui |  | S |  | NOT STARTED |  |  |
| finopsbricks | orchestrator.finopsbricks.com | variable-interpolation |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | webhook-trigger |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | work-record-running-status |  | S |  | IN PROGRESS (~70%) |  |  |
| finopsbricks | orchestrator.finopsbricks.com | worker-control-signals |  | S |  | NOT STARTED — partly superseded by D2 (2026-08-12) |  |  |
| finopsbricks | orchestrator.finopsbricks.com | worker-health |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | worker-session-observability |  | L |  | IN PROGRESS — Phase 1 (UI) + Phase 2 (API & CLI) shipped 202 |  |  |
| finopsbricks | orchestrator.finopsbricks.com | worker-watch-mode |  | L |  | EVALUATION |  |  |
| finopsbricks | recordings.finopsbricks.com | app-configuration |  | M |  | COMPLETE |  |  |
| finopsbricks | recordings.finopsbricks.com | database-and-models |  | S |  | COMPLETE |  |  |
| finopsbricks | recordings.finopsbricks.com | devops-setup |  | S |  | IN PROGRESS |  |  |
| finopsbricks | recordings.finopsbricks.com | notes-api |  | M |  | COMPLETE |  |  |
| finopsbricks | tally-sync | cloud-mirror |  | L |  | IN PROGRESS (~90%): both mirrors live as one product (2026-1 |  |  |
| finopsbricks | tally-sync | cloud-mirror-sequences |  | M |  |  |  |  |
| finopsbricks | tally-sync | cloud-pages-and-api |  | M |  | IN PROGRESS (~90%): the pages (one copy, in the package), th |  |  |
| finopsbricks | tally-sync | cloud-replication |  | M |  | IN PROGRESS (~75%): the load deployed, the push built (2026- |  |  |
| finopsbricks | tally-sync | mirror-package |  | S |  | IN PROGRESS (~85%): both apps on the package (2026-11-28); l |  |  |
| finopsbricks | tally-sync | mirror-spec |  | L |  | IN PROGRESS (~65%): naming (`0007`), fields, API and envelop |  |  |
| finopsbricks | tally-sync | sync-now-button |  | S |  | NOT STARTED |  |  |
| finopsbricks | tally-sync | tally-sync-architecture |  | S |  | IN PROGRESS (~40%): local mirror done (0.1.1, running at SRG |  |  |
| finopsbricks | tally-sync | write-path |  | S |  | NOT STARTED |  |  |
| finopsbricks | tooling-handbook | partial-staging-note |  | S |  | EVALUATION |  |  |
| finopsbricks | tooling-handbook | tool-notes-brainstorm |  | M |  | EVALUATION |  |  |
| finopsbricks | transactions-cashflowy-io | comment-save-feedback |  | S |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | transactions-cashflowy-io | daily-digest-email |  | M |  | IN PROGRESS (~80%) — built and tested locally; not committed |  |  |
| finopsbricks | transactions-cashflowy-io | dcb-savings-account-alerts |  | M |  | COMPLETE |  |  |
| finopsbricks | transactions-cashflowy-io | digest-money-and-periodic |  | L |  | IN PROGRESS (~80%) — built and tested locally; not yet run a |  |  |
| finopsbricks | transactions-cashflowy-io | idfc-first-credit-card-alerts |  | M |  | BLOCKED - awaiting the first IDFC card statement (card issue |  |  |
| finopsbricks | transactions-cashflowy-io | mobile-friendly |  | M |  | IN PROGRESS (~95%) — Phase 5 fix-up shipped; awaiting a chec |  |  |
| finopsbricks | transactions-cashflowy-io | transaction-comment-api |  | S |  | NOT STARTED |  |  |
| finopsbricks | transactions-cashflowy-io | two-alerts-for-one-transaction |  | S |  | NOT STARTED |  |  |
| finopsbricks | txn.finopsbricks.com | comment-save-feedback |  | S |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | txn.finopsbricks.com | daily-digest-email |  | M |  | IN PROGRESS (~80%) — built and tested locally; not committed |  |  |
| finopsbricks | txn.finopsbricks.com | dcb-savings-account-alerts |  | M |  | COMPLETE |  |  |
| finopsbricks | txn.finopsbricks.com | digest-money-and-periodic |  | L |  | IN PROGRESS (~80%) — built and tested locally; not yet run a |  |  |
| finopsbricks | txn.finopsbricks.com | idfc-first-credit-card-alerts |  | M |  | BLOCKED - awaiting the first IDFC card statement (card issue |  |  |
| finopsbricks | txn.finopsbricks.com | mobile-friendly |  | M |  | IN PROGRESS (~95%) — Phase 5 fix-up shipped; awaiting a chec |  |  |
| finopsbricks | txn.finopsbricks.com | transaction-comment-api |  | S |  | NOT STARTED |  |  |
| finopsbricks | txn.finopsbricks.com | two-alerts-for-one-transaction |  | S |  | NOT STARTED |  |  |
| finopsbricks | vendors.finopsbricks.com | vendor-access-and-portal-pages |  | M |  | NOT STARTED |  |  |
| finopsbricks | vendors.finopsbricks.com | vendors-app-setup |  | M |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | vscode-helper | factory-view-experiment |  | M |  | IN PROGRESS (~70%) |  |  |
| finopsbricks | vscode-helper | finopsbricks-vscode-helper |  | M |  | IN PROGRESS (~65%) — v0.4.0 shipped: all of v0.3.0 plus a ge |  |  |
| finopsbricks | worker-actual | txn-to-actual-line |  | M |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | worker-actual | txn-updates-to-actual |  | L |  | COMPLETE — 2026-09-04 |  |  |
| finopsbricks | worker-agilitas | ap-line-retrofit-to-workpiece-mode |  | M |  | NOT STARTED |  |  |
| finopsbricks | worker-agilitas2 | agilitas2-bootstrap |  | M |  | COMPLETE — scaffold committed (root-commit `1a2c34e`) |  |  |
| finopsbricks | worker-agilitas2 | ap-line-migration |  | L |  | NOT STARTED |  |  |
| finopsbricks | worker-agilitas2 | worker-template-update |  | M |  | IN PROGRESS (~85%) — local edits done, commit + upstream pus |  |  |
| finopsbricks | worker-alex | bin-watch-platform-generalization |  | M |  | IN PROGRESS (~98%) — orchestrator + lib-worker shipped, all  |  |  |
| finopsbricks | worker-alex | bookkeeping-statement-rename-line |  | M |  | IN PROGRESS (~90%) — BK-SR0/BK-SR1/BK-SR2 built and verified |  |  |
| finopsbricks | worker-alex | classify-transactions-process |  | L |  |  |  |  |
| finopsbricks | worker-alex | doing-bin |  | M |  | PHASE 2 IN PROGRESS (~80%) |  |  |
| finopsbricks | worker-alex | em-file-processed-email |  | M |  | IN PROGRESS (~95%) |  |  |
| finopsbricks | worker-alex | email-transaction-capture-line |  | L |  |  |  |  |
| finopsbricks | worker-alex | fix-supporting-docs |  | M |  |  |  |  |
| finopsbricks | worker-alex | lib-worker-jsdoc-cleanup |  | M |  |  |  |  |
| finopsbricks | worker-alex | migrate-fin-ops-alex-business-logic |  | L |  |  | - [ ] Confirm process definitions exist in orchestrator (or need to be created) |  |
| finopsbricks | worker-alex | pending-from-completed-wips |  | S |  |  |  |  |
| finopsbricks | worker-alex | promote-send-email-to-core |  | M |  |  |  |  |
| finopsbricks | worker-alex | shared-step-utils |  | S |  | COMPLETE |  |  |
| finopsbricks | worker-alex | si-file-processed-email |  | M |  | IN PROGRESS (~95%) |  |  |
| finopsbricks | worker-alex | statement-intake-line |  | M |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | worker-alex | step-folder-naming-migration |  | S |  | COMPLETE (worker-alex side) — 2026-06-01 |  |  |
| finopsbricks | worker-alex | temp-retention-cleanup |  | M |  | IN PROGRESS (~70%) — Stage 1 prototype built, tested, and sm |  |  |
| finopsbricks | worker-alex | worker-alex-mac-split |  | S |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | worker-alex | worker-log-cleanup |  | M |  | EVALUATION |  |  |
| finopsbricks | worker-alex | worker-log-cleanup-current |  | M |  |  |  |  |
| finopsbricks | worker-alex | worker-log-cleanup-target |  | M |  |  |  |  |
| finopsbricks | worker-alex | workpiece-log |  | M |  | COMPLETE |  |  |
| finopsbricks | worker-alex-mac | car-line-olx-adapter |  | S |  | COMPLETE |  |  |
| finopsbricks | worker-alex-mac | car-replace-sheet-with-inbox-file |  | M |  | IN PROGRESS (~92%) |  |  |
| finopsbricks | worker-alex-mac | mac-worker-file-access |  | S |  | IN PROGRESS - CAR/M/Y fixed by relocation; VM still blocked |  |  |
| finopsbricks | worker-alex-mac | offline-youtube-line |  | M |  | COMPLETE (Phases 1-7) — 2026-06-27 |  |  |
| finopsbricks | worker-alex-mac | vm3-remux-all-audio |  | M |  | NOT STARTED |  |  |
| finopsbricks | worker-alex-mac | vm3-scratch-in-wp-doing |  | L |  | NOT STARTED |  |  |
| finopsbricks | worker-alex-mac | vm3-whisper-chunking |  | L |  | COMPLETE |  |  |
| finopsbricks | worker-alex-mac | voice-memo-line-rearchitecture |  | L |  | IMPLEMENTED — VERIFICATION DEFERRED |  |  |
| finopsbricks | worker-alex-mac | voice-memo-processing |  | L |  |  |  |  |
| finopsbricks | worker-alex-mac | voice-memo-vm0-redesign |  | M |  | COMPLETE |  |  |
| finopsbricks | worker-chisel | bk-di4-line-quantities |  | L |  | BILLS DONE; RECONCILIATION PARKED (2026-10-07). The 15 bills |  |  |
| finopsbricks | worker-chisel | document-checks-station |  | L |  | PHASE 1 DONE (2026-10-07): BK-DI3 runs report-only. Raised 2 |  |  |
| finopsbricks | worker-chisel | operations-dashboard-line |  | L |  | LIVE (~90%): first live publish 2026-10-05 (15 widgets, 2 da |  |  |
| finopsbricks | worker-chisel | zoho-books-posting |  | L |  | IN PROGRESS (~95%): posting and orchestrated cascade verifie |  |  |
| finopsbricks | worker-nowapps | alternate-process-design |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap14-fetch-drive-files |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap7-extract-nowapps-invoice |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap8-extract-vendor-invoice |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap9-split-invoice-bundle |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | bp1-document-intake-billing-app |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | bp2-extract-msa-billing-app |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | cli-push-create-support |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | colocate-cp-report-templates |  | S |  | COMPLETE |  |  |
| finopsbricks | worker-nowapps | cp-process-documentation |  | M |  | COMPLETE |  |  |
| finopsbricks | worker-nowapps | cp5-billing-api-test-guide |  | L |  | COMPLETE |  |  |
| finopsbricks | worker-nowapps | cp5-cp10-scripts-to-processes |  | M |  | IN PROGRESS (~80%) |  |  |
| finopsbricks | worker-nowapps | cp5-simplest-customers |  | M |  | COMPLETE |  |  |
| finopsbricks | worker-nowapps | cp6-per-customer-billing-classification |  | S |  | IN PROGRESS — Pipeline consolidated, ready for testing |  |  |
| finopsbricks | worker-nowapps | extract-service-libs |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | filename-based-classification |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | gdrive-sync-step |  | S |  | IMPLEMENTED — needs test |  |  |
| finopsbricks | worker-nowapps | impl-03-process-catalog |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | migrate-runclaude-to-ai-sdk |  | S |  | COMPLETE ✅ |  |  |
| finopsbricks | worker-nowapps | rclone-hetzner-storagebox-sync |  | M |  | IN PROGRESS — Phases 1–4 done, Phase 5 (docs) done |  |  |
| finopsbricks | worker-nowapps | revert-schedule-disabling |  | S |  |  |  |  |
| finopsbricks | worker-nowapps | rich-msa-rate-card-extraction |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | todo-need-inputs |  | L |  |  |  |  |
| finopsbricks | worker-nowapps2 | ad-hoc-vs-periodic-billing-model |  | M |  | EVALUATION |  |  |
| finopsbricks | worker-nowapps2 | cd-customer-documents-pipeline |  | M |  | IN PROGRESS (~75%) |  |  |
| finopsbricks | worker-nowapps2 | google-sheet-setup |  | M |  | IN PROGRESS (~70%) |  |  |
| finopsbricks | worker-nowapps2 | hi5-archive-invoices |  | M |  | IN PROGRESS (~70%) — rename done, new HI5 station + step lan |  |  |
| finopsbricks | worker-nowapps2 | ig-line-bill-pattern-workpiece |  | L |  | IN PROGRESS (~45%) — IG0 redesigned around metrics feed; end |  |  |
| finopsbricks | worker-nowapps2 | invoice-pipeline |  | L |  | IN PROGRESS (~40%) |  |  |
| finopsbricks | worker-nowapps2 | itc-duplicate-invoices |  | S |  | NOT STARTED |  |  |
| finopsbricks | worker-nowapps2 | pat-0083-duroflex-period-inputs |  | S |  | NOT STARTED |  |  |
| finopsbricks | worker-nowapps2 | pat-0140-tvssrichakra-quantity-input |  | M |  | NOT STARTED |  |  |
| finopsbricks | worker-nowapps2 | pattern-definition-redesign |  | L |  | IN PROGRESS (~43%) — Phase 3 of 7 complete |  |  |
| finopsbricks | worker-nowapps2 | stuck-work-record-investigation |  | M |  | IN PROGRESS (~60%) |  |  |
| finopsbricks | worker-nowapps2 | tally-ledger-mapping-audit |  | L |  | EVALUATION — awaiting accountant sign-off |  |  |
| finopsbricks | worker-nowapps2 | users-vs-channels-dms-sfa |  | S |  |  |  |  |
| finopsbricks | worker-nowapps2 | worker-repo-consolidation |  | L |  | EVALUATION (~5%) |  |  |
| finopsbricks | worker-o2c | alternate-process-design |  | L |  | CORE COMPLETE — designing AP7/AP8/AP9 |  |  |
| finopsbricks | worker-o2c | ap7-extract-nowapps-invoice |  | M |  | IN PROGRESS | - [x] Create `src/schemas/nowapps-invoice.js` |  |
| finopsbricks | worker-o2c | ap8-extract-vendor-invoice |  | M |  | IN PROGRESS | - [x] Create `src/schemas/vendor-invoice.js` |  |
| finopsbricks | worker-o2c | ap9-split-invoice-bundle |  | M |  | IN PROGRESS | - [x] Install `pdf-lib` dependency |  |
| finopsbricks | worker-o2c | cleanup-old-p-series-processes |  | S |  |  | - [x] Delete `src/steps/discover_pending_msas/` (P1) |  |
| finopsbricks | worker-o2c | cli-push-create-support |  | L |  | IN PROGRESS (~60%) — push-create tested, remaining: tags + d |  |  |
| finopsbricks | worker-o2c | contract-to-invoice-implementation |  | L |  |  |  |  |
| finopsbricks | worker-o2c | delete-unused-nowapps-steps |  | S |  | COMPLETE |  |  |
| finopsbricks | worker-o2c | fix-rate-card-matching |  | S |  | NOT STARTED |  |  |
| finopsbricks | worker-o2c | google-drive-integration |  | S |  | IN PROGRESS (~90%) |  |  |
| finopsbricks | worker-o2c | impl-03-process-catalog |  | M |  |  |  |  |
| finopsbricks | worker-o2c | metered-billing-data-model |  | M |  | EVALUATION | ### Phase 1: Sheet + Schema for Tiers ❌ |  |
| finopsbricks | worker-o2c | msa-transformation-implementation |  | M |  | IN PROGRESS (~85%) |  |  |
| finopsbricks | worker-o2c | shadow-ledger-evaluation |  | M |  | EVALUATION |  |  |
| finopsbricks | worker-o2c | standardize-document-type-naming |  | S |  | COMPLETE |  |  |
| finopsbricks | worker-o2c | todo-need-inputs |  | L |  |  |  |  |
| finopsbricks | worker-sarveda | fix-supporting-docs |  | M |  |  |  |  |
| interalops-ai | console.internalops.ai | auth-429-investigation |  | M |  | IN PROGRESS (~95%): fix live (`a8bb653`); one day of nginx l |  |  |
| interalops-ai | console.internalops.ai | auth-rate-limit-for-pods |  | S |  | NOT STARTED |  |  |
| interalops-ai | timelog.internalops.ai | button-pending-feedback |  | M |  | IN PROGRESS (~95%): built and verified in Storybook; Alex's  |  |  |
| interalops-ai | timelog.internalops.ai | calendar-scroll-layering |  | M |  | IN PROGRESS (~95%) - live; real-iPhone check left |  |  |
| interalops-ai | timelog.internalops.ai | edit-running-start |  | M |  | IN PROGRESS (~85%) |  |  |
| interalops-ai | timelog.internalops.ai | landing-page |  | S |  | NOT STARTED |  |  |
| interalops-ai | timelog.internalops.ai | ready-time-range |  | M |  | IN PROGRESS (~90%) |  |  |
| interalops-ai | timelog.internalops.ai | start-again |  | M |  | IN PROGRESS (~90%) |  |  |
| interalops-ai | timelog.internalops.ai | stuck-spinner-after-sleep |  | M |  | IN PROGRESS (~70%): fix built and tested (Phase 2); real-app |  |  |
| interalops-ai | timelog.internalops.ai | timer-dial |  | M |  | IN PROGRESS (~95%) - live; real-iPhone check left |  |  |
| interalops-ai | timelog.internalops.ai | ux-polish |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | api-and-cli |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | cards-and-feeds |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | claims |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | domain-model |  | L |  | IN PROGRESS (~50%): first slice live; D1–D18 stay open until |  |  |
| interalops-ai | tne.internalops.ai | expenses-and-receipts |  | M |  | IN PROGRESS (~25%): receipts live (`7d367a5`); items, alloca |  |  |
| interalops-ai | tne.internalops.ai | extension-model |  | M |  | EVALUATION |  |  |
| interalops-ai | tne.internalops.ai | first-slice |  | M |  | IN PROGRESS (~90%): live on production (`e4976d5`); Phase 4  |  |  |
| interalops-ai | tne.internalops.ai | masters |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | settlement-and-export |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | tax-and-gst |  | S |  | NOT STARTED (lower priority: a real enterprise BRD didn't ne |  |  |
| interalops-ai | tne.internalops.ai | tne-v1 |  | M |  | IN PROGRESS (~20%): first slice live; receipts in progress;  |  |  |
| interalops-ai | tne.internalops.ai | trips-and-advances |  | S |  | NOT STARTED |  |  |
| interalops-ai | tne.internalops.ai | workbench-and-reports |  | S |  | NOT STARTED |  |  |

## Blocked

| Org | Repo | Task | Area | SRGA | Blocked on |
|-----|------|------|------|------|------------|
| assembly-line | orchestrator.assemblyline.sh | widgets-in-markdown |  | yes | Phase 2 blocked on pdf-pipeline-upgrade; Phase 3 needs product/design decisions |
| finopsbricks | snapshots.finopsbricks.com | demo-seed-data |  | yes | Remaining bar/area/pie widgets need product decisions on what business story to tell |

## Done

| Org | Repo | Task | Area | SRGA | Done date |
|-----|------|------|------|------|-----------|
| finopsbricks | statements.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | yes | 2026-12-05 |
| finopsbricks | statements.finopsbricks.com | jpm_curr__pdf |  | yes | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | icici_cc__csv | 1 |  | 2026-12-05 |
| finopsbricks | lib-ui | alert-status-text-contrast | 2 |  | 2026-12-05 |
| finopsbricks | lib-ui | status-colours-raw-palette | 2 |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | parser-conflict-analysis-results | 3 |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | parser-matrix-results | 3 |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | remove-sorting-from-parsers | 3 |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | td-parser-investigation-2025-12-14 | 3 |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | account-filter-not-working |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | account-settings-tab |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | ai-accountant-implementation-plan |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | ai-chat |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | app-vs-components-separation |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | backward-compatibility-removal-plan |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | balance-vs-transfer-report-comparison |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | centralized-date-utilities |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | chart-data-fetching-patterns |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | chatbot-implementation-deviations |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | claude-code-agents-skills-commands-study |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | claude-code-discord-bridge |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | claude-code-telegram-bridge |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | claude-code-web-dashboard |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | claude-code-whatsapp-bridge |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | client-status-script-refactor |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | close-management-implementation |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | fix-invalid-regex-pattern-in-rules |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | image-based-pdf-parsing |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | issue-duplicate-validation-standards |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | overview-vs-extracted-data-tabs |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | pdf-types-flat-vs-column-based |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | period-selector-account-page |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | prevent-refetch-on-tab-change |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | raw-markdown-endpoint |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | reports-api-standardization |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | reports-rename-refactor |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | rules-dropdown-actions-fixes |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | rules-model-introspection |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | similarity-algorithms |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | statement-metadata-display |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | statement-settings-tab |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | tab-implementation-comparison |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | test_fix_priority |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | testing-strategy |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | uploads-tab-redesign |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | whatsapp-api-provider-choice |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | why-tests-were-committed-failing |  |  | 2026-12-05 |
| finopsbricks | transactions-cashflowy-io | work-records-ui |  |  | 2026-12-05 |
| assembly-line | factory-chisel | migrate-from-worker-chisel |  | yes | 2026-12-05 |
| finopsbricks | ledger.finopsbricks.com | list-filters-multi-select | 7 | yes | 2026-12-05 |
| finopsbricks | snapshots.finopsbricks.com | presentation-polish |  | yes | 2026-12-03 |
| finopsbricks | snapshots.finopsbricks.com | widget-configuration |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | decoupling-auth-service |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | confirm-account-status-migration |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | icici_curr__txt-period-from-bf | 1 | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | sbi_save_v2__xlsx-summary-row |  | yes | 2026-12-03 |
