# 发布、回滚与备份

## 静态发布管线

```text
draft -> 严格 public schema 校验 -> content/public/posts/<slug>.md
      -> 固定参数 Next.js build（单飞互斥、限时）
      -> 静态导出 RSC 规范化 -> .br/.gz 预压缩
      -> 私有/草稿金丝雀、版式预览与路径隔离扫描
      -> staged 目录原子替换 current release（保留 previous 与历史版本）
```

- 每次构建使用固定可执行文件与参数，不拼接 shell 命令。
- 后台「发布」页面显示状态（`idle` / `building` / `scanning` / `promoting` / `failed`）、当前/回滚版本、文件数与构建日志。
- 同一时间只允许一个 build/rollback（单飞互斥）；冲突请求返回 409；构建失败、超时或扫描失败保留当前 release。
- 构建后扫描私有/草稿金丝雀与意外设计预览路由；只有公开内容输入进入构建。
- `storage/releases/` 保留 `current`、`previous` 与最多 4 个历史版本，可按 release ID 恢复；所有发布/回滚操作需要管理员会话 + CSRF + 发布限流。

![站点发布与回滚演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/publish-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/publish-demo.mp4)

> 演示中的 release ID、日期、文件数、日志与站点地址均为合成演示数据。

## 回滚

- 无参数回滚：原子交换 `current` 与 `previous`。
- 按 release ID 回滚：从历史版本中恢复指定版本并更新 release 记录。
- 回滚与构建共享互斥锁和频率限制；失败时保留可重试状态；回滚会写入审计日志。

## 备份与恢复

后台「备份与恢复」页面与 `/api/v1/admin/backups` 提供：

- **创建归档**：`content/`（公开、草稿、私有、回收与修订）、公开/私有媒体、`media-library.json` 说明、SQLite `VACUUM INTO` 快照的流式 `.tar.gz`。
- **校验与下载**：每个归档附带 SHA-256 清单 sidecar；页面提供校验、下载、删除与恢复；所有操作仅允许管理员会话 + CSRF。
- **恢复流程**：
  1. 校验归档 SHA-256、tar 头与成员路径安全（拒绝路径穿越/危险链接/超限归档）。
  2. 覆盖前自动创建一份安全备份（`safety` 触发）。
  3. 原子替换内容与媒体目录；SQLite 快照写入 `northframe.db.restore-pending`。
  4. **下次启动服务**时应用 pending 快照；在重启前写接口返回 503，避免覆盖正在使用的 WAL 数据库。
  5. 恢复后静态发布目录不包含在备份中，请重启并执行一次「发布站点」。
- 限制：提取后最多 20,000 个文件 / 1 GiB；数据库快照最大 256 MiB。
- 恢复失败支持回滚已替换的目录与数据库暂存状态。

### 自动备份与保留策略

- 生产环境默认每 **24 小时**自动备份一次，保留最新 **7** 份归档并清理更旧归档。
- 通过 `NORTHFRAME_BACKUP_SCHEDULE_HOURS`（`0` 关闭）与 `NORTHFRAME_BACKUP_RETENTION`（1–100）配置；开发/测试默认关闭自动备份。
- 调度状态来自备份目录，重启不会重复创建；恢复/待重启或手动备份期间自动跳过。
- 备份清单记录触发类型：`manual`、`scheduled`、`safety`。
- 备份归档包含私有内容与数据库快照，请定期下载到独立存储并妥善保管。

### 恢复演练

已在一次性隔离副本中验证：创建备份 → 篡改内容/媒体/删除评论 → 恢复（自动安全备份 + pending 数据库）→ 重启前写入 503 → 重启服务后数据恢复并可继续写入。生产部署后建议在隔离副本中周期性重复恢复演练。

## 审计日志

后台「审计」页面与 `audit_log` 表记录管理员和 MCP 的变更事件：

- 字段仅包含 actor、action、target、时间（最新 5000 条）；不保存请求正文、密码、Token、评论正文或媒体内容。
- 覆盖登录/登出、凭据/账号安全、TOTP/恢复码/Passkey/OIDC、会话吊销、草稿/文章/媒体/设置/评论/备份/发布/回滚/MCP Token 与审批等操作。
- 审计页面只读，仅管理员会话可访问。

## MCP 发起的发布 / 回滚

启用 MCP 后，`publish:run` 与 `release:rollback` 工具不会直接执行操作，而是在后台创建人工审批项（默认 15 分钟有效、最长 60 分钟、单次使用）。管理员在账号页的 MCP 审批队列确认后，才会触发与手动操作相同的构建/回滚管线；失败、过期、Token 撤销或拒绝都会更新审批状态并写入审计。详见 [MCP 接口](MCP)。
