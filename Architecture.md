# 架构总览

## 仓库结构

```text
apps/
  web/                Next.js 16 静态公开站、五套文章版式、设计预览、工具/留言板/RSS/Sitemap
  admin/              Vite + React 19 管理后台（统一文章/草稿编辑器、统计、版本信息、媒体、设置、评论、发布、备份、审计、账号安全）
  service/            Fastify 5 + 内置 node:sqlite 单体服务
packages/
  content/            Zod 内容/站点设置 schema、Markdown/YAML 加载与校验
  editor/             @northframe/editor 独立块感知 Markdown 编辑器（零业务依赖，适配器驱动）
  article-view/       @northframe/article-view 共享五套文章模板壳
  ui/                 设计 tokens、组件样式、共享 Markdown 清洗/KaTeX/Mermaid/directives 渲染器
docs/                 功能、部署、安全、版式与路线图文档
examples/             公开/私有/草稿合成示例内容
scripts/              构建规范化、预压缩、产物隔离扫描、迁移等脚本
```

### 独立编辑器与共享模板

- `@northframe/editor` 是公开文章编辑器与草稿编辑器的唯一内核：块扫描保留精确源码偏移，支持即时/源码/双栏/只读预览四种模式、无损语法高亮、图片粘贴/拖拽上传、锚点双向滚动同步与本地恢复。旧的 Vditor、Cherry Markdown、CodeMirror 包装与依赖均已移除。
- `@northframe/article-view` 提供 Metro Technical、Editorial Serif、Swiss Research、Photo Journal、Project Log 五套模板壳；公开站与后台预览共用同一 DOM 结构与 `nf-prose-preview` 样式管线，避免“预览与线上不一致”。
- `packages/editor` 不引用 Northframe 业务代码或 API；宿主通过 `EditorAdapter` 注入 Markdown 渲染、模板预览、上传与主题。

## 运行拓扑

开发模式下，公开站（3000）、管理后台（5173）和服务（4100）各自运行；服务只绑定回环地址。生产模式下，单个 Fastify 服务可同时提供：

- 公开静态站（按 `NORTHFRAME_PUBLIC_ORIGIN` 的 Host 约束）
- 管理后台 SPA（仅在 `NORTHFRAME_ADMIN_ORIGIN` 且开启 `NORTHFRAME_SERVE_ADMIN_STATIC` 时可访问）
- `/api/v1/*`、`/media/*`、`/private-media/*` 媒体与 API 路由
- 私有文章运行时页面（`/private/<slug>/`，仅公开 host）
- 可选 MCP 端点（`/mcp`，仅在 MCP/admin host 且明确启用时可用）

反向代理（如 Caddy）终止 HTTPS，并把原始 Host 转发给服务。服务层执行 Host 隔离、Origin/Fetch-Metadata 校验、CSRF 与会话校验；公开和管理 API 响应带 `no-store` 与 `noindex` 防护。静态资源使用带哈希的不可变缓存，HTML 保持可重新验证并携带预压缩 `.br`/`.gz`。

## 内容与数据目录

| 路径 | 作用 | 是否进入公开构建 |
| --- | --- | --- |
| `content/public/` | 公开 Markdown 文章与 `site.yaml` 站点设置 | 是 |
| `content/drafts/` | 版本化服务器草稿（含修订） | 否 |
| `content/private/` | 密码保护私有文章 | 否 |
| `content/trash/` | 下线/删除文章回收目录 | 否 |
| `content/revisions/` | 已发布文章修订快照（最多 20 份/篇） | 否 |
| `storage/media/` | 公开媒体（WebP，内容寻址）与 960/1600 派生图 | 仅运行时 `/media` |
| `storage/private-media/` | 私有媒体（按文章授权与引用交付） | 否 |
| `storage/backups/` | 备份归档、清单与保留 | 否 |
| `storage/releases/` | 静态发布版本 `current` / `previous` / 历史 | 公开构建产物 |
| `storage/northframe.db` | SQLite：阅读计数、评论、会话、安全状态、发布/审计等 | 否 |

