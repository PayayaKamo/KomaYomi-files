# KomaYomi Files

[English](README.md) | **简体中文** | [日本語](README.ja.md)

KomaYomi 的 `.mnproj` 作品商店，纯静态站点。可按作品名、作者、标签、收录话号或文件名搜索。
点兔、摇曳百合、大室家的单独工程包仍在准备中。可在商店首页、详情页和使用指南下载
[三话合并示例](https://github.com/PayayaKamo/KomaYomi-mobile/releases/download/demo-library-v1/demo-project.mnproj)
（30 页，约 65.4 MiB），也可以在[在线版](https://payayakamo.github.io/KomaYomi-online/)选择「打开演示工程」。

- 仓库：<https://github.com/PayayaKamo/KomaYomi-files>
- 视觉沿用苹果 App Store 式设计语言（tokens.css / SidebarNav / PosterCard / SectionHeader /
  PillButton / Artwork / HorizontalShelf）。

## 技术栈

- Vue 3.5 + TypeScript + Vue Router 4
- Vite 6 构建，产物为纯静态文件

## 页面与路由

| 路由 | 页面 |
|------|------|
| `/store` | 作品货架：编辑精选小卡（三部作品统一海报卡）、分类标签、精选合集横滑、榜单、全部作品；`?q=` 过滤作品名 / 原名 / 作者 / 标签 |
| `/titles/:slug` | 作品详情：头图与图标、下载主按钮、截图横滑、简介、信息表、评分与评论（示例）、按卷折叠的章节目录、版本历史 |
| `/guide` | 使用指南：什么是 `.mnproj`、各平台入口、常见问题 |
| `/` | 重定向到 `/store` |

单独作品包的下载按钮在上架后可用，未上架时显示「准备中」并禁用。页面上的评分、评论、
榜单、合集与编辑精选文案均为示例内容，界面上有对应小字说明。

## 数据维护

唯一数据源：[src/data/titles.ts](src/data/titles.ts)，类型见
[src/types/title.ts](src/types/title.ts)。

### 作品信息

名称、原名、罗马字、作者、状态、简介、标签、主题色。

### 卷与话

`volumes[].chapters[]` 记录话号，`packed: true` 标出当前 `.mnproj` 内实际收录的话。
未核实的章节标题不写入，页面只显示话号。

### 上架作品包

1. 把文件放到 `public/packs/<slug>.mnproj`（例如 `public/packs/gochiusa-14.mnproj`）；
2. 把对应 `pack.status` 改为 `'available'`，并填写真实 `sizeLabel`（例如 `'24.6 MB'`）。

改完后详情页与海报卡会自动出现下载入口，无需改组件。

### 封面规格

`public/covers/<slug>.jpg`，取自 `demo-project.mnproj` 的页面图，宽度 800px、
单张控制在 300KB 以内。

## 开发与构建

```bash
npm install
npm run dev        # http://localhost:5273
npm run build      # vue-tsc 类型检查 + vite build
npm run preview
```

## 部署

`dist/` 可直接托管在任意静态服务器；使用 history 路由，需要把未知路径回退到
`index.html`（参考 [nginx.conf](nginx.conf) 的 `try_files` 配置）。

### GitHub Pages

仓库内置 [.github/workflows/deploy.yml](.github/workflows/deploy.yml)，推送到 `main`
后会自动构建并发布到 GitHub Pages：

- 地址：<https://payayakamo.github.io/KomaYomi-files/>
- 项目站点挂在 `/KomaYomi-files/` 子路径下，workflow 通过 `VITE_BASE` 注入 base，
  Vite 资源与 vue-router 的 history 都使用同一 base。
- 构建后会把 `dist/index.html` 复制为 `dist/404.html`，用于详情页等深链接回退。
- 首次部署需要在仓库 Settings → Pages 中把 Source 设为 **GitHub Actions**
  （GITHUB_TOKEN 没有创建 Pages 站点的权限，需要先手动启用一次）。

### 部署到其他机器

保持默认根路径即可：

```bash
npm run build          # base 为 /
# 若部署在子路径，构建时显式传入
VITE_BASE=/sub-path/ npm run build
```
