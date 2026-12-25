# 写作台与媒体

## 统一文章 / 草稿工作台

管理后台的 **文章** 视图承载完整内容流程（原独立的 Editor Lab 实验页已移除）：

- **已发布 / 草稿 / 全部** 标签：全部视图混排草稿和已发布文章，草稿带徽标；支持按标题/slug/标签搜索、按分类筛选、按最近更新/发布时间/阅读量排序。
- **新建文章** 先创建服务器草稿并打开统一编辑器；草稿保存允许不完整元数据，转为公开时执行严格 public schema 校验。
- 已发布文章支持原位置编辑、保存修订快照、查看/恢复历史修订；保存/下线/删除使用 SHA-256 ETag 与 `If-Match`，过期请求返回 409 而不静默覆盖。
- 草稿可转为公开（两步确认并处理与公开文章的冲突）、转为私密（设置阅读密码）或删除；已发布文章可复制为新草稿、下线（生成新草稿并移出公开）或移入 `content/trash` 安全回收。
- 已发布文章和草稿使用同一个 **Northframe Editor** 编辑壳与同一套 front matter 表单（标题、slug、导语、分类、标签、封面与焦点、版式、可见性、置顶权重等）。

![Northframe Editor 文章与草稿统一编辑器](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/editor-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/editor-demo.mp4)

## Northframe Editor（`@northframe/editor`）

独立的块感知无损 Markdown 编辑器，不依赖任何 Northframe 业务模块：

### 四种模式

- **即时渲染（instant）**：渲染真实公开模板结构与块锚点。点击任意内容块，在原位替换成与正文同样式的内联 textarea（没有卡片、Done/Cancel 按钮或重复预览框）：
  - 输入即时同步源码，无需点击确认
  - 失焦或点击另一块自动提交并切换
  - `Enter` 拆分段落/标题并立即聚焦新块；段落开头 `Backspace` 合并到上一段
  - `Escape` 回退当前块修改；`Ctrl/Cmd+Enter` 提交；输入法组合期间不拦截快捷键
  - 底部「添加内容块」按钮在末尾新增并聚焦块
  - 空块提交时删除该块与一个相邻空行分隔符，避免空行堆积
- **仅源码（source）**：完整 Markdown 源码编辑，带行号栏、软换行（`pre-wrap`）、无损语法高亮与合并式撤销/重做（最多 100 个快照）。
- **双栏（split）**：左侧软换行源码（行号按折行后的实际视觉行高对齐），右侧共享公开模板预览；两侧按块锚点双向同步滚动（块内插值、模板头部基线、块间空隙处理、首尾钳制与防反馈锁）。**编辑器预览隐藏文章侧边目录栏**，让正文占满宽度；宽屏桌面自动选择双栏。
- **只读预览（preview）**：完整公开模板预览；移动端使用「编辑 / 公开预览」标签切换，公开预览隐藏工具栏。

### 源码保真与语法高亮

- 块扫描器为标题、段落、围栏代码、`:::` 指令、列表、引用、表格、公式、分隔线与 Setext 标题保留精确源码偏移；替换一个块不重写其他块、不改变 CRLF/LF、硬换行、任务列表空格或多余空白。
- front matter 保持在编辑器正文之外，由宿主页面单独编辑并在保存时重新拼接；预览中不会出现元数据。
- 源码/双栏模式带无损语法高亮覆盖层：标题、粗体/斜体/删除线、行内代码与围栏代码、链接/URL、引用、列表/任务列表、分隔线与 `:::` 指令；覆盖层与 textarea 使用相同字体/换行/滚动度量，不修改任何源字节。
- 共享 `@northframe/article-view` 模板壳与 `nf-prose-preview` 管线渲染 `:::` 提示块、折叠块、Gallery 斜体图注、KaTeX 公式、Mermaid 占位与代码块。

### 工具栏与快捷键

- 可读的工具栏按钮（38×36px 点击区，14–18px 字形/图标）：H1–H3、粗体、斜体、删除线、行内代码、代码块、引用、无序/有序/任务列表、链接、图片、表格、分隔线、撤销/重做、双栏同步滚动开关、全屏。
- 快捷键：`Mod+B` 粗体、`Mod+I` 斜体、`Mod+K` 链接、`Mod+E` 行内代码；`Tab` 插入两个空格（源码/活动块）；`Mod+Enter` 提交活动块；`Escape` 回退。
- 适配器可注入图片上传、最大字节、允许 MIME、本地化文案与主题 CSS 变量（`--nfe-*`）。

