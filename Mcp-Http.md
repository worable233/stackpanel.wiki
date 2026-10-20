# MCP HTTP 接入

向 `POST /mcp` 发送 JSON-RPC 2.0 消息，并携带与 `/api/v1` 相同的平台凭证：

```http
POST /mcp
Authorization: Bearer sp_...
Content-Type: application/json
```

服务端支持 `initialize`、`tools/list` 和 `tools/call`。GET 不提供 SSE，会返回 `405`；DELETE 是无状态终止，返回 `204`。通知消息返回 `202` 且无 body。

`tools/call` 的变更工具必须传 `idempotencyKey`。工具会重新进入对应的 `/api/v1` 路径，因此 HTTP API 的权限、配额、审计和错误语义保持有效。
