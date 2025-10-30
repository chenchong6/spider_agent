# 配置 Cursor MCP 详细步骤

## 📋 步骤总览

1. 打开 Cursor 设置
2. 找到 MCP 配置
3. 添加 chrome-devtools-mcp 配置
4. 保存并重启 Cursor
5. 验证配置成功

---

## 🔧 详细操作步骤

### 步骤 1: 打开 Cursor 设置

**Windows/Linux:**
```
按 Ctrl + ,
```

**Mac:**
```
按 Cmd + ,
```

或者通过菜单：
```
File → Preferences → Settings
```

---

### 步骤 2: 找到 MCP 配置

在设置页面的**搜索框**中输入：
```
MCP
```

或者导航到：
```
Settings → Extensions → Model Context Protocol (MCP)
```

找到后，点击：
```
"Edit in settings.json" 
或 
"Configure MCP Servers"
```

---

### 步骤 3: 添加配置

在打开的 `settings.json` 文件中，添加以下配置：

#### 配置选项 A: 使用 npx（推荐 - 总是最新版本）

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

#### 配置选项 B: 使用已安装的版本（更快启动）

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

**注意：**
- 如果文件中已有其他配置，只需在 `mcpServers` 对象中添加 `"chrome-devtools"` 部分
- 确保 JSON 格式正确（注意逗号和括号）
- `--headless` 参数让浏览器在后台运行，不弹出窗口

---

### 步骤 4: 保存并重启 Cursor

#### 4.1 保存文件
```
Ctrl + S (Windows/Linux)
Cmd + S (Mac)
```

#### 4.2 重启 Cursor

**方法 1: 重新加载窗口**
```
按 Ctrl + Shift + P (或 Cmd + Shift + P)
输入: Developer: Reload Window
回车
```

**方法 2: 完全重启**
```
关闭 Cursor
重新打开
```

---

## ✅ 验证配置是否成功

重启后，回到这个对话，告诉我：

```
"测试 MCP 浏览器功能"
```

我会尝试使用浏览器工具。如果配置成功，我应该能：
- ✅ 打开网页
- ✅ 点击元素
- ✅ 截图
- ✅ 监控 Network 请求
- ✅ 执行 JavaScript

---

## 🐛 如果遇到问题

### 问题 1: 找不到 MCP 设置

**解决：**
- 确保 Cursor 版本是最新的
- 尝试搜索 "Model Context Protocol"
- 检查是否在正确的设置页面（用户设置，不是工作区设置）

### 问题 2: 保存后没有效果

**解决：**
1. 检查 JSON 格式是否正确（使用 JSON 校验器）
2. 确保完全重启了 Cursor
3. 查看 Cursor 的开发者控制台是否有错误：
   ```
   Help → Toggle Developer Tools → Console
   ```

### 问题 3: MCP 服务器启动失败

**解决：**
```bash
# 确保 Node.js 版本足够新
node --version  # 需要 >= v20.19

# 确保 chrome-devtools-mcp 已安装
npm install -g chrome-devtools-mcp

# 然后使用配置选项 B
```

---

## 📸 配置示例截图说明

你的 `settings.json` 应该看起来像这样：

```json
{
  // ... 其他已有的设置 ...
  
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--headless"]
    }
  },
  
  // ... 其他已有的设置 ...
}
```

**关键点：**
- `mcpServers` 是一个对象
- `chrome-devtools` 是服务器名称（可以自定义）
- `command` 和 `args` 指定如何启动服务器

---

## 🚀 配置完成后

完成配置并重启后，告诉我"测试浏览器功能"，我会：

1. 尝试使用新的浏览器工具
2. 如果成功，重新抓取武汉大学招聘信息
3. 这次能看到更多 Network 数据和实时页面状态

---

**准备好了吗？按照上面的步骤配置，完成后告诉我！** 🎯