### 本地恢复与冲突

- IndexedDB 按 `post:<slug>` / `draft:<slug>` 保存未保存修改，重新打开可恢复并关联当前文档。
- 草稿与已发布文章保存都携带 SHA-256 ETag/`If-Match`；冲突时显示重载/比较提示，避免覆盖其他标签页的修改。
- 草稿和文章保存在原子写入文件中；服务器端修订快照最多保留 20 份/篇。

## 媒体上传与图片管线

- 编辑器支持工具栏选择、拖拽、`Ctrl+V` 粘贴图片；上传通过管理员会话 + CSRF 的媒体接口。
- 编辑器内「图片上传：公开 / 私密」开关决定插入 `/media/...` 或 `/private-media/...`（封面仍使用公开媒体）。
- 服务端限制：单张最大 12 MiB、最大 4000 万像素、长边上限 2560px（不放大）；接受 JPEG、PNG、WebP、AVIF、静态 GIF。
- `sharp` 校验真实图片字节并转换为 WebP（quality 82），移除 EXIF 等元数据；不接受客户端伪造 MIME 或文件名。
- 文件按内容 SHA-256 寻址写入 `storage/media/ab/cd/<digest>.webp`，写入是原子且幂等的；自动生成 960/1600px 展示派生图供卡片与 Photo Journal 使用。
- 媒体库支持公开/私有双标签、筛选/排序、60 张分批缩略图、多文件拖拽（一次最多 20 张）、复制 URL/Markdown/HTML、alt/说明元数据、引用位置检查、孤儿扫描与批量删除引用安全校验。
- 私有媒体单独存放，仅在私有文章授权且渲染后的实际引用 URL 出现时交付；删除被引用媒体返回 409。

## 账号安全与 MFA

后台「用户设置 / 账号」页面集中管理登录与安全：

- **登录凭据**：修改用户名/密码必须验证当前密码；保存后所有会话立即注销；环境变量凭据始终作为恢复来源。
- **TOTP 二次验证**：
  - 设置时服务端生成 20 字节随机 Base32 密钥并返回一次 `otpauth://` URI；账号页在浏览器本地用无依赖编码器生成内联 SVG 二维码（QR Model 2、Byte 模式、ECC M、版本 1–10），不调用外部二维码服务，符合后台 CSP。
  - 同时提供手动密钥与可折叠 `otpauth` 链接作为回退；只有输入正确的 6 位验证码后才会真正启用。
  - 启用后返回 8 个一次性恢复码（`XXXXX-XXXXX`，只显示一次，仅存 SHA-256）；验证码与恢复码校验有尝试上限与限流。
  - TOTP 算法为 HMAC-SHA-1 / 6 位 / 30 秒，允许 ±1 步时钟漂移；记录最后使用步长防止窗口内重放。
  - 关闭 TOTP 或重新生成恢复码需要当前密码 + CSRF；关闭会清空全部恢复码。
- **通行密钥 Passkey / WebAuthn**：支持 ES256、RS256、EdDSA；注册要求管理员会话 + CSRF，由本机认证器/密码管理器保存私钥；可免密码登录，也可在启用 TOTP 后作为第二因素；校验 origin、RP ID、challenge、签名与计数器。
- **OIDC SSO（默认关闭）**：启用后登录页显示 SSO 入口；授权码 + PKCE（S256），state 同时写入 URL 与哈希存储并绑定 HttpOnly `SameSite=Lax` 状态 Cookie；ID Token 经 JWKS 校验发行者、受众、nonce、时效与邮箱/组允许列表；失败只返回通用错误码。
- **会话与空闲超时**：默认空闲 24 小时、绝对过期 7 天；账号页可在 5 分钟到 `min(10080, 绝对小时×60)` 范围调整空闲超时或恢复部署默认；显示活动会话（认证方式、User-Agent、最近活动、到期时间）并可吊销单个或全部其他会话。
- **MCP 凭证**：账号页可创建/吊销独立 MCP Bearer Token、设置最小作用域与过期天数；制定密钥只显示一次。

![账号安全与 MFA 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/security-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/security-demo.mp4)

## 统计仪表板

