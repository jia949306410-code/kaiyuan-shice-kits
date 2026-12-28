# OmniRoute 常见排错清单

## 1. Dashboard 无法访问
- 检查 `docker compose logs` 是否有启动错误。
- 确认 `.env` 中 `JWT_SECRET` 和 `API_KEY_SECRET` 已设置且非空。
- 确认端口 20128 未被占用，或修改 `PORT` / `DASHBOARD_PORT`。

## 2. 请求返回 401
- 确认 `Authorization: Bearer <key>` 中的 key 是在 Dashboard 创建的 OmniRoute Key，不是供应商原始 Key。
- 检查 `REQUIRE_API_KEY` 设置。

## 3. `/v1/models` 返回空
- 在 Dashboard 中至少连接一个供应商并启用模型。
- `/v1/models` 只返回当前 Key 可访问的模型。

## 4. 编码代理内存溢出 / FATAL ERROR
- 将 `NODE_OPTIONS` 调至 `--max-old-space-size=8192` 以上。
- 容器内存至少 10GB（两个并发长上下文建议 12–16GB）。

## 5. Web Cookie 供应商失败
- 使用 `web` profile 启动：`docker compose --profile web up -d`。
- 镜像已包含 Chromium/Playwright，首次请求前确认浏览器依赖就绪。

## 6. 端口冲突
- 修改 `.env` 中 `PORT`、`DASHBOARD_PORT`、`API_PORT` 后重启。

## 7. 数据丢失
- 确认 `./data:/app/data` 卷挂载存在且 `DATA_DIR=/app/data`。

## 8. 安装警告
- `npm warn ERESOLVE` 和 peer-dependency 警告无害，可忽略。

## 9. 健康检查
- 运行 `omniroute doctor` 检查配置、数据库、端口和 Node 运行时。

## 10. 获取帮助
- 查看 `docs/guides/TROUBLESHOOTING.md` 或提交 issue 并附上 `npm run system-info` 输出。