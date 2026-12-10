# Coolify MCP

Workspace rules for using the Coolify MCP server on the ZimaStack VPS. Read
[AGENTS.md](../AGENTS.md), the target [repo card](../repos/repos.md) and that repo's
deployment runbook first. Publishing a service follows [web-services.md](web-services.md).
Server-level changes follow the [VPS runbook](vps/README.md).

## Connection

| Item | Value |
|---|---|
| Endpoint | `https://admin.zimastack.com/mcp` (Coolify 4.x built-in MCP) |
| Tool prefix | `mcp__coolify__*` (Claude Code; the name depends on the client config) |
| Authentication | Coolify team API token held in the MCP client's own config; never in Git, issues or logs |
| Scope | One Coolify team; the token's abilities (`read`, `read:sensitive`, `deploy`, `write`, `delete`) decide what works |

The server was added by the owner on 2026-12-10. A session sees it only if its client
has the server configured. Check the session's real tool list (for example a tool search
for `coolify`) before relying on it. Never assume a configuration file implies access.

## Rules

1. **Read freely.** Use overview, list, get, deployment history, env key names, storages
   and rollback image lists without asking. Start with `coolify_help` and
   `get_infrastructure_overview`, then `search_resources`.
2. **Ask before changes, as one batch.** Writes, deploys, control, rollback and deletes
   (`create_*`, `manage_*`, `deploy`, `control`, `cancel_deployment`,
   `rollback_application`, `docker_cleanup`) need the owner's explicit yes in the active
   chat. Present the planned changes as one numbered list (resource, action, effect) and
   get one approval for the whole list (owner decision 2026-12-10). The approval covers
   exactly that list: anything added or changed later needs a new approval. Mark
   destructive items (`confirm=true`, deletes) as irreversible in the list. No standing
   approvals across tasks.
3. **Secrets.** Prefer `list_env_keys` (names only). Use `get_env_values` only when a
   value is needed. It returns every value of the resource, so call it once and never
   repeat any value in chat, issues, PRs, commits, files or logs. Values that are
   public by design, such as a Cloudflare Access AUD tag, can be named.
   Generate new secrets locally (`openssl rand -hex 32`) and enter them only through MCP
   or the Coolify UI.
4. **Chain of command.** Only the leader calls Coolify write tools, after the owner's
   approval. Subagents may use read tools when the task says so, and report findings to
   the leader.
5. **Stay in scope.** Touch only the target project's resources. Other projects on the
   server (for example Obsidian, Coin Bot) are off-limits unless the task names them.
   Server, proxy, DNS, tunnel and cleanup actions also follow [vps/](vps/README.md).
6. **Debug from the database first.** Use `list_deployments`, then
   `get_deployment` with `include_log_summary=true`. Call `get_logs` only for running
   resources. Do not loop on a failure; read its reason.
7. **The repo is the source of truth.** Compose files, watch paths and env key lists live
   in the member repo's deployment doc. A setting changed through MCP that the repo
   documents must be updated there in the same task.
8. **Evidence.** Record the deployment UUID, commit SHA, status and checks in the issue's
   evidence comment, without secret values.

## Related

- [web-services.md](web-services.md) - publishing a service, DNS, Access, webhooks
- [cloudflare.md](cloudflare.md) - Cloudflare MCP and account tooling
- [vps/docker-coolify.md](vps/docker-coolify.md) - server-side Docker and Coolify baseline
- [Documentation index](README.md) · [workspace router](../AGENTS.md)
