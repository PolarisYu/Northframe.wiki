# 演示视频

以下动画由 1920×1080、30fps 的原始 MP4 转成循环 GIF（约 10–12fps，约 720–760px 宽），用于在不加载视频播放器的 Markdown 页面中直接预览。完整 MP4 可在各行链接下载/播放。

> 原始成片、生成代码与真实素材归档在维护者本地；公开 Wiki 只放合成/公开演示的压缩预览与 MP4。含真实照片的旅拍相册演示不发布到公开 Wiki，公开版本使用仓库示例 SVG 重制。

## 1. 动态背景与主题切换

主页像素 Macintosh 动态背景：光标特写、全景、亮/暗主题切换、进入文章时的像素淡出。

![动态背景演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/camera-demo.gif)

[完整 MP4](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/camera-demo.mp4) · 15.6s · 1920×1080 · 4.18 MB

## 2. 代码块交互

文章代码块：语言图标与文件名标题、点击复制反馈、长代码块自动折叠与平滑展开、滚轮穿透滚动。

![代码块演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/code-block-demo.gif)

[完整 MP4](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/code-block-demo.mp4) · 14.33s · 1920×1080 · 3.20 MB

## 3. Vditor 写作工作台

后台 Editor Lab：文章列表、分栏 Markdown 源码/实时预览、滚动同步、KaTeX 与表格、媒体选择插入、全屏/预览面板、保存草稿与发布菜单确认。

![Vditor 写作台演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/editor-demo.gif)

[完整 MP4](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/editor-demo.mp4) · 30.0s · 1920×1080 · 2.81 MB

## 4. 站点发布与回滚

后台站点发布：构建 → 扫描 → 原子提升，日志与进度；新版本生效；两步确认回滚；live/previous 交换与历史版本恢复。

![发布与回滚演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/publish-demo.gif)

[完整 MP4](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/publish-demo.mp4) · 26.5s · 1920×1080 · 1.14 MB

## 5. Photo Journal 相册版面（示例图）

使用仓库内置示例 SVG 重制的相册演示：12 张合成图片（9 横 3 竖）、堆叠翻阅、FLIP 平铺、网格滚动、灯箱缩放/拖动与返回堆叠。内容与图片均来自 `examples/content/public/posts/demo-photo-journal.md` 与 `apps/web/public/demo/travel-01..12.svg`，不含真实照片。

![相册版面示例演示](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/example-album-demo.gif)

[完整 MP4](https://raw.githubusercontent.com/wiki/PolarisYu/Northframe/assets/videos/example-album-demo.mp4) · 23.4s · 1920×1080 · 2.93 MB

## 说明

- 视频中文章、代码、媒体与 release ID 均为合成演示数据，不含真实内容、凭据或私有地址。
- 动画 GIF 在 GitHub Wiki 的 Markdown 图片语法中直接循环显示；完整 MP4 保留为下载/播放链接。
- 原始 1080p 成片与确定性逐帧录制脚本（`record.mjs`）位于维护者本地归档目录，不提交到公开代码仓库。
