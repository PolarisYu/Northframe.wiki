# 发布、回滚与备份

## 静态发布管线

```text
draft -> 严格 public schema 校验 -> content/public/posts/<slug>.md
      -> 固定参数 Next.js build（单飞互斥）
      -> 静态导出 RSC 规范化 -> .br/.gz 预压缩
      -> 金丝雀/版式预览/路径隔离扫描
      -> staged 目录原子替换 current release（previous 保留）
```

- 每次构建使用固定可执行文件与参数，不拼接 shell 命令
- 同一时间只允许一个 build/rollback；冲突请求返回 409
- 构建超时或失败不会影响当前线上 release
- `storage/releases/` 保留 `current`、`previous` 与最多 4 个历史版本，可按 ID 回滚

![站点发布与回滚演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/publish-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/publish-demo.mp4) · 时长 26.5s · 1920×1080

> 演示中所有 release ID、日期、文件数、日志与站点地址均为合成演示数据。

## 回滚

- 无参数回滚：交换 `current` 与 `previous`
- 按 release ID 回滚：从历史版本中恢复指定版本
- 回滚与构建共享单飞互斥与频率限制；失败时保留可重试状态

## 备份与恢复

后台 **备份** 页面与 `/api/v1/admin/backups` 提供：

- 创建：`content/`、公开/私有媒体、`media-library.json`、SQLite `VACUUM INTO` 快照的流式 `.tar.gz`
- SHA-256 清单 sidecar；校验、下载、删除与恢复均只允许管理员会话 + CSRF
- 恢复前先校验归档完整性与路径安全；恢复前自动创建安全备份
- 内容/媒体目录原子替换；SQLite 快照写入 `northframe.db.restore-pending`，**下次重启服务**时应用；重启前拒绝写入并返回 503
- 限制：提取后 20,000 文件 / 1 GiB，数据库快照最大 256 MiB

### 自动备份与时区保留

- 生产默认每 **24 小时**自动备份一次，保留最新 **7** 份归档
- 通过 `NORTHFRAME_BACKUP_SCHEDULE_HOURS`（`0` 关闭）与 `NORTHFRAME_BACKUP_RETENTION`（1–100）配置；开发/测试默认关闭
- 调度状态来自备份目录，重启不会重复创建；恢复/待重启或手动备份期间自动跳过
- 备份清单记录触发类型：`manual`、`scheduled`、`safety`

### 恢复演练

已在一次性副本中验证：创建备份 → 篡改内容/媒体/删除评论 → 恢复（安全备份 + pending 数据库）→ 重启前写入 503 → 重启服务后数据恢复并可继续写入。生产部署后建议在隔离副本中周期性重复恢复演练。

## MCP（可选）

MCP 默认关闭，详见 [MCP 接口](MCP) 页面与仓库 `docs/MCP.md`。
