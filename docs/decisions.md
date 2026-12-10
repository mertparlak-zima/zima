# Workspace decision log

Chronological, dated, append-only. Decisions here are workspace-level and bind all repos
via AGENTS.md; repo-specific decisions live in the repo's own docs.
Historical entries describe their original scope; later decisions supersede retired
gates and infrastructure. Current setup: [workspace.md](workspace.md).

| Date | Decision | Context |
|---|---|---|
| 2026-10-07 | coin-tracker runner `ct-docker-1` stays RUNNING between tasks | owner decision; shared engine — others must not quit Docker Desktop because of it |
| 2026-10-16 | Chain of command: subagent → leader → user. Subagents never contact the user directly (Telegram included); only the leader notifies/asks | a device agent messaged the user directly on Telegram; single point of contact enforced since |
| 2026-10-18 | Automation-first: the agent performs device/OS/app settings itself (adb etc.) and verifies by measurement; walking the user through menus is forbidden except for physically-required actions | repeated manual-UI requests slowed device work |
| 2026-10-19 | zima meta-repo architecture: plain clones + gitignore + JSON manifest; no submodules; harness-agnostic repo root (AGENTS.md + .agents/skills, no CLAUDE.md/.claude at zima root) | multi-research plan v1-v5; architecture audit accepted |
| 2026-10-19 | Telegram becomes ONE-WAY: only `telegram_send_notification`; ask_user + session-mailbox tools denied at settings level; broker code untouched (stays sole getUpdates consumer for the Daily Moods product bot) | reply mechanism unreliable; park-file protocol replaces blocking asks |
| 2026-10-19 | Review tiering replaces fixed "2 independent reviewers": leader decides T0-T3 via risk/scope self-check; "merge-bound" alone never triggers T3 | fixed dual review slowed small changes (user decision) |
| 2026-10-19 | Sessions always start at the zima root; repo rules are read on demand through cards (rules-read record) | single workspace context; path-keyed surfaces repaired in cutover |
| 2026-10-19 | Task & Issue standard centralized in zima (`docs/issues.md`); issues live in the repo they belong to (zima included); legacy issues read-only; commit auto-close keywords forbidden (`Refs` in commits, `Closes` in PR body only) | prior auto-close-before-evidence incidents |
| 2026-10-19 | Folder README convention (D19): every committed folder carries a short technical README; exceptions whitelisted in verify | workspace navigability for agents and humans |
| 2026-10-19 | Deferred cutover: zima built in `projects/zima` while old workspace keeps running; single maintenance window moves repos with their uncommitted changes; old root ends containing only `zima/` | user decision — zero-interruption build, atomic switch |
| 2026-10-21 | A1.4 live agent startup/context tests WAIVED; no custom launcher or model/profile answer required. Agents read documents and record the relevant rules read | explicit user decision; see [scope and preserved gates](#agent-startup-decision--2026-10-21) |
| 2026-10-26 | Mandatory local self-hosted Docker CI runner for ALL workspace repos (existing and newly onboarded). GitHub-hosted runners (`ubuntu-latest`, etc.) and `no-ci-by-design` exemptions are forbidden; every repo runs CI on `<repo-slug>-docker-N` with lifecycle `stop-when-idle` unless otherwise specified | owner decision; enforced by `repos.schema.json` and `zima.ps1 verify` |
| 2026-11-04 | Validation CI workflows run on `pull_request` + `workflow_dispatch` only; no post-merge `push` validation run on `main`/default branch | owner decision; PR CI already validates the merge ref on single-concurrency local Docker runners - applied to `coin-tracker` 2026-11-04 and all remaining active validation repos 2026-11-05 (`drive-trace` exempt: its test-protected layered policy already dedupes post-merge full runs and keeps fail-closed direct-push verify) |
| 2026-11-10 | Pre-authorized GitHub issue & PR workflows: issue open, close, status/review/evidence/note comments, and PR creation (`gh pr create`) execute directly via tooling without asking user confirmation | user instructions; eliminates unnecessary approval pauses for routine issue and PR workflows |
| 2026-11-14 | Manifest members are clone-on-demand: an absent or empty member directory is a valid "not cloned" state; verify/status report info instead of failing; bulk sync/update skip it; explicit sync/update refuse with a clone hint; a missing irreplaceable directory remains STOP | user decision: locally finished projects may be deleted; zima must stay committable and verifiable regardless of which members are checked out |
| 2026-11-18 | Telegram notifications require explicit user request in chat: never send Telegram notifications unless the user explicitly asks ("telegram bildirimi gönder" or similar) in the active conversation | user decision; eliminates unsolicited/automatic Telegram messages |

## Factual correction — 2026-10-20

The 2026-10-19 Telegram row's product-bot dependency was an unverified premise, not
evidence of shared bot identity or polling ownership. Preserve the workspace broker's
single-consumer invariant, discover its actual polling owner during A2, and keep the
Daily Moods personal product bot separate. Environment-variable names establish no
credential/identity relationship; never inspect their values to compare them.
See [notification contract](telegram/NOTIFICATIONS.md) and the
[current workspace record](workspace.md). The historical row is retained unchanged.

## Agent startup decision — 2026-10-21

User instruction: “boşver canlı testleri zaten her agent dökümanları okuyarak kendisi
anlayacaktır özel bir şey vs yapmaya gerek yok”

A1.4 is WAIVED, never PASS. Cancel live Claude/OpenCode startup/context tests,
model/profile requests and the custom startup helper. Normal AGENTS/card/member
rules/skill reads and task-log records remain required. G08 records document reads;
G19 verifies selected-memory source/destination paths and content hashes while
retaining originals, without a model/session spot-check. Earlier test attempts and
their authorization remain historical observations, not proof of automatic loading.

This waiver changed only agent startup/model callbacks. Historical CI and permission
enforcement, backup/restore, AVD/device and Telegram checks were separate gates.
Commit/push hold and A2 NO-GO applied at that historical point. Durable local resolution:
`.local-state/decisions/a1-harness-profile.md`; the pending profile question is closed.

## Publication and partial adoption — 2026-10-23

The user released the commit/push hold for zima and authorized gradual transfer of
current projects except active DriveTrace. Four projects were initially eligible;
DriveTrace, its worktrees/runner/evidence and shared infrastructure remained outside
that historical operation. The prior hold and
full-workspace-only cleanup assumption are superseded for this authorized scope;
data integrity and independent Git boundaries remain required.

## DriveTrace adoption and old-root retirement - 2026-10-25

The user explicitly released the DriveTrace exclusion, requested publication of
existing local commits, and authorized deleting its old directory and the last
two root instruction Markdown files. All five catalogued projects now use
`zima/projects/`; [the setup record](workspace.md) documents the completed operations.
Existing machine infrastructure stays in place.
The earlier DriveTrace exclusion applies only to its historical partial stage.

## Local workspace settings and outbound Telegram - 2026-10-25

The user requested moving the two local Claude files into ignored `zima/.claude/`
and replacing the old JARVIS infrastructure with a single outbound command.
Its local `CLAUDE.md` imports the canonical Zima AGENTS. This supersedes the
historical no-local-Claude arrangement; harness-specific settings stay untracked.

`scripts/telegram-notify.mjs` reads the bot token and chat ID only from ignored
root `.env`, sends one message, then exits. No MCP, broker, listener, startup
service, session routing, question or reply handling remains. Ask in the active
agent conversation. The user's explicit env-storage instruction supersedes the
earlier HKCU-only/broker-preservation rules for workspace Telegram; unrelated
credentials and product Telegram features remain outside this change.

## Workspace adoption and migration-record cleanup — 2026-10-25

All six catalogued projects are active under `projects/`. The user authorized removal
of superseded migration/backup scripts, their dedicated tests, and migration planning
documents. The concise current state and preserved recovery references are in
[workspace.md](workspace.md); no local data or external recovery copy is removed.

## Cloudflare MCP across agent sessions — 2026-10-26

The owner requested the official Cloudflare API MCP before coin-tracker implementation,
completed OAuth, and asked for reusable workspace instructions. The native Codex user
profile holds the connection/grant; zima tracks the public endpoint and
[operational runbook](cloudflare.md), never credentials. New sessions must verify
their actual tool inventory and account/resource access. Configuration and OAuth
success alone do not certify a running session's tools or product permissions.
Repo-local product rules and local Docker CI remain authoritative.

## Telegram notifications require explicit user request — 2026-11-18

User instruction: "telegram bildirim kuralını şöyle güncelle: user sohbette telegram bildirimi gönder demediği sürece göndermesin".
Telegram notifications are no longer sent automatically upon task completion, CI outcomes, or blocking states. They are strictly opt-in per session: the leader sends a Telegram notification only if the user explicitly asks for it in the active chat (e.g. "telegram bildirimi gönder", "send telegram notification"). Unattended blocked work leaves a park file in `.local-state/parked/` without sending a Telegram notification unless requested.

## VPS runbook documented in repo - 2026-11-26

The owner's zimastack-vps-guvenlik-ve-bakim-runbook.md (ZimaStack VPS security/maintenance baseline of 2026-11-26) was split losslessly into [vps/](vps/README.md) so agents understand the server hosting the member projects; the loose root file was removed. The docs contain real IPs/fingerprints (no secrets): keep the repo private.

## Coolify MCP: reads free, changes per-action approved - 2026-12-10

The owner enabled the Coolify MCP server (`https://admin.zimastack.com/mcp`) and said: "kesinlikle bana sormadan write işlemi yapma mcp ile". Agents may use Coolify MCP read tools freely. Every write, deploy, control, rollback or delete needs the owner's explicit yes in the active chat for that single action. Rules: [coolify-mcp.md](coolify-mcp.md).

Update the same day: the owner said "tek tek onay değil de toplu şekilde onay alsan yeterli". Changes are approved as one listed batch; the approval covers only the listed items.
