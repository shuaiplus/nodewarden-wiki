# 邮件架构

NodeWarden 的邮件支持是可选的，且自成一体。本页说明它的实现方式，便于你在不了解全部文件的情况下扩展它。

配置与变量请见[邮件与 SMTP](/zh/guide/deployment/email)。

## 代码位置

```text
src/services/mail/
  config.ts      resolveMailConfig、功能开关、验证码位数/有效期/尝试次数
  index.ts       sendMail 分发、所有 send*Email 函数、queueMail
  templates.ts   HTML 与纯文本模板、共享的 renderLayout
  codes.ts       一次性验证码生成与 HMAC 哈希
  links.ts       签名邮件链接 token 与 buildEmailLink
  mime.ts        MIME 报文构建、邮箱解析、头部注入校验
  smtp.ts        基于 Cloudflare 对外 TCP 的 SMTP 传输
  resend.ts      Resend HTTPS 传输
  types.ts       MailConfig、MailMessage、MailError、状态类型
```

发送邮件的 handler：

- `src/handlers/accounts.ts`——欢迎、验证、密码提示、变更邮箱、删除账号
- `src/handlers/identity.ts`——新设备、未完成的两步验证登录
- `src/handlers/two-factor-email.ts`——邮箱两步验证验证码与恢复
- `src/handlers/sends-shared.ts`——文件 Send 访问验证码
- `src/handlers/admin-email.ts`——模板预览与测试发送

## 配置解析

一切都从 `config.ts` 的 `resolveMailConfig(env)` 开始：

1. 选择传输方式：显式 `MAIL_TRANSPORT`；否则存在 `RESEND_API_KEY` 时用 `resend`；否则存在 `SMTP_HOST` 时用 `smtp`；都没有则为 `null`。
2. 解析发件人（`RESEND_FROM` / `SMTP_FROM` / `MAIL_FROM`）与显示名。
3. 校验传输细节（SMTP 主机/端口/TLS/认证，Resend Key/URL）。
4. 返回 `{ config, warnings, error }`。

`isMailConfigured(env)` 就是 `!!resolveMailConfig(env).config`。`isEmail2faEnabled`、`isSignupsVerifyEnabled` 等开关都是 `isMailConfigured(env) && flag(...)`，因此在没有可用传输方式时会自动关闭。

`src/types/index.ts` 中的 `Env` 接口记录了所有支持的变量。

## 发送一封邮件

`index.ts` 为每种邮件导出一个 `send*Email` 函数。每个函数都会：

1. 调用 `resolveMailConfig(env)`，邮件关闭时直接返回。
2. 用 `templates.ts` 中的模板构建内容。
3. 调用 `sendMail(env, message)`，分发到 `sendSmtpMail` 或 `sendResendMail`。

`sendMail` 返回传输层返回的消息 id。失败会抛出 `MailError`，由调用方决定如何处理。

`mime.ts` 负责构建原始报文（`multipart/alternative` 的 HTML + 纯文本）、编码头部，并拒绝头部注入，确保用户提供的值永远不会新增头部。

## 模板

`templates.ts` 通过共享的 `renderLayout` 同时渲染 HTML 与纯文本正文。规则：

- 所有用户提供的值都会被转义（HTML 用 `escapeHtml`，文本用 `oneLine`）。
- 安全提醒（新设备、两步验证、恢复）**不能**告诉读者可以“安全地忽略”该邮件。
- 低风险邮件各自带自己的“可安全忽略”说明；没有统一的页脚句子。
- 设备名称来自 `src/utils/device.ts` 中唯一的 Bitwarden 设备类型映射。

## 一次性验证码与签名链接

模板之外还有两套机制：

- **验证码**（`codes.ts`）：`generateEmailCode(length)` 生成无偏的纯数字验证码。`hashEmailCode(secret, { scope, id, code })` 只存储 HMAC，绝不存明文，`verifyEmailCodeHash` 以恒定时间比较。秘钥为 `JWT_SECRET`。
- **链接**（`links.ts`）：`createEmailLinkToken` 使用 `purpose`（`verify-email`、`register-verify`、`delete-account`）、主体（`sub`）、邮箱和过期时间（默认 24 小时）签名一个 token。`verifyEmailLinkToken(env, token, purpose)` 校验用途、签名和有效期。`buildEmailLink` 把 token 追加到基于 `APP_URL` 的路径上。

## 后台投递

邮件通过 `queueMail(promise, label)` 派发，HTTP 请求不会在传输层建立连接期间被挂住。`queueMail` 使用 Worker 的 `waitUntil`，失败时记录日志而不是向请求链路抛出异常。对于不能泄露时序的触发点（例如密码提示或删除恢复中未知地址），始终走同一代码路径。

公开接口的限流预算检查在**超时时会放行**，因此卡住的限流存储永远不会卡死请求。

## 流程

| 流程 | 入口 | 涉及存储 |
| --- | --- | --- |
| 注册欢迎 | `POST /api/accounts/register` | `users.email_verification_required` |
| 邮箱验证 | `verify-email` 链接 → `POST /api/accounts/verify-email-token` | `users.email_verified_at` |
| 新设备提醒 | `identity.ts` 中登录 | `devices` |
| 邮箱两步验证 | `two-factor-email.ts` | `email_two_factor` |
| Send 访问验证码 | `sends-shared.ts` | `sends_otp` |
| 密码提示 | `POST /api/accounts/password-hint` | `users.master_password_hint` |
| 变更邮箱 | `POST /api/accounts/email-token`、`POST /api/accounts/email` | `users.email_new`、`users.email_new_token` |
| 删除账号 | `POST /api/accounts/delete-recover`、`POST /api/accounts/delete-recover-token` | 删除用户 |

变更邮箱分两步：`email-token` 校验主密码、确认新地址可用、发送验证码并写入 `email_new` / `email_new_token`；`email` 校验验证码、替换地址与 key、轮换 security stamp 并撤销 refresh token。删除账号会发送签名链接，链接处理时会删除用户及其存储文件。

## 新增一封邮件

1. 在 `templates.ts` 添加 `*Template`（HTML + 纯文本）。
2. 在 `index.ts` 添加 `send*Email`。
3. 在触发点用 `queueMail(...)` 调用它。
4. 在 `admin-email.ts` 添加预览项，方便管理员测试。
5. 在 `scripts/mail.test.ts` 添加渲染检查（`npm run test:mail`）。

## 测试

- `npm run test:mail`——MIME 构建、验证码/链接往返、模板渲染、设备名称。
- `npm run test:email-account-flows`——基于假 D1 的变更邮箱与删除账号 handler。
- `npm run test:client-compat`——公开接口对官方客户端来源可达。

由于传输层访问真实网络，传输行为通过报文构建相关单元测试和管理员测试发送路径覆盖，而不是网络集成测试。
