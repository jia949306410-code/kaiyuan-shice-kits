# 常见排错清单

## 1. pip install 报 CERTIFICATE_VERIFY_FAILED
公司网络有 SSL 拦截。先安装 Rust 再装，或用预编译 wheel：
```bash
pip install --only-binary headroom-ai headroom-ai
```

## 2. 运行时 TLS 证书错误
用 `headroom doctor --network` 查看上游证书签名和信任状态。若企业根证书不在系统存储，导出 PEM 并设置：
```bash
export HEADROOM_CA_BUNDLE=/path/to/root.pem
```

## 3. 报 "Basic Constraints of CA cert not marked critical"
Python 3.13 + OpenSSL 3.x 默认启用严格校验。设置 `HEADROOM_TLS_STRICT=0` 可清除 strict 标志，链验证和主机名检查仍保留。

## 4. 接第三方 OpenAI 兼容端点报 401
`headroom wrap` 默认把 OpenAI 兼容流量发到 `https://api.openai.com/v1`。接 DeepSeek 等需传：
```bash
headroom wrap opencode --openai-api-url https://api.deepseek.com/v1
```
或设置 `OPENAI_TARGET_API_URL`。

## 5. npm 包找不到 headroom 命令
`npm install headroom-ai` 只是 TypeScript SDK，不提供 CLI。CLI 只在 PyPI 包中：`pip install "headroom-ai[proxy]"`。

## 6. x86 主机无 AVX2
ONNX 功能（Magika 检测、embedding 相关性）需要 AVX2。无 AVX2 时自动回退到 BM25 和启发式检测，不会崩溃。

## 7. Docker 端口无法从其他机器访问
compose 默认只绑 127.0.0.1。跨机器访问必须同时设置 `HEADROOM_PROXY_TOKEN` 并修改端口绑定为 `8787:8787`，缺一不可。

## 8. 压缩后没看到明显节省
短对话和纯散文压缩收益很小。先跑 `headroom savings` 查看实际流量节省比例。低于 `min_input_words` 阈值的块会原样返回。

## 9. wrap 后代理一直不退出
wrap 启动的代理在 Agent 退出后默认再监听 15 分钟（`HEADROOM_WRAP_ORPHAN_GRACE_SECONDS`，最小 60）。需要持久服务用 `headroom deploy`。

## 10. Intel macOS 无预编译 ONNX Runtime
设置 `ORT_STRATEGY=system`、`ORT_LIB_LOCATION` 指向 `lib/` 目录，并设 `ORT_PREFER_DYNAMIC_LINK=1`。