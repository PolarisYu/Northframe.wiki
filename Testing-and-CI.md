# 测试与 CI

## 本地验证

```sh
npm run typecheck
npm test
npm run test:production-build
```

发布准备基线（`v0.1.0`，2026-12-25；生产当前仍运行 `v0.1.0-beta.4`）：

- 测试 **333/333** 通过：root 脚本 3、admin 48、service 144、web 97、content 17、editor 24。
- 全工作区 TypeScript 类型检查通过。
- `npm run test:production-build` 通过：公开产物隔离扫描 **634 个文件**，无私有/草稿金丝雀泄漏、无 sourcemap，设计预览路由与资源已正确排除。
- 生产依赖审计仍有已知的 KaTeX 嵌套依赖 low 级 advisory 记录（不阻断，详见 `docs/RELEASE_NOTES.md` 与 `THIRD_PARTY_NOTICES.md`）。

覆盖范围摘要：

- **内容/站点 schema**：YAML 严格解析、模板选择、可见性与封面裁切位置校验、自定义页面/导航/动态背景设置、公开/私有/草稿目录隔离。
- **服务端**：登录/会话/CSRF/限流、TOTP RFC 6238 向量与漂移/重放、TOTP 二维码绑定流程、恢复码一次性、WebAuthn（软件认证器注册、免密登录、第二因素、重放/计数器）、OIDC（PKCE、JWKS、state、allow-list、fail-closed 配置）、账号会话策略与吊销；文章/草稿修订与冲突、私有文章授权与媒体隔离、图片 WebP 处理、评论与限流、备份校验/恢复/定时任务、发布构建/扫描/原子回滚、MCP Token/权限/审批/杀开关、审计脱敏、统计聚合。
- **公开站与渲染**：五套模板、共享模板壳、提示块/折叠块/Gallery 与消毒、代码块语言图标/折叠/复制、KaTeX、Mermaid 占位、目录锚点冲突安全、动态背景开关与偏好、社交/关于/可选页面、分享卡与 JSON-LD、搜索结果、访问统计隐私边界。
- **后台**：统一文章/草稿路由、编辑器布局选择（窄屏/触屏/平板/桌面/全屏）、草稿恢复记录校验、文章保存 gzip 与 ETag、统计仪表板模型（阅读摘要、排行/分类、内容/评论环图、标签 Top5+其他标签）、版本信息页数据（工作区包版本对照、开源依赖与参考项目清单）与 `#/about` 路由、QR 编码器矩阵确定性/版本选择/超长失败保护、CSP 元数据、控制台布局；浏览器实测覆盖 Typora 式内联即时编辑（Enter 拆分/Backspace 合并/Escape 回退）、工具栏可读性、源码软换行与行高同步、双栏无目录侧栏与双向同步滚动、图片上传、MFA 二维码截图经 OpenCV 解码验证、移动端无横向溢出与页面触摸滚动、统计图表桌面/移动响应式排版。
- **编辑器包**：块扫描与偏移保真、未闭合围栏/指令、源码语法高亮、命令格式化、剪贴板/粘贴辅助、滚动映射（含软换行视觉行高）、适配器渲染与 SSR 模式。

其他脚本：

- `npm run test:artifacts`：检查已生成的公开构建产物（可配合设计预览模式）
- `npm run verify:alpha`：类型检查 + 全部测试 + 生产构建 + 生产依赖审计
- `npm run backup:offsite`：本地归档异地同步（不随公开仓库提供凭据）

> 旧 Vditor 序列化检查脚本（`check:editor-fidelity`）已随 Vditor 移除；编辑器保真由 `packages/editor` 的块扫描/偏移测试与后端保存测试覆盖。

## CI 工作流

仓库包含 `.github/workflows/ci.yml`，在推送到 `main` / `dev` 以及 pull request 时运行：

```yaml
- actions/checkout@v4
- actions/setup-node@v4 (node-version: 24, cache: npm)
- npm ci
- npm run typecheck
- npm test
- npm run test:production-build
```

- **GitHub Actions**：使用 GitHub 托管 Runner 自动执行。
- **Gitea Actions**：兼容同一份 `.github/workflows/ci.yml`，但需要管理员在 Gitea 实例注册并运行 `act_runner`，并使用匹配 `ubuntu-latest` 标签的 Runner；否则推送只会产生等待中的任务。

CI 只负责验证，不会自动部署或修改线上站点、DNS、备份或服务。

## 提交前建议

1. 运行 `npm run typecheck` 与 `npm test`。
2. 修改构建/渲染/媒体/安全/发布相关行为后运行 `npm run test:production-build`。
3. 更新对应功能文档与 `docs/` 下的说明；Wiki 与 README 截图/视频必须使用演示站合成内容或仓库合成示例，不含真实文章、照片、凭据或私有地址。
4. 确保 `.env`、真实内容、草稿、SQLite、媒体与凭据都未进入 Git；个人运维工具保留在本地忽略目录。
