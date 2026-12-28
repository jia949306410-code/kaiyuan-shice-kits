# OmniRoute 中文部署速查

## 项目简介
OmniRoute 是免费开源的 AI 网关，聚合 540 家供应商（78 家免费、311 个免费模型），提供统一 OpenAI 兼容端点 `/v1`，支持智能路由、配额感知回退、缓存、token 压缩（15 个引擎）和密钥加密。兼容 Claude Code、Codex、Cursor、Cline、Copilot。

## 快速开始（Docker）

1. 复制环境变量：`cp .env.example .env`
2. 生成密钥并填入 `.env`：
   - `JWT_SECRET`：`openssl rand -base64 48`
   - `API_KEY_SECRET`：`openssl rand -hex 32`
3. 启动：`docker compose --profile base up -d`
4. 访问 `http://localhost:20128`，设置密码，连接供应商，创建 OmniRoute Key。
5. 测试：
   ```bash
   curl http://localhost:20128/v1/chat/completions \
     -H "Authorization: Bearer YOUR_OMNIROUTE_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"auto","messages":[{"role":"user","content":"Hello!"}]}'
   ```

## 常用 Profile
- `base`：最小镜像，无 CLI 工具
- `web`：含 Chromium/Playwright，用于 Web Cookie 供应商
- `cli`：容器内预装 CLI 工具
- `host`：Linux 专用，挂载宿主机 CLI
- `cliproxyapi`：CLIProxyAPI 边车（8317）
- `memory`：Qdrant 边车（6333）
- `bifrost`：Bifrost 边车（8080）

## 关键环境变量
见 `env_guide`。

## 排错
见 `troubleshooting_md`。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
