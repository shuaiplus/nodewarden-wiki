# 配置与密钥

NodeWarden 的配置分两类：部署绑定和运行时数据。部署绑定由 Cloudflare 提供，运行时数据多数保存在 D1 的 `config` 表里。

## JWT_SECRET 必须用 Secret 保存

正式环境必须把 `JWT_SECRET` 保存为 Cloudflare Secret：

```powershell
npx wrangler secret put JWT_SECRET

# KV 模式
npx wrangler secret put JWT_SECRET -c wrangler.kv.toml
```

不要把它写进：

- `wrangler.toml`
- `.dev.vars`
- GitHub Actions 日志
- README 截图
- 任何能被提交到仓库的文件

JWT_SECRET 变更的影响很大：

- 旧 access token 会失效。
- 附件上传/下载短 token 会失效。
- Send 文件上传/下载短 token 会失效。
- Send 访问 token 会失效。
- 备份配置 runtime 加密信封无法直接解密，需要管理员重新激活或修复。

因此更新项目时不要重新生成 JWT_SECRET。它应该像数据库密码一样长期保存。

## 服务端会拒绝弱 JWT_SECRET

`src/router.ts` 和 `src/handlers/accounts.ts` 都会检查 JWT_SECRET：

- 缺失：拒绝。
- 等于示例值 `Enter-your-JWT-key-here-at-least-32-characters`：拒绝。
- 少于 32 个字符：拒绝。

弱密钥不是警告级问题，而是会阻止注册或 API 请求继续执行。

## 隐藏 Web Vault

在 Worker 的运行时“变量和机密”添加文本变量 `HIDE_WEB_VAULT=1`。启用后，服务端前端页面和静态资源返回 `404 Not Found`；官方客户端所需的登录、同步、附件、Send、图标和通知 API 仍可使用。删除变量或将值改为非 `1` 即可恢复。

已安装或缓存的 PWA 可能继续使用本地前端。此开关不负责撤销会话或清除本地数据；需要移除设备时使用设备管理。WebAuthn 连接 HTML/JS 也属于前端资源，依赖这些页面的客户端验证流程会受影响，应在启用前确认所用登录方式。

## WebAuthn 与 Yubico 配置

| 变量 | 用途 |
| --- | --- |
| `WEBAUTHN_RP_ID` | 可选的 WebAuthn RP ID；默认按请求主机确定。 |
| `WEBAUTHN_RP_NAME` | 可选的认证器显示名称。 |
| `WEBAUTHN_ALLOWED_ORIGINS` | 逗号分隔的额外可信来源，追加到内置官方扩展和桌面端来源。 |
| `YUBICO_VALIDATION_URLS` | 可选的 Yubico OTP 验证服务地址；保留旧别名 `globalSettings__yubico__validationUrls`。 |

改变域名或 RP ID 会影响已有 Passkey 的可用性。默认官方来源见 `src/utils/origins.ts`，只追加确实可信的来源。Yubico Client ID 和 Secret Key 由活跃管理员在安全设置中管理，相关更改写入审计日志。

## 邮件发送

NodeWarden 可以通过 SMTP 或 Resend API 发送事务性邮件。邮件是可选的：只有在配置了传输方式后，账号验证、邮箱两步验证和邮件发送密码提示才会生效。

完整的邮件变量参考、如何开启 SMTP 或 Resend、服务端会发送哪些邮件以及排错方法，见独立页面：[邮件与 SMTP](/zh/guide/deployment/email)。

## D1 config 表

`config` 表保存项目内部配置，例如：

- `registered`：是否已经完成首次注册。
- `schema.version`：当前 D1 schema 版本。
- `backup.settings.v1`：备份中心配置，加密后保存。
- `backup.runner.lock.v1`：备份/还原运行锁，临时运行态数据。

注意：`backup.runner.lock.v1` 不会进入实例备份。它只是避免多个备份任务重叠运行的锁。

## 备份目标配置

备份中心最多支持 24 个目标。每个目标包括：

- 名称
- 类型：`webdav` 或 `s3`
- 是否包含附件
- 远程路径
- 定时开关
- 开始时间
- 时区
- 间隔小时数
- 保留份数
- 运行状态

S3 是当前规范名称。旧配置里如果还有 `e3`，`src/services/backup-config.ts` 会兼容映射成 `s3`。

## 本地开发变量

本地开发可以用 `.dev.vars`，但不要把真实密钥提交。示例值只用于提醒格式，不能用于正式环境。

```ini
JWT_SECRET=Enter-your-real-random-secret-here
```

## 修改配置时的原则

- 密钥类配置用 Cloudflare Secret 或项目内加密信封保存。
- 运行态锁和临时状态不要进入备份。
- 新增持久配置时，先判断是否应该被备份，再同步改 `backup-archive.ts` 和 `backup-import.ts`。
