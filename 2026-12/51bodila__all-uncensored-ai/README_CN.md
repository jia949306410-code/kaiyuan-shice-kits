# all-uncensored-ai 中文速查手册

## 项目简介
all-uncensored-ai 是一个自动化工具，帮助你在本地电脑或手机上部署无审查AI模型。它自动检测硬件、选择最佳模型、安装Ollama并调优上下文，全程离线免费。

## 快速开始

### 安装
- **macOS/Linux**: `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`
- **Windows**: `irm https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.ps1 | iex`

### 运行配置
```bash
uai
```
按提示选择模型（A自动选或B手动指定）。

### 开始聊天
```bash
uai chat
```
或 `ollama run my-ai`。

## 常用命令
| 命令 | 说明 |
|------|------|
| `uai` | 完整设置流程 |
| `uai list` | 列出适合你电脑的模型 |
| `uai chat` | 终端聊天 |
| `uai compare <A> <B> "问题"` | 比较两个模型 |
| `uai test` | 20题拒绝测试 |
| `uai update` | 更新模型列表 |
| `uai code` | 用本地模型运行编码助手 |
| `uai me "事实"` | 保存个人信息 |
| `uai phone` | 获取手机端模型推荐 |
| `uai remove` | 卸载 |

## 硬件要求
- Python 3.9+（安装脚本会自动处理）
- 磁盘空间：模型大小 + 5GB
- 内存预算：GPU显存（减去系统占用）或RAM的60%（无GPU）或75%（Apple Silicon）

## 手机部署
参考仓库中的 `PHONE.md`，使用 PocketPal AI 应用。

## 更多信息
- 项目地址：https://github.com/51bodila/all-uncensored-ai
- 模型列表网站：https://0xcodila.com/uncensored-ai/

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
