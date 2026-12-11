# Yixuan Zhou (Ann) — Portfolio · 项目说明 / Technical README

> 单文件静态作品集网站。所有样式、数据、脚本都在 `index.html` 内；图片、PDF、字体、pdf.js 放在 `assets/`。
> 本文档描述当前迁移包的完整结构与运行方式。线上版本：`https://4mnjbchfee0u8.doubao.link/app/app_17kau9brq7s`（豆包应用 `app_17kau9brq7s`）。

---

## 1. 文件结构

```
项目迁移包-Yixuan-Zhou-Ann-Portfolio/
├── index.html                     ← 网站本体（已把全部远程 URL 改写为 assets/ 相对路径）
├── README.md                      ← 本文档
├── PROMPT.md                      ← 开新对话用的提示词（直接粘贴给助手）
├── HANDOVER.md                    ← 一页纸交接摘要
├── data/
│   ├── projects.json              ← 全部项目内容 + 排版参数（DATA.projects 的完整导出，路径已本地化）
│   └── media-manifest.json        ← 每个媒体文件的清单：原 URL / 本地路径 / 字节数 / 在哪个 stage-item / 是否来自本地原图
├── source/
│   └── index-original-remote.html ← 线上版本的原始副本（媒体仍指向 media.doubao.com），仅作对照与回滚
└── assets/
    ├── fonts/                     ← Montserrat / Barlow / 思源黑体 VF（woff2），原为豆包 CDN
    ├── vendor/                    ← pdf.js 3.11.174（pdf.min.js + pdf.worker.min.js）
    ├── profile/                   ← 头像 portrait.png
    ├── cv/                        ← Ann-Zhou-CV.pdf
    ├── phone-centred-design/      ← p1（10 个文件）
    ├── whats-the-matter/          ← p2（5）
    ├── matterlabs/                ← p3（3）
    ├── boll/                      ← p4（19）
    ├── care-aware/                ← p5（17，含 6 个 PDF + 对应封面）
    ├── st-laurence-church/        ← p6（21）
    └── people-make-glasgow/       ← p7（12 张照片 + brief-lite.pdf + 封面）
```

目录按 **项目 id** 分组（`p1…p7` → 可读项目名），文件名保留上传时的原始命名（例如 `photo-01.jpg`、`brief-lite.pdf`、`boll-cover.jpg`、`church-1.jpg`）。
若同一项目内出现重名，自动加 `-2`、`-3` 后缀。**改名后必须同步改 `index.html` 里的 `src`**，否则图片会断。

---

## 2. HTML 与资源如何关联

- `index.html` 里只有一个 `const DATA = {...}`（约第 1750 行起）保存全部内容，图片路径直接写在 `DATA` 的字符串字段里，所以**引用方式是普通的相对路径**：`assets/people-make-glasgow/photo-01.jpg`。没有 manifest、没有打包器、没有 base64 内嵌。
- 一个 `item` 可能用到的资源字段：

| 字段 | 用途 |
| --- | --- |
| `src` | 主资源：图片、PDF、视频直链 |
| `poster` | PDF 的封面缩略图（`type:"pdf"`） |
| `thumb` / `cover` | 视频封面 / 项目在 Work 列表里的缩略图 |
| `local` | 本地视频在浏览器 IndexedDB 中的 key（**不是文件路径**，见 §8） |

- 页面加载后 `renderStage()` 按 `stage.layout` 生成 DOM；`<img>` 的地址就是 `item.src`，因此**只要保持 `assets/` 的相对层级，整个文件夹搬到任何域名下都能直接跑**。

---

## 3. 技术栈与外部依赖

- **纯静态**：HTML + CSS + 原生 JS（ES5 风格，无箭头函数 / 模板串 / 可选链，只有 `const DATA` 与 Promise 例外），**没有框架、没有构建步骤、没有 npm**。
- **本地化依赖**（已在包内）：
  - `assets/vendor/pdf.min.js`、`pdf.worker.min.js` — pdf.js 3.11.174，PDF 阅读器用（原走 jsDelivr CDN）。
  - `assets/fonts/*.ttf|*.woff2` — Montserrat 700/800、Barlow 400/500/600/700、思源黑体 SC VF（原走豆包 CDN，woff2 为 14MB，全字库，可覆盖所有中文字形）。
