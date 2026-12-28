# OmniRoute 关键环境变量说明

## 必填密钥
- `JWT_SECRET`：Dashboard 会话签名密钥。生成：`openssl rand -base64 48`。不设置无法登录。
- `API_KEY_SECRET`：API Key 加密密钥（AES-256-GCM）。生成：`openssl rand -hex 32`。不设置密钥无法加密存储。
- `INITIAL_PASSWORD`：初始管理员密码。留空则首次访问在向导中设置；无头部署建议提前生成：`openssl rand -base64 24`。

## 存储与端口
- `DATA_DIR`：数据目录，Docker 中必须为 `/app/data`，与卷挂载一致。
- `PORT`：主服务端口，默认 20128。
- `DASHBOARD_PORT`：Dashboard 端口，默认 20128。
- `API_PORT`：API 端口，默认 20129。
- `API_HOST`：API 绑定地址，默认 127.0.0.1。
- `LIVE_WS_PORT` / `LIVE_WS_HOST`：WebSocket 端口与地址，默认 20132 / 127.0.0.1。
- `REDIS_URL`：Redis 连接串，默认 `redis://redis:6379`。

## 运行时
- `NODE_OPTIONS`：Node 内存参数。默认 `--max-old-space-size=2048`；编码代理（Claude Code、Codex）建议 `--max-old-space-size=8192` 以上，容器内存至少 10GB。
- `OMNIROUTE_BASE_PATH`：基础路径，默认空。

## 安全与认证
- `REQUIRE_API_KEY`：是否强制 API Key。
- `AUTH_COOKIE_SECURE`：Cookie 是否仅 HTTPS。
- `STORAGE_ENCRYPTION_KEY`：存储加密密钥（可选）。
- `MANAGEMENT_PASSWORD`：管理密码（可选）。

## 供应商与路由
- `PROVIDER_LIMITS_SYNC_INTERVAL_MINUTES`：供应商限额同步间隔。
- `QUOTA_STORE_DRIVER`：配额存储驱动。
- `ENABLE_SOCKS5_PROXY`：启用 SOCKS5 代理。

## 边车服务
- `QDRANT_PORT` / `QDRANT_GRPC_PORT`：Qdrant 端口，默认 6333 / 6334。
- `BIFROST_PORT`：Bifrost 端口，默认 8080。
- `CLIPROXYAPI_PORT`：CLIProxyAPI 端口，默认 8317。

完整列表见仓库 `.env.example` 与 `docs/reference/ENVIRONMENT.md`。