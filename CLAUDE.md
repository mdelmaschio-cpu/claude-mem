# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions.

Current version: **13.3.0** (Apache-2.0 license)

---

## Repository Overview

- **Source**: TypeScript, built with esbuild via `scripts/build-hooks.js`
- **Runtime**: Bun (worker service), Node.js (hook scripts, npx CLI)
- **Storage**: SQLite3 (default, local), Postgres (server-beta mode)
- **Search**: Hybrid SQLite FTS5 + Chroma vector database
- **Distributed as**: npm package (`npx claude-mem install`) and Claude Code plugin marketplace

---

## Directory Structure

```
claude-mem/
├── src/                        # TypeScript source
│   ├── adapters/               # Platform-specific data mappers (claude-code, generic-rest)
│   ├── cli/                    # Hook subcommand handlers (context, session-init, observation, etc.)
│   │   ├── adapters/           # Per-IDE stdin adapters (claude-code, cursor, codex, gemini-cli, windsurf)
│   │   └── handlers/           # Handler functions for each hook subcommand
│   ├── core/schemas/           # Zod schemas for core domain types
│   ├── npx-cli/                # `npx claude-mem` commands (install, uninstall, server, runtime)
│   ├── sdk/                    # Public SDK exports (parser, prompts)
│   ├── server/                 # Server-beta: Postgres + BullMQ event pipeline
│   │   ├── auth/               # BetterAuth + API key services
│   │   ├── generation/         # AI providers (Claude, Gemini, OpenRouter) + response processing
│   │   ├── jobs/               # BullMQ job queue definitions
│   │   ├── mcp/                # MCP server routes for server-beta
│   │   ├── middleware/         # Auth, request-id middleware
│   │   ├── queue/              # BullMQ engine + Redis config
│   │   ├── routes/v1/          # HTTP API routes (Postgres + SQLite variants)
│   │   ├── runtime/            # ServerBetaService, session runtime, policy
│   │   └── services/           # IngestEventsService, EndSessionService
│   ├── servers/                # Standalone MCP server entrypoint
│   ├── services/               # Core worker services
│   │   ├── context/            # Context building, observation compiling, token calculation
│   │   ├── domain/             # ModeManager
│   │   ├── hooks/              # Runtime selector, server-beta bootstrap/client
│   │   ├── infrastructure/     # ProcessManager, HealthMonitor, GracefulShutdown, WorktreeAdoption
│   │   ├── integrations/       # IDE installers (Cursor, Codex, GeminiCLI, OpenClaw, OpenCode, Windsurf)
│   │   ├── queue/              # SessionQueueProcessor
│   │   ├── server/             # Express Server, ErrorHandler, Middleware
│   │   ├── smart-file-read/    # Tree-sitter based file content parser
│   │   ├── sqlite/             # SQLite store classes (Sessions, Observations, Summaries, Prompts, etc.)
│   │   ├── sync/               # ChromaSync, ChromaMcpManager, ChromaSyncState
│   │   ├── transcripts/        # Transcript watcher for cursor/codex session files
│   │   ├── worker/             # Worker HTTP route handlers, SearchManager, SessionManager, etc.
│   │   └── worker-service.ts   # Main worker service entrypoint (Express API + lifecycle)
│   ├── shared/                 # Cross-cutting utilities (paths, settings defaults, env, constants)
│   ├── storage/                # Storage adapters
│   │   ├── postgres/           # Postgres tables: agent-events, observations, teams, projects, etc.
│   │   └── sqlite/             # SQLite storage for server-beta mode
│   ├── supervisor/             # Process registry, health checker, graceful shutdown
│   ├── types/                  # TypeScript type declarations
│   ├── ui/viewer/              # React web viewer (built separately to plugin/ui/viewer.html)
│   └── utils/                  # Logger, tag-stripping, project-name, context-injection, etc.
├── plugin/                     # Built plugin (committed; deployed to marketplace)
│   ├── hooks/hooks.json        # Claude Code hook definitions (Setup, SessionStart, etc.)
│   ├── hooks/codex-hooks.json  # Codex-specific hook definitions
│   ├── modes/                  # Mode JSON files (code, code--zh, law-study, etc.)
│   ├── scripts/                # Built CJS bundles: worker-service.cjs, server-beta-service.cjs, etc.
│   ├── skills/                 # Skill markdown files (mem-search, make-plan, do, etc.)
│   └── ui/                     # Built viewer HTML + assets
├── scripts/                    # Build, release, maintenance scripts
│   ├── build-hooks.js          # esbuild bundler (worker-service, server-beta-service, mcp-server, context-generator)
│   ├── build-viewer.js         # esbuild React viewer bundler
│   ├── sync-marketplace.cjs    # Copies plugin/ to installed marketplace location
│   ├── generate-changelog.js   # Auto-generates CHANGELOG.md (do not edit changelog manually)
│   └── translate-readme/       # Auto-translates README.md into docs/i18n/
├── tests/                      # Bun test suite (mirrors src/ structure)
├── docs/                       # Developer docs and internal architecture notes
│   └── public/                 # Mintlify MDX source for https://docs.claude-mem.ai
├── cursor-hooks/               # Cursor IDE integration materials
├── docker/claude-mem/          # Full E2E docker image (Bun + uv + Claude Code CLI)
├── docker-compose.yml          # Server-beta production stack (Postgres + Valkey + services)
├── docker-compose.e2e.yml      # E2E test compose
├── Dockerfile.test-installer   # Lightweight sandbox for testing `npx claude-mem install` (Ubuntu, no Bun/uv)
├── CHANGELOG.md                # Auto-generated — never edit manually
├── NOTICE                      # Copyright notice (Apache-2.0)
├── WARP.md                     # Warp terminal integration notes
├── bunfig.toml                 # Bun config (smol test mode)
└── package.json                # Root package (version 13.3.0, node >=20, bun >=1.0.0)
```

