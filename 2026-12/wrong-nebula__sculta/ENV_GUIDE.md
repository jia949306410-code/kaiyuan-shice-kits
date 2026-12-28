仓库未声明任何环境变量（env_vars 为空）。

已知可选配置（来自 README 文本，非环境变量）：
- `BLENDER_BIN`：可选本地 Blender 桥接，用于 `.blend` 与 `.fbx` 互转（README 提及，未在静态事实中列为 env_vars）。
- `SCULTA_BOOLEAN_APPROXIMATE`：严格模式下布尔近似时的错误标识，不是可配置环境变量。

单位与坐标轴通过 CLI 参数控制：`--unit`、`--from-unit`、`--to-unit`、`--from-up`、`--to-up`。

MCP 服务器支持 `--root` 限制文件访问（v0.4.7 新增）。