后台「统计」页面展示聚合站点数据（`/api/v1/admin/stats` 仍只保存聚合计数，不持久化 IP、User-Agent 或任何单访客记录）：

- **指标卡**：累计阅读、公开文章数、篇均阅读、最高单篇阅读。
- **文章阅读排行**：Top 8 有阅读记录文章的横向条形图，显示标题、分类、slug 与阅读数。
- **站点内容构成**：文章状态环图（公开 / 未列出 / 服务器草稿）以及其下的**标签占比环图**——展示关联文章数排名前 5 的标签，其余折叠为「其他标签」；下方附带分类数、标签数、媒体文件（公开/私有）与媒体存储事实。
- **分类文章分布**：按分类统计文章数与累计阅读量的条形图（最多 8 个分类，隐藏项汇总提示）。
- **评论审核状态**：已通过 / 待审核 / 已拒绝的环图。
- **全部文章明细**：完整文章列表与最近阅读时间。
- `/api/v1/admin/stats` 同时返回每篇文章的 `category`、`publishedAt` 以及 `categories`/`tags` 聚合（`{ name, articles, views }`）。

![统计仪表板演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/stats-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/stats-demo.mp4)

## 版本信息页

后台左侧导航的「版本信息」（`#/about`）展示当前系统与开源归属：

- **版本摘要**：Northframe 应用版本、实时 `/api/v1/health` 服务端版本、当前线上 release ID、MIT 许可证。
- **Northframe 核心与编辑器**：Northframe 主产品与独立 `@northframe/editor` 产品卡片（版本、许可、核心特性、源码/文档入口），以及 `@northframe/article-view`、`@northframe/ui`、`@northframe/content`、`@northframe/admin`、`@northframe/service`、`@northframe/web` 工作区包版本与角色。
- **使用的开源项目**：React、Next.js、Fastify、Vite、TypeScript、Node.js、SQLite、Zod、YAML、KaTeX、Mermaid、Unified/Remark/Rehype、highlight.js/lowlight、sharp、Model Context Protocol SDK、Pixelarticons、OpenCode 文件图标与构建工具链，列出实际版本、许可证、用途与项目链接；全部 logo 为本地内联 SVG，不请求外部图片或脚本。
- **设计参考与评审项目**：NextMe、Vditor、Cherry Markdown、CodeMirror 6、SilverBullet、Milkdown、Joplin、HedgeDoc、rehype-mermaid 的参考范围、当前状态与许可说明。
- **许可与归属**：链接到仓库 `THIRD_PARTY_NOTICES.md`、源码仓库与 Wiki。

## 评论审核与站点设置

- **评论审核**：待审核/已通过/已拒绝/全部队列，按页面筛选、全选当前列表、批量通过/拒绝/删除、回复关系与屏蔽词列表；所有公开提交先进入待审核。
- **站点设置**：编辑 `site.yaml` 的站点身份（名称/描述/Logo/Favicon）、导航、页脚（版权/链接/备案）、SEO 默认值、社交链接（平台 logo 自动识别或手选）、关于页面、可选页面、强调色、动态背景（开关/预设/配色/默认开启/按钮变体与文案）、差异预览、保存与「保存并发布」。设置页使用严格 schema 校验并检查公开媒体路径。
- **MCP**：账号页下方提供 Token 管理、审批队列与能力状态；MCP 默认关闭。

## 通用适配器（复用编辑器包）

其他博客系统可通过 `EditorAdapter` 复用 `@northframe/editor`：

```ts
interface EditorAdapter {
  id: string
  renderMarkdown?: (markdown: string) => ReactNode
  renderBlock?: (block: EditorBlock) => ReactNode
  renderPreview?: (context: PreviewRenderContext) => ReactNode
  uploadImage?: (file: File) => Promise<{ url: string; alt?: string; title?: string }>
  maxImageBytes?: number
  acceptedImageTypes?: string[]
  labels?: Partial<EditorLabels>
  className?: string
  style?: React.CSSProperties
}
```

`renderPreview` 中使用 `context.renderBlockList()` / `context.renderAnchoredBlocks()` 即可获得锚点滚动同步与即时块编辑能力；Markdown 清洗与模板 CSS 由宿主负责。编辑器主题通过 `--nfe-*` CSS 变量注入，样式与逻辑完全独立于 Northframe。
