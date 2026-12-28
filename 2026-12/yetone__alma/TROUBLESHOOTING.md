# 常见排错清单

## 1. 启动失败，端口被占用
- 现象：`go run .` 报错端口冲突。
- 原因：alma-server 默认从 23001 开始，若被占用会自动递增，但可能被防火墙拦截。
- 解决：检查 23001 及以上端口是否被占用，或放行防火墙。

## 2. Node 版本过低
- 现象：`pnpm install` 或构建报错。
- 原因：要求 Node.js 22+。
- 解决：升级 Node 到 22 或更高版本。

## 3. pnpm 版本不匹配
- 现象：安装依赖异常。
- 原因：要求 pnpm 10。
- 解决：`corepack enable && corepack prepare pnpm@10 --activate`。

## 4. iOS 构建失败
- 现象：`xcodegen` 命令不存在。
- 解决：先安装 xcodegen（如 `brew install xcodegen`）。

## 5. Android 构建失败
- 现象：Gradle 报错。
- 解决：确认 JDK 和 Android SDK 环境变量正确，再运行 `./gradlew :app:assembleDebug`。

## 6. 找不到 Docker 镜像
- 说明：仓库未提供官方 Docker 镜像或 compose，请勿使用来源不明的镜像。

## 7. 测试失败
- 桌面端：`cd desktop-native && go test ./...`
- Go 服务端：`cd server-go && go test ./...`
- Node/TS：`pnpm exec vitest run`
- 类型检查：`pnpm typecheck`
- Android：`cd android-native && ./gradlew :app:testDebugUnitTest`

## 8. 环境变量不生效
- 确认 `.env` 文件位于项目根目录，且变量名与 `.env.example` 一致。
- 前端变量需以 `VITE_` 开头。