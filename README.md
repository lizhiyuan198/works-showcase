# 作品展厅

四个独立作品：两个三维模型（一个单文件 HTML，一个 3DGS 高斯泼溅实景重建）与两个网页作品。

在线展厅：<https://lizhiyuan198.github.io/works-showcase/>

## 目录

```
index.html            展厅首页（GitHub Pages 入口）
models/               作品文件
models/images/        个人作品集网页用的作品封面图（27 张）
thumbs/               展厅缩略图
.nojekyll             关闭 Jekyll 处理，保证文件原样发布
```

## 作品清单

| 文件 | 说明 | 大小 |
|---|---|---|
| `models/gaoshancun-anime-3d.html` | 高山村 · 动漫风三维模型，7845 栋建筑 / 4009 株树 | 2.9 MB |
| `models/mountain-bike-3dgs.html` | 山地自行车 · 3DGS 高斯泼溅查看器（内联 PlayCanvas 2.12） | 2.2 MB |
| `models/mountain-bike-3dgs.sog` | 山地自行车 · 3DGS 模型数据，约 268 万点 | 39.0 MB |
| `models/beigang-island-travel.html` | 风情北港岛 · 旅游介绍网页 | 93 KB |
| `models/lizhiyuan-portfolio.html` | 李志远 · 个人作品集网页（封面图在 `models/images/`） | 55 KB |

## 使用方式

- **在线看**：打开展厅首页，点击卡片。
- **本地看**：下载 `models/` 下的任意 `.html`，双击用 Chrome / Edge 打开。
- **嵌入**：单个文件可直接用 `<iframe src="models/xxx.html">` 引入，或直接把文件当作静态资源部署到任意静态服务器。
- **3DGS 模型**：`mountain-bike-3dgs.sog` 需要通过 HTTP 加载（浏览器禁止 `file://` 读本地二进制）。在线直接点展厅卡片即可；本地看需在仓库根目录起一个静态服务器，例如 `python -m http.server 8000`，然后访问 `http://localhost:8000/models/mountain-bike-3dgs.html`。

## 说明

- `gaoshancun-anime-3d.html`、`mountain-bike-3dgs.html` 无外部依赖，可离线打开（后者需 HTTP）。
- `beigang-island-travel.html` 无外部依赖，可离线打开。环岛路线用的是内置 SVG 示意图 + 一键调起地图导航，不需要地图 Key；页面里出现的 `key=你的Key` 只在源码注释中（升级为内嵌实时地图的说明），实际不会发起高德请求。
- `lizhiyuan-portfolio.html` 的作品封面用相对路径 `images/*`，图片在 `models/images/`（27 张，21.9 MB）。本地双击打开时图片同样能正常显示。
- 作品体积较大（最大 39 MB），首次加载需要几秒，属正常现象。
- 各页面都残留一个 `/page/page_comm/inject.js` 引用（原发布平台注入脚本），在 GitHub Pages 上会 404，不影响页面功能。
