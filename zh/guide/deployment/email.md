# 邮件与 SMTP

NodeWarden 可以发送事务性邮件：账号验证、新设备登录提醒、两步验证验证码、密码提示、邮箱变更和账号删除链接。

邮件是可选的。不配置邮件时，服务端仍可运行，但部分功能会改变行为：

- 注册验证（`SIGNUPS_VERIFY`）和邮箱两步验证（`EMAIL_2FA_ENABLED`）只有在邮件可用时才生效。
- 请求主密码提示时，会在页面上直接显示提示，而不是发送邮件（见 `SHOW_PASSWORD_HINT`）。

本页所有配置都通过 Worker 的 **Variables and Secrets** 设置。`SMTP_PASSWORD`、`RESEND_API_KEY` 等凭据请存为 **Secret**。

## 你需要准备

- 本 NodeWarden Worker。Cloudflare Workers 可以对外建立 `587`、`465` 端口的 TCP/TLS 连接；**`25` 端口被封锁**。
- 一个发信账号：**SMTP** 邮箱，或 **Resend** API Key。
- 将 `APP_URL` 设置为实例的公开地址，邮件内的链接才会指向正确位置。

## 使用 Resend 快速开始

Resend 通过 HTTPS API 发信，无需关心对外 TCP。

1. 注册 Resend，验证一个域名（或使用其测试发件人），复制 API Key。
2. 在 Worker 添加：
   - `RESEND_API_KEY`（Secret）——你的 API Key。
   - `RESEND_FROM`——已验证的发件人，例如 `NodeWarden <noreply@example.com>`。
   - `APP_URL`——例如 `https://nodewarden.example.workers.dev`。
3. 保存并重新部署。邮件即刻可用。

`MAIL_FROM` 可作为 `RESEND_FROM` 的别名，只设置 `MAIL_FROM` 也可以。

## 使用 SMTP 快速开始

1. 从邮件服务商获取 SMTP 凭据（主机、端口、用户名、密码）。
2. 在 Worker 添加：
   - `SMTP_HOST`——例如 `smtp.example.com`。
   - `SMTP_PORT`——`587`（STARTTLS）或 `465`（隐式 TLS）。不要使用 `25`。
   - `SMTP_SECURITY`——`starttls`（默认）、`force_tls` 或 `off`。
   - `SMTP_USERNAME` / `SMTP_PASSWORD`——要么都设置，要么都不设置。
   - `SMTP_FROM`——发件地址，例如 `NodeWarden <noreply@example.com>`。
   - `APP_URL`——你的公开地址。
3. 保存并重新部署。

注意：

- Cloudflare Workers 拒绝 `25` 端口。请使用 `587` + STARTTLS 或 `465` + 隐式 TLS。
- `SMTP_USERNAME` 与 `SMTP_PASSWORD` 必须同时设置。
- TLS 证书始终会被校验；`SMTP_ACCEPT_INVALID_CERTS` 和 `SMTP_ACCEPT_INVALID_HOSTNAMES` 会被接受但不生效。

## 选择传输方式

`MAIL_TRANSPORT` 显式指定传输方式：

| 值 | 传输方式 |
| --- | --- |
| `smtp` | 通过 Cloudflare 对外 TCP 的 SMTP |
| `resend` | Resend HTTPS API |

如果未设置 `MAIL_TRANSPORT`（或其别名 `EMAIL_TRANSPORT`），NodeWarden 会自动选择：

1. 存在 `RESEND_API_KEY` 时用 `resend`；
2. 否则存在 `SMTP_HOST` 时用 `smtp`；
3. 都没有则邮件功能关闭。

## 验证是否可用

管理员可以打开后台邮件工具，把一个模板预览或单条测试邮件发送到指定地址。若未收到，请查看 Worker 日志中的传输错误。

## 变量

### 传输选择与发件人

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `MAIL_TRANSPORT` | 自动 | 强制 `smtp` 或 `resend`。 |
| `EMAIL_TRANSPORT` | — | `MAIL_TRANSPORT` 的别名。 |
| `APP_URL` | 请求来源 | 邮件链接使用的公开基础地址，生产环境建议设置。 |
| `DOMAIN` | — | `APP_URL` 的别名（兼容 Vaultwarden）。 |
| `MAIL_FROM` | — | 两种传输共用的发件地址。 |
| `MAIL_FROM_NAME` | `NodeWarden` | 发件人显示名。 |

