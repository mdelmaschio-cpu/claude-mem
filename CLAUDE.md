# Claude-Mem: AI Development Instructions

Claude-mem is a persistent memory compression system and Claude Code plugin. It automatically captures tool-usage observations during AI coding sessions, compresses them into structured summaries using AI (Claude, Gemini, or OpenRouter), and injects relevant context into future sessions. It supports Claude Code, Gemini CLI, Cursor, OpenCode, Windsurf, Codex CLI, and other AI coding assistants.

Two runtimes exist:
- **Local**: SQLite + Express/Bun worker daemon (default, single-user)
- **Server-beta**: Postgres + BullMQ/Valkey (team deployments, activated via `CLAUDE_MEM_RUNTIME=server-beta`)

## Repository Structure

```
claude-mem/                            # npm package (v13.3.0), Apache-2.0
├── package.json                       # scripts, dependencies, bin: claude-mem → dist/npx-cli/index.js
├── tsconfig.json                      # TypeScript config (ES2022, strict, outDir: dist, rootDir: src)
├── bunfig.toml                        # Bun test config (smol = true)
├── CLAUDE.md                          # This file (auto-regeneratable via npm run claude-md:regenerate)
├── README.md                          # User-facing docs + badges; 30+ language translations
├── CHANGELOG.md                       # Auto-generated — never edit manually
├── docker-compose.yml                 # Server-beta stack: Postgres 17 + Valkey 8 + server + worker
├── docker-compose.e2e.yml             # E2E test variant
├── Dockerfile.test-installer          # Docker image for install testing
│
├── src/                               # TypeScript source (compiled → dist/ by tsc/esbuild)
│   ├── npx-cli/                       # `npx claude-mem` CLI: install/uninstall/start/stop/search
│   │   ├── index.ts                   # CLI entry point — command dispatch
│   │   └── commands/                  # install.ts, uninstall.ts, update.ts, repair.ts, etc.
│   ├── services/
│   │   ├── worker-service.ts          # Main worker entry point — Express HTTP API (Bun-managed daemon)
│   │   ├── worker/                    # Worker internals: routes, agents, search, session, knowledge
│   │   │   ├── http/routes/           # SessionRoutes, DataRoutes, SearchRoutes, SettingsRoutes, etc.
│   │   │   ├── agents/                # ObservationBroadcaster, ResponseProcessor, FallbackErrorHandler
│   │   │   ├── search/                # ChromaSearchStrategy, SQLiteSearchStrategy, HybridSearchStrategy
│   │   │   └── knowledge/             # CorpusBuilder, KnowledgeAgent, CorpusStore
│   │   ├── sqlite/                    # SQLite data layer (bun:sqlite); 34+ migrations via runner.ts
│   │   │   ├── schema.sql             # Authoritative schema tip state
│   │   │   ├── migrations/runner.ts   # Migration runner — applied on every worker startup
│   │   │   ├── Observations.ts        # Observation CRUD
│   │   │   ├── Sessions.ts            # Session lifecycle
│   │   │   └── Summaries.ts           # Summary storage
│   │   ├── context/                   # Context injection at SessionStart
│   │   │   ├── ContextBuilder.ts      # Assembles memory context block
│   │   │   └── formatters/            # AgentFormatter, HumanFormatter
│   │   ├── sync/                      # ChromaSync.ts, ChromaMcpManager.ts — vector embeddings
│   │   ├── integrations/              # IDE installers: Cursor, GeminiCLI, Windsurf, OpenClaw, etc.
│   │   ├── infrastructure/            # ProcessManager, HealthMonitor, GracefulShutdown, WorktreeAdoption
│   │   ├── hooks/                     # runtime-selector.ts, server-beta-bootstrap.ts
│   │   ├── queue/                     # SessionQueueProcessor (local in-process queue)
│   │   └── transcripts/               # Transcript watching/parsing for Codex/other IDEs
│   ├── server/                        # Server-beta runtime (Postgres + BullMQ path)
│   │   ├── runtime/ServerBetaService.ts  # HTTP server for server-beta (port 37877)
│   │   ├── generation/                # Providers: Claude, Gemini, OpenRouter observation generation
│   │   ├── queue/                     # BullMqObservationQueueEngine, ObservationQueueEngine
│   │   ├── auth/                      # better-auth API key management
│   │   ├── mcp/                       # MCP server tools, resources, prompts
│   │   └── routes/v1/                 # ServerV1Routes (SQLite), ServerV1PostgresRoutes
│   ├── storage/                       # Dual-backend storage abstraction (distinct from services/sqlite/)
│   │   ├── postgres/                  # Postgres storage (server-beta): sessions, observations, teams
│   │   └── sqlite/                    # SQLite storage (server-beta compat): same interface shapes
│   ├── shared/                        # Utilities shared by worker AND hooks (loaded early)
│   │   ├── paths.ts                   # All runtime paths (DATA_DIR, DB_PATH, LOGS_DIR, etc.)
│   │   ├── SettingsDefaultsManager.ts # All 80+ CLAUDE_MEM_* env-var keys + settings.json management
│   │   ├── EnvManager.ts              # Auth method detection
│   │   └── worker-utils.ts            # Port calculation: 37700 + uid % 100
│   ├── supervisor/                    # Process supervisor: health-checker, process-registry, shutdown
│   ├── adapters/                      # claude-code mapper, generic-rest examples
│   ├── core/schemas/                  # Zod schemas (zod v4)
│   ├── cli/                           # hook-command.ts, stdin-reader.ts, adapters/handlers
│   ├── hooks/hook-response.ts         # Hook response type helpers
│   ├── servers/mcp-server.ts          # Standalone MCP server entry point
│   ├── sdk/                           # parser.ts (transcript parsing), prompts.ts
│   ├── utils/                         # logger.ts, tag-stripping.ts, json-utils.ts, worktree.ts
│   ├── integrations/opencode-plugin/  # OpenCode-specific plugin integration
│   ├── bin/                           # Utility binaries: cleanup-duplicates.ts, import-xml-observations.ts
│   └── ui/viewer/                     # React 19 web viewer (built → plugin/ui/viewer.html)
│       ├── tsconfig.json              # Separate TS config for the viewer (typecheck:viewer target)
│       ├── components/                # Memory stream UI components
│       ├── hooks/                     # React hooks for live data
│       └── utils/                     # UI utilities
│
├── plugin/                            # Built plugin artifacts (deployed to ~/.claude/plugins/...)
│   ├── hooks/hooks.json               # Hook definitions: Setup, SessionStart, UserPromptSubmit,
│   │                                  #   PreToolUse(Read), PostToolUse, Stop
│   ├── scripts/
│   │   ├── worker-service.cjs         # esbuild CJS bundle — never edit directly, always rebuild
│   │   ├── server-beta-service.cjs    # esbuild CJS bundle of server-beta runtime
│   │   ├── mcp-server.cjs             # esbuild CJS bundle of MCP server
│   │   ├── context-generator.cjs      # esbuild CJS bundle of context generator
│   │   ├── bun-runner.js              # Wrapper: ensures Bun is available, invokes *.cjs files
│   │   ├── version-check.js           # Setup hook: checks plugin version (standalone, not bundled)
│   │   └── worker-cli.js              # CLI wrapper for worker commands
│   ├── skills/                        # 17 bundled skills
│   │   ├── mem-search/SKILL.md        # Search past observations via HTTP API
│   │   ├── make-plan/SKILL.md         # Create phased implementation plans
│   │   ├── do/SKILL.md                # Execute phased plans using subagents
│   │   ├── timeline-report/SKILL.md   # Timeline/history reporting (resolves worker port)
│   │   ├── babysit/SKILL.md           # PR monitoring skill
│   │   ├── knowledge-agent/SKILL.md   # Knowledge corpus management
│   │   ├── learn-codebase/SKILL.md    # Codebase onboarding skill
│   │   └── [10 more skills]
│   ├── modes/                         # 32 operation mode definitions (code.json, law-study.json, etc.)
│   └── .claude-plugin/plugin.json     # Plugin manifest (name, version, author, license)
│
├── scripts/                           # Build and dev scripts
│   ├── build-hooks.js                 # Main build: esbuild TypeScript → CJS bundles in plugin/scripts/
│   ├── build-viewer.js                # Build React viewer → plugin/ui/viewer.html
│   ├── sync-marketplace.cjs           # Copies plugin/ to ~/.claude/plugins/marketplaces/thedotmack/
│   ├── sync-plugin-manifests.js       # Syncs version across all plugin.json files before build
│   ├── generate-changelog.js          # Auto-generates CHANGELOG.md
│   ├── regenerate-claude-md.ts        # Auto-regenerates this CLAUDE.md from source
│   ├── translate-readme/              # Translates README.md into 30+ languages via Claude API
│   ├── bug-report/cli.ts              # Bug report collector CLI
│   └── [data maintenance scripts]     # export/import memories, fix timestamps, etc.
│
├── tests/                             # 153 test files — Bun test runner (bun test)
│   ├── sqlite/                        # Database layer tests
│   ├── worker/                        # Worker agent and search tests
│   ├── context/                       # Context generation tests
│   ├── infrastructure/                # Process management, health, version consistency
│   ├── integration/                   # Chroma sync, hook execution E2E, API endpoints
│   ├── server/                        # Server and auth tests
│   └── [root-level tests]             # Hook lifecycle, cursor, gemini compat, etc.
│
├── openclaw/                          # OpenClaw gateway plugin (separate package.json)
│   ├── install.sh
│   ├── SKILL.md
│   └── src/index.ts
│
├── docs/                              # Mintlify documentation source (auto-deploys on push to main)
│   ├── public/                        # MDX files; edit docs.json for navigation
│   └── i18n/                          # Translated READMEs (30+ languages)
│
├── docker/                            # Docker configs for server-beta
├── cursor-hooks/                      # Cursor IDE hook config files
├── evals/                             # Evaluation scripts
├── ragtime/                           # ragtime.ts — semantic search helper
├── install/                           # Install script assets
└── plans/                             # Implementation plans (markdown)
```

