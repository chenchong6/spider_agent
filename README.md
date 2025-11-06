# Chrome DevTools MCP 集成

本项目已经预装 `chrome-devtools-mcp`，并提供了示例配置，方便在本地或任意支持 MCP 协议的客户端中快速启用 Chrome DevTools MCP 服务器。

## 前置条件

- Node.js 版本需在 20.19.0、22.12.0 或 23 及以上。
- 本地需安装可执行的 Chrome 浏览器。

## 运行 MCP 服务器

```bash
npm install
npm run mcp:chrome-devtools
```

脚本默认传入 `--headless=true` 与 `--isolated=true`，可避免在沙箱环境中打开可视化窗口，同时使用临时用户数据目录。

## MCP 客户端配置

根目录提供了示例文件 `mcp.config.json`：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp",
        "--headless=true",
        "--isolated=true"
      ]
    }
  }
}
```

将上述片段复制到你的 MCP 客户端配置中，或直接引用本项目中的 `mcp.config.json`，即可让客户端通过 STDIO 启动 Chrome DevTools MCP 服务器。

## 验证提示

成功连接后，可以在 MCP 客户端中尝试如下提示词验证是否正常工作：

```
检查 https://developers.chrome.com 的性能表现
```

如果客户端可以正常返回性能分析结果，即表示 Chrome DevTools MCP 集成成功。
