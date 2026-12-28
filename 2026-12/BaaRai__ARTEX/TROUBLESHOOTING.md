# ARTEX 常见排错清单

## 1. 启动后容器崩溃循环（Docker Desktop）
**现象**：`artex` 容器不断重启，日志显示 `self-test failed ... Bash can create files in /app/data`。
**原因**：Docker Desktop 的绑定挂载权限问题，导致隔离自检失败。
**解决**：使用 desktop overlay 启动：
```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

## 2. 第一个任务报错 `No such image: artex-egress-proxy:local`
**原因**：未构建 build-only 服务。
**解决**：执行：
```bash
docker compose --profile build-only build artex-worker artex-egress-proxy
```

## 3. 无法访问 Web UI
**检查**：
- 确认端口 8787 未被占用。
- 如果从其他机器访问，在 `.env` 中设置 `ARTEX_BIND_ADDR=0.0.0.0` 并重启。
- 查看日志：`docker compose logs artex`。

## 4. 登录时提示 Setup token 无效
**解决**：重新获取 token：
```bash
docker compose logs artex | grep "Setup token"
```
确保复制完整，不要有多余空格。

## 5. LLM 连接失败
**检查**：
- API Key 是否正确。
- Base URL 格式：Anthropic 不带 `/v1`，OpenAI 带 `/v1`。
- 如果使用本地 Ollama，将地址加入 `ARTEX_LLM_PRIVATE_ENDPOINTS`，例如 `host.docker.internal:11434`。

## 6. 任务卡住或超时
**可能原因**：预算耗尽或目标无响应。
**解决**：检查任务日志，调整 `ARTEX_TASK_BUDGET_TOKENS` 等预算参数，或检查目标可达性。

## 7. 磁盘空间不足
**原因**：`data/` 目录存储流量和归档。
**解决**：将 `data/` 挂载到大容量卷，或设置 `ARTEX_ARCHIVE_STORAGE=s3` 将冷归档转移到对象存储。

## 8. 反向代理后登录被限流
**原因**：所有请求来自代理 IP，共享登录限流。
**解决**：设置 `ARTEX_TRUSTED_PROXIES` 为代理的 CIDR，例如 `127.0.0.1/32` 或 Docker 网桥网关。

## 9. 更新后技能未更新（Docker Desktop）
**原因**：`skills` 命名卷仅在首次创建时从镜像填充。
**解决**：手动刷新：
```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./skills/. artex:/app/skills
```
或删除 `skills` 卷后重启。

## 10. 合规提醒
ARTEX 仅限用于授权测试。如遇法律问题，请自行承担责任。