## Development Environment Setup

**Requirements:**
- Node.js >= 20.0.0 (CLI install phase, esbuild, scripts)
- Bun >= 1.0.0 (worker daemon, SQLite via `bun:sqlite`, test runner — auto-installed by hooks if missing)
- uv (Python runtime for Chroma — auto-installed if missing)

**Initial setup:**
```bash
npm install
npm run build-and-sync   # Build all bundles + sync to installed plugin path + restart worker
```

This is the single command needed to get a working local development environment. It runs `sync-plugin-manifests.js` + `build-hooks.js` (esbuild) + `sync-marketplace.cjs` + worker restart in sequence.

## Key Commands

### Primary Development Workflow

```bash
npm run build-and-sync       # Build all + sync to marketplace + restart worker (also: npm run dev)
npm run build                # Build only (sync-plugin-manifests + esbuild TS → CJS)
npm run sync-marketplace     # Copy plugin/ to ~/.claude/plugins/marketplaces/thedotmack/
npm run sync-marketplace:force  # Force sync even if versions match
```

### Type Checking

```bash
npm run typecheck            # Full typecheck: root src/ + src/ui/viewer/
npm run typecheck:root       # Root TypeScript only (tsconfig.json)
npm run typecheck:viewer     # Viewer React app only (src/ui/viewer/tsconfig.json)
```

