# Durable Objects Architecture

NodeWarden exports `NotificationsHub` and `BackupTransferRunner` from `src/index.ts`. Their bindings and migrations belong in both Wrangler configurations. The runtime configuration is shown in [Cloudflare Settings](/guide/deployment/cloudflare).

## NotificationsHub

`src/durable/notifications-hub.ts` maintains SignalR-compatible WebSocket connections and emits JSON or MessagePack according to the handshake. Normal connections route through `env.NOTIFICATIONS_HUB.idFromName(userId)`; anonymous login-request connections use their authentication-request ID.

| Update type | Use |
| --- | --- |
| `5` | Vault sync notification; clients refetch the actual data. |
| `11` | Logout notification, optionally targeted to a device. |
| `12` | Device online-status changes. |
| `13` | Backup and restore progress. |

The hub also stores and consumes short-lived WebSocket connection tickets. Clients obtain a ticket through Bearer-authenticated negotiation and put the ticket, not an access JWT, in the WebSocket URL. See [Realtime Notifications](/guide/architecture/realtime-notifications).

WebSocket tags support device targeting. Internal identity parameters such as `nw_uid` and `nw_did` are added by the authenticated Worker handler; clients should not construct them as an authentication mechanism.

## BackupTransferRunner

`src/durable/backup-transfer-runner.ts` coordinates configured backups, scheduled runs, remote restores, and attachment transfer operations through a singleton object. Callers use `env.BACKUP_TRANSFER_RUNNER.idFromName('singleton')`.

| Internal path | Use |
| --- | --- |
| `/internal/run-configured-backup` | Run a selected backup target. |
| `/internal/run-scheduled-backups` | Check and run due targets. |
| `/internal/restore-remote-backup` | Restore a remote archive. |
| `/internal/upload-attachment-chunk` | Transfer attachment chunks. |
| `/internal/download-remote-attachment` | Download one remote attachment. |
| `/internal/download-remote-attachment-batch` | Download an attachment batch. |

These are internal stub calls, not public HTTP endpoints. Public actions go through authenticated administrator backup routes.

The job lease is stored in Durable Object storage. The current code sets `BACKUP_JOB_LEASE_MS` to ten minutes and rate-limits lease touches with `BACKUP_JOB_HEARTBEAT_MS` at thirty seconds. Job tokens ensure that one task cannot release another task's lease. Long-running code must continue to touch the lease and release it when finished.

## Execution and maintenance boundaries

Durable Objects provide coordination and execution context; they do not remove platform CPU, duration, storage, or connection limits. Actual capacity and cost depend on the deployed Cloudflare plan and settings. Do not use old fixed quota or pricing tables in this wiki as deployment sizing guidance.

A redeploy does not erase persistent Durable Object storage or guarantee that an active lease disappears. Keep migration history and object names stable during updates, and inspect logs and task state before treating a backup as stuck.

## Troubleshooting

- No realtime refresh: check `NOTIFICATIONS_HUB`, migration class names, fresh negotiation tickets, proxy WebSocket Upgrade, and SignalR handshake errors.
- Backup cannot start: check `BACKUP_TRANSFER_RUNNER`, cron configuration, target schedule, target credentials, and any active job or run lock.
- A task stays busy: inspect errors and lease renewal. If the task is confirmed stopped, an unrenewed lease can expire; do not delete databases or reset Secrets to clear it.
- Progress stops: inspect remote target state and the latest backup result as well as the WebSocket, because failed progress delivery does not prove the backup failed.

See [Remote Backup Flow](/guide/backup/remote-flow), [Backup Incidents](/guide/operations/backup-incidents), and [Realtime Notifications](/guide/architecture/realtime-notifications).
