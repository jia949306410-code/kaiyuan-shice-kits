# HyperFrames 中文速查包

## 项目简介
HyperFrames 是 HeyGen 开源的 AI 视频编辑器，用 HTML/CSS/JS 编写视频，通过无头 Chrome 逐帧捕获、FFmpeg 编码输出确定性 MP4。支持 Claude Code、Codex 等 AI 代理直接生成和修改视频。

## 环境要求
- Node.js >= 22.19
- 基础使用无需环境变量
- 可选：GEMINI_API_KEY（用于网站捕获时的 AI 图片描述，约 $0.001/张）

## 快速开始
```bash
# 1. 初始化项目
npx hyperframes init my-video
cd my-video

# 2. 浏览器实时预览
npx hyperframes preview

# 3. 渲染 MP4
npx hyperframes render
```

## 给 AI 代理安装技能
```bash
npx skills add heygen-com/hyperframes
# 在交互选择器中选择 "Core Skills"
```

或通过插件市场：
```bash
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Codex 用户：
```bash
codex plugin marketplace add heygen-com/hyperframes
codex plugin add hyperframes@hyperframes
```

## 核心特性
- HTML 原生：无 React 要求，无专有格式
- 确定性渲染：相同输入输出相同帧
- 无构建步骤：index.html 直接播放
- 适配器动画：支持 GSAP、CSS、Lottie、Three.js 等
- Apache 2.0 许可，免费商用

## 与 Remotion 对比
| 特性 | HyperFrames | Remotion |
|------|-------------|----------|
| 编写方式 | HTML+CSS+可寻址动画 | React 组件 |
| 构建步骤 | 无 | 需要打包器 |
| 代理交接 | 纯 HTML 文件 | JSX/React 项目 |
| 许可证 | Apache 2.0 | 源码可用许可 |

## 注意事项
- 克隆完整仓库需安装 Git LFS（约 240MB 测试视频），只取源码可跳过
- 仓库提供 Dockerfile.test，但无现成 docker-compose，需自行构建
- 渲染器使用 Puppeteer + FFmpeg，确保系统已安装 FFmpeg

## 官方文档
- 快速开始：https://hyperframes.heygen.com/quickstart
- 示例：https://hyperframes.heygen.com/examples
- 目录：https://hyperframes.heygen.com/catalog

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