### Testing

```bash
npm run test                 # bun test — all 153 test files
npm run test:sqlite          # tests/sqlite/ only
npm run test:agents          # tests/worker/agents/ only
npm run test:search          # tests/worker/search/ only
npm run test:context         # tests/context/ only
npm run test:infra           # tests/infrastructure/ only
npm run test:server          # tests/server/ only
```

Tests use Bun's built-in test runner, not Jest or Vitest. Test files must import from `bun:test`.

### Worker Control

```bash
npm run worker:start         # Start worker daemon
npm run worker:stop          # Stop worker daemon
npm run worker:restart       # Restart worker daemon
npm run worker:status        # Show worker status
npm run worker:logs          # Show last 50 lines of today's log
npm run worker:tail          # Tail worker logs live
```

### Queue Management

```bash
npm run queue                # Check pending queue
npm run queue:process        # Process pending queue
npm run queue:clear:pending  # Clear all pending items
```

### CLAUDE.md Regeneration

```bash
npm run claude-md:regenerate  # Regenerate CLAUDE.md from source via bun scripts/regenerate-claude-md.ts
npm run claude-md:dry-run     # Preview without writing
```

### Release

```bash
npm run release:patch        # np patch
npm run release:minor        # np minor
npm run release:major        # np major
```

### User-Facing CLI (after install)

