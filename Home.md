# Northframe Wiki

Northframe 是一个**内容优先的个人博客发布系统**：Next.js 16 静态公开站 + Vditor 写作台 + Fastify/SQLite 服务，采用 MIT 开源协议。

> 当前公开版本：**`v0.1.0-beta.4`**

## 它解决什么问题

- **Markdown 是唯一事实源**：文章、草稿、站点设置都是普通文件，便于迁移、审查和备份。
- **公开展示是全静态的**：公开页面在构建时导出，不依赖运行时数据库；阅读计数、评论与留言板通过同源 Fastify API 提供。
- **接近 Typora 的写作体验**：Vditor IR 实时渲染，桌面分栏源码 + 预览，IndexedDB 本地恢复，草稿 ETag 冲突检测。
- **完整的后台运维**：文章/修订、媒体库与私有媒体、评论审核、站点设置、发布构建、历史版本回滚、备份/恢复、聚合统计、审计日志。
- **默认收紧的安全边界**：公开/私有/草稿目录隔离，Host / 路由级 Origin / Fetch-Metadata / CSRF / CSP / 限流 / 权限分离；真实内容与密钥不进入 Git。
- **可选 MCP 接口**：默认关闭，独立 Bearer Token、严格作用域、人工审批发布/回滚，不复用后台会话。
- **轻量自托管**：Node.js 24 + 内置 `node:sqlite`，不需要 Redis 或 PostgreSQL。

## 五套文章版式

Metro Technical、Editorial Serif、Swiss Research、Photo Journal、Project Log。每篇文章通过 front matter 中的 `template` 选择版式。

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](Quick-Start) | 环境要求、启动、端口、管理员初始化、构建与验证命令 |
| [架构总览](Architecture) | 仓库结构、运行拓扑、内容/数据目录与安全模型 |
| [公开站点与阅读体验](Public-Site) | 页面、版式、提示块、代码块、动态背景、相册与评论 |
| [写作台与媒体](Authoring) | Vditor 分栏工作台、版本化草稿、文章修订、媒体库与私有媒体 |
| [发布、回滚与备份](Publishing) | 静态发布管线、原子提升、回滚、备份恢复、定时保留 |
| [MCP 接口](MCP) | 可选 MCP 的权限边界、工具与审批流程（默认关闭） |
| [测试与 CI](Testing-and-CI) | 本地验证命令、测试覆盖、CI 工作流 |
| [演示视频](Demo-Videos) | 动态背景、代码块、Vditor 写作台、发布与回滚的动态演示 |

## 演示视频

所有演示的内嵌版均为循环动画 GIF，完整 MP4 见 [演示视频](Demo-Videos) 页面。公开 Wiki 只收录合成演示内容。

## 相关文档

- [README](https://github.com/PolarisYu/Northframe/blob/main/README.md) / [README (English)](https://github.com/PolarisYu/Northframe/blob/main/README_EN.md)
- [Beta 发布说明](https://github.com/PolarisYu/Northframe/blob/main/docs/BETA_RELEASE.md)
- [安全策略](https://github.com/PolarisYu/Northframe/blob/main/SECURITY.md)
- [Roadmap](https://github.com/PolarisYu/Northframe/blob/main/docs/ROADMAP.md)
