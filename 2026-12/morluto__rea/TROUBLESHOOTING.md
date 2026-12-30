# 常见排错清单

## 1. setup 命令失败
- 检查 Node.js 是否安装：`node -v`
- 确保网络可访问 npm 仓库
- 尝试使用 `npx rea-agents@latest setup`

## 2. 代理无法识别 REA
- 确认已重启代理
- 检查代理是否在支持列表中
- 可尝试手动注册 MCP 服务器（参考官方文档）

## 3. 原生分析不可用
- 确认已安装 Hopper、Ghidra、IDA 或 Kuna 之一
- 运行 setup 时选择安装 Hopper

## 4. 配置文件冲突
- 确保在项目目录之外运行 setup
- setup 会自动备份现有配置，可从备份恢复

## 5. 更新问题
- 重新运行 `npx rea-agents@latest setup`
- 或让代理执行更新