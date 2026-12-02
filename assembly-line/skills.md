# skills

## Overview

`skills` is a **Claude Code plugin repository** published by the Assembly Line platform. It provides AI agent "skills" — structured procedure files that teach Claude Code how to design, build, debug, and migrate Assembly Line factories.

The business purpose is to give Claude Code a library of first-party, platform-specific playbooks so that users can invoke plain-language commands and have Claude execute well-defined, step-by-step procedures with guardrails. The repository also functions as its own Claude Code plugin marketplace, meaning users can self-host and distribute it directly via the CLI.

The only currently released skill is **`migrate-worker-to-factory`**, which converts a legacy FinOpsBricks `worker-*` repo (built on `@fob/lib-worker`) into an Assembly Line `factory-*` repo (built on `@assemblyline/lib-factory`), then orchestrates a live cutover of each processing line — never running a line on both systems simultaneously. The migration is a 7-phase procedure covering survey, rename, cutover, and retirement.

Planned but not yet implemented skills: `design-a-line`, `build-a-station`, `run-a-line`, `debug-a-line`.

## Tech Stack

- **Language:** Bash (helper scripts), JavaScript/Node.js (inline `node -e` calls inside scripts)
- **Plugin system:** Claude Code's `claude plugin` CLI (`claude plugin validate`, `claude --plugin-dir`)
- **No application framework, database, Dockerfile, or package.json** — this repo has no runnable service

## Relationship to Other Repos

| Repo / Service | Role |
|---|---|
| `lib-factory` | The npm dependency target repos are migrated **to** |
| `orchestrator.assemblyline.sh` | Orchestrator API endpoint referenced in cutover scripts |
| `al-orc` | CLI for pushing lines/stations, managing sessions during cutover |
| `al-control` | Referenced as the replacement for legacy `fob-worker` commands |
| `finopsbricks/lib-worker` | The legacy dependency being replaced |

## Key Directory Structure

```
skills/
├── .claude-plugin/
│   ├── plugin.json              # Claude Code plugin manifest (name, version, author)
│   └── marketplace.json         # Self-hosted marketplace definition
├── skills/
│   └── migrate-worker-to-factory/
│       ├── SKILL.md             # The agent procedure (7 phases)
│       ├── name-map.md          # Every rename: lib-worker → lib-factory
│       ├── run-plan.md          # How to order line migrations
│       ├── cutover.md           # CLI profiles, session startup, line moves, rollback
│       ├── troubleshooting.md   # Known failures and fixes
│       └── scripts/
│           ├── scan-worker.sh   # Read-only survey of a worker repo
│           └── apply-renames.sh # Mechanical sed/perl/node renames
├── CLAUDE.md                    # Rules for contributors
├── CONTRIBUTING.md              # Skill folder layout, frontmatter spec, local testing
└── CHANGELOG.md                 # Keep a Changelog format
```

## Setup and Usage Instructions

This is **not a deployable app** — it is a Claude Code plugin.

```bash
# Install via Claude Code plugin marketplace
/plugin marketplace add assemblyline-sh/skills
/plugin install assemblyline@assemblyline

# Invoke a skill
/assemblyline:migrate-worker-to-factory ~/code/worker-acme

# Manual install (per-project)
cp -r skills/migrate-worker-to-factory .claude/skills/

# Load a local checkout for development/testing
claude --plugin-dir /path/to/this/repo

# Validate plugin manifests
claude plugin validate .

# Reload skills mid-session
/reload-plugins
```

No environment variables are required by this repo itself. The skills reference env vars belonging to the target factory repos (`ORCHESTRATOR_URL`, `FACTORY_LOCATION`, `ORCHESTRATOR_API_KEY/SECRET`).
