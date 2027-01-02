# 开源实测笔记 — GitHub 热门 AI / 开源工具中文部署总库

每日自动同步「开源实测笔记」（B站 / 百家号同名）实测过的 GitHub 高增速 AI 与开源项目：
包含 **中文部署速查（`README_CN.md`）**、**注释版 `docker-compose.commented.yml`**、**环境变量说明（`ENV_GUIDE.md`）** 与 **常见排错清单（`TROUBLESHOOTING.md`）**。

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。

## 每日实测项目目录（按日期倒序自动更新）

| 日期 | 开源项目 | Stars | 中文部署包 |
| :--- | :--- | :---: | :--- |
| 2027-01-02 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 118268 | [中文部署包](2027-01/heygen-com__hyperframes/README_CN.md) |
| 2027-01-01 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 119582 | [中文部署包](2027-01/pingdotgg__t3code/README_CN.md) |
| 2026-12-31 | [stablyai/orca](https://github.com/stablyai/orca) | 226077 | [中文部署包](2026-12/stablyai__orca/README_CN.md) |
| 2026-12-30 | [morluto/rea](https://github.com/morluto/rea) | 515710 | [中文部署包](2026-12/morluto__rea/README_CN.md) |
| 2026-12-29 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 277016 | [中文部署包](2026-12/NousResearch__hermes-agent/README_CN.md) |
| 2026-12-28 | [yetone/alma](https://github.com/yetone/alma) | 6965 | [中文部署包](2026-12/yetone__alma/README_CN.md) |
| 2026-12-27 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | 53907 | [中文部署包](2026-12/BaaRai__ARTEX/README_CN.md) |
| 2026-12-26 | [sai2fast/zword](https://github.com/sai2fast/zword) | 6569 | [中文部署包](2026-12/sai2fast__zword/README_CN.md) |
| 2026-12-25 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 8609 | [中文部署包](2026-12/51bodila__all-uncensored-ai/README_CN.md) |
| 2026-12-24 | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 82517 | [中文部署包](2026-12/headroomlabs-ai__headroom/README_CN.md) |
| 2026-12-23 | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 95722 | [中文部署包](2026-12/cheaper-inference__OmniRoute/README_CN.md) |
| 2026-12-22 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 35303 | [中文部署包](2026-12/wrong-nebula__sculta/README_CN.md) |
| 2026-12-21 | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 123345 | [中文部署包](2026-12/paperclipai__paperclip/README_CN.md) |
| 2026-12-20 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | 325333 | [中文部署包](2026-12/affaan-m__ECC/README_CN.md) |

## 3 步使用本仓库任意项目

1. 点击上表对应项目的「中文部署包」查看核心功能、端口与依赖。
2. 对照 `ENV_GUIDE.md` 填入自己的模型 API Key（DeepSeek / 智谱 GLM 等均可）。
3. 运行 `docker compose up -d` 启动服务，遇到常见报错先查 `TROUBLESHOOTING.md`。