- **仍需联网的部分**（内容链接，非运行依赖）：YouTube 内嵌播放（`youtube.com/embed`、`i.ytimg.com` 封面）、LinkedIn 链接、GSA Showcase 外链。当前站点没有配置任何 YouTube 视频，所以实际不触发。
- 兼容目标：现代 Chrome / Safari / Edge，含旧版 Safari（ES5 写法）；iOS Safari 未做真机验证（见 §9）。

---

## 4. 本地预览

必须用 HTTP 服务，**不要直接双击 `index.html`（file://）**：PDF 阅读器用 `fetch` 取文件，file 协议会被 CORS 拦掉，字体与 IndexedDB 也会受限。

```bash
cd 项目迁移包-Yixuan-Zhou-Ann-Portfolio
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

Node 也可以：`npx serve .`。

---

## 5. 部署到服务器

1. 把 **整个文件夹**（`index.html` + `assets/`）上传到站点根目录或子目录，保持相对层级不变。
2. 只上传 `index.html` 会得到一排破图 —— 图片、PDF、字体都在 `assets/` 里。
3. 建议配置（nginx，放在子目录时同样适用）：

```nginx
server {
  root /var/www/portfolio;      # 内含 index.html 与 assets/
  index index.html;
  location / { try_files $uri $uri/ /index.html; }
  types { application/pdf pdf; } # 确保 pdf 以 application/pdf 返回
  gzip on; gzip_types text/css application/javascript image/svg+xml;
}
```

4. 无需环境变量、无需数据库、无需后端接口；整站是纯静态文件。
5. 迁移到新域名后**不需要改任何路径**（除 YouTube/LinkedIn 这类站外链接）。若换成子路径部署（如 `/portfolio/`），也仍然可用，因为全部是相对路径。

---

## 6. 站点内容一览（当前 7 个项目）

| id | 项目 | 年 | 分类 | 阶段（编号 / 布局） |
| --- | --- | --- | --- | --- |
| p1 | Phone-Centred Design | 2026 | product | 02 User journey `grid-3` · 03 Design development `solo` · 04 Using moment `grid-3` · 05 Final outcome `grid-3` |
| p2 | 'What's the Matter?' | 2026 | service | 01 Research `solo` · 02 User journey `grid-2` · 03 Final outcome `grid-2` |
| p3 | MatterLabs™ | 2026 | brand | 05 Final outcome `solo` · （无编号阶段）`grid-2` |
| p6 | St. Laurence Church | 2026 | brand | 01 Research `slider`(8 图) · 02–06 `grid-2` |
| p7 | People Make Glasgow | 2026 | other | 01 Photo wall `wall`(12 图) · 02 Project brief `solo`(PDF) |
| p4 | BOLL | 2025 | product | 01 brief `solo` · 02 Research `solo` · 03 Design dev `solo` · 04–05 Unbalanced Bowl / Plate `product` |
| p5 | Care Aware | 2023 | service | 01 Research `slider`(4 PDF) · 02 Stakeholder `solo` · 03 Curriculum `solo` · 04 Website & videos `grid-3` · 05 Final outcome `grid-2` |

列表按 `yr` 从新到旧排序，同一年按数组顺序；筛选计数 all 07 / product 02 / service 02 / brand 02 / other 01。

### 布局类型

| layout | 说明 |
| --- | --- |
| `solo` | 单列，图片按原比例（自适应宽高） |
| `grid-2` / `grid-3` | 两列 / 三列并排，等宽等高 |
| `slider` | 单帧轮播，`slideSize` 固定帧高，左右切换（可拖拽/键盘 ←→） |
| `product` | BOLL 的产品页双栏（左文右图，含规格表） |
| `wall` | 照片墙（p7 专用，见下） |

### 各项目的特殊排版规则（改版时务必保留）

- **p6 St. Laurence Church**：`slider` 帧固定为教堂图的 3:2 `cover`，8 张图切换不改变帧高；该阶段 `auto:true`，**自动轮播 4.2 秒／张**（悬停、聚焦时暂停，循环播放）；poster / zine 等长图点击进入 `.lightbox` 灯箱，可拖动平移、Esc 或点空白关闭；小册子白底图与 zine 同组；`logo.jpg` 同时是 Work 卡缩略图。
- **p7 People Make Glasgow**：`wall` —— 桌面 4 列（容器 1320 下约 290×199 / 张，3 行 12 张正好一屏），≤1100 与 ≤880 三列，≤600 两列（移动 171×120，首屏即可见 4 张以上）；每张 `frame:"contain"` + `ratio:"r-3x2"`，**等尺寸且不裁切**；全部同时展示，无轮播无自动播放；PDF brief 在照片墙之后。照片顺序 = 数组顺序（可 ↑↓ 调）。
- **p4 BOLL**：两个 `product` 阶段（Unbalanced Bowl / Unbalanced Plate）为产品详情版式，不要套用 `grid-*`。三视图、测量图成对出现保持等大。
- **p5 Care Aware**：`slider` 里放的是 **PDF 卡片**（每个 PDF 有 `poster` 封面）；点击进入站内阅读器或内嵌多页预览；第 04 阶段含两个**空视频占位**（`type:"video"`、`url:""`，仅编辑态可见）。
- 通用图片规则：容器（`ratio` + `frame`）与图片（`zoom` / `tx` / `ty`）分离，`.frame` 为 `overflow:hidden` 的裁剪框；`frame:"contain"` 表示完整显示不裁切，`"cover"` 表示铺满裁切。

---

### 图片组（轮播）与自动播放设置

- 轮播由 `stage.layout:"slider"` 触发，`items` 即幻灯片顺序（↑↓ 可调），`slideSize` 为帧高（px）。
- 自动播放开关是 stage 级字段 **`auto: true|false`**（渲染为 `data-auto="1"`）：`true` 时每 4200ms 自动前进并循环，悬停或键盘聚焦时暂停；`false`（默认）时手动翻页，首尾按钮禁用。
- 目前全站只有 **p6 St. Laurence Church / 01 Research** 开启了自动播放。编辑器里没有这个开关的 UI，需要改 `DATA` 里对应 stage 的 `auto` 字段（或直接改 `data/projects.json` 再同步回 `DATA`）。
- 照片墙（`wall`）与其它 `grid-*` 布局都没有轮播，不存在自动播放。

## 7. 编辑方式（站内可视化编辑器）

页面右下角工具栏：**编辑 / 导出 HTML / 还原默认**。

- **编辑**：点任意文字可直接改（中英双语各自独立）；点图片弹出换图；项目头、图片组、单图旁边出现增删按钮与 **↑ ↓** 排序；`+ 图组` 加阶段；图片下方控件可调比例、`cover/contain`、缩放（`+/−`）、在框内拖动平移、`自动适配`。
- **视频**：`type:"video"` 支持三种形态 —— 上传本地视频（存 IndexedDB，自动抓首帧做封面）、填直链（YouTube/Vimeo/MP4）、空占位。封面与封面下灰色简介均可改。
- **PDF**：`+ PDF` 可上传本地 PDF（自动用首页生成封面，存 IndexedDB）或填直链。
- **导出 HTML**：把当前 DOM 克隆成单文件，移除编辑 UI（`.edit-bar`、`#img-picker`、`#video-picker`、`#pdf-picker`、`.pm-bar`、`.pm-fig`、`.add-project`、`.lightbox`、`.pdfrd`、`.vid-fallback`），并清除 `body` 的 overflow。
- **还原默认**：清空本机 `localStorage` 覆盖，回到 `DATA` 的原始内容（会丢掉你在这台浏览器里做的所有编辑）。

