# Zword 常见排错清单

## 1. Windows 桌面预览版启动警告
**现象**：SmartScreen 提示“Windows 已保护你的电脑”。
**解决**：点击“更多信息”→“仍要运行”。预览版未签名，属正常现象。

## 2. macOS/Linux 没有桌面预览
**现象**：找不到 `zword-gui` 可执行文件。
**解决**：官方仅提供 Windows 桌面预览，macOS/Linux 需从源码构建 `zword-gui`。

## 3. 升级后 sweeps 不可用
**现象**：从 0.2.4 或更早版本升级后，旧 sweeps 无法使用。
**解决**：重新准备 sweeps，参考 `docs/release-0.2.5.md#upgrading-a-store`。

## 4. MCP 客户端未检测到
**现象**：`zword-mcp setup` 没有注册任何客户端。
**解决**：确认客户端已安装并在 PATH 中，或手动注册（参考 README 中 Claude Code 手动注册示例）。

## 5. 多 Agent 连接失败
**现象**：第二个 Agent 无法连接。
**解决**：使用 `zword-mcp --http` 启动 HTTP 服务，并确保端口未被占用。浏览器客户端需加 `--cors-origin`。

## 6. 构建失败（Rust 版本）
**现象**：`cargo install` 报错。
**解决**：确认 Rust 版本 ≥ 1.98，Windows 需安装 Visual Studio C++ Build Tools 或 MinGW-w64。

## 7. 分析大文件内存不足
**现象**：反编译超大二进制时内存占用高。
**解决**：Zword 内存效率很高（峰值 83 MiB），如仍不足可尝试分片分析或增加系统内存。

## 8. 伪代码不完整
**现象**：函数标记为 `partial`。
**解决**：这是正常现象，表示部分代码未能完全反编译。可查看 `detail: full` 获取更多信息。