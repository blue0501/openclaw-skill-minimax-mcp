# OpenClaw MiniMax MCP Skill

> MiniMax MCP 服务器 - 为 OpenClaw 提供网络搜索和图片理解能力

## 功能

| 工具 | 功能 | 支持格式 |
|------|------|----------|
| `web_search` | 网络搜索，返回结构化结果（标题、链接、摘要） | - |
| `understand_image` | AI 图片分析和内容识别 | JPEG, PNG, GIF, WebP |

## 前置要求

- **uvx**: MCP 服务器运行时
- **MiniMax API Key**: Coding Plan 订阅获取
  - 🌏 全球: https://www.minimax.io/platform/user-center/basic-information/interface-key
  - 🇨🇳 国内: https://platform.minimaxi.com/user-center/basic-information/interface-key

## 安装

### 方式一：mcporter（推荐）

```bash
# 1. 安装 uv（如已安装可跳过）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. 安装 mcporter
npm install -g mcporter

# 3. 添加 MiniMax MCP 服务器
mcporter config add minimax \
  --command "uvx minimax-coding-plan-mcp -y" \
  --env MINIMAX_API_KEY="你的API密钥" \
  --env MINIMAX_API_HOST="https://api.minimax.io"  # 或 https://api.minimaxi.com

# 4. 验证
mcporter list
```

### 方式二：OpenClaw Skill 安装

```bash
skillhub install minimax-mcp
```

## 使用示例

### 网络搜索

```
用户: 搜索 OpenClaw MCP
→ 调用 web_search 返回结构化搜索结果
```

### 图片理解

```
用户: 分析这张图片
→ 调用 understand_image 返回图片描述
```

### 命令行调用

```bash
# 搜索
mcporter call minimax.web_search query="什么是 OpenClaw"

# 图片理解
mcporter call minimax.understand_image \
  prompt="描述这张图片" \
  image_source="https://example.com/image.jpg"
```

## OpenClaw 配置

在 OpenClaw 中使用：

1. 配置 mcporter（如上）
2. 重启 OpenClaw Gateway
3. 使用 skill：`skillhub install minimax-mcp`

## 环境变量

| 变量 | 必填 | 说明 |
|------|------|------|
| `MINIMAX_API_KEY` | ✅ | 你的 MiniMax API 密钥 |
| `MINIMAX_API_HOST` | ✅ | API 端点 |

⚠️ **注意**：API 密钥必须与主机区域匹配！

| 区域 | API Key 来源 | API Host |
|------|-------------|----------|
| 全球 | minimax.io | https://api.minimax.io |
| 国内 | minimaxi.com | https://api.minimaxi.com |

## 故障排除

- **"uvx not found"**: 安装 uv - `brew install uv` 或 `curl -LsSf https://astral.sh/uv/install.sh | sh`
- **"Invalid API key"**: 确认 API Key 和 Host 来自同一区域
- **图片下载失败**: 确保图片 URL 可公开访问，支持 JPEG/PNG/WebP

## 相关资源

- MiniMax MCP 官方: https://github.com/MiniMax-AI/MiniMax-Coding-Plan-MCP
- MiniMax 平台: https://platform.minimaxi.com (国内) / https://www.minimax.io (全球)
- OpenClaw 文档: https://docs.openclaw.ai

## License

MIT
