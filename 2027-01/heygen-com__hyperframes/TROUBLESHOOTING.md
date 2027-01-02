# 常见排错清单

## 1. Node 版本过低
**现象**：运行命令报错，提示 Node 版本不满足要求。
**解决**：升级到 Node.js >= 22.19。使用 nvm：
```bash
nvm install 22.19
nvm use 22.19
```

## 2. Git LFS 文件未拉取
**现象**：克隆仓库后测试视频文件为空或很小。
**解决**：安装 Git LFS 后重新拉取：
```bash
git lfs install
git lfs pull
```
如果只需要源码，可跳过 LFS：
```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/heygen-com/hyperframes.git
```

## 3. 渲染时找不到 FFmpeg
**现象**：render 命令报错，提示 FFmpeg 不可用。
**解决**：确保系统已安装 FFmpeg 并加入 PATH。
- macOS：`brew install ffmpeg`
- Ubuntu/Debian：`sudo apt install ffmpeg`
- Windows：从 ffmpeg.org 下载并配置 PATH

## 4. 预览页面空白
**现象**：`npx hyperframes preview` 打开后页面空白。
**解决**：检查项目目录下是否存在 `index.html`，确保 HTML 文件包含正确的 data 属性。可先运行 `npx hyperframes init` 生成示例项目。

## 5. 技能安装后代理不识别
**现象**：Claude Code 或 Codex 没有使用 HyperFrames 技能。
**解决**：确认安装时选择了 "Core Skills"。可运行 `npx hyperframes skills update` 更新技能。

## 6. Docker 渲染问题
**现象**：使用 Dockerfile.test 构建失败或渲染异常。
**解决**：仓库未提供官方 docker-compose，需自行编写。确保容器内已安装 FFmpeg 和 Chrome 依赖。建议先在本地验证通过后再容器化。

## 7. 渲染结果与预览不一致
**现象**：导出的 MP4 与浏览器预览有差异。
**解决**：确保使用最新版本（v0.10.86 已修复多个导出问题）。运行 `npx hyperframes@latest render` 或更新 CLI。

## 8. 环境变量未生效
**现象**：设置了 GEMINI_API_KEY 但未生效。
**解决**：确认 `.env` 文件位于项目根目录，或使用 `export` 导出。检查变量名拼写。
