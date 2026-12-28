# 环境变量说明（来自 .env.example）

以下变量均为可选，不配置不影响核心功能。

## Sentry
- `SENTRY_DSN`：Sentry 数据源，用于错误上报。
- `VITE_SENTRY_DSN`：前端 Sentry 数据源。
- `SENTRY_DEBUG`：设为 `true` 在开发环境启用 Sentry，默认 `false`。
- `VITE_SENTRY_DEBUG`：前端调试开关，默认 `false`。
- `SENTRY_AUTH_TOKEN`：CI 上传 source map 用，需要 Project:Read&Write 和 Release:Admin 权限。

## PostHog
- `VITE_PUBLIC_POSTHOG_KEY`：PostHog API Key。
- `VITE_PUBLIC_POSTHOG_HOST`：自托管 PostHog 地址，默认 `https://us.i.posthog.com`。

## 使用建议
复制 `.env.example` 为 `.env`，按需填写。本地开发可全部留空。