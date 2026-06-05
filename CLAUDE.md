# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions.

## Architecture

**6 Lifecycle Hooks**: Setup → SessionStart → UserPromptSubmit → PreToolUse (Read) → PostToolUse → Stop

**Hooks** - Entries in `plugin/hooks/hooks.json` dispatch to the unified worker (`plugin/scripts/worker-service.cjs`, built from `src/services/worker-service.ts` via `scripts/build-hooks.js`) through `bun-runner.js`, invoking subcommands like `context`, `session-init`, `observation`, `file-context`, and `summarize`. The Setup-phase `version-check.js` is the only standalone hook script.

**Worker Service** (`src/services/worker-service.ts`) - Express API on the per-user worker port (default `37700 + (uid % 100)`, configurable via `CLAUDE_MEM_WORKER_PORT`), Bun-managed, handles AI processing asynchronously

**Database** (`src/services/sqlite/`) - SQLite3 at `~/.claude-mem/claude-mem.db`

**Search Skill** (`plugin/skills/mem-search/SKILL.md`) - HTTP API for searching past work, auto-invoked when users ask about history

**Planning Skill** (`plugin/skills/make-plan/SKILL.md`) - Orchestrator instructions for creating phased implementation plans with documentation discovery

**Execution Skill** (`plugin/skills/do/SKILL.md`) - Orchestrator instructions for executing phased plans using subagents

**Chroma** (`src/services/sync/ChromaSync.ts`) - Vector embeddings for semantic search

**Viewer UI** (`src/ui/viewer/`) - React interface served by the worker on its configured port (default `http://127.0.0.1:<worker-port>`), built to `plugin/ui/viewer.html`

## Technology Stack

- **Runtime**: Node.js >= 20.0.0, Bun >= 1.0.0 (worker service), TypeScript 6.x
- **UI**: React 19.x (viewer SPA)
- **AI/SDK**: `@anthropic-ai/claude-agent-sdk`, `@modelcontextprotocol/sdk`
- **HTTP**: Express 5.x
- **Storage**: SQLite3 (local), ChromaDB (vectors), PostgreSQL (server-beta)
- **Queue**: BullMQ + ioredis (server-beta), SQLite queue (local)
- **Auth**: better-auth (server-beta)
- **Validation**: Zod 4.x
- **Code Parsing**: Tree-sitter (18+ language grammars)
- **Build**: esbuild (hooks), Bun compile (binaries)

## Directory Structure

