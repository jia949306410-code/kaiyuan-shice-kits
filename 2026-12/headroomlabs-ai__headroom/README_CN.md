# Headroom 中文速查手册

## 项目简介
Headroom 是一个本地运行的上下文压缩层，在内容到达 LLM 之前压缩工具输出、日志、RAG 片段、文件和对话历史。答案不变，输入 Token 减少。

## 核心能力
- **Library**：`compress(messages)`，Python/TypeScript 进程内调用，无需 API Key。
- **Proxy**：`headroom proxy --port 8787`，零代码改动。
- **Agent wrap**：`headroom wrap claude|codex|cursor|aider|...`，一条命令包装。
- **MCP server**：`headroom_compress`、`headroom_retrieve`、`headroom_stats`。
- **可逆压缩（CCR）**：原文本地缓存，按需取回。

## 快速开始
```bash
# Python 应用
pip install headroom-ai

# 编程 Agent
uv tool install --python 3.13 "headroom-ai[all]"
headroom wrap claude

# Docker 全栈
cp .env.example .env
docker compose up -d
```

## 环境要求
- Python 3.11+
- x86 主机 ONNX 功能需要 AVX2（无则自动回退）
- Docker 部署需设置 `HEADROOM_PROXY_TOKEN` 和 `NEO4J_AUTH`

## 常用命令
- `headroom proxy --port 8787`：启动代理
- `headroom wrap <tool>`：包装 Agent
- `headroom unwrap <tool>`：撤销包装
- `headroom savings`：查看节省统计
- `headroom doctor --network`：网络诊断
- `headroom learn`：挖掘失败会话写纠正

## 端口说明（Docker Compose）
- 8787：代理（OpenAI 兼容端点）
- 6333/6334：Qdrant REST/gRPC
- 7474/7687：Neo4j Browser/Bolt

所有端口默认绑定 127.0.0.1。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
