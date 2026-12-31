# 环境变量说明

本项目未在仓库中提供 .env.example 或环境变量列表。Orca 作为桌面应用，配置主要通过图形界面完成（Settings → Agents 等）。

如需远程运行时，请参考官方文档中的配对流程，通常需要在界面中生成配对码或配置 SSH 连接。

## 关键配置项（界面内）
- Settings → Agents：添加 Claude Code / Codex CLI
- Settings → Notifications：配置 Slack / Discord / Telegram 等通知
- Settings → General → Updates：设置更新行为

## 注意
- 不要手动修改配置文件，除非官方文档明确说明。
- 所有 CLI 路径由 Orca 自动检测，确保 CLI 在 PATH 中。
