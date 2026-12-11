# 开新对话用的提示词（直接整段粘贴）

下面这一整段是给新对话的助手看的。粘贴前请把压缩包一起上传，或告诉助手文件在哪。

---

我在继续开发我的个人作品集网站。压缩包里是当前完整项目（`index.html` + `assets/` + `data/` + `README.md`）。

**请先做这三件事**：读 `README.md`（文件结构、部署方式、已知问题）、读 `data/projects.json`（全部内容与排版参数）、打开 `index.html` 里的 `const DATA` 和渲染函数，确认现状再动手。

## 网站概况

- 作者：Yixuan Zhou（Ann），Glasgow School of Art 产品设计 2026 届，广州／格拉斯哥。
- 单页作品集 + 站内可视化编辑器；纯静态、无框架、无构建步骤，样式与脚本全部内联在 `index.html`（约 2000 行）。
- 7 个项目：Phone-Centred Design、'What's the Matter?'、MatterLabs™、St. Laurence Church、People Make Glasgow、BOLL（2025）、Care Aware（2023）。
- 双语（EN / 中文 切换），首页 Work 索引卡 + 长滚动项目详情 + Contact。

## 必须遵守的硬约束

1. **增量修改，不要重构视觉**：黑白灰调色板（`--ink:#0A0A0A`、`--grey:#767674`、`--line:#E4E4E2`），容器 1320px，断点 1100 / 880 / 600，字体 Montserrat（标题）、Barlow（正文）、思源黑体（中文）。不要引入新配色、圆角卡片或阴影风格。
2. **代码风格保持 ES5**：不用箭头函数、模板字符串、可选链；`const DATA` 与 Promise 例外。要兼容旧版 Safari。
3. **内容一律走 `DATA`**：文字、图片、布局都在 `DATA.projects` 里，编辑器读写 `localStorage`（键 `portfolio-v1-projects` / `-edits` / `-removed`），本地视频与 PDF 在 IndexedDB（库 `portfolio-videos`）。
4. **资源用相对路径**：`assets/<项目>/<文件>`。新增素材要放对目录并在 `DATA` 里写相对路径，不要用外链或 base64。
5. **导出 HTML 的清理列表要同步维护**：`.edit-bar`、`#img-picker`、`#video-picker`、`#pdf-picker`、`.pm-bar`、`.pm-fig`、`.add-project`、`.lightbox`、`.pdfrd`、`.vid-fallback`。新增的运行时节点（弹层、灯箱、拾取器）必须加进去，否则会漏进导出文件。
6. **不要动其它项目的排版**：改一个项目时不要顺手改别人的 `layout` / `ratio`。

## 各项目的特殊排版规则（务必保留）

- **p6 St. Laurence Church**：`slider` 帧固定 3:2 `cover`，该阶段 `auto:true` 自动轮播 4.2s/张（悬停暂停），改图时别把 `auto` 字段弄丢；poster / zine 长图点击进 `.lightbox` 灯箱，可拖动平移、Esc 或点空白关闭；`logo.jpg` 同时是 Work 卡缩略图。
- **p7 People Make Glasgow**：`wall` 照片墙 —— 桌面 4 列（每张约 290×199，3 行 12 张正好一屏）、≤1100/≤880 三列、≤600 两列（移动 171×120，首屏 ≥4 张）；每张 `frame:"contain"` + `ratio:"r-3x2"`，**等尺寸、不裁切**；全部同时展示，无轮播；PDF brief 在照片墙下方。
- **p4 BOLL**：两个 `product` 阶段（Unbalanced Bowl / Plate）是产品详情版式，别套 `grid-*`。
- **p5 Care Aware**：`slider` 里是 PDF 卡片（带 `poster` 封面），点击进站内阅读器。
- 通用：容器（`ratio`+`frame`）与图片（`zoom`/`tx`/`ty`）分离；`contain` 不裁切，`cover` 铺满；改 `ratio` 后调一次 `applyAutoFit`。

## 已实现的功能（不要重复实现）

站内编辑器（改字、换图、增删项目/阶段/单图、↑↓ 排序）、图片缩放平移与自动适配、灯箱、照片墙、PDF 阅读器（pdf.js 3.11.174 本地化，支持翻页/页码/缩放/适宽/键盘/手势，不提供下载）、视频三态（本地 IndexedDB / 直链 / YouTube 门面页内播放，封面+灰色简介）、本地 PDF 上传（存 IndexedDB + 自动生成封面）、导出 HTML、还原默认。

## 当前待办与已知问题

1. Care Aware 第 04 阶段有两个空视频占位（`type:"video"`、`url:""`），需要补链接或删掉。
2. Phone-Centred Design 的阶段编号从 02 开始（01 早期被删），页面上显示 02–05，是否重编待定。
3. 站内上传的视频/PDF 只存在本机浏览器，跨设备不生效；正式公开要走直链。
4. 13 页 brief PDF 在弱网下首屏要 7–20 秒；思源黑体全字库 14MB，可考虑子集化。
5. iOS Safari 只在模拟环境测过，真机未验证。

## 工作方式

- 改完先本地验证：`python3 -m http.server`（**必须走 http，file:// 会让 PDF 阅读器失效**），检查图片不破、照片墙列数、阅读器翻页、导出文件里没有编辑 UI 残留。
- 如果还要更新线上版本（豆包应用 `app_17kau9brq7s`），告诉我，我会说明发布方式；你也可以自己把 `index.html` + `assets/` 传到服务器。
- 上传新素材时，把文件放进对应 `assets/<项目>/` 并更新 `data/media-manifest.json` 与 `data/projects.json`（保持一致），再同步改 `index.html` 里的 `DATA`。

这次我想改的是：**（在这里写你这一轮的需求）**