```bash
npx claude-mem install                          # Interactive install
npx claude-mem install --ide <id>               # Install for specific IDE
npx claude-mem install --provider claude|gemini|openrouter
npx claude-mem uninstall
npx claude-mem update
npx claude-mem repair
npx claude-mem start|stop|restart|status
npx claude-mem search "<query>"
npx claude-mem transcript watch
```

### Other Scripts

```bash
npm run cursor:install|uninstall|status
npm run e2e:server-beta:docker               # bash scripts/e2e-server-beta-docker.sh
npm run bug-report                           # npx tsx scripts/bug-report/cli.ts
npm run strip-comments:check                 # Check without modifying
```

## Architecture

### Hook Lifecycle

Six lifecycle hooks in `plugin/hooks/hooks.json`:

```
Setup → SessionStart → UserPromptSubmit → PreToolUse(Read) → PostToolUse → Stop
```

All hooks dispatch through:
```
hooks.json → bun-runner.js → worker-service.cjs (subcommand)
```

Subcommands: `context`, `session-init`, `observation`, `file-context`, `summarize`

The Setup-phase `version-check.js` is the only hook that does NOT route through `worker-service.cjs` — it runs standalone.

### Two Runtimes

**Local runtime** (default):
- Entry point: `src/services/worker-service.ts` → compiled to `plugin/scripts/worker-service.cjs`
- Express HTTP API served by Bun daemon
- Port: `37700 + (uid % 100)`, overridable via `CLAUDE_MEM_WORKER_PORT`
- SQLite database at `~/.claude-mem/claude-mem.db`
- In-process queue (`SessionQueueProcessor`)

**Server-beta runtime** (team deployments):
- Activated by `CLAUDE_MEM_RUNTIME=server-beta`
- Entry point: `src/server/runtime/ServerBetaService.ts` → compiled to `plugin/scripts/server-beta-service.cjs`
- Port: 37877
- Postgres 17 + BullMQ + Valkey/Redis
- Docker Compose: `docker-compose.yml`

### Storage Abstraction

Two separate storage layers exist — do not confuse them:

- `src/services/sqlite/` — Original SQLite-only implementation used by the **local worker**. `schema.sql` is authoritative; `migrations/runner.ts` evolves existing databases.
- `src/storage/` — Dual-backend abstraction (SQLite + Postgres with identical interfaces) used by the **server-beta** runtime.

### Context Injection

`src/services/context/ContextBuilder.ts` assembles the memory block injected at `SessionStart`. It controls what observations appear and how they are formatted (agent vs. human format via `formatters/`).

### Vector Search

`src/services/sync/ChromaSync.ts` syncs observations to Chroma for semantic (vector) similarity search. Three search strategies in `src/services/worker/search/`:
- `SQLiteSearchStrategy` — keyword/text search
- `ChromaSearchStrategy` — semantic search
- `HybridSearchStrategy` — combined

### Privacy Tags

`<private>content</private>` tags are stripped at the hook layer (edge processing) before data reaches the worker or database. Tag stripping is implemented in `src/utils/tag-stripping.ts`.

## Key Files

