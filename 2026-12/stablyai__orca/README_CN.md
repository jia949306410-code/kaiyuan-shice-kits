# Orca 中文部署速查包

## 项目简介
Orca 是一个开源 ADE（智能体开发环境），让你用自己的 Claude Code / Codex 订阅运行多 Bot 舰队，支持桌面、手机和远程运行时。

## 安装方式

### macOS
```bash
brew install --cask stablyai/orca/orca
```

### Arch Linux
```bash
yay -S stably-orca-bin
```

### 升级
```bash
brew upgrade --cask stablyai/orca/orca
```

### 尝鲜 RC 版
```bash
brew install --cask stablyai/orca/orca@rc
```

## 快速开始
1. 确保已安装并登录 Claude Code 或 Codex CLI。
2. 启动 Orca，进入 Settings → Agents，添加你的 CLI。
3. 新建 Bot，选择工作目录，即可在 Slack / Linear / GitHub 中 @它 干活。
4. 手机端下载 Orca App，与桌面端配对，开启远程通知。

## 核心功能
- 多 Bot 并行（独立 worktree）
- Chat 与终端无缝切换
- 手机远程控制与通知
- 代码审查与批注
- 远程运行时（SSH / 云 VM）

## 注意事项
- Orca 本身不收费，但底层 CLI 需要你已有订阅。
- 远程运行时需要配对，确保网络互通。
- Linux 包名为 `stably-orca-bin`。

## 资源建议
- 本地桌面：普通笔记本即可。
- 远程运行时：2 核 2G 轻量云服务器可稳定运行。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
