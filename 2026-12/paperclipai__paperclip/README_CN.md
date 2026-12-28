# Paperclip 中文部署速查

## 项目定位
开源的多 AI Agent 编排与治理平台（Node.js 服务端 + React UI）。

## 三条部署路径

### 1. npx 一键初始化
```bash
npx paperclipai@latest onboard --yes
# 局域网
npx paperclipai@latest onboard --yes --bind lan
# Tailnet
npx paperclipai@latest onboard --yes --bind tailnet
# 指定 npm 源
npx --registry https://registry.npmjs.org paperclipai@latest onboard --yes
```

### 2. 本地源码开发
```bash
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install
pnpm dev
```

常用脚本：
- `pnpm dev`：API + UI 全量开发（watch）
- `pnpm dev:once`：不 watch 的全量开发
- `pnpm dev:server`：仅服务端
- `pnpm dev:mobile`：在 :3101 提供预构建 UI，代理 /api → :3100
- `pnpm dev:both`：同时跑 dev 与 dev:mobile
- `pnpm build`：全量构建
- `pnpm typecheck`：类型检查
- `pnpm test`：Vitest 默认测试
- `pnpm test:e2e`：Playwright 浏览器测试
- `pnpm db:generate` / `pnpm db:migrate`：生成 / 应用数据库迁移

### 3. Docker 构建
仓库根目录有 `Dockerfile`（多阶段：base / deps / build / production 等），基础镜像 `node:24.24.0-trixie-slim`、`node:24.22.3-bookworm`。**仓库未提供 docker-compose**，需自行编排。

## 快速验证 harness
```bash
ANTHROPIC_API_KEY=... npx paperclipai test-drive
OPENAI_API_KEY=... npx paperclipai test-drive --harness codex
OPENROUTER_API_KEY=... npx paperclipai test-drive \
  --harness opencode \
  --model openrouter/anthropic/claude-sonnet-4.5
```

## 版本
当前 release：v2026.1214.0（含 4 个在线索引迁移）。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