---

## Architecture

### Hook Lifecycle (6 hooks)

Hooks in `plugin/hooks/hooks.json` dispatch through `bun-runner.js` → `worker-service.cjs` with these subcommands:

| Hook | Trigger | Subcommand |
|------|---------|------------|
| Setup | On Claude Code start | `version-check.js` (standalone script) |
| SessionStart (start) | Session start/clear/compact | `start` then `context` |
| UserPromptSubmit | Each user prompt | `session-init` |
| PreToolUse (Read) | Before file reads | `file-context` |
| PostToolUse | After every tool | `observation` |
| Stop | Session end | `summarize` |

### Worker Service (`src/services/worker-service.ts`)

- Express HTTP API on port `37700 + (uid % 100)` (default), configurable via `CLAUDE_MEM_WORKER_PORT`
- Managed by Bun as a daemon (PID file at `~/.claude-mem/worker.pid`)
- Serves web viewer UI at `http://127.0.0.1:<worker-port>`
- Handles AI observation generation asynchronously via Claude Agent SDK
- `bun-runner.js` handles auto-install of Bun if missing and delegates to `worker-service.cjs`

### Worker Service Subcommands

Dispatched via: `node bun-runner.js worker-service.cjs <subcommand>`

- `start` / `stop` / `restart` / `status` — daemon lifecycle
- `hook claude-code context` — inject context into session
- `hook claude-code session-init` — initialize/resume session
- `hook claude-code observation` — capture tool use observation
- `hook claude-code file-context` — pre-read file context injection
- `hook claude-code summarize` — end-of-session summary generation

### Database

- **SQLite** (default): `~/.claude-mem/claude-mem.db` via `bun:sqlite`
  - Tables: sessions, observations, summaries, prompts, pending_messages
  - FTS5 full-text search on observations
  - Migrations in `src/services/sqlite/migrations.ts`