### 本机数据存哪里（重要）

| 键 | 位置 | 内容 |
| --- | --- | --- |
| `portfolio-v1-projects` | localStorage | 编辑后的完整项目数组（优先于 `DATA`） |
| `portfolio-v1-edits` | localStorage | 文字类微调 |
| `portfolio-v1-removed` | localStorage | 被删除项目的 id（防止 `DATA` 里的项目"复活"） |
| `portfolio-videos` / `files` | IndexedDB | 本地视频与本地 PDF 的二进制 |

`loadProjects()` 会做一次迁移：`DATA` 里新增而本机列表缺失的项目自动补入。所以线上更新后，你本机看到的是"旧编辑 + 新项目"，不是覆盖。

---

## 8. 哪些功能依赖 Agent / 平台环境

- **完全不依赖**：整站渲染、照片墙、轮播、灯箱、PDF 阅读器（pdf.js 已本地化）、图片编辑、导出 HTML、响应式布局 —— 在任意静态服务器上都能跑。
- **依赖豆包平台**：只有"在线预览地址"本身（`4mnjbchfee0u8.doubao.link`）和预览页右下角的「登录 / 豆包 AI 生成」浮动角标。该角标由平台容器绘制，**不在 `index.html` 里**，导出的 HTML 与本站点代码都不含它。
- **依赖用户本机浏览器**：站内「上传本地视频 / 本地 PDF」存的是 IndexedDB。它是持久化的（刷新、关机都在），但**只属于这台电脑的这个浏览器**，不会跟着 `index.html` 走，也不会在别人的电脑上出现。要长期公开，请把 mp4/pdf 上传到服务器并改用直链（`视频直链` / `PDF 直链`）。
- **依赖外网**：YouTube 内嵌播放、外链跳转。

