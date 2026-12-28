# Sculta 中文速查

Sculta 是纯 Rust 无头 3D 建模引擎，专为 AI Agent 设计，提供 CLI、WASM 和 MCP 服务器。

## 快速开始

### npm 零安装（Node.js 18+）
```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

### 源码编译
```bash
git clone https://github.com/wrong-nebula/sculta.git
cd sculta
cargo build --release
./target/release/sculta eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

### MCP 服务器
```bash
npx -y -p sculta-3d@0.4.7 sculta-mcp
```

## 常用命令
- `sculta eval --strict --out model.glb`：求值并导出 GLB
- `sculta eval --render out.png`：生成四视图 PNG
- `sculta draw --out blueprint.svg`：生成矢量工程图
- `sculta inspect <mesh>`：检查几何特征
- `sculta lint`：工艺检查
- `sculta spec --gbnf`：输出 GBNF 约束解码语法

## 格式转换
支持 20 种格式：`.glb`、`.gltf`、`.obj`、`.stl`、`.3mf`、`.ply`、`.off`、`.usda`、`.usdz`、`.dae`、`.amf`、`.x3d`、`.wrl`、`.fbx`、`.vox`、`.dxf`、`.svg`、`.step`、`.png`、`.sculta`。

常用参数：`--from-unit`/`--to-unit` 单位缩放，`--from-up`/`--to-up` 坐标轴转换，`--extrude` 2D 拉伸，`--section` 截面，`--merge` 合并多部件。

## 可选 HTTP 服务器
```bash
cargo build --release -p sculta-server
```
Dockerfile 基于 `FROM scratch`，镜像小于 5MB。

## 版本
当前 v0.4.7。npm 包名已从 `forma-3d` 改为 `sculta-3d`。

---

## 一键打包下载全套部署包（夸克网盘高速总库）

不想逐个复制文件？全部历史开源项目中文部署模板、注释版配置与排错清单已打包同步至夸克网盘总库：https://pan.quark.cn/s/7cab97519bd1

## 低配轻量云服务器部署参考（含作者推广返佣链接）

如果你本地电脑不便 24 小时开机，大多数轻量 Docker / AI Agent 工具在 **2核2G / 4核4G 轻量应用服务器** 上即可稳定运行（选购时可直接选择内置 Docker 的应用镜像）：
- **轻量应用服务器新人专场（性价比首选）**：https://curl.qcloud.com/Vk73kGyQ
- **腾讯云官方特惠服务器合集**：https://curl.qcloud.com/Vpbvo9ya

> 说明：以上为腾讯云官方推广链接，通过该链接选购新客特惠机型价格与官网一致，作者可获得官方推广返佣，用于支持「开源实测笔记」免费部署总库的持续更新。
