# 关键环境变量说明

## 代理与网络
- `HEADROOM_HOST`：代理监听地址。容器内需 `0.0.0.0`，宿主机默认 `127.0.0.1`。
- `HEADROOM_PROXY_TOKEN`：代理数据面令牌。非 loopback 绑定时必须设置，用 `openssl rand -hex 32` 生成。
- `HEADROOM_WORKSPACE_DIR`：Headroom 读写状态目录，Docker 中设为 `/home/nonroot/.headroom`。
- `HEADROOM_CONFIG_DIR`：配置目录，Docker 中设为 `/home/nonroot/.headroom/config`。

## 数据库（Docker Compose）
- `NEO4J_AUTH`：Neo4j 凭据，格式 `user/password`，compose 强制要求。
- `NEO4J_PASSWORD`：仅密码，供库模式使用。
- `NEO4J_PLUGINS`：Neo4j 插件列表，如 `["apoc"]`。
- `QDRANT__SERVICE__GRPC_PORT`：Qdrant gRPC 端口，默认 6334。

## 构建与运行
- `HEADROOM_BUILD_VERSION`：构建版本标记，默认 `source-build`。
- `HOME`：容器内用户主目录，设为 `/home/nonroot`。
- `HEADROOM_OFFLINE=1`：零网络运行，禁用遥测和模型下载。
- `HEADROOM_BEACON=off` / `HEADROOM_TELEMETRY=off` / `DO_NOT_TRACK=1`：关闭匿名遥测。
- `HEADROOM_WRAP_ORPHAN_GRACE_SECONDS`：wrap 启动的代理在无流量后的保留秒数，默认 900，最小 60。
- `OPENAI_TARGET_API_URL`：第三方 OpenAI 兼容端点地址，如 `https://api.deepseek.com/v1`。
- `HEADROOM_CA_BUNDLE`：自定义 CA 证书路径，用于企业 SSL 拦截环境。
- `HEADROOM_TLS_STRICT=0`：放宽 TLS 严格校验（仅清除 strict 标志，保留链验证）。