- **Postgres** (server-beta mode): configured via `CLAUDE_MEM_SERVER_DATABASE_URL`
  - Tables: agent_events, observation_generation_jobs, observations, teams, projects, server_sessions

### Search Architecture

Hybrid search strategy: SQLite FTS5 (keyword) + Chroma (semantic vector). Both strategies are queried and merged by `SearchOrchestrator`. Chroma is optional (disabled by default in Docker).

### Server-Beta Mode

A separate production runtime for multi-tenant deployments:
- **Stack**: Postgres + Valkey (Redis-compatible, for BullMQ) + Express HTTP + BullMQ worker
- **Entry**: `src/server/runtime/ServerBetaService.ts` → built to `plugin/scripts/server-beta-service.cjs`
- **API**: `POST /v1/events`, `/v1/sessions/start`, `/v1/sessions/:id/end`; generation-job CRUD; MCP routes
- **Auth**: API key via BetterAuth (`CLAUDE_MEM_AUTH_MODE=api-key`)
- **Scale**: `docker compose up -d --scale claude-mem-worker=N`
- Enable with: `CLAUDE_MEM_RUNTIME=server-beta`

### MCP Server

`src/servers/mcp-server.ts` → `plugin/scripts/mcp-server.cjs`

Exposes 3 search tools following a 3-layer token-efficient workflow:
1. `search` — compact index (~50-100 tokens/result)
2. `timeline` — chronological context around an observation
3. `get_observations` — full details by IDs (~500-1,000 tokens/result)

---

## Skills (15 total in `plugin/skills/`)

| Skill | Purpose |
|-------|---------|
| `mem-search` | Search past work; auto-invoked when user asks about history |
| `make-plan` | Phased implementation plans with documentation discovery |
| `do` | Execute phased plans with subagents |
| `babysit` | Monitor and manage long-running processes |
| `how-it-works` | Explain claude-mem internals |
| `knowledge-agent` | Build/query knowledge corpus |
| `learn-codebase` | Deep codebase exploration |
| `pathfinder` | Navigation and orientation in large codebases |
| `smart-explore` | Benchmark-verified codebase exploration |
| `timeline-report` | Generate timeline reports of session history |
| `version-bump` | Automated version bumping workflow |
| `design-is` | Audit designs against Dieter Rams' 10 principles |
| `weekly-digests` | Serial weekly digest of project timeline |
| `oh-my-issues` | Root-cause issue clustering (cluster/triage/bundle modes) |
| `wowerpoint` | Kawaii NotebookLM slide-deck generator |

---

## Privacy

- Wrap sensitive content in `<private>content</private>` to prevent storage
- Tag stripping happens at the hook layer before data reaches worker/database
- Implementation: `src/utils/tag-stripping.ts`

---

## Build Commands

```bash
# Standard build + sync to marketplace + restart worker
npm run build-and-sync

# Build only (no sync/restart)
npm run build

# Typecheck (root + viewer)
npm run typecheck

# Tests
npm test
npm run test:sqlite
npm run test:server
npm run test:search
npm run test:infra

# Worker management
npm run worker:start
npm run worker:stop
npm run worker:restart
npm run worker:status
npm run worker:logs

# Queue inspection
npm run queue
npm run queue:process

# Bug report
npm run bug-report
```

### Build Pipeline Details

`npm run build` runs two steps:
1. `node scripts/sync-plugin-manifests.js` — syncs version/metadata across manifests
2. `node scripts/build-hooks.js` — esbuild bundles four entrypoints to `plugin/scripts/`:
   - `worker-service.cjs` ← `src/services/worker-service.ts`
   - `server-beta-service.cjs` ← `src/server/runtime/ServerBetaService.ts`
   - `mcp-server.cjs` ← `src/servers/mcp-server.ts`
   - `context-generator.cjs` ← `src/services/context-generator.ts`