```
/
├── src/
│   ├── services/
│   │   ├── worker-service.ts       # Main Express daemon
│   │   ├── worker-spawner.ts       # Subprocess lifecycle
│   │   ├── worker/                 # Core worker logic
│   │   │   ├── SessionManager.ts
│   │   │   ├── ClaudeProvider.ts   # Anthropic SDK
│   │   │   ├── GeminiProvider.ts
│   │   │   ├── OpenRouterProvider.ts
│   │   │   ├── SearchManager.ts
│   │   │   ├── DatabaseManager.ts
│   │   │   ├── SSEBroadcaster.ts
│   │   │   ├── agents/             # Agent SDK integration
│   │   │   ├── http/routes/        # REST API route handlers
│   │   │   ├── knowledge/          # Knowledge graph, corpus
│   │   │   ├── search/             # Semantic search strategies
│   │   │   └── session/            # Generator lifecycle
│   │   ├── sqlite/                 # SQLite data access layer
│   │   │   ├── Database.ts
│   │   │   ├── Sessions.ts, Observations.ts, Summaries.ts
│   │   │   ├── SessionSearch.ts    # Full-text search
│   │   │   └── migrations/
│   │   ├── server/                 # Server-beta (multi-tenant)
│   │   │   ├── generation/         # Observation pipeline
│   │   │   ├── queue/              # BullMQ + SQLite engines
│   │   │   ├── mcp/                # MCP tool/resource registration
│   │   │   ├── auth/               # API key + BetterAuth
│   │   │   └── runtime/            # Team/project scope
│   │   ├── infrastructure/
│   │   │   ├── ProcessManager.ts   # PID files, daemon spawning
│   │   │   ├── HealthMonitor.ts    # Port checks, graceful shutdown
│   │   │   ├── WorktreeAdoption.ts # Git worktree support
│   │   │   └── GracefulShutdown.ts # 7-step shutdown sequence
│   │   ├── transcripts/            # IDE transcript parsing
│   │   │   ├── watcher.ts          # File system monitor
│   │   │   └── processor.ts        # JSON-L extraction
│   │   ├── sync/
│   │   │   ├── ChromaSync.ts       # Vector embedding sync
│   │   │   └── ChromaMcpManager.ts # MCP process management
│   │   └── integrations/           # IDE-specific installers
│   │       ├── CursorHooksInstaller.ts
│   │       ├── WindsurfHooksInstaller.ts
│   │       ├── GeminiCliHooksInstaller.ts
│   │       ├── OpenClawInstaller.ts
│   │       └── CodexCliInstaller.ts
│   ├── cli/                        # Hook command layer
│   │   ├── hook-command.ts         # Orchestrator (graceful degradation)
│   │   ├── adapters/               # IDE output format parsers
│   │   └── handlers/               # Hook event processors
│   │       ├── context.ts          # SessionStart → context injection
│   │       ├── session-init.ts     # UserPromptSubmit → session setup
│   │       ├── observation.ts      # PostToolUse → capture
│   │       └── summarize.ts        # Stop → summary generation
│   ├── shared/
│   │   ├── SettingsDefaultsManager.ts  # 80+ env var defaults
│   │   ├── EnvManager.ts
│   │   ├── paths.ts                # Cross-platform path management
│   │   ├── hook-constants.ts       # Hook timeouts and matchers
│   │   ├── worker-utils.ts         # Port/host resolution
│   │   └── spawn.ts                # Safe subprocess spawning
│   ├── storage/
│   │   ├── sqlite/                 # Local SQLite schema/queries
│   │   └── postgres/               # Server-beta PostgreSQL schema
│   ├── ui/viewer/                  # React viewer SPA
│   │   ├── App.tsx
│   │   ├── hooks/                  # SSE, settings, pagination
│   │   ├── components/
│   │   └── utils/                  # Data formatting, API calls
│   ├── utils/
│   │   └── tag-stripping.ts        # <private> tag removal
│   └── npx-cli/                    # `claude-mem` NPM CLI
│       ├── index.ts
│       └── commands/               # install, uninstall, start, search
├── plugin/                         # Claude Code plugin (distributed)
│   ├── hooks/hooks.json            # Hook event definitions
│   ├── scripts/                    # Compiled hook runners
│   │   ├── worker-service.cjs
│   │   ├── bun-runner.js
│   │   ├── version-check.js
│   │   └── mcp-server.cjs
│   ├── skills/                     # 17 custom subagent skills (see below)
│   ├── modes/                      # Localized LLM behavior configs
│   │   ├── code.json + 30 language variants
│   │   ├── law-study.json
│   │   └── email-investigation.json
│   └── ui/
│       ├── viewer.html             # SPA entry point
│       └── viewer-bundle.js        # React app bundle
├── openclaw/                       # OpenClaw gateway plugin
├── scripts/                        # Build/maintenance scripts
├── tests/                          # 153+ test files
├── docs/                           # Architecture docs + public MDX
│   └── public/                     # Mintlify MDX source
├── docker/                         # Docker deployment configs
├── install/                        # Installation scripts
└── evals/                          # SWE-Bench evaluation harness
```

## Skills (17 total)

