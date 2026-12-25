# 公开站点与阅读体验

## 页面与导航

公开站是 Next.js 16 静态导出，不依赖运行时数据库。内置页面包括：

- 首页、文章归档、搜索页、文章页（支持五套版式）、关于页、工具页、留言板
- RSS（`/feed.xml`）、Sitemap（`/sitemap.xml`）、`robots.txt`、公开 404 页面
- 可选启用的常见页面（设置中开启后加入导航与 Sitemap）：友链、项目、近况、书影音、资源导航、更新日志
- 私有文章运行时页面（仅公开 host，密码解锁后以文章作用域授权阅读）

首页采用 Metro × NextMe 风格；支持浅/暗主题与站点强调色；窄屏导航可横向滚动而不是直接隐藏。

## 五套文章版式

通过 front matter 的 `template` 选择版式，默认 `metro-technical`：

- **Metro Technical**：长文技术文章，左侧可跳转章节目录、较窄阅读列、代码/表格/图注
- **Editorial Serif**：居中衬线阅读列与缓慢阅读节奏
- **Swiss Research**：章节编号、研究表格、公式与可折叠目录
- **Photo Journal**：大标题封面、拍立得堆叠、`:::gallery` 图集与灯箱
- **Project Log**：进度节点、状态清单与工程日志

封面支持可选的 `coverPosition` 焦点（X/Y 百分比偏移）与响应式裁切；没有封面时，卡片可从正文首张可用图片提取缩略图。五套模板共用 `@northframe/article-view` 模板壳和 `nf-prose-preview` 渲染样式，公开站与后台预览保持一致。

## 结构化内容与指令

除标准 GFM Markdown（任务列表、表格、粗体/斜体/删除线、行内与围栏代码）外，公开站支持块级 `:::` 指令：

| 指令 | 渲染 |
| --- | --- |
| `:::tip` / `:::note` / `:::info` / `:::warning` / `:::danger` / `:::success` | 不同语义色的提示块 |
| `:::details 摘要` | 原生 `<details>` 折叠块 |
| `:::gallery 标题` | 图集（Photo Journal 画廊） |

- 指令支持 `::: name` 与 `:::name`，允许行首最多三个空格；结束行是单独的 `:::`。
- 未知名称、未闭合或游离标记会按原始 Markdown 显示，不会静默吞掉内容。
- 围栏代码块（``` 或 `~~~`）内的 `:::` 不会解析，适合写文档示例。
- 指令内部与普通文章一样经过 `react-markdown` + `rehype-sanitize` 白名单清洗，标题按纯文本渲染；脚本、事件处理器、iframe 与危险 URL 会被移除。
- `:::gallery` 每行一张 `![alt](src "caption")`；允许 `/media/...`、`/private-media/...`、站内根路径与 `https://...`，拒绝协议相对地址、`data:` 与 `javascript:`。后续非图片文本行会作为上一张图片的图注。
- 数学公式使用 KaTeX（`$$...$$` 块级与行内公式），Mermaid 图表由客户端按需懒加载渲染；私有文章阅读页保留源码，不执行外源脚本。
- 标题自动生成稳定锚点，文章目录与标题共享碰撞安全的 ID 空间（包括指令片段内标题）。

## 代码块体验

代码块采用标题栏 + 本地语言 SVG logo + 语言名 + 可选文件名注释：

- 支持常见 192 种语法高亮 grammar；显式语言标签优先，未标注使用自动检测，`text/txt/plaintext` 保持纯文本。
- 一键复制按钮与短时反馈。
- 超长代码块默认在安全高度折叠，可点击「展开全部」在 200ms 内平滑展开/折叠；滚轮在代码块内滚动时不会阻挡页面继续纵向滚动。
- 语言图标来自本地 SVG 资源，无外部 CDN 请求。

![代码块交互演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/code-block-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/code-block-demo.mp4)

## 动态背景（Pixel Macintosh）

站点可在**宽屏桌面（≥1024px）、默认仅首页**启用内置动态背景，设置位于后台「站点设置 → 动态背景」：

- 内置 `pixel-macintosh` 主题：倾斜的像素图标场、四个小 Macintosh 窗口（FILES / EDITOR+TERMINAL / POST.MD / PUBLISH）、缓慢相机平移与鼠标视差。
- 画布 `pointer-events: none`，正文、导航和交互控件始终位于上层，不会被遮挡。
- 浅/暗主题自动切换 ink 配色与页面底色，并通过内容加权的底色遮罩保证小字与正文清晰。
- 首页默认自动开启（可用 `defaultOn` 配置），离开首页时播放左到右像素淡出；用户开关偏好保存在 `localStorage`（`nf-dynamic-bg`），窄屏不渲染。
- `prefers-reduced-motion: reduce` 只渲染静态帧；引擎按需懒加载，不增加首屏公开 bundle。
- 支持 `grey / blue / mint / rose` 配色和 `macintosh / keycap / terminal / minimal` 开关变体；默认是 44×44 像素 Macintosh 开关。

![动态背景演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/camera-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/camera-demo.mp4)

## 摄影、媒体与 Photo Journal 图集

- 媒体文件按内容 SHA-256 寻址存储为 WebP，原始上传经过大小、像素、类型校验并移除 EXIF；自动生成 960/1600px 展示派生图，支持响应式来源集。
- Photo Journal 支持图集封面、堆叠翻阅、平铺两列网格、FLIP 布局过渡、灯箱放大/拖动平移与返回堆叠；懒加载与滚动由独立客户端组件处理。
- 所有公开演示使用 `examples/content/public/posts/demo-photo-journal.md` 与 `apps/web/public/demo/travel-01..12.svg` 的合成 SVG 示例（9 横 3 竖，共 12 张）。

![Photo Journal 相册版面示例演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/example-album-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/example-album-demo.mp4)

## 评论与留言板

公开文章页与 `/guestbook/` 复用同一套 SQLite 评论存储：

- 公开提交默认进入**待审核**队列；只有管理员审核通过后显示在公开页面。
- 支持回复已通过的评论；可按页面筛选、批量审核/拒绝/删除。
- 防滥用：蜜罐字段、最短提交时间、屏蔽词（命中直接拒绝且仍进入审核记录）、按页面/IP 与全局 IP 限流、固定上限待审队列、读取评论限流。
- 不保存 IP 地址；只保存带服务端盐的 HMAC 用于限流键。
- 正文以 React 转义纯文本展示，不执行 HTML；网站链接只接受 `https://` 并安全打开。

## 搜索、SEO 与阅读细节

- 全站 canonical、Open Graph / Twitter 卡片、默认 1200×630 分享图（SVG 自动回退）、JSON-LD（WebSite / Person / BlogPosting / BreadcrumbList）、favicon 与私有页 `noindex`。
- 静态导出保持内容优先，页面级动画与重组件按需客户端加载；`prefers-reduced-motion` 被尊重。
- 文章页支持阅读列、目录锚点、代码块折叠、图集灯箱、评论与统计计数；导航滚动隐藏/显示与回到顶部由独立客户端组件处理，仅键盘焦点会保持顶栏展开，触摸导航残留焦点不会阻止下拉收起。
- 公开站不包含任何第三方统计脚本；`analytics` 仅保留受限的 `snippetId` 预留字段。
