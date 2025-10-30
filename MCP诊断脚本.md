# MCP 问题诊断清单

## 🔍 系统性排查步骤

---

## 第 1 步：检查 Node.js 环境

### 在 Cursor 终端中运行：

```bash
# 检查 Node.js 版本（需要 >= v20.19）
node --version

# 检查 npm 版本
npm --version

# 检查 npx 是否可用
npx --version

# 测试 chrome-devtools-mcp 是否可访问
npx -y chrome-devtools-mcp@latest --help
```

**预期结果：**
- Node.js >= v20.19
- 应该显示 chrome-devtools-mcp 的帮助信息

**如果报错：**
- 记录错误信息
- 可能需要更新 Node.js

---

## 第 2 步：检查 Cursor 版本和 MCP 支持

### 查看 Cursor 版本：

```
Help → About
```

**记录：**
- Cursor 版本号：_____________
- 发布日期：_____________

**检查 MCP 功能：**
```
Settings → 搜索 "MCP"
```

**是否能搜索到 MCP 相关设置？**
- [ ] 是 - 说明 Cursor 支持 MCP
- [ ] 否 - 可能版本太旧，需要更新

---

## 第 3 步：检查开发者控制台

### 打开开发者工具：

```
Help → Toggle Developer Tools
```

### 在 Console 标签中查找：

**搜索关键词：**（使用 Ctrl+F）
- `MCP`
- `chrome-devtools`
- `mcpServers`
- `error`
- `failed`

**记录以下信息：**

#### 3.1 MCP 启动信息
```
搜索 "MCP" 找到的所有消息：
_________________________________
_________________________________
_________________________________
```

#### 3.2 错误信息（红色）
```
所有红色错误信息：
_________________________________
_________________________________
_________________________________
```

#### 3.3 警告信息（黄色）
```
所有黄色警告信息：
_________________________________
_________________________________
_________________________________
```

---

## 第 4 步：检查配置文件位置

### 确认配置文件：

```
Ctrl + Shift + P → "Preferences: Open User Settings (JSON)"
```

**检查文件路径：**
- Windows: `%APPDATA%\Cursor\User\settings.json`
- Mac: `~/Library/Application Support/Cursor/User/settings.json`
- Linux: `~/.config/Cursor/User/settings.json`

**确认：**
- [ ] 文件路径显示是 "User/settings.json"（正确）
- [ ] 文件路径显示是 ".vscode/settings.json"（错误 - 这是工作区设置）

---

## 第 5 步：测试 MCP 服务器手动启动

### 在终端中手动启动 MCP 服务器：

```bash
# 尝试启动 MCP 服务器
npx -y chrome-devtools-mcp@latest --headless --logFile /tmp/mcp-test.log

# 等待 10 秒

# 按 Ctrl+C 停止

# 查看日志
cat /tmp/mcp-test.log
```

**记录：**
```
启动时的输出：
_________________________________
_________________________________

日志文件内容：
_________________________________
_________________________________
```

---

## 第 6 步：检查 Cursor 日志

### 查看 Cursor 日志文件

**位置：**
- Windows: `%APPDATA%\Cursor\logs\`
- Mac: `~/Library/Application Support/Cursor/logs/`
- Linux: `~/.config/Cursor/logs/`

**查找最新的日志文件，搜索：**
- `MCP`
- `chrome-devtools`
- `error`

**记录相关内容：**
```
_________________________________
_________________________________
```

---

## 第 7 步：验证 Cursor 是否真的支持 MCP

### 尝试添加一个简单的 MCP 服务器测试：

在 `settings.json` 中添加一个测试服务器：

```json
{
  "mcpServers": {
    "test-server": {
      "command": "node",
      "args": ["--version"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--headless"]
    }
  }
}
```

**重启后检查：**
- 开发者控制台是否有关于 "test-server" 的消息？
- 是否有任何 MCP 服务器启动的迹象？

---

## 📋 诊断结果汇总表

请填写以下信息：

```
1. Node.js 版本：______________
2. Cursor 版本：______________
3. 能搜索到 MCP 设置：[ ] 是  [ ] 否
4. 开发者控制台有 MCP 消息：[ ] 是  [ ] 否
5. 开发者控制台有错误：[ ] 是  [ ] 否
6. 配置文件位置正确（User）：[ ] 是  [ ] 否
7. 手动启动 MCP 成功：[ ] 是  [ ] 否

错误信息摘要：
_________________________________
_________________________________
_________________________________
```

---

## 🎯 根据诊断结果的解决方案

### 场景 A：Node.js 版本太低
```bash
# 更新 Node.js 到最新 LTS 版本
# 访问 https://nodejs.org/
```

### 场景 B：Cursor 不支持 MCP
```
更新 Cursor：
Help → Check for Updates
或访问 https://cursor.sh/ 下载最新版
```

### 场景 C：MCP 服务器启动失败
```bash
# 全局安装 chrome-devtools-mcp
npm install -g chrome-devtools-mcp

# 修改配置使用本地命令
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "chrome-devtools-mcp",
      "args": ["--headless"]
    }
  }
}
```

### 场景 D：配置文件位置错误
```
删除 Workspace settings.json 中的 MCP 配置
只在 User settings.json 中配置
```

---

## 📸 需要提供的信息

完成诊断后，请提供：

1. **Node.js 和 Cursor 版本号**
2. **开发者控制台的截图或错误信息**
3. **诊断结果汇总表的填写内容**
4. **手动启动 MCP 时的输出**

提供这些信息后，我可以精确定位问题！

---

## 🚨 如果一切正常但还是不工作

可能是 Cursor 的 MCP 实现问题。在这种情况下：

**选项 1：** 等待 Cursor 更新
**选项 2：** 使用 Playwright（已验证可用，功能相同）
**选项 3：** 在 Cursor 社区报告问题

---

**完成诊断后，告诉我结果，我会帮你解决！** 🔧
