# Passkey 登录

NodeWarden 支持 WebAuthn/FIDO2 账户登录，以及可选的 PRF 保险库解锁。请保留主密码和恢复方式：完成身份认证与取得密码库解密密钥是两个步骤。

## 区分三种 Passkey 功能

| 功能 | 用途 |
| --- | --- |
| 账户 Passkey 登录 | 不输入主密码即可完成 NodeWarden 身份认证；通过验证的账户 Passkey 可满足登录 2FA 要求。 |
| PRF 保险库解锁 | 使用认证器的 PRF 输出在本地解开保险库密钥，需要凭证已保存加密密钥集，且当前浏览器和认证器能返回 PRF 输出。 |
| 通行密钥作为第二因素 | 在密码登录后追加 WebAuthn 验证，与账户登录凭证使用不同的用途标记，见 [两步验证与设备](/zh/guide/security/two-factor-devices)。 |

Bitwarden Desktop 的 Windows 原生凭据集成是另一项客户端能力。NodeWarden 在配置中声明 `windows-native-credential-sync: true`，这个开关不代表所有桌面版本都支持账户 Passkey 登录或 PRF 解锁。

## 创建与管理账户 Passkey

1. 登录 Web Vault，在安全设置中打开账户 Passkey 管理。
2. 添加 Passkey，验证主密码，并填写便于识别的名称。
3. 按浏览器或认证器提示完成操作；设备支持 PRF 时可启用保险库解锁。
4. 先尝试一次登录流程，再将其作为主要访问方式。

每个账户最多登记五个账户登录 Passkey；第二因素 Passkey 列表另有五个凭证的上限。安全设置中还可以删除凭证、更新 PRF 密钥集，敏感操作需要验证主密码。

只用于身份认证的凭证，登录后仍需主密码解锁保险库。支持 PRF 时，可以通过“用于解锁”操作为已有凭证补充 PRF 密钥集。

## 登录与客户端兼容

在 NodeWarden Web Vault 选择“使用 Passkey 登录”，选择凭证并完成设备验证。只有已保存解锁密钥集、且当前环境能返回 PRF 输出时，才能直接解锁保险库。

| 环境 | 当前仓库提供的支持 |
| --- | --- |
| NodeWarden Web Vault | 账户登录、管理和 PRF 解锁流程；具体可用性取决于浏览器与认证器。 |
| 官方 Chromium 扩展 | 内置官方扩展可信来源和账户 WebAuthn API；对应客户端版本仍需提供登录入口。 |
| 官方桌面端 | 信任 `bw-desktop-file://bundle` 来源，提供 WebAuthn 连接页面兼容、设置对话框与 Windows 原生凭据功能标记。 |
| 官方移动端 | 提供带回调处理的移动 WebAuthn 连接页面，用于验证流程；这不等于每个移动版本都支持账户 Passkey 登录。 |
| 其他浏览器扩展 | 取决于扩展自身的 WebAuthn/RP ID 支持和客户端实现，不能只按浏览器能力推断。 |

仓库提供的是协议兼容能力，不是所有设备的验收矩阵。反馈时请写明客户端版本、操作系统、浏览器、认证器，以及失败的是账户登录、PRF 解锁还是 2FA。

## 连接页面与部署

官方客户端的验证流程可能使用 `/webauthn-connector.html`、`/webauthn-mobile-connector.html` 及配套 JS。必须保留精确 URL：返回 SPA 首页、重定向掉 `.html` 或额外施加嵌入限制，都可能破坏协议。Worker 为桌面/浏览器连接页面单独放行嵌入，页面代码会验证父窗口。

使用当前 Wrangler 的 `html_handling = "none"` 配置。`HIDE_WEB_VAULT=1` 也会隐藏连接页面资源，选择客户端登录方式时需要考虑这一点。更换域名或 RP ID 可能导致已有凭证不可用，参见 [配置与密钥](/zh/guide/deployment/configuration)。

## PRF 密钥处理与离线使用

前端从认证器 PRF 输出派生加密与认证密钥，在本地解开包装后的用户密钥。PRF 输出不发送到 NodeWarden 服务端。`webauthn_credentials` 保存登记的公钥凭证和加密密钥集，认证器私钥留在认证器中。

账户登录仍需连接服务器。离线解锁是独立流程，需要事先缓存密码库数据和离线解锁记录；依赖前请先阅读 [离线使用](/zh/guide/client/offline-usage)。

## 排错

- 创建失败：检查 HTTPS、WebAuthn 能力、五个凭证上限，以及 RP ID 和来源配置。
- 验证成功但密码库仍锁定：检查是否保存了解锁密钥集，以及当前认证器能否返回 PRF 输出，必要时使用主密码。
- 官方客户端验证弹窗失败：检查连接页面是否重定向、返回 `404` 或 SPA HTML、出现嵌入策略错误，并检查代理和 `HIDE_WEB_VAULT`。
- 客户端没有 Passkey 入口：先确认该客户端的功能支持，服务端不能替它增加 UI。

## API 与实现

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| `GET` | `/identity/accounts/webauthn/assertion-options` | 公开的账户登录挑战。 |
| `POST` | `/identity/connect/token` | `grant_type=webauthn` 账户 Passkey 认证。 |
| `GET`, `POST`, `PUT` | `/api/webauthn` | 列出、创建凭证或更新加密密钥集。 |
| `POST` | `/api/webauthn/attestation-options` | 验证主密码后获取注册选项。 |
| `POST` | `/api/webauthn/assertion-options` | 获取更新凭证密钥集所需的验证选项。 |
| `POST` | `/api/webauthn/{id}/delete` | 验证后删除凭证。 |

实现见 `src/handlers/account-passkeys.ts`、`src/utils/account-passkeys.ts`、`src/utils/origins.ts` 和 `webapp/src/lib/account-passkeys.ts`。连接页面回归检查使用 `npm run test:webauthn-connectors`，更多账户接口见 [API 参考](/zh/guide/core/api-reference)。
