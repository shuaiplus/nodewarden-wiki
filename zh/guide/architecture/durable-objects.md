# Durable Objects 架构

NodeWarden 从 `src/index.ts` 导出 `NotificationsHub` 和 `BackupTransferRunner`。两份 Wrangler 配置都要保留它们的绑定和迁移条目，完整运行配置见 [Cloudflare 参数](/zh/guide/deployment/cloudflare)。

## NotificationsHub

`src/durable/notifications-hub.ts` 维护兼容 SignalR 的 WebSocket 连接，按握手选择 JSON 或 MessagePack。普通连接通过 `env.NOTIFICATIONS_HUB.idFromName(userId)` 路由，匿名登录请求连接使用审批请求 ID。

| 通知类型 | 用途 |
| --- | --- |
| `5` | 密码库同步通知，客户端重新读取真实数据。 |
| `11` | 登出通知，可定向到设备。 |
| `12` | 设备在线状态变化。 |
| `13` | 备份和还原进度。 |

hub 还负责保存和消费短期 WebSocket 连接票据。客户端先用 Bearer 认证协商，再将票据放入 WebSocket URL，不把访问 JWT 放入 URL，详见 [实时通知](/zh/guide/architecture/realtime-notifications)。

WebSocket tag 用于设备定向。`nw_uid`、`nw_did` 等内部身份参数由 Worker 认证后添加，客户端不应自行构造这些参数作为认证方式。

## BackupTransferRunner

`src/durable/backup-transfer-runner.ts` 通过单例对象协调指定目标备份、定时执行、远程还原和附件传输。调用方使用 `env.BACKUP_TRANSFER_RUNNER.idFromName('singleton')`。

| 内部路径 | 用途 |
| --- | --- |
| `/internal/run-configured-backup` | 执行选定目标的备份。 |
| `/internal/run-scheduled-backups` | 检查并运行到期目标。 |
| `/internal/restore-remote-backup` | 还原远程归档。 |
| `/internal/upload-attachment-chunk` | 传输附件分片。 |
| `/internal/download-remote-attachment` | 下载单个远程附件。 |
| `/internal/download-remote-attachment-batch` | 批量下载附件。 |

这些路径由内部 stub 调用，不是公开 HTTP 接口；公开操作经过需要管理员认证的备份路由。

任务租约保存在 Durable Object storage。当前代码的 `BACKUP_JOB_LEASE_MS` 为十分钟，`BACKUP_JOB_HEARTBEAT_MS` 将续租检查频率限制为三十秒。任务 token 防止一个任务释放另一个任务的租约，长任务需要持续触发续租并在结束时释放。

## 执行与维护边界

Durable Object 提供协调和执行上下文，不会取消平台的 CPU、时长、存储或连接限制。实际容量与费用取决于 Cloudflare 套餐及部署设置，不要依靠 wiki 中旧的固定配额或价格表规划容量。

重新部署不会清空持久化的 Durable Object storage，也不保证活动租约立刻消失。更新时保持迁移历史和对象命名稳定，判断备份是否卡住前先检查日志与任务状态。

## 排错

- 实时刷新失效：检查 `NOTIFICATIONS_HUB`、迁移类名、新协商的连接票据、代理的 WebSocket Upgrade 和 SignalR 握手错误。
- 备份无法启动：检查 `BACKUP_TRANSFER_RUNNER`、cron、目标定时配置、目标凭据，以及是否有活动任务或运行锁。
- 持续提示忙碌：检查错误和续租情况。确认任务已停止后，未续租的租约会到期；不要通过删除数据库或重置 Secret 清理。
- 进度停止：同时检查远端文件和最近备份结果，不能仅凭 WebSocket 进度中断判断备份失败。

相关文档：[远程备份流程](/zh/guide/backup/remote-flow)、[备份事故处理](/zh/guide/operations/backup-incidents)、[实时通知](/zh/guide/architecture/realtime-notifications)。
