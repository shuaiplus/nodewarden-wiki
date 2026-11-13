# 兼容性策略

NodeWarden 的兼容性目标是：常用官方 Bitwarden 客户端可以登录、同步、读写、上传附件和使用 Send。

## 不追求完整企业版协议

当前明确不实现：

- 组织
- 集合
- 成员权限
- SSO
- SCIM
- 企业策略

因此同步响应里 `collections` 和 `policies` 为空是预期行为。

## EncString 校验

密码项里的加密字段必须符合 Bitwarden EncString 形状。服务端会校验一些关键字段，避免坏数据进入 sync 响应。

例如：

- cipher name 必须是有效 EncString，sync 才会返回。
- login username/password/totp/uri 会被规范化。
- fields name/value 会被规范化。
- attachments fileName 必须有效，否则不会输出。

## Android 兼容点

当前代码里专门保留了一些 Android 客户端需要的字段：

- token payload 的 `email_verified`、`amr`。
- `UserDecryptionOptions` 和 camelCase `userDecryption`。
- SSH key 的 `keyFingerprint`。
- 附件对象的非空 `url`。
- 2FA 恢复码 provider 兼容不同历史值。

## 扩展密码项类型

Web 保险库与 `/api/sync` 支持 **银行账户**、**驾驶证**、**护照** 等 Bitwarden 扩展类型，与登录项、卡、身份、安全笔记、SSH 密钥等一并处理，并受 EncString 校验约束。

## 未知字段透传

密码项保存时会保留未知字段，输出时也会透传。这样客户端新增字段后，只要字段不和服务端控制字段冲突，就不会被 NodeWarden 吃掉。

服务端覆盖的字段主要是身份、归属、时间、权限、附件、删除/归档状态等。

## stale update 防护

客户端提交更新时如果带 `lastKnownRevisionDate`，服务端会判断客户端副本是否太旧。若服务端现有 `updatedAt` 比客户端已知时间新超过阈值，会拒绝更新，避免旧副本覆盖新数据。

## 发现兼容问题时怎么排查

优先看：

- 客户端版本。
- 出错前最后一次 `/api/sync` 响应。
- 失败的 cipher 是否有无效 EncString。
- 是否是 SSH key、FIDO2、附件或 UserDecryption 字段变化。
- 是否只有某个平台失败。

## 当前客户端响应兼容

`src/config-response.ts` 声明 API、identity、通知和图标地址，以及已支持的功能标记。返回的 Bitwarden 服务端版本来自 `LIMITS`，是兼容值，不是 NodeWarden 的包版本。配置、预登录、账户密钥、token 和 sync 响应需要一起维护；新客户端可能拿到 token 后，仍因字段或后续接口缺失而登录失败。

`POST /api/accounts/key-management/user-key-id` 支持新客户端（包括 CLI 2026.9+）的用户密钥 ID 回填。请求接受 `userKeyId` 或 `UserKeyId`，值为 32 位小写十六进制；它只是元数据，不能用于解密密码库。首次写入使用条件更新；同值重复或并发写入返回空 `200`，不同值拒绝。首次成功写入会更新密码库 revision，下一次 sync 返回 `UserKeyId`。

配置启用了桌面设置对话框和 `windows-native-credential-sync`，官方桌面与扩展来源集中在 `src/utils/origins.ts`。WebAuthn 连接页面及其响应头必须一起检查。账户登录、2FA、PRF 解锁与原生凭据集成的区别见 [Passkey 登录](/zh/guide/security/passkey-login)。
