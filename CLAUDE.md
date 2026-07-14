# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Happy is

Happy is a mobile, web, and desktop client for **Claude Code** and **Codex**, plus the CLI that
wraps them, all end-to-end encrypted. On your machine you run `happy claude` / `happy codex`
instead of `claude` / `codex`; the session can then be controlled remotely from the phone/web/desktop
app. The server only ever sees ciphertext — encryption keys never leave the user's devices.

## Monorepo layout

This is a **pnpm workspace** monorepo (`pnpm-workspace.yaml`). Use `pnpm` only — never `npm` or `yarn`,
even though a few package READMEs still show `yarn` commands.

| Package | npm name | What it is |
|---|---|---|
| `packages/happy-cli` | `happy` | The `happy` CLI + background daemon that wraps Claude Code / Codex. Published to npm. |
| `packages/happy-app` | `happy-app` | Expo (React Native) client: iOS, Android, web, and macOS desktop (Tauri). |
| `packages/happy-agent` | `happy-agent` | Headless CLI that only *controls* agents remotely (list/spawn/send/monitor/stop). |
| `packages/happy-server` | `happy-server` | Fastify + Prisma backend for encrypted sync. |
| `packages/happy-wire` | `@slopus/happy-wire` | Shared Zod schemas + wire types. The single source of truth for the protocol; all other packages depend on it. |
| `packages/happy-app-logs` | `happy-app-logs` | Dev-only HTTP receiver for the mobile app's remote console logs. |
| `packages/codium` | `codium` | Electron desktop app (experimental). |

**Read the package-local `CLAUDE.md` before working inside a package** — they carry the detailed,
authoritative conventions and override anything general here:
- `packages/happy-cli/CLAUDE.md` and `packages/happy-cli/src/daemon/CLAUDE.md`
- `packages/happy-app/CLAUDE.md`
- `packages/happy-server/CLAUDE.md`

`docs/` documents the internals (protocol, sync, encryption, backend/CLI architecture, deployment).
Start at `docs/README.md`.

## Architecture big picture

The whole system is a set of clients that never trust the server with plaintext:

- **happy-cli** runs on the developer's machine. It spawns Claude Code / Codex (via the
  `@anthropic-ai/claude-code` SDK or a PTY), and a long-lived **daemon** keeps sessions alive and
  reachable. State lives under `~/.happy/` (auth key, sessions, logs); `HAPPY_HOME_DIR` overrides it.
- **happy-server** stores and relays sessions/messages/machine state as opaque encrypted blobs. It's
  Fastify 5 + Prisma/PostgreSQL, with Redis for cross-process pub/sub (Socket.IO in a multi-replica
  setup) and S3/MinIO for files. It is designed to be **idempotent** — clients retry automatically.
- **happy-app / happy-agent** connect over Socket.IO, decrypt locally, and drive the session remotely.
- **happy-wire** is the shared contract. Every message on the wire is an encrypted envelope
  (`content: { t: 'encrypted', c: <base64> }`) carrying a versioned, `seq`-ordered update. There are
  two decrypted payload formats — a **legacy** `role: 'user' | 'agent'` shape and the **modern
  session protocol** (`role: 'session'` wrapping a `SessionEnvelope` event stream). Both are defined,
  validated, and versioned in `happy-wire`; treat discriminator (`t`) values as protocol API and prefer
  additive changes. See `packages/happy-wire/README.md` and `docs/protocol.md` / `docs/session-protocol.md`.

Sync uses optimistic concurrency: encrypted values are version-tracked (`{ version, value }`) and
updates carry a monotonically increasing `seq`. Because the server is untrusted, all merge/decrypt
logic lives in the clients (`packages/happy-app/sources/sync/`).

## Common commands

There is **no repo-wide build/test/lint** — each package has its own scripts, driven via
`pnpm --filter <name> <script>`. `typecheck` (`tsc --noEmit`) is the primary correctness gate; there
is no repo-wide linter. See the `/dev` skill (`.agents/skills/dev/SKILL.md`) for the fuller guide.

**First-time setup**
```bash
pnpm install                       # installs deps for every package (hoisted to repo root)
pnpm --filter happy cli:install    # builds happy-cli and links it as the global `happy` binary + restarts daemon
```

**happy-cli** (`pnpm --filter happy …`)
```bash
pnpm --filter happy typecheck
pnpm --filter happy build          # rm -rf dist && tsc --noEmit && pkgroll
pnpm --filter happy test           # build THEN vitest run (build is required — tests spawn the built binary)
pnpm --filter happy exec vitest run src/path/to/file.test.ts   # single test file
pnpm --filter happy exec vitest run --project unit             # fast unit-only pass
pnpm --filter happy cli:install    # rebuild + relink + restart daemon (your dev loop)
```
Integration tests hit real APIs and are flaky — run on demand, never as a gate.

