# CLAUDE.md — claude-mem

This file provides guidance to AI assistants working in this repository.

## Project Overview

**claude-mem** is a persistent memory compression system built for Claude Code. It automatically captures tool usage observations, generates semantic summaries, and injects relevant context into future sessions — enabling Claude to maintain continuity of knowledge about projects across sessions.

- **Version**: 13.3.0
- **License**: Apache-2.0
- **Node.js**: ≥ 20.0.0
- **Bun**: ≥ 1.0.0 (primary runtime for worker service and hooks)
- **Docs**: https://docs.claude-mem.ai

## Tech Stack

- **Language**: TypeScript (strict mode, ES2022 target, ESNext modules)
- **Runtime**: Node.js ≥ 20 for the npm CLI; **Bun** ≥ 1.0 for the worker service, hook runner, and tests
- **Build**: esbuild (via `scripts/build-hooks.js`); TypeScript compiler for type declarations
- **Database**: SQLite3 (`~/.claude-mem/claude-mem.db`) with FTS5 full-text search
- **Vector search**: Chroma (`~/.claude-mem/chroma/`) via `src/services/sync/ChromaSync.ts`
- **HTTP server**: Express 5 (worker API on per-user port)
- **UI**: React 19 (viewer built to `plugin/ui/viewer.html`)
- **MCP**: `@modelcontextprotocol/sdk` for MCP search tools
- **AI SDK**: `@anthropic-ai/claude-agent-sdk` for memory compression

## Repository Structure

```
claude-mem/
├── src/                        # TypeScript source (compiled to dist/)
│   ├── adapters/               # External service adapters
│   ├── bin/                    # Executable entry points
│   ├── cli/                    # CLI command implementations
│   ├── core/                   # Core memory/observation logic
│   ├── hooks/                  # Hook handler implementations
│   ├── integrations/           # Third-party integrations
│   ├── npx-cli/                # npx claude-mem CLI (install/uninstall/search)
│   ├── sdk/                    # Public SDK exports
│   ├── server/                 # HTTP server setup
│   ├── servers/                # MCP server implementations
│   ├── services/               # Core services
│   │   ├── sqlite/             # SQLite database layer
│   │   ├── sync/               # ChromaSync vector embeddings
│   │   └── worker-service.ts   # Main worker HTTP API (Express + Bun)
│   ├── shared/                 # Shared utilities (SettingsDefaultsManager, etc.)
│   ├── storage/                # Storage abstractions
│   ├── supervisor/             # Worker lifecycle management
│   ├── types/                  # TypeScript type definitions
│   ├── ui/
│   │   └── viewer/             # React viewer UI (separate tsconfig)
│   └── utils/                  # Utilities (tag-stripping, etc.)
├── plugin/                     # Built plugin (deployed to Claude Code marketplace)
│   ├── hooks/hooks.json        # 6 lifecycle hook definitions
│   ├── scripts/
│   │   ├── worker-service.cjs  # Built worker (from worker-service.ts)
│   │   └── bun-runner.js       # Hook dispatch shim
│   ├── skills/
│   │   ├── mem-search/         # SKILL.md: HTTP API for searching past work
│   │   ├── make-plan/          # SKILL.md: Phased planning orchestrator
│   │   └── do/                 # SKILL.md: Plan execution orchestrator
│   ├── modes/                  # Workflow mode configs (code, code--zh, code--ja, etc.)
│   └── ui/viewer.html          # Built React viewer
├── tests/
│   ├── sqlite/                 # SQLite layer tests
│   ├── worker/
│   │   ├── agents/             # Agent tests
│   │   └── search/             # Search tests
│   ├── context/                # Context injection tests
│   ├── infrastructure/         # Infrastructure tests
│   └── server/                 # Server tests
├── scripts/                    # Build and maintenance scripts
│   ├── build-hooks.js          # Builds worker-service.ts → plugin/scripts/
│   ├── sync-marketplace.cjs    # Syncs plugin to ~/.claude/plugins/
│   ├── sync-plugin-manifests.js
│   ├── generate-changelog.js   # Auto-generates CHANGELOG.md (do not edit manually)
│   ├── translate-readme/       # README translation scripts
│   └── bug-report/             # Bug report generator CLI
├── ragtime/                    # Apache-2.0 licensed sub-package (see ragtime/LICENSE)
├── openclaw/                   # OpenClaw gateway integration
├── cursor-hooks/               # Cursor IDE hook configs
├── evals/                      # Evaluation scripts
├── docker/                     # Docker support files
├── docs/
│   └── public/                 # MDX documentation source (Mintlify)
├── install/                    # Installation helpers
├── plans/                      # Implementation plans
├── .claude/                    # Claude Code project settings
├── .claude-plugin/             # Claude Code plugin manifest
├── .agents/                    # Agent configs (includes plugin marketplace.json)
├── .codex-plugin/              # Codex plugin config
├── .windsurf/                  # Windsurf IDE config
├── tsconfig.json               # Root TypeScript config (src/ → dist/)
├── package.json                # npm package manifest
├── docker-compose.yml          # Docker Compose for development
└── CHANGELOG.md                # Auto-generated — do not edit manually
```

