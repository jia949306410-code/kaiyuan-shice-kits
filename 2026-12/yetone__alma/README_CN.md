# Alma 中文速查手册

## 项目简介
Alma 是 herdr 的 GUI 客户端，也是一个 AI agent harness，支持 macOS、Windows、Linux、iPhone 和 Android。它能统一管理 Claude Code、Codex、pi 等 Agent，并支持在桌面和手机上回复。

## 环境要求
- Go（版本见 `desktop-native/go.mod`）
- Node.js 22+
- pnpm 10

## 快速开始（桌面端）
```sh
pnpm install
pnpm build:server
cd desktop-native && go run .
```
启动后 alma-server 默认监听 23001 端口（自动递增）。

## 移动端构建
iOS：
```sh
cd ios-native && xcodegen generate && open Alma.xcodeproj
```
Android：
```sh
cd android-native && ./gradlew :app:assembleDebug
```

## 测试
```sh
cd desktop-native && go test ./...
cd server-go && go test ./...
pnpm exec vitest run
pnpm typecheck
cd android-native && ./gradlew :app:testDebugUnitTest
```

## 目录结构
- `desktop-native/`：桌面应用（Go + Mygo）
- `electron/`：alma-server 无头 Node.js 后端
- `server-go/`：Go 版 alma-server
- `ios-native/`：iOS/iPadOS 应用
- `android-native/`：Android 应用
- `relay-server/`：端到端加密中继部署
- `shared/`：前后端共享契约
- `website/`：官网与文档

## 官方下载
各平台安装包见 alma.now。

## 许可
MIT。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
