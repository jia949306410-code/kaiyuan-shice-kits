# Hermes Agent 中文部署速查包

## 项目定位
Nous Research 开源的自我进化 AI Agent，核心是一个常驻消息网关 + 终端 TUI，支持 Telegram、Discord、Slack、WhatsApp、Signal、Email 与 CLI。

## 快速开始（Docker）
1. 准备数据目录：`mkdir -p ~/.hermes`
2. 复制仓库 `docker-compose.yml` 到 `~/.hermes`
3. 启动：`HERMES_UID=$(id -u) HERMES_GID=$(id -g) docker compose up -d`
4. 配置模型 Key：复制 `.env.example` 为 `.env`，取消对应 provider 注释
5. 默认模型在 `~/.hermes/config.yaml` 的 `model.default` 修改，或执行 `hermes model`

## 服务说明
- `gateway`：消息网关主进程，`network_mode: host`，命令 `gateway run`
- `dashboard`：Web 面板，默认 `--host 127.0.0.1 --no-open`，远程访问用 `ssh -L 9119:localhost:9119 服务器`

## 关键环境变量
- `HERMES_UID` / `HERMES_GID`：宿主机用户映射，避免挂载目录权限问题
- `API_SERVER_KEY`：开启 OpenAI 兼容 API Server 时必填
- `TEAMS_*`：Microsoft Teams 网关配置
- `GOOGLE_CHAT_*`：Google Chat 网关配置
- `BROWSERBASE_PROXIES` / `BROWSERBASE_ADVANCED_STEALTH`：浏览器工具代理与隐身
- `BROWSER_SESSION_TIMEOUT` / `BROWSER_INACTIVITY_TIMEOUT`：浏览器会话超时
- `WEB_TOOLS_DEBUG` / `VISION_TOOLS_DEBUG` / `MOA_TOOLS_DEBUG` / `IMAGE_TOOLS_DEBUG`：排错调试开关

## 安装方式（非 Docker）
- Linux/macOS/WSL2：`curl -fsSL https://hermesagent.com/install.sh | bash`
- Windows 原生：PowerShell 执行 `iex (irm https://hermesagent.com/install.ps1)`
- Android/Termux：使用官方 Termux 指南中的 APT 仓库，不要用桌面安装脚本

## 资源建议
2 核 2G 轻量云可稳定运行网关；需要并行子任务或本地模型再升配。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
