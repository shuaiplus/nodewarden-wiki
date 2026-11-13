# 常见问题

## JWT_SECRET 可以随便换吗

不可以。换了会导致旧 token 失效，备份配置 runtime 解密失败。正式环境应该用 Cloudflare Secret 长期保存。

## 忘记主密码能改数据库恢复吗

不能。`master_password_hash` 只是登录验证，不是 vault 解密密钥。改数据库无法解密已有密码库。

## 备份会备份 Send 吗

当前实例备份不导出 `sends` 表，也不导出 Send 文件。它主要备份用户、密码项、文件夹、域名规则、附件和备份配置。

## 为什么远程备份 ZIP 里没有附件文件

远程备份为了增量复用附件，附件正文单独放在远程 `attachments/` 目录。ZIP 的 manifest 记录引用。还原时会按需读取这些 blob。

本地完整导出勾选附件后，前端会拉取 blob 并重新打包成带附件文件的 ZIP。

## KV 模式为什么大附件失败

Cloudflare KV 单对象有大小限制。NodeWarden 在 KV 模式下会把附件/Send 文件限制压到 25 MiB。需要大附件请使用 R2。

## 更新后需要手动跑 SQL 吗

通常不需要。Worker 会根据 `config.schema.version` 自动运行幂等 schema 初始化。

## 第一个用户为什么是管理员

首次注册时，如果 `users` 表为空，服务端会把第一个用户设为 admin，并写入 `registered=true`。

## 密码安全检查会上传我的密码吗？

不会。Web 保险库用 Have I Been Pwned 的 **k-匿名** range API 检查「已泄露」：浏览器本地算 SHA-1 后，**只发送前 5 位十六进制**。「重复使用」和「弱密码」完全本地完成。该功能不经过 NodeWarden Worker。详见 [密码安全检查](/zh/guide/security/password-security)。

## 可以向 Bitwarden 官方反馈 NodeWarden 的问题吗

不要。NodeWarden 是独立项目，和 Bitwarden 官方无关。产品问题请在 [NodeWarden Issues](https://github.com/shuaiplus/NodeWarden/issues) 反馈。

## 文档写错了怎么反馈？

本站文档在独立仓库：[github.com/shuaiplus/nodewarden-wiki](https://github.com/shuaiplus/nodewarden-wiki)。

- **直接改：** 页面右上角 **在 GitHub 上编辑此页**，改完提 Pull Request。
- **不方便改：** 在 wiki 仓库开 [Issue](https://github.com/shuaiplus/nodewarden-wiki/issues)，写上页面链接和错误说明。
- **程序 Bug**（登录、同步、备份、客户端）：请用 NodeWarden 主仓库 Issue，不要开在 wiki 仓库。

## 配置了 JWT_SECRET，为什么仍提示缺失

将它配置在 Worker 运行时的“变量和机密”，并使用 Secret；构建变量只供构建过程使用，不能代替运行时 Secret。KV CLI 部署使用 `npx wrangler secret put JWT_SECRET -c wrangler.kv.toml`。更新时检查原 Secret 仍存在，不要重新生成。

## 重新部署为什么还需要邀请码

重新部署或删除 Worker 不会自动删除 D1 的用户和注册配置。绑定到原数据库时，实例继续按已有注册状态要求邀请码。已有实例升级应保留这些数据。

## 能只保留官方客户端访问吗

可以设置运行时 `HIDE_WEB_VAULT=1`，隐藏服务端前端页面和静态资源，保留客户端 API。缓存 PWA 仍可能打开，依赖 WebAuthn 连接页面的验证流程会受影响，详见 [配置与密钥](/zh/guide/deployment/configuration)。

## 生成器会自动保存密码或 SSH 私钥吗

不会自动写入密码库。选项保存在当前浏览器，SSH 密钥对只在页面内存中，离开或重新生成前先保存私钥，详见 [密码与密钥生成器](/zh/guide/core/generator)。