SQLite 主要数据域：

- `article_views`：文章 slug、非负累计阅读数、`updated_at`（仅聚合计数，无访客标识）
- `comments` / `comment_blocklist`：评论、回复关系、审核状态、屏蔽词
- `admin_sessions` / `auth_challenges` / `admin_account` / `admin_totp` / `admin_recovery_codes` / `admin_passkeys`：会话、MFA、WebAuthn、凭据与恢复码
- `article_grants`：私有文章授权哈希、密码版本摘要与过期时间
- `audit_log`：actor / action / target / 时间（最新 5000 条）
- `mcp_tokens` / `mcp_approvals`：MCP 令牌哈希、作用域、过期与人工审批
- 发布、备份、文章/草稿等状态与元数据

默认路径可由 `NORTHFRAME_*` 环境变量覆盖；配置校验会拒绝把私有/草稿/存储/备份目录放在公开输出根内。SQLite 数据库与媒体只位于 `0600` 权限的数据目录。

## 发布管线

```text
draft (content/drafts/<slug>.md)
  -> 严格 public schema 校验并 promote
  -> content/public/posts/<slug>.md
  -> 固定参数 Next.js build（单飞互斥、限时）
  -> 静态导出规范化 -> 预压缩（.br/.gz）
  -> 私有/草稿金丝雀与设计预览路由扫描
  -> 原子 promote 到 storage/releases/current
  -> 保留 previous/ 与最多 4 个历史版本，可一键回滚
```

每次发布只读取公开内容输入；构建失败或扫描失败不会替换当前 release。详见 [发布、回滚与备份](Publishing)。

## 安全模型

- **目录隔离**：公开构建只读公开输入；私有、草稿与运行时文件不会进入公开输出，也不在仓库中提交。
- **Host / Origin 隔离**：公开与后台使用不同 hostname；公开 host 上访问管理 API 返回 404；管理 Origin 仅接受同源 `same-origin`，公开写接口仅接受公开 Origin。
- **会话与 CSRF**：管理员密码使用 scrypt 哈希；不透明 Session token 与每会话 CSRF token 以哈希形式存储；所有变更请求校验 Host + Origin + Fetch-Metadata + CSRF；敏感操作有独立限流，限流键不落库。
- **MFA 与登录**：支持 TOTP（RFC 6238，30 秒、6 位、SHA-1，防重放）、一次性恢复码（仅存哈希）、WebAuthn Passkey（免密登录或第二因素）、默认关闭的通用 OIDC SSO（PKCE + state cookie + JWKS 校验 + 邮箱/组允许列表）；账号页支持二维码扫描绑定 TOTP（浏览器本地生成内联 SVG QR，不调用外部服务）、会话空闲超时与活动会话查看/吊销；修改凭据立即注销全部旧会话。
- **私有文章与媒体**：文章作用域的授权 Cookie（窄 Path、HttpOnly、Secure）与私有媒体按文章授权及渲染后实际引用交付；密码轮换或授权过期立即失效；解锁接口按 IP/文章限流。
- **MCP 默认关闭**：`NORTHFRAME_MCP_ENABLED=false`；独立 Bearer Token、严格作用域、发布/回滚人工审批、kill switch。
- **输出隔离**：构建后扫描私有/草稿金丝雀、sourcemap、意外路径；失败会保留上一份可用 release。
- **审计与隐私**：审计仅记录 actor / action / target / 时间，不记录请求体、密码、Token、评论正文或媒体内容；阅读统计仅聚合计数，不持久化 IP/User-Agent。

更多细节见仓库中的 `SECURITY.md`、`docs/ADMIN.md`、`docs/PRIVATE.md`、`docs/AUTHENTICATION.md`、`docs/MEDIA.md`、`docs/MCP.md`。
