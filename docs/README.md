# docs

Workspace-level documentation: policy documents that member repos reference instead of
duplicating. Link-only for repo content (cards under `repos/` carry those links).

## Contents / rules
- `runners.md` - runner policy; its registry table is GENERATED from repos.json.
- `issues.md` - task & issue standard (form marker, comment types, workflow, milestones).
- [cloudflare.md](cloudflare.md) - official MCP/OAuth setup, live tool checks and account/deployment workflow across sessions.
- [web-services.md](web-services.md) - new web repository onboarding, Coolify deploys, Cloudflare access and backup design.
- [coolify-mcp.md](coolify-mcp.md) - Coolify MCP connection and rules: reads free, changes need the owner's approval of a listed batch, no secret values in output.
- [codex-context-and-limits.md](codex-context-and-limits.md) - separate thread context from account quota; native read-only checks and successor handoff.
- [vps/](vps/README.md) - ZimaStack VPS security, infrastructure and maintenance runbook (Contabo, Docker, Coolify, Traefik, Cloudflare); private-repo only.
- `local-state.md` - irreplaceable local data inventory + backup/restore policy.
- `decisions.md` - dated workspace decision log (append-only).
- [workspace.md](workspace.md) - current six-project layout, setup and retained recovery evidence.
- `telegram/NOTIFICATIONS.md` - one-way notification contract.
- `templates/` - issue/comment/PR/folder-README templates.
- Every doc cross-links; no content duplication; nearer (repo) rules win except the
  never-loosened set in AGENTS.md.

## Related
- [../AGENTS.md](../AGENTS.md) - [../repos/README.md](../repos/README.md)