The React viewer is built separately: `node scripts/build-viewer.js` → `plugin/ui/viewer.html`.

---

## Docker Usage

### `Dockerfile.test-installer` — Installer Sandbox

Lightweight Ubuntu 24.04 container with Node.js only (no Bun, no uv). Used to test that `npx claude-mem install` bootstraps correctly from scratch:

```bash
docker build -f Dockerfile.test-installer -t claude-mem-test .
docker run --rm -it -v $(pwd):/workspace claude-mem-test

# Inside container:
node dist/npx-cli/index.js install --no-auto-start
node dist/npx-cli/index.js repair
```

### `docker/claude-mem/` — E2E Integration Harness

Full image with Bun + uv + Claude Code CLI. Runs the actual plugin end-to-end:

```bash
docker/claude-mem/build.sh
docker/claude-mem/run.sh
# Inside container:
claude --plugin-dir /opt/claude-mem
```

Persistent DB survives at `.docker-claude-mem-data/claude-mem.db` on the host.

### `docker-compose.yml` — Server-Beta Production Stack

Postgres 17 + Valkey 8 + claude-mem-server + claude-mem-worker:

```bash
POSTGRES_USER=... POSTGRES_PASSWORD=... POSTGRES_DB=... docker compose up
```

Required env vars: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `CLAUDE_MEM_SERVER_DATABASE_URL`, `ANTHROPIC_API_KEY` (for generation). Server listens on port 37877.

---

## Configuration

Settings file: `~/.claude-mem/settings.json` (auto-created on first run)

Key environment variables (all honoured in hooks, CLI, and OpenCode/OpenClaw integrations):

| Variable | Purpose |
|----------|---------|
| `CLAUDE_MEM_DATA_DIR` | Override data directory (default `~/.claude-mem`) |
| `CLAUDE_MEM_WORKER_PORT` | Worker HTTP port (default `37700 + (uid % 100)`) |
| `CLAUDE_MEM_MODEL` | AI model for observation generation |
| `CLAUDE_MEM_PROVIDER` | AI provider: `claude` / `gemini` / `openrouter` |
| `CLAUDE_MEM_MODE` | Workflow mode (`code`, `code--zh`, `law-study`, etc.) |
| `CLAUDE_MEM_LOG_LEVEL` | Log verbosity |
| `CLAUDE_MEM_RUNTIME` | `worker` (default) or `server-beta` |
| `CLAUDE_MEM_CHROMA_ENABLED` | Enable vector search (default off) |
| `CLAUDE_MEM_AUTH_MODE` | `local-dev` or `api-key` (server-beta) |
| `CLAUDE_MEM_EXCLUDED_PROJECTS` | Comma-separated project paths to skip |

See `src/shared/SettingsDefaultsManager.ts` for the full list of configurable keys.

### Multi-Account / Multi-Profile

Isolate completely by setting both:
```bash
export CLAUDE_MEM_DATA_DIR="$HOME/.claude-mem-work"
export CLAUDE_MEM_WORKER_PORT=37800
```

---

## Multi-Platform Support

Hooks detect IDE and adapt accordingly:
- **Claude Code** — primary; `plugin/hooks/hooks.json`
- **Cursor** — `cursor-hooks/hooks.json`; install via `npm run cursor:install`
- **Codex** — `plugin/hooks/codex-hooks.json`
- **Gemini CLI** — `src/services/integrations/GeminiCliHooksInstaller.ts`
- **OpenCode** — `src/integrations/opencode-plugin/`
- **Windsurf** — `.windsurf/rules/claude-mem-context.md`

---

## File Locations

