# 架构总览

## 仓库结构

```text
apps/
  web/        Next.js 16 静态公开站、版式预览、文章/归档/搜索等页面
  admin/      Vite + React 管理后台（Vditor 写作台、媒体、设置、评论、发布、备份）
  service/    Fastify 5 + node:sqlite 服务
packages/
  content/    Zod 内容/站点设置 schema 与 Markdown 加载
  ui/         设计 tokens、样式与共享 Markdown 渲染器
docs/         架构、功能、部署、路线图等文档
examples/     公开/私有/草稿合成示例内容
scripts/      构建规范化、预压缩、产物隔离扫描、迁移等脚本
```

## 运行拓扑

开发模式下，公开站（3000）、管理后台（5173）和服务（4100）各自运行；服务只绑定回环地址。生产模式下，单个 Fastify 服务可同时提供：

- 公开静态站（按 `NORTHFRAME_PUBLIC_ORIGIN` 的 Host 约束）
- 管理后台 SPA（仅 `NORTHFRAME_ADMIN_ORIGIN` 可访问）
- `/api/v1/*` 与 `/media/*`
- 私有文章运行时页面与私有媒体路由

反向代理（如 Caddy）终止 HTTPS，并把原始 Host 转发给服务。服务层执行 Host 隔离、Origin/Fetch-Metadata 校验、CSRF 与会话校验。

## 内容与数据目录

| 路径 | 作用 | 是否进入公开构建 |
| --- | --- | --- |
| `content/public/` | 公开 Markdown 文章与站点设置 | 是 |
| `content/drafts/` | 版本化草稿 | 否 |
| `content/private/` | 密码保护文章 | 否 |
| `storage/media/` | 公开媒体（WebP，内容寻址） | 仅运行时 `/media` |
| `storage/private-media/` | 私有媒体（按文章授权交付） | 否 |
| `storage/backups/` | 备份归档、清单与保留 | 否 |
| `storage/releases/` | 静态发布版本、上一版本与历史 | 公开构建产物 |
| `storage/northframe.db` | SQLite（计数、评论、会话、草稿/文章索引、审计等） | 否 |

默认路径可由 `NORTHFRAME_*` 环境变量覆盖；配置校验会拒绝把私有/草稿/存储放在静态输出根内。

## 发布管线

```text
draft (content/drafts/<slug>.md)
  -> 严格 public schema 校验并 promote
  -> content/public/posts/<slug>.md
  -> 固定参数 Next.js build（单飞）
  -> 静态导出规范化 -> 预压缩（.br/.gz）
  -> 金丝雀/设计预览路由扫描
  -> 原子 promote 到 storage/releases/current
  -> 保留 previous/ 与最多 4 个历史版本，可一键回滚
```

详见 [发布、回滚与备份](Publishing)。

## 安全模型

- **目录隔离**：公开构建只读公开输入；私有、草稿与运行时文件不会进入公开输出，也不在仓库中提交。
- **Host/Origin 隔离**：公开与后台使用不同 hostname；公开 host 上访问管理 API 返回 404。
- **会话与 CSRF**：管理端使用 scrypt 密码哈希、哈希存储的不透明会话、每会话 CSRF token、Origin/Fetch-Metadata 检查与限流。
- **私有文章**：文章作用域的授权 Cookie（窄 Path、HttpOnly、Secure）与私有媒体按文章引用授权交付；密码轮换立即使既有授权失效。
- **MCP 默认关闭**：`NORTHFRAME_MCP_ENABLED=false`；独立 Bearer Token，作用域受限，发布/回滚需人工审批。
- **输出隔离**：构建后扫描私有/草稿金丝雀、sourcemap、意外路径；失败会保留上一份可用 release。
- **审计日志**：仅记录 actor / action / target / 时间，不记录请求体、密码、评论正文或文件内容。

更多细节见仓库中的 `SECURITY.md`、`docs/ADMIN.md`、`docs/PRIVATE.md`、`docs/MCP.md`。
