# Sculta 常见排错清单

## 1. 严格模式报 SCULTA_BOOLEAN_APPROXIMATE，退出码 3
**现象**：`eval --strict` 不写任何输出文件，退出码 3。
**原因**：布尔结果依赖工具移动，严格求值回滚。
**解决**：加 `--no-strict` 检查结果，或在会话中设置 `strict: false`。确认无误后撤销移动操作或重置场景再恢复严格模式。

## 2. npm 命令找不到包
**现象**：`npx forma-3d` 失败。
**原因**：包名已从 `forma-3d` 改为 `sculta-3d`。
**解决**：使用 `npx -y sculta-3d`；MCP 使用 `npx -y -p sculta-3d@0.4.7 sculta-mcp`。

## 3. Node 版本过低
**现象**：npx 运行报错。
**解决**：升级到 Node.js 18 或更高版本。

## 4. 无网络沙箱无法执行二进制
**现象**：ChatGPT VM 等 `noexec` 挂载卷上直接运行失败。
**解决**：从 GitHub Releases 下载 `sculta-sandbox-linux-x86_64.zip`，内含 `sandbox/sculta.py`，会自动复制到 `/tmp/sculta` 并 `chmod +x`。

## 5. 单位或坐标轴不对
**现象**：导入导出后尺寸或朝向异常。
**解决**：用 `units("mm")` 或 `--unit mm` 声明单位；转换时加 `--from-unit`/`--to-unit` 和 `--from-up`/`--to-up`。

## 6. 编译失败
**现象**：`cargo build --release` 报错。
**解决**：确认 Rust 工具链版本，官方 Dockerfile 使用 `rust:1.83-alpine`。

## 7. MCP 文件访问受限
**现象**：MCP 工具无法读写指定目录。
**解决**：v0.4.7 支持 `--root` 参数限制文件访问，检查启动参数是否覆盖了目标路径。