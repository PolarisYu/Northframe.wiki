# Northframe Wiki

Northframe 是一个**内容优先的个人博客发布系统**：Next.js 16 静态公开站 + 独立块感知 Northframe Editor 写作台 + Fastify/SQLite 服务，采用 MIT 开源协议。

> 发布状态：正式版 **`v0.1.1`** 已于 2026-12-25 发布（`main`、annotated tag、GitHub Release），包含移动端顶栏触摸导航修复；生产与演示站均已切换至 `v0.1.1`。

## 它解决什么问题

- **Markdown 是唯一事实源**：文章、草稿、站点设置都是普通文件，便于迁移、审查和备份；编辑只替换当前块的精确源码偏移，不经过 HTML→Markdown 往返。
- **公开展示是全静态的**：公开页面在构建时导出，不依赖运行时数据库；阅读计数、评论与留言板通过同源 Fastify API 提供。
- **不打断的即时写作体验**：Northframe Editor 支持 Typora 式原位内联编辑、双栏源码/公开模板预览同步滚动、源码无损语法高亮、IndexedDB 本地恢复、草稿 ETag/`If-Match` 冲突检测与已发布文章修订快照。
- **完整的后台运维**：文章/草稿统一管理、媒体库与私有媒体、评论审核、站点设置、发布构建、历史版本回滚、备份/恢复、审计日志、聚合统计仪表板、版本信息页（Northframe / Northframe Editor、开源依赖与参考项目、许可与归属）。
- **统计仪表板**：累计/篇均/最高单篇阅读指标、文章阅读排行、站点内容构成双环图（文章状态 + 排名前 5 标签与其他标签占比）、分类分布、评论审核状态与文章明细表；只保存聚合计数，不记录 IP、User-Agent 或单访客记录。
- **默认收紧的登录与安全边界**：管理员 scrypt 密码哈希、会话 + CSRF、可选 TOTP 二次验证（支持本地生成二维码扫描绑定）与一次性恢复码、WebAuthn 通行密钥（免密登录 / 第二因素）、默认关闭的 OIDC SSO、可配置空闲超时与活动会话吊销；公开/私有/草稿目录隔离，Host / 路由级 Origin / Fetch-Metadata / CSP / 限流 / 权限分离；真实内容与密钥不进入 Git。
- **可选 MCP 接口**：默认关闭，独立 Bearer Token、严格作用域、人工审批发布/回滚，不复用后台会话。
- **轻量自托管**：Node.js 24 + 内置 `node:sqlite`，不需要 Redis 或 PostgreSQL；唯一原生依赖是 `sharp`。

## 五套文章版式

Metro Technical、Editorial Serif、Swiss Research、Photo Journal、Project Log。每篇文章通过 front matter 中的 `template` 选择版式；共享 `@northframe/article-view` 模板壳同时用于公开站与后台编辑预览。

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](Quick-Start) | 环境要求、启动、端口、管理员初始化、目录与构建验证命令 |
| [架构总览](Architecture) | 仓库结构、运行拓扑、内容/数据目录、认证与安全模型、发布管线 |
| [公开站点与阅读体验](Public-Site) | 页面、五套版式、`:::` 指令、代码块、公式/Mermaid、动态背景、图集与评论 |
| [写作台与媒体](Authoring) | 统一文章/草稿工作台、Northframe Editor、语法高亮、修订、媒体与私有媒体、账号安全、统计面板、版本信息页 |
| [发布、回滚与备份](Publishing) | 静态发布管线、原子提升、回滚、备份恢复、定时保留与审计 |
| [MCP 接口](MCP) | 可选 MCP 的认证、权限边界、工具与人工审批（默认关闭） |
| [测试与 CI](Testing-and-CI) | 本地验证命令、当前测试覆盖、产物隔离与 CI 工作流 |
| [演示视频](Demo-Videos) | 新版编辑器、统计图表、账号安全、发布回滚、代码块、动态背景与相册动态演示 |

## 演示视频

所有演示画面均来自**演示站合成内容**或仓库内置合成示例，不含真实文章、照片、凭据或私有地址。内嵌版为循环 GIF，完整 MP4 见 [演示视频](Demo-Videos) 页面。

## 相关文档

- [README](https://github.com/PolarisYu/Northframe/blob/main/README.md) / [README (English)](https://github.com/PolarisYu/Northframe/blob/main/README_EN.md)
- [正式版发布说明](https://github.com/PolarisYu/Northframe/blob/main/docs/RELEASE_NOTES.md)
- [安全策略](https://github.com/PolarisYu/Northframe/blob/main/SECURITY.md)
- [Roadmap](https://github.com/PolarisYu/Northframe/blob/main/docs/ROADMAP.md)
