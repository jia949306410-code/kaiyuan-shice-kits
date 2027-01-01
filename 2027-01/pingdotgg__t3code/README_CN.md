# T3 Code 中文部署速查包

## 项目简介
T3 Code 是开源编码代理控制平面，让你在本地运行 Claude Code、Codex 等代理，并通过手机或任意电脑远程审批和继续对话。

- 仓库：https://github.com/pingdotgg/t3code
- 版本：v0.1.18
- 协议：MIT（商标受保护）

## 快速开始

### 1. 安装 CLI

macOS / Linux / WSL：
```bash
curl -fsSL https://t3.codes/install.sh | sh
```

Windows PowerShell：
```powershell
irm https://t3.codes/install.ps1 | iex
```

临时试用：
```bash
npx t3@latest
```

### 2. 启动服务
```bash
t3
```
启动后自动打开 Web 应用。

### 3. 登录代理
在 Welcome 页面或 Settings → Providers 登录 Claude Code / Codex / Copilot。

### 4. 手机连接
下载 iOS / Android App，按官方 remote access 文档连接。

## 环境变量（可选）
复制 `.env.example` 为 `.env` 后按需修改，详见 `env_guide.md`。

## 常见问题
见 `troubleshooting_md`。

## 合规提醒
源码 MIT，但 T3 Code 名称、Logo、图标等商标受保护。fork 或二次分发必须更换品牌并声明非官方。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