**happy-server** (`pnpm --filter happy-server …`)
```bash
pnpm --filter happy-server standalone:dev   # localhost:3005 with embedded PGlite — no Docker/Postgres/Redis
pnpm --filter happy-server test             # vitest run
pnpm --filter happy-server build            # tsc --noEmit
pnpm --filter happy-server generate         # regenerate Prisma client (do NOT create migrations — humans only)
```

**happy-app** (`pnpm --filter happy-app …`)
```bash
pnpm --filter happy-app start        # Expo Metro bundler
pnpm --filter happy-app ios:dev      # iOS simulator (development variant); also android:dev
pnpm --filter happy-app web          # web build
pnpm --filter happy-app tauri:dev    # macOS desktop app
pnpm --filter happy-app test         # vitest
pnpm --filter happy-app typecheck    # run after every change
```
Three coexisting variants: `development` (`com.slopus.happy.dev`), `preview` (`com.slopus.happy.preview`),
`production` (`com.ex3ndr.happy`).

**Point a client at a local server:** `HAPPY_SERVER_URL=http://localhost:3005` for the CLI,
`EXPO_PUBLIC_HAPPY_SERVER_URL=http://localhost:3005` for the app.

**Isolated dev environments:** `pnpm env:new` / `env:use` / `env:cli` / `env:server` / `env:web`
create sandboxes under `environments/data/` with their own `HAPPY_HOME_DIR` / `HAPPY_SERVER_URL` and a
copied fixture project. See `docs/dev-environments.md`.

## Cross-cutting conventions

- **pnpm only.** Node >= 20. Deps are hoisted to the repo root; `packages/*/node_modules` is mostly empty
  and resolution walks up. Workspace deps (`@slopus/happy-wire: workspace:*`) are picked up live.
- **`@/` import alias** everywhere maps to that package's source root (`src/` for CLI/wire/agent,
  `sources/` for app/server). Always use it; keep **all imports at the top of the file** (never mid-code).
- **Strict TypeScript, minimal classes.** Prefer functional/declarative code and explicit signatures.
  Don't add backward-compatibility shims unless explicitly asked.
- **Tests use Vitest and make real calls — no mocking.** Test-file naming differs by package: `.test.ts`
  in happy-cli/app/wire/agent, **`.spec.ts`** in happy-server.
- **Indentation is 4 spaces** in happy-app and happy-server (see their CLAUDE.md).
- **happy-wire is the protocol source of truth.** On a clean checkout it must build before dependents can
  typecheck. Changing wire schemas is a protocol change — additive only, document it, and coordinate a
  version bump.

Package-specific rules that are easy to miss (all detailed in the package CLAUDE.md files):
- **happy-app:** every user-visible string goes through `t(...)` from `@/text` and must be added to **all**
  language files; use Unistyles (`StyleSheet.create` from `react-native-unistyles`), never React Native's
  `Alert` (use `@/modal`), wrap `useHappyAction` around async actions, use expo-router (not react-navigation).
- **happy-server:** never write migrations yourself; wrap DB work in `inTx`; emit events via `afterTx`, not
  directly; design endpoints to be idempotent.
- **happy-cli:** the build step is not optional — the daemon spawns the *built* binary, so never add a
  tsx-based `dev`/`cli` script that would desync it.

## Skills

This repo ships Claude Code skills under `.claude/skills/` and `.agents/skills/`. Prefer them for
common workflows:
- `/dev` — local build/install/test/run guide for every package.
- `/release` — the **only** supported way to publish (npm, tags, GitHub releases, smoke check). Never
  publish by hand and never reintroduce `release-it`.
- `/maintain` — issue/PR triage and GitHub project-board upkeep (shows exact text and asks before posting).
- `/metrics-graphana`, `/terminal-emulator`, `/agent-browser`, `/control-flow` — infra, TUI testing,
  browser automation, and flow-diagramming helpers.

## Contributing / PRs

From `docs/CONTRIBUTING.md`: keep each PR focused (one fix/feature), lead with a one-paragraph summary,
and **show proof it works end-to-end** (video/screenshots/logs — passing unit tests is not enough).
Changes to the sync engine, RPC protocol, encryption, or server need a design discussion first.
Automated Codex reviews run on every PR — resolve those before requesting human review.