| File | Purpose |
|------|-------|
| `src/services/worker-service.ts` | Main worker entry point — Bun-managed Express daemon |
| `plugin/hooks/hooks.json` | All 6 lifecycle hook definitions |
| `src/services/sqlite/schema.sql` | Authoritative SQLite schema (tip state after all migrations) |
| `src/services/sqlite/migrations/runner.ts` | Migration runner — applied on every worker startup |
| `src/shared/paths.ts` | All runtime paths — the single source of truth for file locations |
| `src/shared/SettingsDefaultsManager.ts` | All 80+ `CLAUDE_MEM_*` env var keys + settings.json management |
| `scripts/build-hooks.js` | esbuild pipeline: TS → CJS bundles in `plugin/scripts/` |
| `src/server/runtime/ServerBetaService.ts` | Server-beta runtime (Postgres + BullMQ, port 37877) |
| `src/npx-cli/index.ts` | `npx claude-mem` CLI entry point |
| `src/services/context/ContextBuilder.ts` | Assembles memory context injected at SessionStart |
| `src/services/sync/ChromaSync.ts` | Vector embedding sync for semantic search |
| `plugin/scripts/bun-runner.js` | Ensures Bun is available, routes to *.cjs bundles |
| `plugin/scripts/version-check.js` | Setup hook — standalone, checks plugin version |

## Code Conventions

### TypeScript

- Strict mode, ES2022 target, ESNext modules
- Import paths use `.js` extensions (compiled module resolution)
- PascalCase for class files: `DatabaseManager.ts`, `SessionManager.ts`
- kebab-case for utility/helper files: `hook-constants.ts`, `tag-stripping.ts`
- All HTTP route groups are classes implementing a `RouteHandler` interface with a `register(app)` method
- Logger everywhere:
  ```typescript
  import { logger } from '../utils/logger.js';
  logger.debug('SYSTEM', message, metadata?);
  logger.info('SYSTEM', message, metadata?);
  logger.warn('SYSTEM', message, metadata?);
  logger.error('SYSTEM', message, metadata?);
  ```

### Exit Codes (Critical for Hook Correctness)

```
Exit 0  — Success or graceful shutdown
Exit 1  — Non-blocking error (stderr shown to user, session continues)
Exit 2  — Blocking error (stderr passed to Claude for processing)
```

Worker/hook errors exit with code 0 by default to prevent Windows Terminal tab accumulation. Only use exit 2 when you need Claude to receive and process the error.

### Database

- Fresh databases boot directly from `schema.sql`; existing databases reach the same state via `migrations/runner.ts`
- Migrations in `MigrationRunner.runAllMigrations()` are **append-only** — never modify existing migrations retroactively
- Observations use `UNIQUE(memory_session_id, content_hash)` for deduplication; inserts use `ON CONFLICT DO NOTHING`
- All tables include `created_at` (ISO text) + `created_at_epoch` (integer) columns

### Paths

**Never hardcode `~/.claude-mem` or any absolute paths.** All runtime paths must go through `src/shared/paths.ts`:

```typescript
import { DATA_DIR, DB_PATH, LOGS_DIR } from '../shared/paths.js';
```

This ensures `CLAUDE_MEM_DATA_DIR` overrides work correctly across all code paths.

### Settings / Configuration

All configuration lives in `~/.claude-mem/settings.json` (auto-created on first run). The canonical list of all `CLAUDE_MEM_*` keys is in `src/shared/SettingsDefaultsManager.ts`. When adding new config keys, add them there first.

Key env vars:
- `CLAUDE_MEM_DATA_DIR` — Override base data directory (multi-profile support)
- `CLAUDE_MEM_WORKER_PORT` — Override worker port (default: `37700 + uid % 100`)
- `CLAUDE_MEM_RUNTIME` — `local` (default) or `server-beta`
- `CLAUDE_MEM_PROVIDER` — `claude` | `gemini` | `openrouter`
- `CLAUDE_MEM_QUEUE_ENGINE` — `in-memory` (default) | `bullmq`

### Build Pipeline

1. `scripts/sync-plugin-manifests.js` — keeps version in sync across all `plugin.json` files
2. `scripts/build-hooks.js` — esbuild bundles `src/services/worker-service.ts` and other entry points → `plugin/scripts/*.cjs`; also strips hardcoded `__dirname`/`__filename`
3. `scripts/sync-marketplace.cjs` — copies `plugin/` to `~/.claude/plugins/marketplaces/thedotmack/`

**Never edit files in `plugin/scripts/*.cjs` directly.** They are esbuild outputs. Edit `src/` and rebuild.

