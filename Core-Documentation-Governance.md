# 开发文档治理

开发者指南的源文件位于 `StackPanel-docs/docs/developer-guide/`，GitHub Wiki 是生成的发布物。
不直接编辑 Wiki。

发布前执行：

```bash
node tools/verify-developer-guide.mjs
node tools/publish-wiki.mjs --wiki /tmp/stackpanel-wiki
node tools/publish-wiki.mjs --wiki /tmp/stackpanel-wiki --check
```

每个公共契约页面必须写明单一来源、适用版本、权限和弃用策略。代码变更若影响
`KERNEL_API_VERSION`、前端 ABI、Capability、MCP、Agent Surface 或 Partner API，必须在同一变更中更新说明、示例和契约 snapshot。

插件领域文档由插件仓库维护；内核文档只记录内核扩展协议和跨插件通用规则。
