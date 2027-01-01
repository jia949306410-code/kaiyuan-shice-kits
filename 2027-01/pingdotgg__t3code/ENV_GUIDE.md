# 环境变量说明

复制 `.env.example` 为 `.env` 后按需修改。以下变量均为公开标识符，不是密钥。

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `T3CODE_CLERK_PUBLISHABLE_KEY` | `pk_live_Y2xlcmsudDMuY29kZXMk` | Clerk 公钥，用于 T3 Connect 认证 |
| `T3CODE_CLERK_JWT_TEMPLATE` | `t3-relay` | JWT 模板名 |
| `T3CODE_CLERK_CLI_OAUTH_CLIENT_ID` | `hzxSgY2cH10sDU2r` | CLI OAuth 客户端 ID |
| `T3CODE_RELAY_URL` | `https://relay.t3.codes` | 中继服务地址，自建中继时修改 |

可选变量（注释状态）：
- `T3CODE_APPLE_TEAM_ID`：macOS 通行密钥构建用
- `T3CODE_MACOS_PROVISIONING_PROFILE`：macOS 描述文件路径
- `T3CODE_CLERK_PASSKEY_RP_DOMAINS`：通行密钥 RP 域名覆盖
- `T3CODE_HOSTED_APP_URL`：托管应用地址，默认 `https://app.t3.codes`
- `T3CODE_MOBILE_OTLP_TRACES_URL` 等：移动端 OpenTelemetry 配置

**警告**：不要在此文件中添加服务端密钥。
