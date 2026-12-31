# 常见排错清单

## 1. 安装后找不到 Orca
- macOS：检查 /Applications 目录，或运行 `brew list --cask` 确认。
- Linux：确认 AUR 包名 `stably-orca-bin` 安装成功。

## 2. 添加 Agent 失败
- 确保 Claude Code 或 Codex CLI 已安装并在终端可执行。
- 检查 CLI 是否已登录（运行 `claude` 或 `codex` 测试）。
- 重启 Orca 后重试。

## 3. 手机 App 无法配对
- 确保桌面端和手机在同一网络，或已开启远程访问。
- 检查防火墙是否阻止了配对端口。
- 重新生成配对码。

## 4. Bot 不执行任务
- 检查 Bot 的工作目录权限。
- 查看 Orca 日志（Settings → Logs）。
- 确认 Slack / GitHub 集成已授权。

## 5. 升级后异常
- 使用 `brew upgrade --cask stablyai/orca/orca` 而非全局升级。
- 如问题持续，卸载后重新安装。

## 6. Linux 下无法启动
- 确保已安装依赖库（如 libgtk 等），参考 AUR 页面说明。
- 尝试从终端启动查看报错信息。

## 7. 远程运行时连接失败
- 检查 SSH 密钥和网络连通性。
- 确认远程服务器已安装 Orca Server 组件。
- 参考官方文档：https://orca.dev/docs/ways-to-run