## Architecture

### 6 Lifecycle Hooks

Hook definitions live in `plugin/hooks/hooks.json`. They dispatch to the unified worker service (`plugin/scripts/worker-service.cjs`) through `bun-runner.js`:

| Hook | Phase | Subcommand |
|---|---|---|
| Setup | Startup | version-check (standalone `version-check.js`) |
| SessionStart | Session init | `session-init` |
| UserPromptSubmit | Per prompt | `context` |
| PreToolUse (Read) | Before file reads | `file-context` |
| PostToolUse | After tool use | `observation` |
| Stop | Session end | `summarize` |

### Worker Service

`src/services/worker-service.ts` — Express API on per-user port (default `37700 + (uid % 100)`, configurable via `CLAUDE_MEM_WORKER_PORT`). Managed by Bun. Handles AI processing asynchronously. Exposes 10+ REST endpoints including MCP search tools and the web viewer UI.

### Database

SQLite3 at `~/.claude-mem/claude-mem.db` with FTS5 full-text search. Schema managed in `src/services/sqlite/`.

### Vector Search

Chroma vector database at `~/.claude-mem/chroma/` via `src/services/sync/ChromaSync.ts`. Hybrid semantic + keyword search.

### MCP Search Tools (3-Layer Workflow)

Token-efficient workflow pattern:
1. **`search`** — compact index (~50-100 tokens/result)
2. **`timeline`** — chronological context around a result
3. **`get_observations`** — full details for specific IDs (~500-1,000 tokens/result)

### Privacy Tags

`<private>content</private>` — User-level privacy control. Tag stripping happens at hook layer before data reaches worker/database. See `src/utils/tag-stripping.ts`.

### Exit Code Strategy

- **Exit 0**: Success or graceful shutdown
- **Exit 1**: Non-blocking error (stderr shown to user, continues)
- **Exit 2**: Blocking error (stderr fed to Claude for processing)

Hook/worker errors exit with code 0 to prevent Windows Terminal tab accumulation.

## Build and Development Commands

### Primary Build

```bash
npm run build-and-sync   # Build, sync to marketplace, restart worker (use this during development)
npm run build            # Build only (sync-plugin-manifests + build-hooks)
npm run sync-marketplace # Sync plugin to ~/.claude/plugins/marketplaces/thedotmack/
```

### Worker Management

```bash
npm run worker:start     # Start the worker service
npm run worker:stop      # Stop the worker service
npm run worker:restart   # Restart the worker service
npm run worker:status    # Check worker status
npm run worker:logs      # View today's logs (last 50 lines)
npm run worker:tail      # Tail today's log file
```

### Type Checking

```bash
npm run typecheck        # Check both root src/ and viewer tsconfig
npm run typecheck:root   # Check root src/ only
npm run typecheck:viewer # Check src/ui/viewer/ only
```

### Release

```bash
npm run release:patch    # Patch release via np
npm run release:minor    # Minor release via np
npm run release:major    # Major release via np
```

### Utilities

```bash
npm run claude-md:regenerate  # Regenerate CLAUDE.md from source
npm run claude-md:dry-run     # Dry run CLAUDE.md regeneration
npm run strip-comments        # Strip comments from built files
npm run bug-report            # Generate a structured bug report
npm run changelog:generate    # Regenerate CHANGELOG.md (automated)
```

