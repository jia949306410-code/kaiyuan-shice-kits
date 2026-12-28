# ECC 中文部署速查

## 项目定位
ECC 是面向 Claude Code、Codex、Cursor、OpenCode、GitHub Copilot 等 AI 编程代理的 harness 优化系统，提供技能、代理、规则、钩子、记忆与安全扫描。

## 前置条件
- Node.js 18 或更高版本
- Git
- Claude Code 2.1 或更高版本（使用 Claude 插件路径时）

## 3 步安装（Claude Code）
1. 运行引导安装器：
   ```bash
   npx ecc-universal@2.2.3 setup
   ```
   Windows PowerShell 使用 `npx.cmd ecc-universal@2.2.3 setup`。
2. 按提示选择安装范围（个人推荐 Global user）与钩子配置（推荐 Standard）。
3. 启动新的 Claude Code 会话，运行 `/plugin list`，确认 `ecc@ecc` 已启用。

## 多 harness 安装命令
- Codex：`codex plugin marketplace add affaan-m/ECC`，然后 `codex plugin add ecc@ecc`
- Cursor：`./install.sh --profile minimal --target cursor`
- OpenCode：`npm install && npm run build:opencode && ./install.sh --profile full --target opencode --enable-hooks`
- Gemini CLI：`./install.sh --profile minimal --target gemini`
- GitHub Copilot CLI：`./install.sh --profile full --target copilot`
- Kimi Code：`./install.sh --profile minimal --target kimi`

## 环境变量
复制 `.env.example` 为 `.env` 后填写。核心变量见 env_guide。

## 诊断与修复
```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
```

## 卸载
```bash
node scripts/ecc.js uninstall --dry-run
node scripts/ecc.js uninstall
```

## 官方来源
- GitHub：https://github.com/affaan-m/ECC
- npm：ecc-universal、ecc-agentshield
- 插件标识：ecc@ecc
- 网站：https://ecc.tools

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