| Path | Purpose |
|------|---------|
| `src/` | TypeScript source |
| `plugin/` | Built plugin (committed) |
| `plugin/scripts/worker-service.cjs` | Bundled worker (the hook's execution target) |
| `plugin/skills/*/SKILL.md` | Skill instruction files |
| `plugin/modes/*.json` | Mode configuration files |
| `~/.claude/plugins/marketplaces/thedotmack/` | Installed plugin location |
| `~/.claude-mem/claude-mem.db` | SQLite database |
| `~/.claude-mem/chroma/` | Chroma vector store |
| `~/.claude-mem/settings.json` | User settings |
| `~/.claude-mem/logs/` | Worker logs (`worker-YYYY-MM-DD.log`) |

---

## Exit Code Strategy

Claude-mem hooks use specific exit codes per Claude Code's hook contract:

- **Exit 0**: Success or graceful non-error
- **Exit 1**: Non-blocking error (stderr shown to user, processing continues)
- **Exit 2**: Blocking error (stderr fed to Claude as context)

Worker/hook errors prefer exit 0 to prevent Windows Terminal tab accumulation.

---

## Key Conventions

- **Changelog**: Auto-generated by `scripts/generate-changelog.js`. Never edit `CHANGELOG.md` manually.
- **Plugin scripts are committed**: `plugin/scripts/*.cjs` are checked in so the installed plugin works without a build step. Always run `npm run build-and-sync` before committing changes to `src/`.
- **`plugin/` is the deployment artifact**: What ends up in `~/.claude/plugins/marketplaces/thedotmack/` mirrors `plugin/`.
- **Bun is the test runner**: `bun test` (configured in `bunfig.toml` with `smol = true`). Test files live in `tests/` mirroring `src/` structure.
- **TypeScript strict mode**: All source compiled with `strict: true`. Viewer has its own `tsconfig.json`.
- **Tag stripping at hook layer**: Privacy tags (`<private>`) are stripped before data reaches the worker — not inside the worker.
- **Worker port arithmetic**: Default port `37700 + (uid % 100)`. Two profiles on same UID need explicit `CLAUDE_MEM_WORKER_PORT`.
- **`CLAUDE_MEM_DATA_DIR` is the root of all runtime paths**: DB, chroma, logs, settings, PID file all derive from it.
- **Daily dependency maintenance**: Keep all packages at latest (including major bumps). Run `npx npm-check-updates -u && npm install && npm audit fix` then `npm run build-and-sync` and verify tests pass.

---

## Notes for AI Assistants

- The `plugin/` directory is built output but **is committed** to the repo. After changing `src/`, run `npm run build-and-sync` to update it.
- `CHANGELOG.md` and all `docs/i18n/README.*.md` files are auto-generated. Do not edit them directly.
- The `.plan/` directory contains in-progress work plans used by subagent skills. Do not delete.
- Worker logs are at `~/.claude-mem/logs/worker-$(date +%Y-%m-%d).log` — use `npm run worker:logs` or `worker:tail`.
- To test the installer from scratch (no Bun/uv), use `Dockerfile.test-installer`.
- Server-beta mode (`CLAUDE_MEM_RUNTIME=server-beta`) is a separate runtime path that uses Postgres + BullMQ instead of the local SQLite + Bun worker. Most development targets the default worker mode.
- The `src/ui/viewer/` subtree has its own `tsconfig.json` and is excluded from the root TypeScript compile. Build it with `node scripts/build-viewer.js`.
- `scripts/regenerate-claude-md.ts` (via `npm run claude-md:regenerate`) can regenerate this file from templates — be aware when making manual edits.

---

## Requirements

- **Node.js** ≥ 20.0.0
- **Bun** ≥ 1.0.0 (auto-installed if missing)
- **uv** (auto-installed if missing — provides Python for Chroma)

---

## Documentation

- **Public docs**: https://docs.claude-mem.ai (Mintlify, source in `docs/public/`)
- **Architecture**: `docs/architecture-overview.md`, `docs/public/architecture/`
- **API**: `docs/api.md`
- **Docker guide**: `docs/docker.md`
- **Internal plans**: `.plan/*.md`
