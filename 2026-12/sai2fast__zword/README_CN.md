# Zword 中文速查手册

## 简介
Zword 是专为 AI Agent 打造的反编译引擎，用 Rust 编写，支持 Linux、macOS、Windows。

## 安装
### 预编译包
从 [Releases](https://github.com/sai2fast/zword/releases) 下载对应平台压缩包，解压后把 `zword` 和 `zword-mcp` 加入 PATH。

### 源码构建
需要 Rust 1.98+：
```bash
git clone https://github.com/sai2fast/zword.git
cd zword
cargo install --path .
```
Windows 需安装 Visual Studio C++ Build Tools 或 MinGW-w64。

## 快速开始
1. 运行 `zword-mcp setup` 自动配置 MCP 客户端（Claude Code、Claude Desktop、Cursor、Pi、OpenCode、Antigravity）。
2. 在 AI 工具中提问，例如：“What does the function that calls `CreateFileW` in app.exe do?”
3. 终端直接使用：`zword decompile app.exe --name main`

## 常用命令
- `zword --version` 查看版本
- `zword-mcp setup --print` 预览配置改动
- `zword-mcp setup --force` 强制覆盖已有配置
- `zword-mcp --http` 启动 HTTP 服务供多 Agent 共享
- `zword-gui --attach <session>` 连接桌面预览

## 桌面预览（可选）
Windows 下载 0.2.5 桌面预览包，保持 `zword-gui.exe` 与 `zword-mcp.exe` 同目录。macOS/Linux 需从源码构建。

## 升级注意
从 0.2.4 或更早版本升级，需重新准备 sweeps（见 `docs/release-0.2.5.md#upgrading-a-store`）。

## 更多文档
- [Agent 快速开始](docs/quickstart-agents.md)
- [Agent 工作流指南](docs/agent-workflow.md)
- [CLI 参考](docs/cli-reference.md)

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
