# AGENTS.md — zima workspace router

zima is the meta-repo that manages this workspace (`C:\Users\mertp\Desktop\projects`) as a
virtual monorepo. zima holds the rules, the manifest (`repos.json`), docs, skills and scripts.
Every repository under `projects/` is an INDEPENDENT git boundary with its own structure,
history, CI and rules. zima provides surface-level oversight only.

## Startup protocol

0. Read pending decisions in `.local-state/parked/` and surface them. Resume dependent
   work only after an explicit answer; independent work may continue. Preserve resolved
   decisions in `.local-state/decisions/` before removing their pending files.
1. Read this file fully.
2. If target is unknown, read `repos/` cards or run `powershell -File scripts/zima.ps1
   status -q`.
3. Read the target repo's card: `repos/<name>.md`. A manifest member marked `deferred`
   is metadata only: stop target operations, leave its source/runner untouched and
   respect its recorded reason. Bulk commands skip it; it is absent from the workspace.
4. Run `powershell -File scripts/zima.ps1 issues -R <name>` and read the newest status
   comment of the relevant issues — that is "where we left off".
5. Member repos are clone-on-demand: an absent (or empty) member directory is a VALID
   state, not workspace breakage — verify/status report it as info and zima commits stay
   possible. Clone the target repo with `zima.ps1 clone <name>` when work on it starts.
   EXCEPTION: if the card/manifest says `local_state: irreplaceable`, NEVER auto-clone —
   a missing directory means lost irreplaceable local state; STOP and notify the user.
6. Read the repo's own AGENTS.md / README / skills through the card's links. They are NOT
   auto-loaded from a zima-root session. Record which rule files you read (rules-read
   record) in the task log. Do not start implementation before reading them.
7. Repo-local rules win over zima for project-specific work — EXCEPT the never-loosened
   set: secrets handling, chain of command, one-way Telegram, git boundaries (never treat
   `projects/` as one repo; run git only at the verified repo root), local Docker CI runners
   only (GitHub-hosted CI and `no-ci` exemptions are forbidden; every repo runs CI on its
   own local self-hosted Docker runner), evidence retention,
   review-tier minimums, issue standard (legacy issues are read-only; `gh` writes are
   leader-only, except an independent PR reviewer posting its own findings once as a
   `<!-- zima:review -->` PR comment (decision 2026-12-04) and a worker/fix agent posting
   its final report once as a `<!-- zima:report -->` comment on its named target
   (decision 2026-12-06); issue operations (open, close, comment) and PR creation are automated
   without user approval prompts). Member adoption follows the [workspace record](docs/workspace.md); deferred members
   keep their existing rules/location until a separate authorized transition.
8. Scope all content searches under `projects/<repo>/`. Root-wide searches only for
   cross-repo questions (the `.ignore` whitelist makes source searchable; sensitive paths
   are excluded).

## Chain of command: subagent → leader → user

A subagent NEVER contacts the user directly — through any channel, Telegram included.
It reports to the leader; the leader asks the user and carries the decision back. Only the
leader sends Telegram notifications. Every subagent prompt must include the verbatim
preamble from `.agents/skills/zima-leader/references/preamble.md`.

## Skill index (read the SKILL.md fully before the matching task)

| Skill | Path | Read before |
|---|---|---|
| zima-leader | `.agents/skills/zima-leader/SKILL.md` | spawning any subagent; assigning review tiers; cross-repo tasks |
| zima-sync | `.agents/skills/zima-sync/SKILL.md` | manifest edits, sync/update operations, adding repos |
| zima-new-repo | `.agents/skills/zima-new-repo/SKILL.md` | onboarding a new repo into zima |
| modern-web-guidance | `.agents/skills/modern-web-guidance/SKILL.md` | web-facing (panel/UI) implementation, analysis or review; using the guidance CLI |
| drizzle | `.agents/skills/drizzle/SKILL.md` | reading/editing Drizzle ORM schemas/queries, `drizzle.config.ts`, or running `drizzle-kit` migrations |
| cypress-author | `.agents/skills/cypress-author/SKILL.md` | authoring, updating, fixing or reviewing Cypress E2E/Component tests (`cypress-docs`, `cypress-explain`, `cypress-tap` also under `.agents/skills/`) |
| shadcn | `.agents/skills/shadcn/SKILL.md` | building or reviewing shadcn/ui (React + Tailwind v4 + Radix) UI, e.g. coin-tracker's new panel; official skill from `shadcn-ui/ui`, pinned by the root `skills-lock.json` |
| opencode-cli | `.agents/skills/opencode-cli/SKILL.md` | delegating subagent roles to the local `opencode` CLI (`zai-coding-plan/glm-5.3` / `glm-5.3-flash`) to save primary quota |

