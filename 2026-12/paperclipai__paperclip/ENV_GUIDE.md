# 环境变量说明（依据 .env.example）

## 必填 / 核心

| 变量 | 示例值 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | `postgres://paperclip:paperclip@localhost:5432/paperclip` | Postgres 连接串，默认库名与用户均为 paperclip |
| `PORT` | `3100` | 服务监听端口 |
| `SERVE_UI` | `false` | 是否由服务端直接托管前端静态资源 |
| `BETTER_AUTH_SECRET` | `paperclip-dev-secret` | 认证签名密钥，**生产必须替换** |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | `paperclip-dev-tool-action-signing-secret-change-me` | 工具动作签名密钥，**生产必须替换** |
| `PAPERCLIP_SENTRY_RUN_FAILURES` | `off` | 运行失败上报开关 |

## 可选（默认注释）

| 变量 | 说明 |
| --- | --- |
| `PAPERCLIP_WORKSPACE_GIT_SCAN_CONCURRENCY` | 全树 Git 扫描并发数，示例 2 |
| `PAPERCLIP_WORKSPACE_GIT_SCAN_QUEUE_CAPACITY` | 扫描队列容量，示例 32 |
| `PAPERCLIP_WORKSPACE_GIT_SCAN_TIMEOUT_MS` | 单次扫描超时，示例 8000 |
| `PAPERCLIP_WORKSPACE_GIT_SCAN_CACHE_TTL_MS` | 扫描缓存 TTL，示例 10000 |
| `PAPERCLIP_HTTP_ADAPTER_PRIVATE_ENDPOINT_ALLOWLIST` | HTTP adapter 内网地址白名单，需填完整 origin（scheme + host + port） |
| `PAPERCLIP_ID_CONNECTOR_BASE_URL` | Gmail OAuth broker 地址，需为 loopback |
| `PAPERCLIP_ID_CONNECTOR_ENVIRONMENT` | 环境标识，示例 development |
| `PAPERCLIP_ID_CONNECTOR_INSTANCE_ID` | 实例 ID |
| `PAPERCLIP_ID_CONNECTOR_SIGN_PRIVATE_KEY` | 签名私钥，放密钥管理 |
| `PAPERCLIP_ID_CONNECTOR_SEAL_PRIVATE_KEY` | 封装私钥，放密钥管理 |
| `DISCORD_WEBHOOK_URL` | 每日合并摘要的 Discord webhook |

## 密钥生成建议

```bash
openssl rand -hex 32
```
分别生成 `BETTER_AUTH_SECRET` 与 `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET`。