### Multi-Profile Support

Isolate work vs. personal profiles by setting env vars in your shell:

```bash
export CLAUDE_MEM_DATA_DIR="$HOME/.claude-mem-work"
export CLAUDE_MEM_WORKER_PORT=37800   # if running two profiles as the same UID
```

All paths and ports derive from these two vars. Hooks, the npx CLI, OpenCode plugin, OpenClaw installer, and timeline-report skill all honor them.

## File Locations

| Location | Path |
|----------|------|
| Source | `<project-root>/src/` |
| Built Plugin | `<project-root>/plugin/` |
| Installed Plugin | `~/.claude/plugins/marketplaces/thedotmack/` |
| Database | `~/.claude-mem/claude-mem.db` |
| Chroma | `~/.claude-mem/chroma/` |
| Settings | `~/.claude-mem/settings.json` |
| Logs | `~/.claude-mem/logs/` |

## How AI Assistants Should Work in This Repo

1. **CLAUDE.md is auto-regeneratable.** Run `npm run claude-md:regenerate` for a fresh version from source, or `npm run claude-md:dry-run` to preview. Do not manually reformat this file — it will be overwritten.

2. **Two distinct runtimes — never confuse them:**
   - Local: `src/services/worker-service.ts` → `plugin/scripts/worker-service.cjs`. SQLite + in-process queue.
   - Server-beta: `src/server/runtime/ServerBetaService.ts` → `plugin/scripts/server-beta-service.cjs`. Postgres + BullMQ/Valkey. Activated by `CLAUDE_MEM_RUNTIME=server-beta`.
   - `src/storage/` (dual-backend abstraction) is separate from `src/services/sqlite/` (original local implementation).

3. **Build artifacts are esbuild outputs — never edit `plugin/scripts/*.cjs` directly.** Edit `src/` and run `npm run build-and-sync`.

4. **When adding new settings/configuration keys**, add them to `src/shared/SettingsDefaultsManager.ts` first. This is the canonical list of all `CLAUDE_MEM_*` keys.

5. **All runtime paths must go through `src/shared/paths.ts`.** Never hardcode `~/.claude-mem` or other absolute paths. This ensures `CLAUDE_MEM_DATA_DIR` overrides work correctly.

6. **When adding new hook behaviors**, update `plugin/hooks/hooks.json`. The hook format routes through `bun-runner.js` → `worker-service.cjs` with a subcommand argument (e.g., `hook claude-code observation`).

7. **Database schema changes** require two updates:
   - Add a new migration method to `MigrationRunner.runAllMigrations()` in `src/services/sqlite/migrations/runner.ts` (append-only, never modify existing migrations)
   - Update `src/services/sqlite/schema.sql` to reflect the new tip state

8. **Tests use Bun's built-in test runner** (`bun test`), not Jest or Vitest. Test files in `tests/` must import from `bun:test`. Run with `npm run test` or targeted subset commands.

9. **The viewer UI** (`src/ui/viewer/`) is a React 19 app compiled separately by `scripts/build-viewer.js`. It has its own `tsconfig.json` at `src/ui/viewer/tsconfig.json`. Type-check it with `npm run typecheck:viewer`.

10. **CHANGELOG.md is auto-generated** — never edit it manually. It is generated by `scripts/generate-changelog.js`.

11. **Worker HTTP routes** are registered as classes in `src/services/worker/http/routes/`. Each class implements `RouteHandler` and has a `register(app)` method.

12. **Exit codes matter for hooks.** Always exit 0 unless blocking behavior is needed (exit 2). Exit 1 shows error to user but continues; exit 2 passes stderr to Claude as an error for processing.

13. **Multi-platform support:** the codebase must work on Windows (see `.github/workflows/windows.yml`). Avoid Unix-only path assumptions; use `path.join()` not string concatenation.

14. **The `openclaw/` directory** is a separate sub-package with its own `package.json`. It installs claude-mem as a gateway plugin on OpenClaw servers. It is not part of the main build pipeline.