Docs referenced by the router instead of skills: Telegram → `docs/telegram/NOTIFICATIONS.md`
(before sending ANY notification); runners → `docs/runners.md` (before any runner action);
issues → `docs/issues.md` (before creating/commenting/closing any issue); Codex context,
quota and handoff → [docs/codex-context-and-limits.md](docs/codex-context-and-limits.md)
(when tracking these metrics or preparing a limit-driven handoff); physical test
phone → `docs/devices.md` (before any device/adb operation); Cloudflare/MCP →
[docs/cloudflare.md](docs/cloudflare.md) (before Cloudflare account, Worker/D1 or deploy operations;
verify actual session tools/account access, not just saved configuration); web service
exposure → [docs/web-services.md](docs/web-services.md) (proxied Cloudflare A record + Coolify
HTTPS domain; before opening any service to the internet); Coolify MCP → [docs/coolify-mcp.md](docs/coolify-mcp.md)
(reads free; changes need the owner's yes on a listed batch); VPS security/maintenance → [docs/vps/README.md](docs/vps/README.md).

## Telegram notifications — one-way only

Never send Telegram notifications unless the user explicitly requests it in the
active chat (e.g. "telegram bildirimi gönder"). When authorized, only the leader
sends outbound messages with `scripts/telegram-notify.mjs`, reading the ignored
root `.env`. No Telegram MCP server, listener, broker, session routing or
reply handling is used. Ask questions in the active conversation. For unattended blocked
work, retain a park file in `.local-state/parked/`.
Usage and message format: `docs/telegram/NOTIFICATIONS.md`.

## CI runners — summary

All member Docker CI runners use measured, bounded RAM-backed storage for disposable
test/runtime temporary data. Persistent workspaces, evidence and physical-durability
fixtures remain on disk. Before adoption or runner changes, follow the compatibility,
capacity and per-repo rollout gates in [runner policy](docs/runners.md#ram-backed-runtime-temporary-storage).

Every repository in the workspace (existing and newly onboarded) MUST have CI workflows
configured to run on its own local self-hosted Docker runner (`<repo>-docker-N`, label =
repo slug; labels are ROUTING, not isolation — isolation comes from per-repo registration)
on the shared local Docker engine. GitHub-hosted runners (`ubuntu-latest`, `windows-*`,
`macos-*`, etc.) and `no-ci` exemptions are FORBIDDEN; inherited upstream workflows in forks
must be migrated to the repo's local self-hosted Docker runner during onboarding.
Validation CI workflows trigger on `pull_request` (default branch, with fork guard) +
`workflow_dispatch` only — do NOT run duplicate post-merge `push` validation on the default
branch (all active validation repos migrated 2026-11-05; `drive-trace` exempt by its
test-protected layered dedupe model). Direct pushes to a default branch get NO CI — use
PRs or a manual `workflow_dispatch` run.
NEVER stop/restart another repo's runner and NEVER quit/restart Docker Desktop without
`zima.ps1 locks list` clean + user approval. Policy and sequences: `docs/runners.md`.

## Workspace rules

- Disk layout: active work data (Docker engine, temp roots, caches, toolchains, build
  outputs) lives on the `E:` SSD under `E:\dev`; never place it on `D:` (HDD, cold archives
  only). See [disk layout](docs/workspace.md#disk-layout).
- Agent temp files live in `.agent-tmp/<task>/` inside the relevant project dir; never in
  AppData; never committed; cleaned task-scoped. PARKED decision files live in
  `.local-state/parked/` (durable — temp cleanup must never touch them).
- No precautionary archives/backups of temp build outputs unless explicitly asked
  (decision 2026-10); permanent acceptance evidence is exempt and never deleted.
- Automation-first (decision 2026-10-18): do yourself what you can do via tooling (adb,
  scripts, APIs) and verify by measurement; ask the user for UI only when physically
  required.
- Issue operations (open, close, comments/updates) and PR creation (`gh pr create`)
  are automated and pre-authorized: the leader executes them directly via gh/tooling without
  asking the user for confirmation or approval (decision 2026-11-10).
- Machine config and Telegram bot token/chat ID live in root `.env` (gitignored).
  Never print or commit these values. Other automation credentials keep their existing
  storage; the Telegram exception does not authorize copying unrelated credentials.
  Existing product signing/private artifacts follow repo-local protection rules; this
  never authorizes exposing or committing secrets. Only the two Telegram fields may
  hold notification credentials in `.env`; unrelated secret values remain forbidden.
- Every committed folder carries a short technical `README.md` (what/why/rules/links).
  New folder ⇒ README in the same change. Exceptions are listed in the verify checker.

## Documentation linking

Every zima doc cross-links up and down (AGENTS.md ↔ cards ↔ repo docs). zima never copies
repo content — a link plus a one-line description only. When a repo doc moves, its card is
updated in the same change. Generated artifacts (`repos/repos.md`, runner registry in
`docs/runners.md`, `zima.code-workspace`) are produced by `zima.ps1 gen` — never hand-edited.

## Catalog

The live repo index is `repos/repos.md` (GENERATED from `repos.json`). `repos.json` is the
single source of truth; `repos/<name>.md` cards are hand-written views.

## Out of scope for zima

Repo-internal rules and docs; repo skill contents and their storage conventions; runner
compose files and Dockerfiles; CI workflow internals; the
Daily Moods product Telegram feature (separate from workspace notifications); third-party repo
contents; `artifacts/` evidence.
