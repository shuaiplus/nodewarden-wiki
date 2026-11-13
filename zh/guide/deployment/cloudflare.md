# Cloudflare 参数

NodeWarden 用一个 Worker 提供原创 Web Vault 和 Bitwarden 兼容 API。前端构建到 `dist/`；D1 保存结构化数据，R2 或 KV 保存文件正文，两个 Durable Object 分别处理通知和备份传输。

## 请求路由与静态资源

`run_worker_first = true` 让请求先经过 `src/index.ts`。Worker 在提供 `ASSETS` 前检查 `HIDE_WEB_VAULT`，并通过 `src/web-vault-visibility.ts` 区分后端路径和前端资源。

后端路径包括 `/api`、`/identity`、`/icons`、`/notifications`、`/fill-assist`、`/.well-known`、`/config`、`/web-bootstrap` 和兼容别名。`html_handling = "none"` 用于保留 `/webauthn-connector.html` 等连接页面的精确 URL，避免重定向。

## 默认 R2 配置

仓库中的 `wrangler.toml` 为：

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

两个 Durable Object 的绑定和迁移条目都要保留。KV 模式使用 `wrangler.kv.toml`，将 R2 绑定替换为 `ATTACHMENTS_KV`。

## 绑定与资源

| 绑定 | 用途 |
| --- | --- |
| `DB` | D1 数据库，保存用户、密码库、元数据和设置。 |
| `JWT_SECRET` | 用于令牌和备份设置加密的运行时 Secret，至少使用 32 个随机字符。 |
| `ASSETS` | `dist/` 中构建好的前端资源。 |
| `NOTIFICATIONS_HUB` | `NotificationsHub` Durable Object，提供同步、设备和进度通知。 |
| `BACKUP_TRANSFER_RUNNER` | `BackupTransferRunner` Durable Object，执行备份和还原任务。 |
| `ATTACHMENTS` | R2 附件与 Send 文件存储。 |
| `ATTACHMENTS_KV` | 可选的 KV 附件与 Send 文件存储，同时绑定时优先 R2。 |

当前仓库的 D1 条目只写 `binding` 和 `database_name`，没有固定的 `database_id`。`npm run deploy` 直接调用 Wrangler，不存在 `scripts/ensure-d1.cjs` 前置步骤。部署时检查 Wrangler 的资源配置输出和 Worker 的实际绑定。要复用指定的已有数据库，在所选 Wrangler 文件中配置其真实 `database_id`，不要新建替代数据库。

`npm run deploy:kv` 会先执行 `scripts/ensure-kv.cjs` 准备 KV 命名空间，再使用 `wrangler.kv.toml` 调用 Wrangler。两份配置都会通过 `[build]` 在部署前执行 `npm run build`。

## 数据库 schema 自动初始化

创建或绑定资源与初始化 SQL schema 是两件事。绑定 `DB` 后，首次后端请求会通过 `ensureDatabaseInitialized()` → `StorageService.initializeDatabase()` → `ensureStorageSchema()` 初始化 schema。

初始化先创建 `config`，读取 `schema.version`，在版本变化或必要表缺失时执行幂等 SQL。普通用户升级后通常不需要上传 SQL 或手动迁移。复用原数据库才能保留账号和密码库数据。

## 定时备份

`*/5 * * * *` 每五分钟唤起 scheduled handler。只有目标的时区、开始时间、间隔和上次运行状态满足条件时才执行备份。cron 本身不会配置备份目标，需要在备份中心设置。

## 可选运行时配置

`HIDE_WEB_VAULT`、WebAuthn 和 Yubico 验证配置见 [配置与密钥](/zh/guide/deployment/configuration)。运行时 Secret 与构建变量要区分，更新时保留原来的 `JWT_SECRET`。

## Demo 部署

`npm run deploy:demo` 构建 Demo 资源并发布到 `package.json` 指定的 Pages 项目。Demo 用于体验界面，真实密码库使用普通 Worker 部署。