| Skill | SKILL.md location | Purpose |
|---|---|---|
| `mem-search` | `plugin/skills/mem-search/` | Semantic memory search (auto-invoked) |
| `make-plan` | `plugin/skills/make-plan/` | Phased implementation planning |
| `do` | `plugin/skills/do/` | Execute phased plans via subagents |
| `learn-codebase` | `plugin/skills/learn-codebase/` | Codebase indexing |
| `smart-explore` | `plugin/skills/smart-explore/` | Smart discovery (benchmarked) |
| `timeline-report` | `plugin/skills/timeline-report/` | Narrative timeline generation |
| `knowledge-agent` | `plugin/skills/knowledge-agent/` | Dynamic knowledge graph |
| `pathfinder` | `plugin/skills/pathfinder/` | Dependency graph analysis |
| `oh-my-issues` | `plugin/skills/oh-my-issues/` | Root-cause issue clustering |
| `weekly-digests` | `plugin/skills/weekly-digests/` | Serial timeline narratives |
| `design-is` | `plugin/skills/design-is/` | Dieter Rams design audits |
| `wowerpoint` | `plugin/skills/wowerpoint/` | NotebookLM-style slide decks |
| `version-bump` | `plugin/skills/version-bump/` | Changelog generation |
| `how-it-works` | `plugin/skills/how-it-works/` | Interactive onboarding |
| `babysit` | `plugin/skills/babysit/` | PR monitoring until merge-ready |

## Build Commands

```bash
npm run build                 # Build hooks via esbuild
npm run build:binaries        # Compile worker binary (Bun)
npm run build-and-sync        # Build, sync to marketplace, restart worker
npm run sync-marketplace      # Sync plugin to installed location only
npm run dev                   # Build and sync (alias)
```

## Worker Management

```bash
npm run worker:start          # Start worker daemon
npm run worker:stop           # Stop worker daemon
npm run worker:restart        # Restart worker daemon
npm run worker:status         # Check daemon status
npm run worker:logs           # View worker logs
npm run worker:tail           # Tail worker logs live
```

## Testing

```bash
npm test                      # Run all tests (Bun test runner)
npm run test:sqlite           # Database layer tests
npm run test:agents           # Agent integration tests
npm run test:search           # Search strategy tests
npm run test:context          # Token calculation tests
npm run test:infra            # Process management tests
npm run test:server           # Server-beta route tests
npm run e2e:server-beta:docker # E2E in Docker
npm run typecheck             # TypeScript validation (no emit)
```

Tests live in `/tests/` and mirror the `src/` structure: `tests/sqlite/`, `tests/worker/`, `tests/server/`, `tests/cli/`, `tests/context/`, `tests/infrastructure/`, `tests/integration/`, `tests/shared/`, `tests/services/`.

## Code Quality

```bash
npm run typecheck             # TypeScript validation
npm run strip-comments        # Remove comments from source
npm run strip-comments:check  # Check for comments (CI)
npm run strip-comments:dry-run # Preview what would be stripped
```

## Worker HTTP API

**Session lifecycle:**
- `POST /api/sessions/init` — Initialize session
- `POST /api/sessions/observations` — Record observation
- `POST /api/sessions/summarize` — Generate summary
- `POST /api/sessions/complete` — Close session
- `GET /api/sessions/status` — Session status by Claude ID

**Search & context:**
- `GET /api/search` — Unified search
- `GET /api/timeline` — Session timeline
- `GET /api/context/inject` — Context for system prompt
- `GET /api/context/preview` — UI context preview
- `GET /api/context/semantic` — Semantic injection
- `GET /api/decisions` — Decision timeline
- `GET /api/changes` — File change history
- `GET /api/search/observations|sessions|prompts`
- `GET /api/search/by-concept|by-file|by-type`

**Data:**
- `GET /api/observations`, `/api/summaries`, `/api/prompts`
- `GET /api/observation/:id`
- `POST /api/observations/batch`

**Knowledge corpus:**
- `POST /api/corpus` — Build corpus
- `GET /api/corpus` — List corpora
- `GET /api/corpus/:name` — Get corpus
- `POST /api/corpus/:name/query` — Vector search
- `POST /api/corpus/:name/rebuild|prime|reprime`
- `DELETE /api/corpus/:name`