15. **When touching context injection**, the entry point is `src/services/context/ContextBuilder.ts`. Formatters live in `src/services/context/formatters/` (AgentFormatter, HumanFormatter).

## Privacy Tags

`<private>content</private>` — User-level privacy control. Content between these tags is stripped at the hook layer (edge processing) before it reaches the worker or database.

Implementation: `src/utils/tag-stripping.ts` — shared utilities used across the hook layer.

## Tech Stack

| Component | Technology |
|-----------|----------|
| Language | TypeScript (strict, ES2022, ESNext modules) |
| Runtime (worker) | Bun >= 1.0.0 |
| Runtime (CLI) | Node.js >= 20.0.0 |
| HTTP Framework | Express v5 |
| Build | esbuild (TS → CJS bundles); tsc (type declarations for dist/) |
| Database (local) | SQLite via `bun:sqlite`; 34+ migrations |
| Database (server-beta) | PostgreSQL 17 |
| Queue (local) | In-process SessionQueueProcessor |
| Queue (server-beta) | BullMQ + Valkey/Redis |
| Vector search | Chroma (via MCP manager + ChromaSync) |
| UI | React 19 + react-dom (built → `plugin/ui/viewer.html`) |
| AI providers | `@anthropic-ai/claude-agent-sdk`, GeminiProvider, OpenRouterProvider |
| MCP | `@modelcontextprotocol/sdk` |
| Auth | better-auth + `@better-auth/api-key` (server-beta) |
| Schema validation | zod v4 + zod-to-json-schema |
| Code parsing | tree-sitter (20+ language grammars) |
| Testing | Bun built-in test runner (153 test files) |
| CI/CD | GitHub Actions (npm-publish on tag, Windows build test) |
| Notifications | Telegram (`CLAUDE_MEM_TELEGRAM_*`), Discord |
| Documentation | Mintlify at https://docs.claude-mem.ai (auto-deploys on push to main) |
| License | Apache-2.0 |

## Pro Features Architecture

Claude-mem is designed with a clean separation between open-source core functionality and optional Pro features.

**Open-Source Core** (this repository):
- All local worker HTTP API endpoints (per-user port) remain fully open and accessible
- Pro features are headless — no proprietary UI elements in this codebase
- Pro integration points are minimal: settings for license keys, tunnel provisioning logic
- The architecture ensures Pro features extend rather than replace core functionality

**Pro Features** (external):
- Enhanced UI (Memory Stream) connects to the same local worker endpoints as the open viewer
- Access gated by license validation, not by modifying core endpoints
- Users without Pro licenses continue using the full open-source viewer UI without limitation

## Daily Maintenance

Run a daily version check across all package manifests and upgrade every dependency to its latest version — including major version bumps:

1. Check `package.json` (root) and all nested `package.json` files (e.g. `plugin/`, `openclaw/`) via `npm outdated`
2. Upgrade every package to `latest` (use `npx npm-check-updates -u && npm install`). Do not skip major bumps.
3. Run `npm audit fix` to resolve advisories
4. After upgrades, run `npm run build-and-sync` and verify the worker starts and tests pass
5. Fix any breakage caused by major bumps in the same change
6. Commit the updated `package.json` and `package-lock.json` files

## Bundled Skills

17 skills ship in `plugin/skills/`:

| Skill | SKILL.md | Purpose |
|-------|----------|---------|
| mem-search | `plugin/skills/mem-search/SKILL.md` | Search past observations via HTTP API |
| make-plan | `plugin/skills/make-plan/SKILL.md` | Create phased implementation plans with documentation discovery |
| do | `plugin/skills/do/SKILL.md` | Execute phased plans using subagents |
| timeline-report | `plugin/skills/timeline-report/SKILL.md` | Timeline/history reporting (includes worker port resolution) |
| babysit | `plugin/skills/babysit/SKILL.md` | PR monitoring |
| knowledge-agent | `plugin/skills/knowledge-agent/SKILL.md` | Knowledge corpus management |
| learn-codebase | `plugin/skills/learn-codebase/SKILL.md` | Codebase onboarding |
| + 10 more | `plugin/skills/*/SKILL.md` | Various task-specific skills |
