# 排错清单

## 部署后 API 500

检查：

- D1 是否绑定为 `DB`。
- JWT_SECRET 是否存在、长度是否至少 32。
- JWT_SECRET 是否仍是示例值。
- Worker 日志里是否有数据库初始化错误。
- `NOTIFICATIONS_HUB` Durable Object 是否迁移/绑定成功。

## 注册失败

常见原因：

- JWT_SECRET 弱或缺失。
- 邮箱格式错误。
- 前端没有提交 publicKey / encryptedPrivateKey。
- KDF 参数低于最低要求。
- 后续用户没有邀请码。

## 官方客户端登录失败

检查：

- 服务器 URL 不要带 `/api`。
- 客户端是否能访问 `/identity/accounts/prelogin`。
- 密码是否正确。
- TOTP 是否需要。
- 账号是否被禁用。
- 登录失败次数是否触发临时锁定。

## 同步成功但客户端打不开库

重点检查：

- 某条 cipher 的 `name` 是否不是有效 EncString。
- 附件 `fileName` 是否不是有效 EncString。
- SSH key 是否缺 `keyFingerprint`。
- `UserDecryptionOptions` 是否被改坏。
- 最近是否导入了异常数据。

## 附件下载 401

可能原因：

- 下载 token 过期。
- token 已被使用过一次。
- JWT_SECRET 变了。
- cipherId 或 attachmentId 不匹配。

## 远程备份失败

检查：

- WebDAV URL 是否以 `http://` 或 `https://` 开头。
- WebDAV 用户名/密码是否正确。
- S3 endpoint、bucket、access key、secret key 是否完整。
- 远程路径是否有权限创建目录。
- Worker 是否能访问目标存储。
- 是否已有备份/还原任务占用运行锁。

## 还原失败

检查：

- ZIP 是否来自 NodeWarden 实例备份。
- 文件名 hash 是否匹配。
- 目标实例是否已有 vault/send 数据，是否需要勾选 replace existing。
- 附件存储是否绑定。
- KV 模式是否遇到大附件。

## 页面或静态资源返回 404

先检查运行时 `HIDE_WEB_VAULT` 是否为 `1`。该设置会隐藏前端及 WebAuthn 连接页面，客户端 API 仍可用。删除变量或改为非 `1` 后恢复；PWA 可能因本地缓存仍能打开。也检查前端构建和 `ASSETS` 绑定。

## 注册提示浏览器加密不可用

使用 HTTPS 和支持 Web Crypto 的浏览器。Web Vault 在生成账户密钥前检查安全上下文与加密能力，避免把浏览器环境错误当作账号或 D1 问题。

## CLI 拿到 token 后仍登录失败

检查 `POST /api/accounts/key-management/user-key-id` 是否返回 404，或 sync 缺少相关字段。升级到包含该接口的服务端，并检查 D1 自动补列日志。该 ID 同值重试和并发回填应返回空 200，不要为兼容性问题重置主密码或删除账号。

## WebSocket 返回 401 或不再推送

使用 Bearer 请求头重新协商，并用新 `connectionToken` 连接 `/notifications/hub?id=...`。票据仅有效 60 秒且只能消费一次；旧的 `access_token=<JWT>` URL 不再认证。检查代理是否保留 Upgrade、请求头和票据参数。

## 条目保存提示冲突

这表示服务器已有更新或保存期间发生了并发修改。先复制草稿中需要保留的内容，重新打开最新条目后再修改。完整更新中省略的备注和自定义字段表示清空，集成方不能再依靠省略这些字段保留旧值。
