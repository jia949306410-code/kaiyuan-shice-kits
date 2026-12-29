# 常见排错清单

## 1. 容器启动后 gateway 不工作
- 检查是否覆盖了 entrypoint。镜像默认入口为 `["/init", "/opt/hermes/docker/main-wrapper.sh"]`，`/init` 是 s6-overlay 的 PID 1，绕过会跳过初始化脚本。

## 2. 宿主机 ~/.hermes 文件权限异常
- 启动时务必传 `HERMES_UID=$(id -u) HERMES_GID=$(id -g)`，让容器内用户映射到宿主机用户。

## 3. dashboard 打不开或担心暴露
- 默认只绑 127.0.0.1。远程访问用 `ssh -L 9119:localhost:9119 服务器`，不要改成 0.0.0.0。

## 4. Windows 杀软报 uv.exe 为病毒
- 官方 README 说明这是误报，uv 是 Astral 的 Rust 包管理器。
- 将 `%LOCALAPPDATA%\hermes\bin` 整个目录加入白名单，不要只加文件哈希（版本更新后哈希会变）。
- Windows Defender 管理员 PowerShell：`Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\hermes\bin"`

## 5. 模型 Key 填了不生效
- 确认 `.env` 已取消对应 provider 注释；默认模型在 `~/.hermes/config.yaml` 的 `model.default`，或执行 `hermes model` 切换。

## 6. Teams / Google Chat 网关不启动
- 对应环境变量在 compose 中默认被注释，需取消注释并填值。
- Google Chat 的 SA JSON 必须先通过 volume 挂载进容器，再把容器内路径填给 GOOGLE_CHAT_SERVICE_ACCOUNT_JSON。

## 7. 日志噪音大
- 检查 WEB_TOOLS_DEBUG、VISION_TOOLS_DEBUG、MOA_TOOLS_DEBUG、IMAGE_TOOLS_DEBUG 是否误开。

## 8. Android/Termux 安装失败
- 不要使用桌面/服务器安装脚本，按官方 Termux 指南使用 APT 仓库。