### SMTP

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `SMTP_HOST` | — | SMTP 服务器主机名，SMTP 必填。 |
| `SMTP_PORT` | `587`（`force_tls` 时为 `465`） | SMTP 端口。`25` 被封锁。 |
| `SMTP_SECURITY` | `starttls` | `starttls`、`force_tls` 或 `off`。 |
| `SMTP_SSL` | `false` | 旧别名；`true` 等同于 `force_tls`。 |
| `SMTP_EXPLICIT_TLS` | `false` | 旧别名；`true` 等同于 `starttls`。 |
| `SMTP_FROM` | — | 发件地址；未设置 `MAIL_FROM` 时 SMTP 必填。 |
| `SMTP_FROM_NAME` | — | 发件人显示名。 |
| `SMTP_USERNAME` | — | SMTP 用户名，与 `SMTP_PASSWORD` 同时设置。 |
| `SMTP_PASSWORD` | — | SMTP 密码，与 `SMTP_USERNAME` 同时设置。 |
| `SMTP_AUTH_MECHANISM` | 协商 | 逗号分隔：`plain`、`login`、`xoauth2`。 |
| `SMTP_TIMEOUT` | `15` | 秒，范围 `5`–`25`。 |
| `SMTP_HELO_NAME` | `nodewarden` | SMTP `EHLO` 名称。 |
| `HELO_NAME` | — | `SMTP_HELO_NAME` 的别名。 |
| `SMTP_DEBUG` | `false` | 记录 SMTP 会话细节。 |
| `SMTP_ACCEPT_INVALID_CERTS` | `false` | 接受但忽略（TLS 始终校验）。 |
| `SMTP_ACCEPT_INVALID_HOSTNAMES` | `false` | 接受但忽略（TLS 始终校验）。 |

### Resend

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `RESEND_API_KEY` | — | Resend API Key，Resend 必填。 |
| `RESEND_FROM` | — | 发件地址；未设置 `MAIL_FROM` 时 Resend 必填。 |
| `RESEND_FROM_NAME` | — | 发件人显示名。 |
| `RESEND_API_URL` | `https://api.resend.com` | API 基础地址（必须 `https://`）。 |
| `RESEND_REPLY_TO` | — | 可选的回复地址。 |

### 邮件相关功能

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `SIGNUPS_VERIFY` | `false` | 邮件可用时，新账号必须先验证邮箱才能登录。 |
| `EMAIL_2FA_ENABLED` | `true` | 邮件可用时，允许邮箱两步验证。 |
| `PASSWORD_HINTS_ALLOWED` | `true` | 是否允许请求主密码提示。 |
| `SHOW_PASSWORD_HINT` | `true` | 邮件**关闭**时，是否直接在页面显示提示。 |
| `EMAIL_TOKEN_SIZE` | `6` | 邮件验证码位数（`6`–`12`）。 |
| `EMAIL_EXPIRATION_TIME` | `600` | 验证码有效期（秒，`60`–`3600`）。 |
| `EMAIL_ATTEMPTS_LIMIT` | `3` | 每个验证码允许的尝试次数（`1`–`20`）。 |

## 服务端会发送哪些邮件

| 邮件 | 触发时机 |
| --- | --- |
| 欢迎 | 新账号创建且不要求验证。 |
| 欢迎（需验证） | `SIGNUPS_VERIFY` 开启时创建新账号。 |
| 验证邮箱 | 用户请求重发验证邮件。 |
| 新设备登录 | 登录来自该账号未使用过的设备。 |
| 两步验证验证码 | 用户使用邮箱两步验证登录。 |
| 两步验证提醒 | 登录需要邮箱验证但用户尚未完成。 |
| 恢复两步验证 | 用户使用恢复码恢复访问。 |
| 密码提示 | 用户请求主密码提示。 |
| Send 访问验证码 | 打开受邮箱验证码保护的文件 Send。 |
| 变更邮箱 | 用户请求变更邮箱（验证码发往新地址）。 |
| 变更邮箱（已占用） | 目标地址已属于某个账号。 |
| 变更邮箱（已邀请） | 目标地址属于一个受邀账号。 |
| 删除账号 | 用户请求删除账号（附带确认链接）。 |
| SMTP 测试 | 管理员发送测试邮件。 |
| 注册验证 | 兼容 Bitwarden 客户端的注册验证邮件。 |

## 排错

- **收不到邮件。** 确认传输方式可解析：有 `RESEND_API_KEY`，或 `SMTP_HOST` 加发件地址。查看 Worker 日志，原因会记录在其中。
- **SMTP 连接失败。** 基本可以确定用了 `25` 端口。改用 `587` 或 `465`。
- **邮件里的链接不对。** 设置 `APP_URL` 为公开地址；否则链接会退回请求来源。
- **密码提示显示在页面而不是发邮件。** 邮件未配置，且 `SHOW_PASSWORD_HINT` 开启。配置传输方式即可改为邮件发送。
- **模板看起来正确却收不到。** 有些模板只在对应功能开启时才会触发（例如 `SIGNUPS_VERIFY`）。
