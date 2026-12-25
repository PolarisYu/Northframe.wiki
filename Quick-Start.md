# 快速开始

## 环境要求

- Node.js **24+**（推荐 24 LTS；使用内置 `node:sqlite`）
- npm **11+**
- 依赖安装使用 `npm ci`（遵循 `package-lock.json`）
- 可选：Chrome / Chromium 用于浏览器验收；`sharp` 会随依赖安装，是唯一的原生依赖

## 本地启动

```sh
npm ci
npm run dev
```

`npm run dev` 会并行启动三个进程（只绑定回环地址）：

| 地址 | 用途 |
| --- | --- |
| <http://localhost:3000> | 公开前台（Next.js 16 开发模式） |
| <http://127.0.0.1:5173> | 管理后台（Vite + React 19） |
| <http://localhost:4100/api/v1/health> | Fastify 服务健康检查 |

开发模式下公开前台会把 `/api/*` 代理到服务的 `4100` 端口；后台 Vite 会把 `/api` 与 `/media` 代理到 `4100`，同时保留浏览器的 Host 以验证后台 hostname 隔离。

## 初始化管理员

```sh
npm run hash-password --workspace @northframe/service
```

把用户名和密码哈希写入仓库外/被忽略的 `.env`（已在 `.gitignore` 中）：

```env
NORTHFRAME_ADMIN_USERNAME=your-admin-name
NORTHFRAME_ADMIN_PASSWORD_HASH=<scrypt-hash>
```

同时配置开发与后台 origin：

```env
NORTHFRAME_PUBLIC_ORIGIN=http://localhost:3000
NORTHFRAME_ADMIN_ORIGIN=http://127.0.0.1:5173
```

服务默认只绑定回环地址；完整的生产变量示例见 `deploy/env.production.example`。生产环境强制 HTTPS 与不同 hostname 的公开/后台 origin。

首次登录后可在后台「用户设置」中修改凭据、启用二次验证（TOTP 支持二维码扫描绑定）、添加 Passkey、配置空闲超时、管理活动会话，以及管理 MCP 凭证。**启用 TOTP 后请保存一次性恢复码；生产部署仍建议保留环境变量作为恢复来源。**

## 内容与运行时数据

| 路径 | 内容 |
| --- | --- |
| `content/public/` | 公开 Markdown 文章与 `site.yaml` 站点设置（公开构建输入） |
| `content/drafts/` | 版本化服务器草稿（不进入公开构建） |
| `content/private/` | 密码保护的私有文章（仅运行时按授权交付） |
| `content/trash/` | 删除/下线文章的安全回收目录（不进入构建） |
| `content/revisions/` | 已发布文章修订快照（最多保留 20 份/篇） |
| `storage/northframe.db` | SQLite：阅读计数、评论、会话、草稿/发布/备份状态、审计等 |
| `storage/media/` | 公开媒体（WebP，按 SHA-256 内容寻址）与 960/1600 派生图 |
| `storage/private-media/` | 私有媒体（不进入公开构建，按文章授权与引用交付） |
| `storage/backups/` | 备份归档、SHA-256 清单与自动保留 |
| `storage/releases/` | 发布版本 `current` / `previous` 与最近历史版本 |

默认路径可由 `NORTHFRAME_*` 环境变量覆盖；配置校验会拒绝把私有、草稿、数据库或备份目录放进公开静态输出根。这些目录都被 Git 忽略，真实内容、媒体、`.env`、SQLite 与凭据不应提交到仓库。

## 构建与验证

```sh
npm run typecheck
npm test
npm run test:production-build
```

生产构建（`npm run build`）生成：

- `apps/web/out`：公开静态站（含 RSC 规范化与 `.br`/`.gz` 预压缩）
- `apps/admin/dist`：管理后台 SPA（含预压缩资产）
- `apps/service/dist`：打包后的 Fastify 服务（external 依赖、`createRequire` YAML banner、无 sourcemap）

`npm run test:production-build` 会在构建后检查公开产物隔离：

- 不含私有/草稿金丝雀（canary）内容
- 不含浏览器 sourcemap 或意外调试文件
- 不含设计预览路由与相关资源
- 公开产物扫描与生产构建当前基线：**634 个文件**

其他脚本：

- `npm run test:artifacts`：检查已生成的公开构建产物（可配合设计预览模式）
- `npm run verify:alpha`：类型检查 + 全部测试 + 生产构建 + 生产依赖审计（存在已知 KaTeX 嵌套依赖 low 级 advisory 记录，详见 `docs/RELEASE_NOTES.md`）
- `npm run backup:offsite`：本地归档的异地同步脚本（不随公开仓库提供凭据）

## 设计预览

如需在本地运行五套版式预览路由：

```powershell
$env:NORTHFRAME_INCLUDE_DESIGN_PREVIEWS='true'
npm run build --workspace @northframe/web
npm run test:artifacts
```

正式生产构建不要设置 `NORTHFRAME_INCLUDE_DESIGN_PREVIEWS`，产物扫描会拒绝这些预览路由。

## 常见问题

- **后台登录返回 404**：请用后台 hostname/origin 访问，并确认 `NORTHFRAME_ADMIN_ORIGIN` 与访问地址一致。
- **修改文章后线上未变化**：文章修改保存到 `content/public` 源码后，需要在后台「发布」页面执行一次站点发布，生成新的静态 release。
- **备份恢复后写接口返回 503**：数据库快照已写入 `northframe.db.restore-pending`，需要重启服务后生效，重启前写接口会被拒绝；恢复后还需执行一次「发布站点」。
- **演示数据**：仓库 `examples/content/` 提供完全合成的公开/私有/草稿示例；不含真实内容或照片。
