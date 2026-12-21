# 测试与 CI

## 本地验证

```sh
npm run typecheck
npm test
npm run test:production-build
```

当前基线（`v0.1.0-beta.4`，2026-12-20）：

- 测试 **299/299** 通过：root 脚本 2、admin 57、service 133、web 92、content 15
- 类型检查通过
- 生产构建通过：公开产物隔离扫描 597 个文件，无私有/草稿金丝雀泄漏、无 sourcemap，设计预览路由正确排除

其他检查脚本：

- `npm run test:artifacts`：检查已生成的公开构建产物
- `npm run verify:alpha`：类型检查 + 全部测试 + 生产构建 + 依赖审计（当前依赖审计包含已知上游 KaTeX 低危 advisory 记录，详见 `docs/BETA_RELEASE.md`）
- `npm run check:editor-fidelity -- --dir "<vanblog-backup-dir>"`：只读检查 Vditor 序列化保真（不修改备份）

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

1. 运行 `npm run typecheck` 与 `npm test`
2. 修改构建/渲染/媒体/安全相关行为后运行 `npm run test:production-build`
3. 更新对应功能文档与 `docs/SESSION_HANDOFF.md`（该文件在本地维护，不随公开仓库发布）
4. 确保 `.env`、真实内容、草稿、SQLite、媒体与凭据都未进入 Git