**Settings & control:**
- `GET/POST /api/settings`
- `GET /api/mcp/status`, `POST /api/mcp/toggle`
- `GET /api/branch/status`, `POST /api/branch/switch|update`
- `GET /api/logs`, `POST /api/logs/clear`
- `GET /health` — Health check
- `GET /` — Viewer SPA
- `GET /stream` — SSE observation feed

## Storage Schema

**SQLite (`~/.claude-mem/claude-mem.db`):**
- `sdk_sessions` — Session lifecycle (`content_session_id`, `memory_session_id`, `status`)
- `observations` — Tool usage (`memory_session_id`, `type`, `title`, `narrative`, `content_hash`)
- `session_summaries` — AI summaries (`request`, `learned`, `completed`)
- `user_prompts` — Prompt history
- `pending_messages` — Per-session observation queue
- `observation_feedback` — Signal tracking

**ChromaDB (`~/.claude-mem/chroma/`):**
- Vector embeddings per observation (narrative + facts)
- Accessed via `chroma-mcp` stdio subprocess

**PostgreSQL (server-beta only):**
- `server_sessions`, `observations`, `generation_jobs`, `teams`, `projects`

## Key Architectural Patterns

**Two session IDs:** `contentSessionId` (Claude Code) ↔ `memorySessionId` (SDK Agent). See `docs/SESSION_ID_ARCHITECTURE.md`.

**Graceful degradation:** Transport errors → exit 0 (non-blocking). Client bugs → exit 2 (blocking, fed to Claude). Worker/hook errors always exit 0 to prevent Windows Terminal tab accumulation.

**Deduplication:** `SHA256(session_id + title + narrative)[:16]` → `content_hash`

**Pending queue:** In-memory + SQLite-backed observation queue with retry logic per session

**Generator restart loop:** 1s → 2s → 4s backoff (max 3 restarts)

**Tier routing:** claude-haiku-4-5 for simple tasks, claude-3-5-sonnet for complex

**Semantic injection:** Cached (60s) observation context prepended to system prompt

## Privacy Tags

`<private>content</private>` — User-level privacy control. Tag stripping happens at the hook layer (edge processing) before data reaches the worker or database. See `src/utils/tag-stripping.ts`.

## LLM Providers

Configured via `CLAUDE_MEM_PROVIDER` (default: `claude`):
- `claude` — Anthropic SDK (`src/services/worker/ClaudeProvider.ts`)
- `gemini` — Google Gemini API (`src/services/worker/GeminiProvider.ts`)
- `openrouter` — OpenRouter aggregator (`src/services/worker/OpenRouterProvider.ts`)

Default model: `CLAUDE_MEM_MODEL=claude-haiku-4-5-20251001`

## Configuration

Settings are managed in `~/.claude-mem/settings.json`. Auto-created with defaults on first run. See `src/shared/SettingsDefaultsManager.ts` for 80+ configurable defaults.

Key environment variables:
- `CLAUDE_MEM_DATA_DIR` — Override data directory (all paths derive from this)
- `CLAUDE_MEM_WORKER_PORT` — Override worker port (default: `37700 + uid%100`)
- `CLAUDE_MEM_MODEL` — LLM model for summarization
- `CLAUDE_MEM_PROVIDER` — LLM provider (`claude`|`gemini`|`openrouter`)
- `CLAUDE_MEM_CONTEXT_OBSERVATIONS` — Observations injected per session (default: 50)
- `CLAUDE_MEM_CHROMA_*` — Vector DB config
- `CLAUDE_MEM_REDIS_*` — BullMQ backend config
- `CLAUDE_MEM_TRANSCRIPTS_*` — IDE transcript watcher config

## Multi-account

Claude-mem supports multiple isolated profiles via environment variables:

```bash
# Switch profiles per shell
export CLAUDE_MEM_DATA_DIR="$HOME/.claude-mem-work"

# Fixed port for same-UID profiles
export CLAUDE_MEM_WORKER_PORT=37800
```

All hooks, the npx-cli, OpenCode plugin, OpenClaw installer, and timeline-report skill honor these env vars. See `src/shared/SettingsDefaultsManager.ts` for canonical defaults and `plugin/skills/timeline-report/SKILL.md` for the port-resolution shell snippet.

