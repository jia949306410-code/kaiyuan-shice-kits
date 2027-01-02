# 环境变量说明

## 基础使用
无需任何环境变量。直接运行 `npx hyperframes init`、`preview`、`render` 即可。

## 可选变量
| 变量名 | 说明 | 默认值 | 备注 |
|--------|------|--------|------|
| GEMINI_API_KEY | 网站捕获时的 AI 图片描述 | 无 | 约 $0.001/张，从 https://aistudio.google.com/apikey 获取 |

## 使用方式
在项目根目录创建 `.env` 文件：
```
GEMINI_API_KEY=your_key_here
```

或直接导出环境变量：
```bash
export GEMINI_API_KEY=your_key_here
```

## 注意
- 基础渲染不需要任何 API Key
- 仅在使用网站捕获并需要 AI 图片描述时才需要 GEMINI_API_KEY
