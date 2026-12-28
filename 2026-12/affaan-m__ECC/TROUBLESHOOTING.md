# ECC 常见排错清单

## 1. ECC 出现两次或钩子触发两次
原因：先装了 Claude 插件，又跑了 `./install.sh --profile full`。
处理：
1. 移除 Claude Code 插件安装。
2. 在 ECC 检出目录运行 `node scripts/ecc.js uninstall --dry-run` 检查。
3. 删除手动复制且不再需要的规则目录。
4. 只用一种方式重新安装。

## 2. 钩子不工作或报 Duplicate hooks file
原因：手动把 `hooks/hooks.json` 复制进 `~/.claude/settings.json`。
处理：Claude Code v2.1+ 会自动加载插件钩子，删除手动复制的钩子条目，不要重复声明。

## 3. Codex 插件已安装但技能不加载
处理：运行 `codex plugin marketplace upgrade ecc`，再执行 `codex plugin add ecc@ecc`，重启 Codex。确认 `codex plugin list` 中有注册项。

## 4. 上下文窗口快速耗尽
处理：单项目 MCP 控制在 10 个以内、活跃工具 80 个以内；用 `/mcp` 关闭不用的服务；运行 `/context-budget` 检查；删除不需要的规则包。

## 5. Windows 原生环境可选功能异常
现象：持续学习 v2 的 observer 守护进程、memory-vault 写入存在问题。
处理：可选功能改用 WSL 或 Git Bash；核心 CLI 与安装器在 Windows 原生可用。

## 6. 安装后状态异常
处理：依次运行
```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
```

## 7. npm 版本或缓存报错
处理：先确认 registry 版本：
```bash
npm view ecc-universal version
```
Windows PowerShell 使用 `npm.cmd view ecc-universal version`。

## 8. 不要使用错误包名
`npx ecc-install` 不是独立 npm 包，`ecc-install` 只是 `ecc-universal` 内的二进制名。请使用 `npx ecc-universal@2.2.3 setup`。
