# 如何配置 Cursor MCP - 详细图解版

## 🎯 目标
让 AI 获得浏览器操作能力，可以：
- 打开网页
- 点击元素
- 监控 Network 请求
- 截图
- 执行 JavaScript

---

## 📋 配置步骤（3分钟完成）

### 第 1 步：打开 Cursor Settings（用户设置）

**方法 A - 快捷键：**
```
Windows/Linux: Ctrl + ,
Mac:          Cmd + ,
```

**方法 B - 菜单：**
```
File → Preferences → Settings
```

---

### 第 2 步：打开 settings.json

在设置页面的**搜索框**中输入：
```
json
```

然后点击：
```
"Preferences: Open User Settings (JSON)"
```

或者直接搜索 "MCP"，然后点击 "Edit in settings.json"

**⚠️ 重要：必须打开 User Settings (JSON)，不是 Workspace Settings！**

---

### 第 3 步：添加 MCP 配置

#### 情况 A：如果文件是空的或只有 `{}`

直接复制粘贴以下内容：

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

#### 情况 B：如果文件已经有其他配置

在已有内容中添加 `mcpServers` 部分：

**示例 - 添加前：**
```json
{
  "editor.fontSize": 14,
  "editor.lineHeight": 24
}
```

**示例 - 添加后：**
```json
{
  "editor.fontSize": 14,
  "editor.lineHeight": 24,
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

**⚠️ 注意：**
- 在 `editor.lineHeight": 24` 后面加一个逗号 `,`
- 然后添加 `"mcpServers"` 部分
- 确保 JSON 格式正确（可以用 JSON 校验器检查）

---

### 第 4 步：保存文件

```
Windows/Linux: Ctrl + S
Mac:          Cmd + S
```

保存后应该看到文件标题上的 "●" 消失。

---

### 第 5 步：完全重启 Cursor

**⚠️ 重要：必须完全关闭再重新打开，不是"重新加载窗口"！**

**正确的重启方式：**

1. **关闭所有 Cursor 窗口**
   - 点击窗口的 ✕ 关闭所有标签页和窗口

2. **完全退出 Cursor 应用**
   ```
   Windows: File → Exit（或 Alt + F4）
   Mac:    Cursor → Quit Cursor（或 Cmd + Q）
   Linux:  File → Quit
   ```

3. **等待 2-3 秒**，确保进程完全退出

4. **重新启动 Cursor**
   - 从开始菜单或应用程序文件夹重新打开

5. **打开你的项目**

---

## ✅ 验证配置是否成功

重启完成后，在 AI 对话中输入：

```
测试 MCP 浏览器功能
```

如果配置成功，AI 应该能：
- ✅ 看到浏览器工具（browser_navigate, browser_click 等）
- ✅ 打开网页
- ✅ 截图
- ✅ 监控 Network 请求

---

## 🐛 常见问题排查

### 问题 1：保存后提示 JSON 格式错误

**原因：** JSON 语法错误

**解决：**
1. 检查所有的括号是否配对 `{ }` `[ ]`
2. 检查每行是否有逗号 `,`（最后一项不需要）
3. 检查引号是否正确 `" "`（必须是双引号）

**使用在线 JSON 校验器：**
- 复制你的配置内容
- 访问 https://jsonlint.com/
- 粘贴并检查错误

### 问题 2：重启后仍然无效

**可能原因：**
- 配置文件位置不对（应该是 User Settings，不是 Workspace）
- 没有完全重启（必须退出应用，不是重新加载窗口）
- Cursor 版本太旧

**解决：**
1. 确认打开的是 **User Settings (JSON)**
2. 完全关闭 Cursor 应用（不是关闭窗口）
3. 更新 Cursor 到最新版本：Help → Check for Updates

### 问题 3：找不到 MCP 设置

**原因：** Cursor 版本可能不支持 MCP

**解决：**
1. 更新 Cursor 到最新版本
2. 检查版本号：Help → About
3. 如果版本较旧，去官网下载最新版

### 问题 4：配置后 Cursor 启动失败或很慢

**原因：** MCP 服务器启动问题

**解决：**
```bash
# 1. 确保 Node.js 已安装且版本正确
node --version  # 应该 >= v20.19

# 2. 全局安装 chrome-devtools-mcp
npm install -g chrome-devtools-mcp

# 3. 修改配置使用本地命令（更快）
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "chrome-devtools-mcp",
      "args": ["--headless"]
    }
  }
}
```

---

## 📝 完整配置示例

### 最简配置（推荐）

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--headless"]
    }
  }
}
```

### 带调试日志的配置

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--headless",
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

### 自定义浏览器窗口大小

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
        "1920x1080"
      ]
    }
  }
}
```

---

## 🎯 配置清单

在配置之前，检查以下项目：

- [ ] Node.js 版本 >= v20.19（运行 `node --version`）
- [ ] 已安装 chrome-devtools-mcp（运行 `npm install -g chrome-devtools-mcp`）
- [ ] 打开的是 User Settings (JSON)（不是 Workspace）
- [ ] JSON 格式正确（使用 JSON 校验器检查）
- [ ] 已保存文件（Ctrl/Cmd + S）
- [ ] 完全重启了 Cursor（退出应用再重新打开）

---

## 💡 快速复制

### 步骤 1：复制配置
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--headless"]
    }
  }
}
```

### 步骤 2：打开 settings.json
```
Ctrl + , → 搜索 "json" → 点击 "Open User Settings (JSON)"
```

### 步骤 3：粘贴配置
- 如果文件为空：直接粘贴
- 如果有内容：在最后一项后加逗号，然后添加 `"mcpServers"` 部分

### 步骤 4：保存并重启
```
Ctrl + S → 完全关闭 Cursor → 重新打开
```

---

## 🚀 配置完成后

回到 AI 对话，输入：

```
测试 MCP 浏览器功能
```

AI 会验证配置并展示浏览器能力！

---

**祝配置成功！如有问题，查看上面的"常见问题排查"部分。** 🎉
