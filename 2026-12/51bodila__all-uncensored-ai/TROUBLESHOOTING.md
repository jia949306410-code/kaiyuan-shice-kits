# 常见排错清单

## 1. 安装脚本执行失败
- **现象**：curl或irm命令报错。
- **解决**：检查网络连接，确保能访问GitHub。可尝试手动克隆仓库：`git clone https://github.com/51bodila/all-uncensored-ai.git`，然后`cd all-uncensored-ai && python3 uai.py`。

## 2. Python版本过低
- **现象**：提示需要Python 3.9+。
- **解决**：安装脚本会自动用uv安装Python，如果失败，请手动安装Python 3.9或更高版本，并确保`python3`或`python`命令可用。

## 3. 模型下载速度慢或失败
- **现象**：下载卡住或报错。
- **解决**：检查磁盘空间是否充足（模型大小+5GB）。可尝试更换网络环境。如果使用代理，确保终端能访问Hugging Face和Ollama。

## 4. 模型运行速度慢（低于5 tokens/s）
- **现象**：`uai test`显示速度很低。
- **解决**：uai会建议换更小的模型。也可以运行`uai list`查看所有适配模型，选择更小的量化版本（如Q3_K_M或Q2_K）手动安装：`uai install <模型ID>`。

## 5. 长对话忘记开头
- **现象**：聊天一段时间后模型不记得之前的内容。
- **原因**：Ollama默认上下文只有4096 tokens（显存<24GB时）。
- **解决**：uai创建的`my-ai`已经根据内存自动设置更大的上下文（8K-64K）。用`ollama ps`查看CONTEXT列确认。如果仍不够，可手动编辑Modelfile增加`PARAMETER num_ctx`。

## 6. 磁盘空间不足
- **现象**：安装或下载模型时提示空间不足。
- **解决**：清理磁盘，确保至少有模型大小+5GB的可用空间。模型大小可在`uai list`中查看。

## 7. 手机端如何部署？
- **解决**：参考仓库中的`PHONE.md`，使用PocketPal AI应用，按步骤操作。

## 8. 如何卸载？
- **解决**：运行`uai remove`，它会询问并移除uai安装的所有内容。

## 9. 模型列表过时
- **解决**：运行`uai update`获取最新模型列表。

## 10. 其他问题
- 查看项目README或GitHub Issues。