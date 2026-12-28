# ARTEX 关键环境变量说明

以下为部署中最常用的环境变量，完整列表请参考 `.env.example`。

## 基础配置
- `ARTEX_BIND_ADDR`：Web UI 监听地址，默认 `127.0.0.1`（仅本机访问）。设为 `0.0.0.0` 可远程访问。
- `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB`：PostgreSQL 数据库凭据，密码必须设置。
- `ARTEX_RUNNER_TOKEN`：面板与运行器之间的共享密钥，用 `openssl rand -hex 32` 生成。不能包含 `$(` 或 `${`。

## LLM 配置
- `ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`：至少设置一个，用于驱动智能体。
- `ARTEX_LLM_PROVIDER`：可选 `anthropic`、`openai`、`openai-responses`、`ollama`、`bedrock-gateway`。
- `ARTEX_LLM_MODEL`：模型名称。
- `ARTEX_LLM_BASE_URL`：自定义 API 地址。注意：Anthropic 格式不要带 `/v1`，OpenAI 格式需要带 `/v1`。
- `ARTEX_LLM_API_KEY`：当使用自定义提供商时的 API Key。
- `ARTEX_LLM_PRIVATE_ENDPOINTS`：允许连接的内网 LLM 地址，逗号分隔，如 `host.docker.internal:11434`。

## 安全与隔离
- `ARTEX_SANDBOX`：默认 `required`，启用沙箱隔离。设为 `off` 可关闭（不推荐）。
- `ARTEX_LANDLOCK`：Landlock 文件系统策略，默认 `enforce`。
- `ARTEX_UNTRUSTED_BOUNDARY`：默认开启，将工具输出标记为不可信数据，防止提示注入。设为 `0` 关闭。
- `ARTEX_TRUSTED_PROXIES`：反向代理的 CIDR 列表，用于正确识别客户端 IP。

## 预算与限速
- `ARTEX_TASK_BUDGET_TOKENS` / `ARTEX_TASK_BUDGET_TURNS`：单个任务的总 Token/轮次上限。
- `ARTEX_INTENT_BUDGET_TOKENS` / `ARTEX_INTENT_BUDGET_TURNS`：单个 worker 运行的预算上限。
- `ARTEX_NOISE_PROFILE`：目标请求限速配置，可选 `quiet`、`balanced`、`aggressive`。

## 其他
- `ARTEX_UPDATE_CHECK`：设为 `1` 开启更新检查。
- `ARTEX_ARCHIVE_STORAGE`：设为 `s3` 可将任务归档存储到 S3 兼容存储。
- `ARTEX_SHARED_BROWSER`：设为 `true` 启用共享浏览器，支持人工接管。