---

## 9. 已知问题 / 待办 / 注意事项

1. **p5 Care Aware 第 04 阶段有两个空视频占位**（`type:"video"`，`url:""`），只在编辑态可见，访客看不到。需要补链接或删除。
2. **p1 阶段编号从 02 开始**（01 在早期迭代中被删除），页面上会显示 02–05。若想连贯，可重新编号或补一个 01 阶段。
3. **导出 HTML 会保留相对路径**：从本迁移包导出的单文件仍引用 `assets/…`，部署时必须连 `assets/` 一起上传；它不再是完全自包含的 base64 单文件（这是为了体积与视频）。
4. **13 页 brief PDF（1.6MB，1440×810pt）** 在弱网下首屏渲染约 7–20 秒（取决于带宽）；pdf.js 是懒加载，只在第一次打开阅读器时拉取。
5. **视频/PDF 上传只在本机可见**（见 §8），跨设备交接需走直链。
6. **思源黑体 woff2 为 14MB 全字库**：首屏中文有 `font-display:swap`，不会白屏，但首次加载偏慢。若要提速，可子集化到实际用字（会牺牲新加生僻字的字形）。
7. **iOS Safari 未真机验证**：本地视频的 `playsinline`、PDF 阅读器的手势翻页在模拟 WebKit 下通过，真实 iPhone 需再测一次。
8. **`localStorage` 优先于 `DATA`**：改 `index.html` 里的 `DATA` 后，本机若已有旧编辑记录，看到的仍是旧内容 —— 需要「还原默认」或直接清 `portfolio-v1-*` 键（注意会丢编辑）。
9. 图片容器与图片参数分离，改 `ratio` 后建议点一次「自动适配」，否则可能出现留白。
10. 删除项目时会写入 `portfolio-v1-removed`；若以后想恢复被删项目，需要同时清掉这个键里的对应 id。

---

## 10. 素材清单

`data/media-manifest.json` 记录了 92 条（90 个站点资源 + CV + 头像）：原始 URL、本地相对路径、字节数、在页面中的位置（`p7.stages:0:items:10:src` 这种格式）、以及该文件是否与本地原图字节一致（`from_local`）。

分组统计：st-laurence-church 21 · boll 19 · care-aware 17 · people-make-glasgow 14 · phone-centred-design 10 · whats-the-matter 5 · matterlabs 3 · cv 1 · profile 1 · fonts 7 · vendor 2。

`people-make-glasgow/photo-01…12.jpg` 是照片墙按显示顺序的 12 张（均为 1500×1000，从 4896×3264 的 `DSCF*.JPG` 原图压缩而来）。原始相机文件（`DSCF6044/6050/6052/6053/6054/6055/6056/6058/6069/6071/6073/6077.JPG`）不在本包内，仍保留在会话附件目录；如需重新裁切或出印刷版，可再索取。