# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Happy is a pnpm monorepo providing a mobile/web client for Claude Code & Codex. Key packages:

- **happy-server** — Fastify backend (port 3005 standalone)
- **happy-cli** (npm name: `happy`) — CLI wrapper for Claude Code/Codex
- **happy-app** — Expo React Native app (web on port 8081)
- **happy-wire** — shared Zod schemas (must build first; handled by postinstall)

### Running services

| Service | Command | Port |
|---------|---------|------|
| Server (standalone, no Docker) | `pnpm --filter happy-server standalone:dev` | 3005 |
| Web app | `EXPO_PUBLIC_HAPPY_SERVER_URL=http://localhost:3005 pnpm --filter happy-app web` | 8081 |
| CLI (local install) | `pnpm --filter happy cli:install` then `happy claude` | — |

### Testing & validation

| Package | Test | Typecheck |
|---------|------|-----------|
| happy-server | `pnpm --filter happy-server test` | `pnpm --filter happy-server build` |
| happy-cli | `pnpm --filter happy test` | (included in build step) |
| happy-app | `pnpm --filter happy-app test` | `pnpm --filter happy-app typecheck` |

### Non-obvious caveats

- The postinstall script (`scripts/postinstall.cjs`) applies patches to node_modules and builds `happy-wire`. If `happy-wire` types are stale, run `pnpm --filter @slopus/happy-wire build`.
- `happy-server standalone:dev` uses PGlite (embedded Postgres in-process). No Docker/PostgreSQL/Redis needed for local dev.
- The server `.env.dev` is pre-configured and checked into the repo — no secrets needed for standalone mode.
- CLI integration tests (`daemon.integration.test.ts`) require a running server and will fail without one; unit tests pass without it.
- One server test (`processImage.spec.ts`) fails due to a missing `__testdata__/image.jpg` fixture — this is a known pre-existing issue.
- `pnpm --filter happy test` first runs a full build (`tsc --noEmit && pkgroll`) then `vitest run`. This can take over 60s.
- The web app Metro bundler shows a warning about `@noble/hashes` subpath exports — this is cosmetic and does not affect functionality.
