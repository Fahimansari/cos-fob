# Fahim Task Board -- 2026-12-05

SRGA deadline: 2026-12-23 | In progress: 0 | Ready: 301 | Blocked: 2 | Done: 7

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
| finopsbricks | statements.finopsbricks.com | cleanup-ci-deploy-workflows | 1 | S | yes | IN PROGRESS (~30%) |  |  |
| finopsbricks | statements.finopsbricks.com | icici_cc__csv | 1 | M | yes | IN PROGRESS (~50%) | Fix `opening_balance` calculation |  |
| finopsbricks | statements.finopsbricks.com | sample-statement-sourcing | 1 | L | yes | IN PROGRESS — expanding parser coverage (10 pars | Replace real identifiers in the U.S. Bank / TD / Westpac moc |  |
| finopsbricks | snapshots.finopsbricks.com | test-coverage | 3 | S | yes | NOT STARTED | Diff engine (`computeSnapshotDiff`) once built — see [snap |  |
| finopsbricks | statements.finopsbricks.com | codebase-cleanup-dead-code | 3 | L | yes | NOT STARTED | `src/jobs/deleteOrganization.js` — stub that never deletes |  |
| finopsbricks | statements.finopsbricks.com | parser-conflict-analysis-results | 3 | M | yes | IN PROGRESS (~50%) | 1. Fix `icici_curr__csv` isValid() to be more restrictive |  |
| finopsbricks | statements.finopsbricks.com | parser-matrix-results | 3 | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | remove-sorting-from-parsers | 3 | M | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | test-coverage-gaps | 3 | M | yes | IN PROGRESS (~30%) | `tests/utils/server/export/transformTransactionData.test.js` |  |
| finopsbricks | snapshots.finopsbricks.com | api-docs-link-fob-snap | 4 | S | yes | NOT STARTED | Add a `fob-snap` example and link to `content/docs/guide/qui |  |
| finopsbricks | statements.finopsbricks.com | fix-seo-crawlability-blocker | 4 |  | yes |  |  |  |
| finopsbricks | mdm.finopsbricks.com | mdm-field-type-validation |  | S | yes | NOT STARTED | `setValues` checks `type` (number, date, boolean, text), `re |  |
| finopsbricks | statements.finopsbricks.com | app-vs-components-separation |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | backward-compatibility-removal-plan |  | L | yes | IN PROGRESS (~60%) | Create feature branch |  |
| finopsbricks | statements.finopsbricks.com | centralized-date-utilities |  | L | yes | IN PROGRESS (~20%) | `parseTimestamp()` correctly interprets database timestamps |  |
| finopsbricks | statements.finopsbricks.com | claude-code-agents-skills-commands-study |  | L | yes | NOT STARTED | 1. **Discuss this architecture** - Does the three-layer mode |  |
| finopsbricks | statements.finopsbricks.com | fix-invalid-regex-pattern-in-rules |  | M | yes | IN PROGRESS (~50%) |  |  |
| finopsbricks | statements.finopsbricks.com | jpm_curr__pdf |  | M | yes | IN PROGRESS (~90%) — Aug + Sep live on `chisel`; |  |  |
| finopsbricks | statements.finopsbricks.com | parity-reports |  | S | yes | NOT STARTED | Currency filter on the report endpoints, matching the UI |  |
| finopsbricks | statements.finopsbricks.com | prevent-refetch-on-tab-change |  | L | yes | NOT STARTED |  |  |
| finopsbricks | statements.finopsbricks.com | tab-implementation-comparison |  | L | yes | NOT STARTED | Create layout.jsx with shared header and tab navigation |  |
| finopsbricks | statements.finopsbricks.com | why-tests-were-committed-failing |  | L | yes | IN PROGRESS (~50%) | Fix TD parser (10 tests) |  |
| finopsbricks | devops | cloudflare-dns-and-env-drift | 1 |  |  |  |  |  |
| finopsbricks | devops | deploy-reset-instead-of-pull | 1 |  |  |  |  |  |
| finopsbricks | devops | pin-ci-runners-ubuntu-24-04 | 1 |  |  |  |  |  |
| finopsbricks | devops | rotate-production-ssh-key | 1 |  |  |  |  |  |
| finopsbricks | devops | umami-replay-masking-hardening | 1 |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | icici_cc__csv | 1 |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | icici-cc-time-confidence | 1 |  |  |  |  |  |
| interalops-ai | console.internalops.ai | typecheck-in-ci | 1 |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | policies-and-rates | 1 |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | workflow-engine | 1 |  |  |  |  |  |
| finopsbricks | app-template | db-setup-dollar-quoting | 2 |  |  |  |  |  |
| finopsbricks | app-template | phone-layout-and-service-worker | 2 |  |  |  |  |  |
| finopsbricks | app-template | sm-phone-desktop-line-rollout | 2 |  |  |  |  |  |
| finopsbricks | assistant.finopsbricks.com | replace-amplitude-with-umami | 2 |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | consolidate-components-to-lib-ui | 2 |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | add-umami | 2 |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | consolidate-components-to-lib-ui | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | alert-status-text-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | breadcrumb-link-full-reload | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | button-aschild-icon-wrap | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | checkbox-indeterminate-icon | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | checkbox-radio-focus-ring | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | combobox-id-for-label | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | custom-tab-props | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | custom-tab-tab-list-name | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | data-table-caption | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | dialog-long-content-scroll | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | dropdown-subtrigger-icon | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | engine-migration | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | engine-migration-phase2 | 2 |  |  |  |  |  |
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
| finopsbricks | lib-ui | primary-button-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | primary-foreground-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | progress-aria-valuenow | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | public-navbar | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | radio-group-prop-types | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-container-phone-layout | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-container-phone-stacking | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-navigation-dark-bar-contrast | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | settings-navigation-hardcoded-colours | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | stats-bar-container-rounding | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | status-colours-raw-palette | 2 |  |  |  |  |  |
| finopsbricks | lib-ui | timeline-connector-gap | 2 |  |  |  |  |  |
| interalops-ai | console.internalops.ai | add-umami | 2 |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | parser-conflict-analysis-results | 3 |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | parser-matrix-results | 3 |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | remove-sorting-from-parsers | 3 |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | td-parser-investigation-2025-12-14 | 3 |  |  |  |  |  |
| assembly-line | assemblyline.sh | marketing-audit | 4 | S |  | IN PROGRESS (~85%) | Rich Results Test on `https://assemblyline.sh/` |  |
| finopsbricks | fde-handbook | BRIEF | 4 |  |  |  |  |  |
| finopsbricks | fde-handbook | placement-strategy | 4 |  |  |  |  |  |
| finopsbricks | internalops.ai | marketing-audit | 4 |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | api-docs | 4 |  |  |  |  |  |
| finopsbricks | fob-cli | profiles-and-switching | 6 |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 05-webhooks | 7 |  |  |  |  |  |
| assembly-line | assemblyline.sh | accounts-to-create |  | S |  | NOT STARTED (0 of 6) | In ZeptoMail, add a Mail Agent "Assembly Line" and the domai |  |
| assembly-line | assemblyline.sh | engine-fork |  |  |  |  |  |  |
| assembly-line | assemblyline.sh | port-and-naming |  | L |  | IN PROGRESS (~85%) | The rest recorded where they govern: auth built in (orchestr |  |
| assembly-line | control-room | fork-and-reshape |  | M |  | IN PROGRESS (~95%) | Alex in the native window: every view on this machine and al |  |
| assembly-line | factory-alex | em-file-processed-email |  | L |  | IN PROGRESS (~95%) | Next real transaction alert → `moved` and it leaves the in |  |
| assembly-line | factory-alex | fix-supporting-docs |  | M |  |  | Add `links` parameter to options: `{ account_url, statement_ |  |
| assembly-line | factory-alex | promote-send-email-to-core |  | M |  |  |  |  |
| assembly-line | factory-alex | statement-intake-line |  |  |  |  |  |  |
| assembly-line | factory-alex | utils-cleanup |  | M |  | IN PROGRESS (~95%) | Confirm the first real upload (only a live upload proves the |  |
| assembly-line | factory-alex | worker-log-cleanup-current |  | M |  |  |  |  |
| assembly-line | factory-alex | worker-log-cleanup-target |  | M |  |  |  |  |
| assembly-line | factory-alex-mac | b2-archive-line |  |  |  |  |  |  |
| assembly-line | factory-alex-mac | car-replace-sheet-with-inbox-file |  |  |  |  |  |  |
| assembly-line | factory-alex-mac | migrate-from-worker-alex-mac |  |  |  |  |  |  |
| assembly-line | factory-vrudhijain | bkdi-30-no-json |  | S |  | BLOCKED - parked 2026-10-23 so the other stations | Full raw reply captured for bkdi-30 (in `error.txt` or as a |  |
| assembly-line | lib-factory | local-step-runner |  | M |  | IN PROGRESS (~98%) — only the site docs are left | assemblyline.sh docs (`quickstart.mdx`, `ai-agents.mdx`, `in |  |
| finopsbricks | accounting-process-standards | fix-docs-pattern-violations |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-api-route-tests |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-centralized-jsdoc-types |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-env-example-file |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-hook-and-service-tests |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | add-member-role-enum |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | adopt-conventional-commits |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | database-restructure |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | delete-returns-deleted-object |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | enable-ts-check-incrementally |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | engineering-standards-deviations |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | engineering-standards-deviations-round2 |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | expand-jsdoc-coverage |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | extract-service-layer |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | fix-boolean-naming-to-be-deleted |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | format-entity-pattern |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | rename-members-columns |  |  |  |  |  |  |
| finopsbricks | auth.finopsbricks.com | return-all-validation-errors |  |  |  |  |  |  |
| finopsbricks | billing.finopsbricks.com | llm-docs-endpoints |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | add-api-route-tests |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | add-centralized-jsdoc-types |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | add-hook-and-service-tests |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | delete-returns-deleted-object |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | enable-ts-check-incrementally |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | engineering-standards-deviations |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | expand-jsdoc-coverage |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | extract-service-layer |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | fix-boolean-naming-to-be-deleted |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | format-entity-pattern |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | rename-members-columns |  |  |  |  |  |  |
| finopsbricks | console.finopsbricks.com | return-all-validation-errors |  |  |  |  |  |  |
| finopsbricks | device-setup | convert-repos-to-inlinemd-format |  |  |  |  |  |  |
| finopsbricks | device-setup | git-on-either-machine |  |  |  |  |  |  |
| finopsbricks | device-setup | markdown-editing-in-vscode |  |  |  |  |  |  |
| finopsbricks | device-setup | review-commands-consistency |  |  |  |  |  |  |
| finopsbricks | documents.finopsbricks.com | object-number-dedup |  |  |  |  |  |  |
| finopsbricks | fob-cli | cli-secrets-advanced-layers |  |  |  |  |  |  |
| finopsbricks | fob-cli | code-signing-and-trust |  |  |  |  |  |  |
| finopsbricks | fob-cli | config-location |  |  |  |  |  |  |
| finopsbricks | fob-cli | distribution-channels |  |  |  |  |  |  |
| finopsbricks | fob-cli | family-install-model |  |  |  |  |  |  |
| finopsbricks | fob-cli | global-vs-project-config |  |  |  |  |  |  |
| finopsbricks | fob-cli | onboarding-and-discovery |  |  |  |  |  |  |
| finopsbricks | fob-cli | open-vs-closed-source |  |  |  |  |  |  |
| finopsbricks | fob-cli | release-v1.1.0 |  |  |  |  |  |  |
| finopsbricks | fob-cli | runtime-and-packaging |  |  |  |  |  |  |
| finopsbricks | fob-cli | secret-storage |  |  |  |  |  |  |
| finopsbricks | fob-cli | token-types-and-lifecycle |  |  |  |  |  |  |
| finopsbricks | fob-cli | tool-matrix |  |  |  |  |  |  |
| finopsbricks | fob-cli | updates-and-self-upgrade |  |  |  |  |  |  |
| finopsbricks | fob-watch | failure-triage-and-housekeeping |  |  |  |  |  |  |
| finopsbricks | fob-watch | integrated-terminal |  |  |  |  |  |  |
| finopsbricks | fob-watch | nextjs-16-migration |  |  |  |  |  |  |
| finopsbricks | fob-watch | retry-workpieces |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 03-microsoft-connections |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 06-google-verification |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 07-mailbox-reconnect |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 08-roles-and-mailbox-access |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 09-phone-and-navigation-fixes |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 12-thread-aware-trimming |  |  |  |  |  |  |
| finopsbricks | mail.finopsbricks.com | 13-load-message-bodies-on-expand |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | audit-log |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | bulk-actions |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | crud-api |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | deprecate-renderTemplate |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | developer-guide-adding-steps |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | dry-run-mode |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | execution-metrics |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | fob-widgets-in-markdown |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | markdown-to-pdf-attachments |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | markdown-to-pdf-stirling-migration |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | notifications |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | org-scoped-processes |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | pdf-pipeline-upgrade |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | pdf-styling-improvements |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | performance-cpu-spike-analysis |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | process-dependency-graph |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | process-versioning |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | programmatic-tagging |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | retry-configuration |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | schedule-history-tracking |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | scheduled-triggers |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | split-view-pattern |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | step-timeout |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | task-structure-redesign |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | template-validation-ui |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | variable-interpolation |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | webhook-trigger |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | work-record-running-status |  |  |  |  |  |  |
| finopsbricks | orchestrator.finopsbricks.com | worker-health |  |  |  |  |  |  |
| finopsbricks | recordings.finopsbricks.com | devops-setup |  |  |  |  |  |  |
| finopsbricks | tally-sync | cloud-mirror-sequences |  |  |  |  |  |  |
| finopsbricks | tally-sync | cloud-pages-and-api |  |  |  |  |  |  |
| finopsbricks | tally-sync | mirror-package |  |  |  |  |  |  |
| finopsbricks | tally-sync | mirror-spec |  |  |  |  |  |  |
| finopsbricks | tally-sync | sync-now-button |  |  |  |  |  |  |
| finopsbricks | tally-sync | windows-installer |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | account-filter-not-working |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | account-settings-tab |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | ai-accountant-implementation-plan |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | ai-chat |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | app-vs-components-separation |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | backward-compatibility-removal-plan |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | balance-vs-transfer-report-comparison |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | centralized-date-utilities |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | chart-data-fetching-patterns |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | chatbot-implementation-deviations |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | claude-code-agents-skills-commands-study |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | claude-code-discord-bridge |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | claude-code-telegram-bridge |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | claude-code-web-dashboard |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | claude-code-whatsapp-bridge |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | client-status-script-refactor |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | close-management-implementation |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | fix-invalid-regex-pattern-in-rules |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | image-based-pdf-parsing |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | issue-duplicate-validation-standards |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | overview-vs-extracted-data-tabs |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | pdf-types-flat-vs-column-based |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | period-selector-account-page |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | prevent-refetch-on-tab-change |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | raw-markdown-endpoint |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | reports-api-standardization |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | reports-rename-refactor |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | rules-dropdown-actions-fixes |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | rules-model-introspection |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | similarity-algorithms |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | statement-metadata-display |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | statement-settings-tab |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | tab-implementation-comparison |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | test_fix_priority |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | testing-strategy |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | uploads-tab-redesign |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | whatsapp-api-provider-choice |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | why-tests-were-committed-failing |  |  |  |  |  |  |
| finopsbricks | transactions-cashflowy-io | work-records-ui |  |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | comment-save-feedback |  |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | digest-money-and-periodic |  |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | idfc-first-credit-card-alerts |  |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | transaction-comment-api |  |  |  |  |  |  |
| finopsbricks | txn.finopsbricks.com | two-alerts-for-one-transaction |  |  |  |  |  |  |
| finopsbricks | worker-agilitas | ap-line-retrofit-to-workpiece-mode |  |  |  |  |  |  |
| finopsbricks | worker-alex | em-file-processed-email |  |  |  |  |  |  |
| finopsbricks | worker-alex | fix-supporting-docs |  |  |  |  |  |  |
| finopsbricks | worker-alex | promote-send-email-to-core |  |  |  |  |  |  |
| finopsbricks | worker-alex | statement-intake-line |  |  |  |  |  |  |
| finopsbricks | worker-alex | worker-log-cleanup-current |  |  |  |  |  |  |
| finopsbricks | worker-alex | worker-log-cleanup-target |  |  |  |  |  |  |
| finopsbricks | worker-alex-mac | car-replace-sheet-with-inbox-file |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap7-extract-nowapps-invoice |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap8-extract-vendor-invoice |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | ap9-split-invoice-bundle |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | bp1-document-intake-billing-app |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | bp2-extract-msa-billing-app |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | cli-push-create-support |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | cp5-cp10-scripts-to-processes |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | cp6-per-customer-billing-classification |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | extract-service-libs |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | filename-based-classification |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | gdrive-sync-step |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | revert-schedule-disabling |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | rich-msa-rate-card-extraction |  |  |  |  |  |  |
| finopsbricks | worker-nowapps | todo-need-inputs |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | google-sheet-setup |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | itc-duplicate-invoices |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | pat-0083-duroflex-period-inputs |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | pat-0140-tvssrichakra-quantity-input |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | stuck-work-record-investigation |  |  |  |  |  |  |
| finopsbricks | worker-nowapps2 | users-vs-channels-dms-sfa |  |  |  |  |  |  |
| finopsbricks | worker-o2c | ap7-extract-nowapps-invoice |  |  |  |  |  |  |
| finopsbricks | worker-o2c | ap8-extract-vendor-invoice |  |  |  |  |  |  |
| finopsbricks | worker-o2c | ap9-split-invoice-bundle |  |  |  |  |  |  |
| finopsbricks | worker-o2c | cleanup-old-p-series-processes |  |  |  |  |  |  |
| finopsbricks | worker-o2c | cli-push-create-support |  |  |  |  |  |  |
| finopsbricks | worker-o2c | fix-rate-card-matching |  |  |  |  |  |  |
| finopsbricks | worker-o2c | google-drive-integration |  |  |  |  |  |  |
| finopsbricks | worker-o2c | todo-need-inputs |  |  |  |  |  |  |
| finopsbricks | worker-sarveda | fix-supporting-docs |  |  |  |  |  |  |
| interalops-ai | console.internalops.ai | auth-rate-limit-for-pods |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | button-pending-feedback |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | calendar-scroll-layering |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | edit-running-start |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | landing-page |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | ready-time-range |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | start-again |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | stuck-spinner-after-sleep |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | timer-dial |  |  |  |  |  |  |
| interalops-ai | timelog.internalops.ai | ux-polish |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | api-and-cli |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | cards-and-feeds |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | claims |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | masters |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | settlement-and-export |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | tax-and-gst |  |  |  |  |  |  |
| interalops-ai | tne.internalops.ai | trips-and-advances |  |  |  |  |  |  |

## Blocked

| Org | Repo | Task | Area | SRGA | Blocked on |
|-----|------|------|------|------|------------|
| assembly-line | orchestrator.assemblyline.sh | widgets-in-markdown |  | yes | Phase 2 blocked on pdf-pipeline-upgrade; Phase 3 needs product/design decisions |
| finopsbricks | snapshots.finopsbricks.com | demo-seed-data |  | yes | Remaining bar/area/pie widgets need product decisions on what business story to tell |

## Done

| Org | Repo | Task | Area | SRGA | Done date |
|-----|------|------|------|------|-----------|
| assembly-line | factory-chisel | migrate-from-worker-chisel |  | yes | 2026-12-05 |
| finopsbricks | ledger.finopsbricks.com | list-filters-multi-select | 7 | yes | 2026-12-05 |
| finopsbricks | snapshots.finopsbricks.com | presentation-polish |  | yes | 2026-12-03 |
| finopsbricks | snapshots.finopsbricks.com | widget-configuration |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | decoupling-auth-service |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | confirm-account-status-migration |  | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | icici_curr__txt-period-from-bf | 1 | yes | 2026-12-03 |
| finopsbricks | statements.finopsbricks.com | sbi_save_v2__xlsx-summary-row |  | yes | 2026-12-03 |
