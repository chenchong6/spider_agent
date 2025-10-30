# Cursor 配置 chrome-devtools-mcp 完整指南

## 📋 目标
让 AI Agent 获得浏览器操作能力，可以打开网页、点击元素、获取 Network 数据等

---

## 🔧 配置步骤

### 方法一：通过 Cursor 设置界面（推荐）

#### 1. 打开 Cursor 设置
```
Windows/Linux: Ctrl + ,
Mac: Cmd + ,
```

或者：
```
File → Preferences → Settings
```

#### 2. 找到 MCP 设置
在设置搜索框中输入：
```
MCP
```

或者导航到：
```
Settings → Extensions → Model Context Protocol (MCP)
```

#### 3. 添加 MCP 服务器配置
点击 **"Edit in settings.json"** 或 **"Configure MCP Servers"**

#### 4. 添加以下配置

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

或者使用本地安装的版本（更快）：
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "chrome-devtools-mcp",
      "args": ["--headless"]
    }
  }
}
```

#### 5. 保存并重启 Cursor
```
Ctrl + Shift + P → Developer: Reload Window
```

---

### 方法二：直接编辑配置文件

#### 1. 找到 Cursor 配置文件位置

**Linux:**
```bash
~/.config/Cursor/User/settings.json
```

**Mac:**
```bash
~/Library/Application Support/Cursor/User/settings.json
```

**Windows:**
```powershell
%APPDATA%\Cursor\User\settings.json
```

#### 2. 编辑 settings.json

在文件中添加 `mcpServers` 配置：

```json
{
  // ... 其他配置 ...
  
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

#### 3. 保存文件并重启 Cursor

---

## 🎛️ 配置选项说明

### 基础配置
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

### 高级配置选项

#### 1. 使用无头模式（后台运行，不显示浏览器窗口）
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--headless"
      ]
    }
  }
}
```

#### 2. 连接到已运行的 Chrome 实例
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--browserUrl",
        "http://127.0.0.1:9222"
      ]
    }
  }
}
```

#### 3. 自定义视口大小
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--viewport",
        "1920x1080"
      ]
    }
  }
}
```

#### 4. 启用调试日志
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--logFile",
        "/tmp/chrome-devtools-mcp.log"
      ],
      "env": {
        "DEBUG": "*"
      }
    }
  }
}
```

#### 5. 使用代理
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--proxyServer",
        "http://proxy.example.com:8080"
      ]
    }
  }
}
```

#### 6. 禁用某些功能类别
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--no-category-performance",  // 禁用性能分析工具
        "--no-category-emulation"     // 禁用设备模拟工具
      ]
    }
  }
}
```

---

## ✅ 验证配置是否成功

### 1. 检查 MCP 服务器状态

配置后，你应该能在 Cursor 的某个地方看到 MCP 服务器状态（具体位置取决于 Cursor 版本）

### 2. 测试工具是否可用

在聊天中询问 AI：
```
"请打开 https://www.google.com 并截图"
```

如果配置成功，AI 应该能：
- ✅ 使用 browser_navigate() 打开网页
- ✅ 使用 browser_screenshot() 截图
- ✅ 看到并使用其他浏览器工具

### 3. 检查可用工具列表

你可以问 AI：
```
"列出你当前可用的所有工具"
```

成功配置后，应该能看到类似这些工具：
- `browser_navigate`
- `browser_click`
- `browser_screenshot`
- `browser_evaluate`
- `browser_console_logs`
- `browser_network_requests`
- 等等...

---

## 🐛 常见问题排查

### 问题 1: 配置后 AI 仍然看不到浏览器工具

**解决方案：**
1. 确保已重启 Cursor（完全退出后重新打开）
2. 检查 settings.json 语法是否正确（JSON 格式）
3. 查看 Cursor 的开发者控制台是否有错误：
   ```
   Help → Toggle Developer Tools → Console
   ```

### 问题 2: MCP 服务器启动失败

**可能原因：**
- Node.js 未安装或版本过低（需要 v20.19+）
- npx 命令不可用
- 网络问题导致无法下载包

**解决方案：**
```bash
# 检查 Node.js 版本
node --version

# 如果版本过低，更新 Node.js
# 访问 https://nodejs.org/

# 预先安装 chrome-devtools-mcp
npm install -g chrome-devtools-mcp

# 然后使用本地命令
{
  "command": "chrome-devtools-mcp"
}
```

### 问题 3: Chrome 浏览器找不到

**解决方案：**
指定 Chrome 可执行文件路径：
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--executablePath",
        "/usr/bin/google-chrome"  // Linux
        // "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"  // Windows
        // "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"  // Mac
      ]
    }
  }
}
```

### 问题 4: 在 WSL/远程环境中无法显示浏览器

**解决方案：**
使用无头模式：
```json
{
  "args": [
    "-y",
    "chrome-devtools-mcp@latest",
    "--headless"
  ]
}
```

---

## 🎯 配置完成后 AI 将拥有的能力

一旦配置成功，AI Agent 就能：

### 1. 页面导航
- 打开任何网页
- 前进/后退
- 刷新页面

### 2. 元素操作
- 点击按钮
- 填写表单
- 滚动页面

### 3. 数据提取
- 获取页面内容
- 执行 JavaScript
- 提取元素属性

### 4. Network 分析 ⭐
- **查看所有 Network 请求**
- **获取 API 响应数据**
- **分析请求头和响应头**
- **监控 XHR/Fetch 请求**

### 5. 调试工具
- 查看控制台日志
- 截图
- 性能分析
- 设备模拟

---

## 📝 完整示例配置

推荐用于武汉大学招聘信息抓取的配置：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--headless",
        "--viewport",
        "1920x1080",
        "--logFile",
        "/tmp/chrome-mcp.log"
      ],
      "env": {
        "DEBUG": "*"
      }
    }
  }
}
```

---

## 🚀 配置后的效果对比

### 配置前（现在的状态）：
```
你: "打开武汉大学招聘网站并分析 Network 请求"
AI: "我无法直接操作浏览器，只能用 curl 下载 HTML..."
```

### 配置后：
```
你: "打开武汉大学招聘网站并分析 Network 请求"
AI: ✅ 打开浏览器
    ✅ 访问网页
    ✅ 监控所有 Network 请求
    ✅ 找到 API 接口
    ✅ 直接获取 JSON 数据
    ✅ 截图验证
```

---

## 📚 参考资源

- **chrome-devtools-mcp GitHub**: https://github.com/modelcontextprotocol/servers
- **MCP 协议文档**: https://modelcontextprotocol.io/
- **Cursor 文档**: https://cursor.sh/docs
- **npm 包**: https://www.npmjs.com/package/chrome-devtools-mcp

---

**配置完成后，请告诉 AI "测试浏览器功能"，AI 就能验证是否成功！** 🎉
