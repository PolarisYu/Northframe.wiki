# 公开站点与阅读体验

## 页面

公开站为 Next.js 16 静态导出，包含首页、归档、文章页、搜索、关于、工具页、留言板、RSS、Sitemap 等。首页为 Metro × NextMe 风格，文章支持五套版式模板：

- **Metro Technical**
- **Editorial Serif**
- **Swiss Research**
- **Photo Journal**
- **Project Log**

通过 front matter 的 `template` 选择；没有封面时卡片可自动取正文首张可用图片作为缩略图。

## 结构化内容

- `:::tip` / `:::note` / `:::info` / `:::warning` / `:::danger` / `:::success` 提示块
- `:::details` 折叠块
- `:::gallery` 图库（Photo Journal 相册，可展开堆叠、平铺与灯箱）
- KaTeX 数学公式
- Mermaid 图表（客户端按需渲染，私密阅读页保留源码）
- 带语言图标与复制按钮的代码块

## 代码块体验

代码块使用 OpenCode 风格的标题栏、语言图标与可选文件名，支持一键复制、长代码块自动折叠与平滑展开，以及滚轮穿透滚动（鼠标在代码块上时页面继续滚动）。

![代码块交互演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/code-block-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/code-block-demo.mp4) · 时长 14.33s · 1920×1080

## 动态背景

站点可在**宽屏桌面、仅首页**自动启用动态背景（可在设置中配置）：

- Shell / Window / Files 像素 Macintosh 风格主题，44×44 像素开关
- 鼠标视差、缓慢相机运动、亮色/暗色主题自适应
- 离开首页使用像素淡出过渡；用户偏好存于 `localStorage`
- `prefers-reduced-motion` 下渲染静态帧；移动端窄屏暂不启用

![动态背景演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/camera-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/camera-demo.mp4) · 时长 15.6s · 1920×1080

## 摄影与图片

- 内容寻址的媒体存储与 WebP 输出
- 自动生成 960/1600 像素展示派生图
- Photo Journal 的堆叠/平铺、FLIP 过渡、灯箱放大与拖动平移
- 懒加载、主题切换与路由滚动由独立组件处理

### Photo Journal 相册版面示例

使用仓库内置的 12 张合成 SVG 示例（`apps/web/public/demo/travel-01..12.svg`，9 张横图 + 3 张竖图）演示相册版面：封面与标题 → 堆叠翻阅 → 平铺两列网格 → 灯箱放大与拖动平移 → 返回堆叠。所有画面均为合成示例，不含真实照片。

![Photo Journal 相册版面示例演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/example-album-demo.gif)

[观看完整 MP4 演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/example-album-demo.mp4) · 时长 23.4s · 1920×1080

## 评论与留言板

公开页面与 `/guestbook/` 使用同一套 SQLite 评论存储。提交默认进入待审核队列；后台审核通过后显示。支持回复、屏蔽词、蜜罐、提交时间与 IP HMAC 限流；正文以 React 转义纯文本呈现，不执行 HTML。

> 真实旅拍相册演示包含真实照片，仅保存在维护者的内部归档中，不发布到公开 Wiki；此处展示的是使用示例图片重制的公开版本。
