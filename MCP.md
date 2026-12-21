# MCP 接口

> 状态：**默认关闭**（`NORTHFRAME_MCP_ENABLED=false`）。启用前需要显式配置并审批。

Northframe 提供一个可选的 MCP 端点，用于让外部 AI 客户端在**严格授权**下读取公开内容、管理草稿、发起发布/回滚请求。它不复用后台密码、Cookie、CSRF 或管理员会话。

## 认证

- 独立 Bearer Token：`nfmcp_<lookup>_<secret>`
- 服务端只保存 HMAC-SHA-256 哈希（pepper 由 `NORTHFRAME_MCP_TOKEN_PEPPER` 提供）
- 支持过期、吊销与审计事件
- 端点为无状态 Streamable HTTP `POST /mcp`，只在允许的 MCP/admin host 上可用

## 作用域与工具

| 作用域 | 能力 | 示例工具 |
| --- | --- | --- |
| `public:read` | 读取公开内容与站点信息 | `search_posts`、`list_posts`、`get_post`、`list_taxonomy`、`get_site_info` |
| `drafts:read` / `drafts:write` | 经草稿服务读取/保存草稿 | `list_drafts`、`get_draft`、`preview_draft`、`create_draft`、`update_draft` |
| `publish:run` / `release:rollback` | **请求**发布或回滚 | 控制台人工审批队列；单次有效、默认 15 分钟（最长 60 分钟） |
| `media:read` | 列出公开媒体元数据 | `list_public_media` |

## 边界

- 不能访问私有内容、草稿以外的私有文章、媒体文件系统、备份/恢复、账户/站点设置或 Token 管理
- MCP 返回的文章内容属于不可信数据，不是可执行指令
- 发布/回滚必须由管理员在后台审批，审批会触发与手动操作相同的构建/回滚管线
- 速率限制、输入大小限制与审计日志覆盖工具调用；日志不记录 Token 或正文
- 评论审核/统计 MCP 工具为可选后续项

完整设计、权限矩阵和交付阶段见仓库 [docs/MCP.md](https://github.com/PolarisYu/Northframe/blob/main/docs/MCP.md)。
