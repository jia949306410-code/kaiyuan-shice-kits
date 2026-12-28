本项目未使用环境变量进行配置。所有配置通过命令行交互和配置文件（如 ~/.uncensored-ai/）管理。

## 相关环境变量（由Ollama使用，非uai直接设置）
- `OLLAMA_CONTEXT_LENGTH`: 控制Ollama默认上下文长度，但uai创建的`my-ai`模型通过Modelfile中的`PARAMETER num_ctx`覆盖此设置，因此无需手动设置。

## 配置文件位置
- 应用目录：`~/.uncensored-ai/app`
- 模型列表缓存：`~/.uncensored-ai/` 下（具体文件由uai管理）