# ECC 环境变量说明

复制 `.env.example` 为 `.env`，不要提交到版本库。

## 核心变量
| 变量 | 用途 | 是否必填 |
|---|---|---|
| ANTHROPIC_API_KEY | Anthropic API 密钥 | 使用 Anthropic 模型时必填 |
| GITHUB_TOKEN | GitHub MCP 服务访问令牌 | 使用 GitHub MCP 时必填 |
| ASTRAFLOW_API_KEY | Astraflow / UModelVerse 全局端点密钥 | 可选 |
| ASTRAFLOW_CN_API_KEY | Astraflow 中国端点密钥 | 可选 |
| ATLAS_API_KEY | Atlas Cloud 多模型推理平台密钥 | 可选 |
| MINIMAX_API_KEY | MiniMax 模型密钥 | 可选 |
| GITHUB_USER | CI 脚本使用的 GitHub 用户名 | 可选 |
| DEFAULT_BASE_BRANCH | 默认基础分支 | 可选 |
| SESSION_SCRIPT | 会话脚本路径 | 可选 |
| CONFIG_FILE | 配置文件路径 | 可选 |
| ENABLE_VERBOSE_LOGGING | 开启详细日志 | 可选 |
| ECC_AGENT_DATA_HOME | 记忆数据根目录，默认 ~/.claude | 多 harness 隔离时设置 |
| ECC_DISABLED_MCPS | 安装/同步时过滤 ECC 生成的 MCP 配置 | 可选 |

## 注意
- `ECC_DISABLED_MCPS` 是安装/同步过滤器，不是 Claude Code 运行时开关；运行时请用 `/mcp`。
- 同时使用 Claude Code 与 Cursor 时，为 Cursor 设置独立的 `ECC_AGENT_DATA_HOME`，例如 `$HOME/.cursor/ecc`。
- 网关地址与模型名在 Claude Code 侧配置，ECC 本身不硬编码传输设置。
