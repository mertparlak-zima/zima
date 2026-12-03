# Current workspace

All seven catalogued repositories are active under `projects/`: DriveTrace, Coin Tracker,
Daily Moods, LG Channel List Editor, str-fixer, Tahmin Ligi, and HeliBoard Archive. Open the Zima folder
directly in VS Code: Explorer has one Zima root and Source Control lists all eight
repositories. The shared [settings](../.vscode/README.md) enable Git discovery to depth
two. Member repositories remain independent Git boundaries.

When a new member needs a hosted web service, use the
[Coolify publishing and backup runbook](web-services.md) for its Git source,
domain, access, deploy and storage setup. Keep the concrete application
configuration in the member repo.

Workspace notifications use `scripts/telegram-notify.mjs`. It reads the Telegram token
and chat ID from ignored root `.env`, sends one outbound message, and exits. No workspace
MCP server, listener, broker or reply handling is used. See
[notification rules](telegram/NOTIFICATIONS.md).

## Disk layout

`D:` is a 2 TB HDD and is too slow for builds, tests and Docker. All active work data
lives on the `E:` SSD under one root, `E:\dev` (owner decision 2026-12-03):

| Path | Use |
|---|---|
| `E:\dev\docker\data` | Docker Desktop disk image (`DataFolder` in Docker settings) |
| `E:\dev\tmp` | User `TEMP` / `TMP` |
| `E:\dev\android-sdk`, `E:\dev\android-avd`, `E:\dev\gradle-home` | Android toolchain, installed only when Android work resumes |
| `E:\dev\drive-trace\docker-runner` | drive-trace runner compose root |

Never put new caches, Docker data, build outputs or temp roots on `D:`. `D:` keeps only
cold archives: the recovery copy below, datasets, and retained drive-trace evidence,
private material and linked worktrees under `D:\development\drive-trace`. The old Docker
disk image and Android toolchain on `D:` were deleted on 2026-12-03; Docker started from
an empty engine on `E:`.

## Preserved recovery record

The pre-adoption external recovery copy, verified on 2026-10-21, remains at
`D:\projects\zima\backups\pre-cutover-2026-10-20`. Its redacted receipt is retained at
`.local-state/migration/backup-2ece30b732914ea0b77439aeb7deef7c/receipt.json` (SHA-256
`15982b946e872d78aa0b947224d2591dcbaf1e409d93e2cb6489fa3ee2987ec1`). The recorded
inventory covered 2,577 files, 136 directories, one named NTFS stream, and seven restore
checks; the recovery record does not certify product, device, AVD or CI acceptance.
See [local-state policy](local-state.md) for protected data categories and preservation
rules. Documentation cleanup does not remove local data or recovery copies.

[Workspace router](../AGENTS.md) · [Repository catalog](../repos/repos.md) ·
[Notification policy](telegram/NOTIFICATIONS.md)