### README Translation

```bash
npm run translate:tier1  # Translate to zh, zh-tw, ja, pt-br, ko, es, de, fr
npm run translate:tier2  # Translate to he, ar, ru, pl, cs, nl, tr, uk
npm run translate:all    # All tiers in parallel
```

### Queue / PR Tooling

```bash
npm run queue             # Check pending queue
npm run queue:process     # Process pending queue
npm run pr:status         # Check PR babysit status
```

## Testing

Tests use **Bun's test runner**:

```bash
npm test                  # Run all tests (bun test)
npm run test:sqlite       # SQLite layer tests
npm run test:agents       # Agent tests
npm run test:search       # Search tests
npm run test:context      # Context injection tests
npm run test:infra        # Infrastructure tests
npm run test:server       # Server tests
```

Test files live under `tests/` and are excluded from the TypeScript build (`tsconfig.json` excludes `tests/`).

## Docker Setup

Docker Compose is available for development:

```bash
docker-compose up         # Start all services
```

See `docker/` for Dockerfiles and `docker-compose.yml` in the repo root. E2E server beta tests can also run in Docker:

```bash
npm run e2e:server-beta:docker
```

## Configuration

Settings are managed in `~/.claude-mem/settings.json` (auto-created with defaults on first run). Key settings:

- AI model, worker port, data directory, log level, context injection behavior
- `CLAUDE_MEM_MODE` — workflow mode (`code`, `code--zh`, `code--ja`, etc.)
- `CLAUDE_MEM_DATA_DIR` — override the data directory (enables multi-profile isolation)
- `CLAUDE_MEM_WORKER_PORT` — override the worker port

See `src/shared/SettingsDefaultsManager.ts` for the canonical defaults.

## Multi-Agent Configs Supported

claude-mem ships with configs for multiple agent platforms:

| Config | Location | Platform |
|---|---|---|
| `.claude-plugin/` | Repo root + `plugin/` | Claude Code plugin system |
| `.agents/plugins/marketplace.json` | Repo root | Claude Code agent marketplace |
| `.codex-plugin/` | Repo root + `plugin/` | OpenAI Codex |
| `.windsurf/` | Repo root | Windsurf IDE |
| `cursor-hooks/` | Repo root | Cursor IDE |
| `openclaw/` | Repo root | OpenClaw gateway |

Installation for each IDE:

```bash
npx claude-mem install               # Claude Code
npx claude-mem install --ide gemini-cli  # Gemini CLI
npx claude-mem install --ide opencode    # OpenCode
# Or via plugin marketplace inside Claude Code:
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

## File Locations at Runtime

- **Source**: `<project-root>/src/`
- **Built Plugin**: `<project-root>/plugin/`
- **Installed Plugin**: `~/.claude/plugins/marketplaces/thedotmack/`
- **Database**: `~/.claude-mem/claude-mem.db`
- **Chroma**: `~/.claude-mem/chroma/`
- **Settings**: `~/.claude-mem/settings.json`
- **Logs**: `~/.claude-mem/logs/worker-YYYY-MM-DD.log`
- **Worker PID**: `~/.claude-mem/worker.pid`

## Important Notes

- **CHANGELOG.md is auto-generated** — never edit it manually; run `npm run changelog:generate`
- **The built plugin in `plugin/`** is committed to the repo and distributed via npm. Always rebuild with `npm run build-and-sync` after source changes.
- **Daily maintenance**: Run `npx npm-check-updates -u && npm install` to upgrade all dependencies (including major bumps), then `npm run build-and-sync` and verify tests pass. Commit updated `package.json` and `package-lock.json`.
- **Pro features**: The architecture separates open-source core (this repo) from optional Pro features (external). All local worker HTTP API endpoints remain fully open.
- **ragtime/**: Licensed under Apache-2.0 (same as root). See `ragtime/LICENSE`.

## Requirements

- **Bun** ≥ 1.0.0 (auto-installed if missing)
- **Node.js** ≥ 20.0.0
- **uv** (Python package manager for Chroma — auto-installed if missing)
- **SQLite 3** (bundled)
