# Cloudflare Settings

NodeWarden serves its original Web Vault and Bitwarden-compatible APIs from one Worker. The frontend builds into `dist/`; D1 stores structured data, R2 or KV stores file bodies, and two Durable Objects handle notifications and backup transfers.

## Request routing and assets

`run_worker_first = true` sends requests through `src/index.ts`. The Worker checks `HIDE_WEB_VAULT` and distinguishes backend paths from frontend assets using `src/web-vault-visibility.ts` before serving `ASSETS`.

Backend paths include `/api`, `/identity`, `/icons`, `/notifications`, `/fill-assist`, `/.well-known`, `/config`, `/web-bootstrap`, and compatibility aliases. `html_handling = "none"` preserves exact connector URLs such as `/webauthn-connector.html` instead of redirecting them.

## Default R2 configuration

The checked-in `wrangler.toml` is:

```toml
name = "nodewarden"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[build]
command = "npm run build"

[assets]
binding = "ASSETS"
directory = "./dist"
html_handling = "none"
not_found_handling = "single-page-application"
run_worker_first = true

[triggers]
crons = [ "*/5 * * * *" ]

[[d1_databases]]
binding = "DB"
database_name = "nodewarden-db"

[[durable_objects.bindings]]
name = "NOTIFICATIONS_HUB"
class_name = "NotificationsHub"

[[durable_objects.bindings]]
name = "BACKUP_TRANSFER_RUNNER"
class_name = "BackupTransferRunner"

[[r2_buckets]]
binding = "ATTACHMENTS"
bucket_name = "nodewarden-attachments"

[[migrations]]
tag = "v1-notifications-hub"
new_sqlite_classes = [ "NotificationsHub" ]

[[migrations]]
tag = "v2-backup-transfer-runner"
new_sqlite_classes = [ "BackupTransferRunner" ]
```

Keep both Durable Object bindings and migration entries. KV mode uses `wrangler.kv.toml`, replacing the R2 binding with `ATTACHMENTS_KV`.

## Bindings and resources

| Binding | Purpose |
| --- | --- |
| `DB` | D1 database for users, vault data, metadata, and settings. |
| `JWT_SECRET` | Runtime Secret for tokens and backup-settings encryption; use at least 32 random characters. |
| `ASSETS` | Built frontend assets in `dist/`. |
| `NOTIFICATIONS_HUB` | `NotificationsHub` Durable Object for sync, devices, and progress events. |
| `BACKUP_TRANSFER_RUNNER` | `BackupTransferRunner` Durable Object for backup and restore jobs. |
| `ATTACHMENTS` | R2 attachment and Send file storage. |
| `ATTACHMENTS_KV` | Alternative KV attachment and Send file storage. R2 takes precedence when both exist. |

The repository's D1 entry has `binding` and `database_name`, with no fixed `database_id`. `npm run deploy` calls Wrangler directly; there is no `scripts/ensure-d1.cjs` step. Check Wrangler's provisioning output and the deployed Worker's bindings. To use a specific existing database, configure its real `database_id` in the selected Wrangler file rather than creating a replacement database.

`npm run deploy:kv` first runs `scripts/ensure-kv.cjs` to prepare the KV namespace, then invokes Wrangler with `wrangler.kv.toml`. Both configs run `npm run build` through `[build]` before deployment.

## Automatic database schema initialization

Resource provisioning and SQL schema initialization are separate. Once `DB` is bound, the first backend request initializes the schema through `ensureDatabaseInitialized()` → `StorageService.initializeDatabase()` → `ensureStorageSchema()`.

The initializer creates `config`, reads `schema.version`, and runs idempotent schema statements when the version changes or required tables are missing. Users normally do not upload SQL or manually migrate after an upgrade. Reusing the original database preserves accounts and vault data.

## Scheduled backups

The cron expression `*/5 * * * *` wakes the scheduled handler every five minutes. A backup runs only when a target's timezone, start time, interval, and last-run state make it due. The cron trigger alone does not configure a destination; use Backup Center.

## Optional runtime configuration

See [Configuration and Secrets](/guide/deployment/configuration) for `HIDE_WEB_VAULT`, WebAuthn settings, and Yubico validation configuration. Keep runtime Secrets separate from build variables, and preserve `JWT_SECRET` during updates.

## Demo deployment

`npm run deploy:demo` builds demo assets and publishes them to the Pages project configured in `package.json`. Demo mode is for interface exploration. Use the normal Worker deployment for a real vault.
