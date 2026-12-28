Zword 没有官方环境变量。所有配置通过命令行参数或配置文件完成。

## 常用参数
- `--store DIR`：指定分析存储目录，默认 `./.zword`
- `--tools all` 或 `--tools core,apple`：控制 MCP 暴露的工具集
- `--cors-origin ORIGIN`：允许浏览器客户端跨域访问
- `--force`：强制覆盖已有 MCP 配置
- `--print`：预览配置改动而不写入

## 存储位置
默认在 `~/zword/store`（由 setup 创建）和 `~/zword/samples`。

## 多 Agent 共享
运行 `zword-mcp --http` 在本地回环启动 HTTP 服务，多个 Agent 可同时连接。