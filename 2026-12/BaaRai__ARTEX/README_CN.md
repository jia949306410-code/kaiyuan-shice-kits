# ARTEX 中文部署速查

## 简介
ARTEX 是一个自托管、模型无关的 AI 自主渗透测试系统，通过多智能体协作自动探索目标、执行真实工具并保留证据链。

## 快速开始（Docker Compose）

### 1. 克隆仓库并配置环境
```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env
```
编辑 `.env`，至少设置：
- `POSTGRES_PASSWORD`：数据库密码（强密码）
- `ARTEX_RUNNER_TOKEN`：运行器令牌，用 `openssl rand -hex 32` 生成（不能包含 `$(` 或 `${`）

### 2. 构建镜像（关键步骤）
```bash
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
```
> 注意：`artex-worker` 和 `artex-egress-proxy` 是 build-only 服务，必须单独构建，否则首个任务会报错 `No such image: artex-egress-proxy:local`。

### 3. 启动服务
```bash
docker compose up -d
```

### 4. 获取登录令牌并访问
```bash
docker compose logs artex | grep "Setup token"
```
打开浏览器访问 `http://localhost:8787`，在 `/setup` 页面输入日志中的 Setup token。

## 配置 LLM
在 `.env` 中设置 `ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`，或启动后在 UI 的 **System → LLM** 页面配置。支持 OpenAI 兼容网关和本地 Ollama（无需 Key）。

## Docker Desktop 用户注意
Windows/macOS 的 Docker Desktop 必须使用 overlay 文件，否则容器会因隔离自检失败而崩溃循环：
```bash
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

## 常用命令
- 查看日志：`docker compose logs -f artex`
- 停止服务：`docker compose down`
- 更新：`git pull` 后重新构建并启动

## 合规提醒
ARTEX 是攻击性安全工具，仅限用于你拥有或获得明确授权的系统（如自己的实验室、公司资产、漏洞赏金计划范围内）。未经授权使用属违法行为，一切后果由使用者承担。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