## File Locations

- **Source**: `<project-root>/src/`
- **Built Plugin**: `<project-root>/plugin/`
- **Installed Plugin**: `~/.claude/plugins/marketplaces/thedotmack/`
- **Database**: `~/.claude-mem/claude-mem.db`
- **Chroma**: `~/.claude-mem/chroma/`
- **Settings**: `~/.claude-mem/settings.json`
- **Logs**: `~/.claude-mem/logs/`

## Exit Code Strategy

- **Exit 0**: Success or graceful shutdown (Windows Terminal closes tabs)
- **Exit 1**: Non-blocking error (stderr shown to user, continues)
- **Exit 2**: Blocking error (stderr fed to Claude for processing)

**Philosophy**: Worker/hook errors exit 0 to prevent Windows Terminal tab accumulation. The wrapper/plugin layer handles restart logic. ERROR-level logging is maintained for diagnostics.

## Multi-IDE Support

Hooks install and transcript watchers exist for:
- **Claude Code** (native, `plugin/hooks/`)
- **Cursor** (`src/services/integrations/CursorHooksInstaller.ts`)
- **Windsurf** (`src/services/integrations/WindsurfHooksInstaller.ts`)
- **Gemini CLI** (`src/services/integrations/GeminiCliHooksInstaller.ts`)
- **Codex Editor** (`src/services/integrations/CodexCliInstaller.ts`)
- **OpenClaw** (`src/services/integrations/OpenClawInstaller.ts`, `/openclaw/`)

## Requirements

- **Bun** (all platforms — auto-installed if missing)
- **uv** (all platforms — auto-installed if missing, provides Python for Chroma)
- Node.js >= 20.0.0

## Documentation

**Public Docs**: https://docs.claude-mem.ai (Mintlify)
**Source**: `docs/public/` — MDX files, edit `docs.json` for navigation
**Key internal docs**: `docs/architecture-overview.md`, `docs/api.md`, `docs/SESSION_ID_ARCHITECTURE.md`
**Deploy**: Auto-deploys from GitHub on push to main

## CI/CD

GitHub Actions in `.github/workflows/`:
- `claude.yml` — Claude Code agent on PR comments
- `npm-publish.yml` — Release to NPM
- `windows.yml` — Windows compatibility tests
- `deploy-install-scripts.yml` — Install script deployment
- `convert-feature-requests.yml` — Issue automation
- `summary.yml` — Release summary generation

## Release & Changelog

```bash
npm run changelog:generate    # Generate CHANGELOG.md (do not edit manually)
npm run release               # Patch release
npm run release:minor         # Minor release
npm run release:major         # Major release
npm run translate-readme      # Generate i18n READMEs (30+ languages)
```

The changelog is auto-generated — never edit it directly.

## Pro Features Architecture

**Open-Source Core** (this repository):
- All local worker HTTP API endpoints remain fully open and accessible
- Pro features are headless — no proprietary UI elements in this codebase
- Pro integration points are minimal: settings for license keys, tunnel provisioning logic

**Pro Features** (external):
- Enhanced UI (Memory Stream) connects to the same local worker endpoints
- Additional filtering, timeline scrubbing, and search tools
- Access gated by license validation, not by modifying core endpoints
- Users without Pro continue using the full open-source viewer without limitation

## Daily Maintenance

Run a daily version check across all package manifests and upgrade every dependency to its latest version — including major version bumps. Staying on the latest is the goal; do not skip majors.

- Check `package.json` (root), `plugin/package.json`, and `openclaw/package.json` for outdated dependencies via `npm outdated`.
- Upgrade every package to `latest` (use `npm install <pkg>@latest` for each, or `npx npm-check-updates -u && npm install`). Bump majors too.
- Run `npm audit fix` to resolve advisories.
- After upgrades, run `npm run build-and-sync` and verify the worker starts and tests pass. Fix any breakage caused by major bumps in the same change.
- Commit the updated `package.json` and `package-lock.json` files.
