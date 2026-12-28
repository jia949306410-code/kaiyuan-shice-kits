# 常见排错清单

## 1. npx 拉取失败 / 超时
先确认源：
```bash
npm config get registry
```
再显式指定官方源：
```bash
npx --registry https://registry.npmjs.org paperclipai@latest onboard --yes
```

## 2. 数据库迁移失败
- 确认 `DATABASE_URL` 指向的 Postgres 已启动
- 确认 `paperclip` 库与用户已创建
- 手动执行：`pnpm db:migrate`

## 3. 手机端访问不到页面
`pnpm dev:mobile` 监听 `:3101`，并把 `/api` 代理到 `:3100`。请访问 3101，而不是 3100。

## 4. HTTP adapter 调用内网地址被拒
默认只允许公网 HTTP(S) origin。把完整 origin 加入白名单：
```env
PAPERCLIP_HTTP_ADAPTER_PRIVATE_ENDPOINT_ALLOWLIST=http://hooks.internal.example:8080
```
注意必须是 scheme + host + port 的完整形式。

## 5. 认证异常 / 会话失效
检查 `BETTER_AUTH_SECRET` 是否仍为示例值 `paperclip-dev-secret`，生产环境必须替换为随机值。

## 6. 工具动作签名校验失败
检查 `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` 是否与调用方一致，且不是示例值。

## 7. 升级到 v2026.1214.0 变慢或卡住
该版本包含 4 个在线索引迁移，大数据量公司升级时预留迁移窗口，避免在高峰期执行。

## 8. 模型链路验证
不启动完整服务时，用 test-drive 单独验证：
```bash
ANTHROPIC_API_KEY=... npx paperclipai test-drive
OPENAI_API_KEY=... npx paperclipai test-drive --harness codex
```

## 9. 端口冲突
默认端口 3100（服务端）与 3101（mobile 预构建 UI）。冲突时修改 `PORT` 或调整启动参数。
