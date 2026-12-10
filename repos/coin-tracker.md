# coin-tracker — Coin Tracker

## Identity

| Field | Value |
|---|---|
| Dir | `projects/coin-tracker` |
| GitHub | https://github.com/mertparlak-zima/coin-tracker |
| Product | Coin Tracker — sandbox-only Binance Futures paper bot; Docker-first DDD + Clean Architecture (Hono API, PostgreSQL 19, BullMQ worker, Redis; layers `packages/{domain,application,contracts,shared,infrastructure}`) with React + Vite + shadcn/ui panel |
| Stack | TypeScript, React + Vite + shadcn/ui, Vitest, Cypress E2E, Hono, zod (contracts), BullMQ, Redis 8, Drizzle ORM (PostgreSQL 19), Docker, Node 24 |
| Default branch | `main` |
| Local state | clean |

## Entry documents

- [README](../projects/coin-tracker/README.md) — stack, quick start, and npm script index
- [AGENTS.md](../projects/coin-tracker/AGENTS.md) — code-first rules, PR VERSION +0.01, runner rules, independent acceptance
- [Documentation index](../projects/coin-tracker/docs/README.md) — overview, architecture diagram, and code path map
- [Architecture](../projects/coin-tracker/docs/architecture.md) and [ADR 0001](../projects/coin-tracker/docs/adr/0001-ddd-clean-architecture.md) — DDD + Clean Architecture layers, dependency rules, guards (#312)
- [Development setup](../projects/coin-tracker/docs/development.md) — local commands, PostgreSQL 19/Drizzle, test isolation, E2E harness, env, and versioning
- [Panel](../projects/coin-tracker/docs/panel.md) — React + shadcn/ui screens, SSE stream, FSD guards, and error mapping
- [Bot commands](../projects/coin-tracker/docs/bot-commands.md) — durable `POST /api/bot/commands` protocol and worker receipts
- [Session history](../projects/coin-tracker/docs/history.md) and [Export schema](../projects/coin-tracker/docs/export-schema.md) — history queries, PnL overview, and JSON/CSV export
- [VPS publishing](../projects/coin-tracker/docs/coolify.md) — Coolify 4-resource deployment (managed Postgres 19 + Redis 8, `api` and `worker` apps), watch paths, rollback; no backups (DB disposable)
- [GitHub roadmap resources](../projects/coin-tracker/docs/github/README.md) — generated milestone/issue map
- [Repo skills](../projects/coin-tracker/.agents/skills/README.md) — `coin-tracker-development` and `coin-tracker-domain` (general skills live in workspace root)
- [Workspace Cloudflare MCP runbook](../docs/cloudflare.md) — shared connection/tool checks; legacy Cloudflare resources decommissioned in #150 Phase A5
- CLAUDE.md in-repo is a pointer stub to AGENTS.md (single-source pattern)

## CI and runner

Workflow: `ci.yml` (typecheck/lint/format:check/check:source-lines/check:circular/check:folder-readmes/check:naming/check:version/test:run/build). Runner: `ct-docker-1`, label
`coin-tracker` (compliant), lifecycle **leave-running** (owner decision 2026-10-07 —
never quit Docker Desktop because of another repo's task). Image: `ct-ci-runner:latest` (standalone Ubuntu 24.04 with PostgreSQL 19 (PGDG), Redis, Xvfb & Chromium libs for headless Cypress; no apt `nodejs`/`npm`, `force-unsafe-io` + BuildKit apt cache mounts). Compose in-repo:
`infra/runner/compose.yml`; start via `scripts/start-ci-runner.ps1` (verifies labels).
2026-10-26: concurrency group + `pull_request: branches: [main]` added (the previously
zima-filed ci.yml fix is DONE); fork guard and exact label set unchanged.
2026-11-04: validation triggers updated to `pull_request: branches: [main]` +
`workflow_dispatch` (redundant post-merge `push` trigger removed per workspace policy).

## Workspace quirks

- Roadmap bootstrap pattern lives here: `scripts/github-roadmap.json` +
  `scripts/bootstrap-github.mjs` (labels/milestones/issues from JSON) — the reference for
  zima-new-repo scaffolding. The owner-authorized 2026-10-26 replacement roadmap contains
  M9 (foundation) and M10 (paper MVP/acceptance); old closed resources remain historical.

## Leader notes

- 2026-12-10 #166 Coolify clean install (PR #339): four Coolify resources — managed `postgres:19-alpine` and `redis:8.12.2-alpine`, `coin-tracker-api` (domain) and `coin-tracker-worker` (no domain) building the shared Dockerfile; per-app watch paths from `infra/compose/coolify-watch-paths.json` (guard test); DB URLs runtime-only and enforced in-app under `NODE_ENV=production`; memory limits api 2g / worker 4g as leak guards; runner image on Redis 8.12.2 (#305). Old app and volumes deleted; all four healthy, docs-only push deployed nothing. Live soak remains. Coolify MCP rules: [docs/coolify-mcp.md](../docs/coolify-mcp.md). `VERSION` `0.07 → 0.08`.
- 2026-12-09 #314 (PR #324): one shared multi-stage `infra/docker/Dockerfile` with compose `target:` stages (api/worker/dev/seed); cache-mounted `npm ci`, prod images drop dev deps and dangling workspace links. Requires Docker Engine 23+ (BuildKit default). Measured: cold build 68 s → 30.5 s; warm app-only edits ~59–73% of before (≤50% target not met: ~2.2 s fixed Compose/buildx overhead, accepted by owner). `VERSION` `0.04 → 0.05`.
- 2026-12-09 #284 (Faz F, closing #278): `docs/` trimmed to 14 kept files, repo skills merged into `coin-tracker-development` + `coin-tracker-domain`, general skill copies (`drizzle`, `cypress-*`) removed in favor of workspace root, dead scripts/trivial tests removed, ESLint comment/import-order rules added, and epic process exceptions ended (`VERSION` bump + `check:version` in CI + independent acceptance restored; `VERSION` `0.03 → 0.04`).

- 2026-12-02 v2 simplification (owner decision, epic [#278](https://github.com/mertparlak-zima/coin-tracker/issues/278), milestone M12): no Rust rewrite. Phases #279 (remove in-app password/auth; Cloudflare Access only), #280 (single PostgreSQL via Drizzle; worker SQLite journal/outbox removed; DB reset authorized, VPS unused meanwhile), #281 (single indicator library + live/replay parity, closed-candle entries by default, TP/SL modes, Order Blocks removed), #282 (`packages/core` + `apps/*`, compose watch), #283 (React + shadcn/ui panel, sidebar + URL routing; Gea removed from this repo), #284 (docs/skills reduced to short, code-first). During the epic: phase PRs to `main`, one independent review per phase; per-PR VERSION bump and independent acceptance suspended. #277 and UI issues #229–#234/#242 closed as superseded.

- 2026-12-08 DDD + Clean Architecture restructure ([#312](https://github.com/mertparlak-zima/coin-tracker/issues/312), PRs #313/#316/#317): layers `packages/{domain,application,contracts,shared,infrastructure}` + `tools/{research,seeds}`; apps split into `presentation/` + `container/` (composition only) + `main.ts` (entry points `dist/api/main.mjs`, `dist/worker/main.mjs`); HTTP schemas in `@coin-tracker/contracts` (zod); tests under `tests/{unit/<layer>/<context>,integration,contract}`. Guards: 400-line source limit, no cycles, folder READMEs (≤40 lines, valid non-self link), naming/role suffixes, per-layer ESLint. Dev/E2E seed is `npm run db:seed:local` (compose profile `fixtures`); the API no longer seeds. Behaviour verified byte-identical to pre-restructure main by differential review.

- 2026-12-04: PostgreSQL 19 everywhere ([#303](https://github.com/mertparlak-zima/coin-tracker/issues/303), PR #304) — compose/Coolify `postgres:19-alpine` (volume `postgres-data-19`, old volume not migrated) and runner image from PGDG; before this the runner had distro PostgreSQL 16. Runner image changes need build + `up -d --force-recreate runner` + `scripts/start-ci-runner.ps1` (the script alone does not rebuild); see the repo runner README. Same day: worker ownership is a schema-scoped PostgreSQL advisory lock (`sessions.epoch` dropped, PR #302); E2E lanes run in parallel (~2 min, PR #301).
- Fork-PR guard required on CI (self-hosted runner).
- Runner stays running; do not "helpfully" stop it when idle.
- 2026-11-15 Phase A5 decommission: owner authorized complete decommissioning of Cloudflare resources (Issue #150). Workers `coin-tracker-dev`, `coin-tracker-auth-dev`, remote D1 databases, and `coin-tracker.zimastack.com` route have been deleted. Platform runs 100% on local Docker (Hono API, BullMQ worker, Redis; API migrated to 16-table function-free PostgreSQL 17 + Drizzle ORM while worker retains `node:sqlite` WAL `SqliteJournal` in Issue #190).
- 2026-10-26 takeover: owner authorized implementation in sandbox/paper mode only; #116 was the first foundation slice. Current development and deployment gates live in the linked development guide; no paid upgrade or real trading is authorized.
- 2026-10-26 reset: owner cancelled the product; all 15 open issues closed `not_planned`
  and milestones M2/M3/M5/M6/M7/M8 closed (owner override of legacy read-only rule —
  decision: `.local-state/decisions/coin-tracker-reset-2026-10-26.md`). Replacement plan was finalized with two independent reviews; milestones M9/M10 and issues #115–#130 are published. No real Binance orders,
  application implementation or production deployment are authorized by this planning task.

Workspace router: [AGENTS.md](../AGENTS.md).
