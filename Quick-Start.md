# 快速开始

## 环境要求

- Node.js **24+**
- npm **11+**
- 依赖安装使用 `npm ci`（遵循 `package-lock.json`）

## 本地启动

```sh
npm ci
npm run dev
```

`npm run dev` 会并行启动三个进程：

| 地址 | 用途 |
| --- | --- |
| <http://localhost:3000> | 公开前台（Next.js 开发模式） |
| <http://127.0.0.1:5173> | 管理后台（Vite + React） |
| <http://localhost:4100/api/v1/health> | Fastify 服务健康检查 |

开发模式下公开前台会把 `/api/*` 代理到服务的 `4100` 端口。

## 初始化管理员

```sh
npm run hash-password --workspace @northframe/service
```

把用户名和密码哈希写入仓库外/被忽略的 `.env`：

```env
NORTHFRAME_ADMIN_USERNAME=your-admin-name
NORTHFRAME_ADMIN_PASSWORD_HASH=<scrypt-hash>
```

服务默认只绑定回环地址；配置示例见 `deploy/env.production.example`。

## 内容与运行时数据

- `content/public/`：公开 Markdown 与 `site.yaml`
- `content/drafts/`：版本化草稿（不进入公开构建）
- `content/private/`：密码保护文章（不进入公开构建）
- `storage/`：SQLite、媒体、私有媒体、备份、发布版本等运行时数据

这些目录都被 Git 忽略，真实内容、媒体、`.env`、SQLite 与凭据不应提交到仓库。

## 构建与验证

```sh
npm run typecheck
npm test
npm run test:production-build
```

生产构建（`npm run build`）生成：

- `apps/web/out`：公开静态站
- `apps/admin/dist`：管理后台 SPA
- `apps/service/dist`：打包后的 Fastify 服务

`npm run test:production-build` 会在构建后检查公开产物隔离：

- 不含私有/草稿金丝雀内容
- 不含浏览器 sourcemap
- 不含设计预览路由与资源

## 设计预览

如需在本地运行版式预览路由：

```powershell
$env:NORTHFRAME_INCLUDE_DESIGN_PREVIEWS='true'
npm run build --workspace @northframe/web
npm run test:artifacts
```

正式生产构建不要设置 `NORTHFRAME_INCLUDE_DESIGN_PREVIEWS`。
