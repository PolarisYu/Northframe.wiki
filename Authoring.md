# 写作台与媒体

## Vditor 写作台

管理后台的 **Editor Lab** 使用 Vditor 4.0.1 作为唯一编辑器核心：

- 桌面分栏：Markdown 源码（SV）实时预览，滚动同步
- 移动/窄屏：单栏即时渲染（IR），源码与预览不会同时渲染两份
- IndexedDB 本地恢复、服务端版本化草稿与 SHA-256 ETag / `If-Match` 冲突检测
- 提示块、公式、Mermaid、图库的结构化预览
- 文章内图片可上传/粘贴，客户端校验类型与大小，服务端转 WebP
- 保留 `<br>` 换行与 Markdown 往返保真规则（`serializeVditorIr()`）

![Vditor 写作工作台演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/editor-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/editor-demo.mp4) · 时长 30.0s · 1920×1080

## 草稿、文章与修订

- 草稿位于 `content/drafts/`，由服务端校验 YAML/正文 schema，原子写入
- 草稿/文章修改使用 ETag，版本冲突返回 409，避免静默覆盖
- 已发布文章可原位编辑，支持历史修订快照与恢复
- 支持转为私有（从公开构建中移除）、移入回收站（`content/trash`）与软删除
- 篇幅较大的修订与差异功能仍在 Roadmap 的后续项中

## 媒体库与图片管线

上传 `POST /api/v1/admin/media`（需要管理员会话 + CSRF）接受 JPEG、PNG、WebP、AVIF、静态 GIF：

- 最大 12 MiB、最大 4000 万像素、长边上限 2560 px（不放大）
- 通过 `sharp` 校验并转为 WebP（quality 82），移除 EXIF 等元数据
- 文件按内容 SHA-256 寻址存放于 `storage/media/ab/cd/<digest>.webp`
- 自动生成 960 / 1600 px 展示派生图（供 Photo Journal）
- 媒体库支持筛选、标签、alt/caption sidecar、引用扫描与孤儿清理
- 私有媒体单独存放并通过 `/private/<slug>/media/...` 的文章授权与引用校验交付

## 评论区与设置

- 评论管理支持待审核 / 已通过 / 已拒绝 / 全部队列、分页、搜索、批量操作、回复与屏蔽词
- 站点设置编辑 `site.yaml`：站点名称/链接、导航、社交链接、主题、动态背景、SEO 等
- 设置页会校验严格 schema 与可访问的 media 路径
