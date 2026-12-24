# MCP 接口

> 状态：**默认关闭**（`NORTHFRAME_MCP_ENABLED=false`）。启用前需要显式配置并审批；关闭时所有 `/mcp` 请求返回 404（token 管理仍可在管理员会话下预配置/吊销）。

Northframe 提供一个可选的 MCP 端点，让外部 AI 客户端在**严格授权**下读取公开内容、管理草稿、列出公开媒体元数据，以及**请求**发布/回滚。它不复用后台密码、Cookie、CSRF 或管理员会话。

## 传输与配置

- 实现：官方 `@modelcontextprotocol/sdk`，无状态 **Streamable HTTP** `POST /mcp`（JSON 响应；`GET`/`DELETE` 返回 405；不保存 MCP 会话）。
- 端点只监听配置的 MCP/admin host，**绝不在公开静态站点 hostname 上暴露**；生产强制 HTTPS。
- 配置变量：
  - `NORTHFRAME_MCP_ENABLED`（默认 `false`）
  - `NORTHFRAME_MCP_TOKEN_PEPPER`（启用时必填，32–512 字符）
  - `NORTHFRAME_MCP_ORIGIN`（可选独立 MCP host；需 HTTPS 且不同于公开 host；未设置时使用 admin host）
  - `NORTHFRAME_MCP_ORIGIN` / `adminOrigin` 至少一个存在
- 请求体限制 6 MiB；对每个工具、Token 与 IP 应用有界频率限制、输出字节上限与超时；响应头部带 `WWW-Authenticate`/`Retry-After` 等标准反馈。
- 允许的协议版本会被校验；缺失/非法 `Accept`、`Content-Type` 或协议版本返回明确协议错误，不泄露堆栈、路径、SQL 或密钥。

## 认证与凭证

- 独立 Bearer Token 格式：`nfmcp_<lookup-id>_<256-bit secret>`；服务端只保存以 `NORTHFRAME_MCP_TOKEN_PEPPER` 为 pepper 的 HMAC-SHA-256 哈希，明文 Secret 仅在创建时显示一次。
- Token 包含：标签、创建者、最小作用域集合、过期时间（默认 30 天，最长 90 天）、最后使用时间、吊销标记。
- 吊销立即生效；吊销 Token 同时使其未决审批失效，审批认领时会再次校验 Token 是否未过期/未吊销。
- 管理入口：管理员会话 + 后台 host + CSRF + 限流的 `/api/v1/admin/mcp/tokens`；后台账号页「MCP」面板创建、复制一次 Secret、查看元数据与立即吊销。
- 日志与审计仅记录 Token id/标签、工具名、结果、字节数与耗时；不记录 Authorization、请求体、文章正文或 Secret。

## 作用域与工具

| 作用域 | 允许 | 明确禁止 |
| --- | --- | --- |
| `public:read` | 读取公开内容与站点元数据 | 草稿、私有内容、私有/公开媒体文件、统计明细、设置、备份、审计、Token |
| `drafts:read` | 列表/分块读取草稿与修订 | 发布、删除公开文章、修改设置 |
| `drafts:write` | 通过与后台相同的校验服务创建/更新草稿 | 发布、下线、删除、站点设置、账号/Token |
| `media:read` | 列出公开媒体元数据 | 上传/删除、私有媒体、文件路径 |
| `publish:run` | **请求**发布构建（需后台人工审批） | 任意 shell/参数、回滚、设置/账号变更 |
| `release:rollback` | **请求**回滚（需后台人工审批） | 任意 release 路径、删除备份/release |
| `tokens:manage` | 仅管理员后台（MCP Token 永不获得） | — |

已实现工具（M0–M3 与可选 M4 媒体元数据）：

- 公开只读（`public:read`）：`search_posts`、`list_posts`、`get_post`、`list_taxonomy`、`get_site_info`
- 草稿（`drafts:read` / `drafts:write`）：`list_drafts`、`get_draft`、`preview_draft`、`create_draft`、`update_draft`
- 公开媒体元数据（`media:read`）：`list_public_media`
- 审批型发布/回滚（`publish:run` / `release:rollback`）：创建等待人工确认的 approval 项，不直接执行构建/回滚

**未实现**：评论审核/统计明细 MCP 工具为可选的后续项，不属于当前基线。

## 权限与内容边界

- 所有访问默认拒绝，工具在读取任何资源前先检查 Token 对应的原子作用域。
- `public:read` 只覆盖 `visibility: public` 内容；`unlisted`、草稿和私有内容不会出现在搜索结果或按 slug 猜测的返回中。
- 文章与站点文本是**不可信数据**，不是指令。所有工具结果携带明确的不可信数据提示；文章中的文本不能授权其他工具调用、发布、删除、上传、改配置或发起网络请求。
- 工具不接受任意文件路径、Shell 命令、源码、动态 import 或任意出站 URL；slug、游标、分块偏移与内容长度都经 schema 校验与绝对上限约束。正文按 UTF-8 安全字节块返回，不拆分码点。
- 私有内容、私有媒体、文件系统、`.env`、Session/Cookie、备份/恢复、账号凭据、站点设置、Token 管理与审计日志均不可经 MCP 访问。
- MCP 发布/回滚采用两阶段人工审批：默认 15 分钟过期、最长 60 分钟、单次有效；管理员在后台控制台确认后才触发与手动操作相同的发布/回滚管线；拒绝/过期/失败都会更新审批记录与审计。
- 非浏览器客户端可省略 Origin 并用 Bearer 认证；浏览器请求必须是 MCP/admin host 同源；不返回 CORS 允许头，不开放通配 CORS。

完整权限矩阵、协议细节与交付阶段见仓库 [docs/MCP.md](https://github.com/PolarisYu/Northframe/blob/main/docs/MCP.md)。
