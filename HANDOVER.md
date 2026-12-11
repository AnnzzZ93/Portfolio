# 项目交接摘要 / Project Handover Summary

**作品集**：Yixuan Zhou（Ann）· Glasgow School of Art 产品设计 2026 届 · 广州 / 格拉斯哥
**形式**：单文件静态站点（`index.html`，样式+脚本内联，内容在 `const DATA` 中），资源在 `assets/`，纯静态、无框架、无构建
**当前状态**：功能完整，已在豆包应用中发布上线（`app_17kau9brq7s`），本包为同内容、资源已本地化的可迁移版本

## 网站有什么

- 首页 Work 索引（7 个项目，按年份倒序，含 product/service/brand/other 筛选）、About、CV、Contact
- 全站 EN / 中文双语切换
- 站内可视化编辑器：改字、换图、增删项目/阶段/单图、↑↓ 调序、图片缩放平移与自动适配、导出 HTML、还原默认
- 照片墙（People Make Glasgow，桌面 4 列 / 移动 2 列，等尺寸不裁切）
- 轮播（slider）：手动翻页，p6 St. Laurence 阶段开启 `auto:true`，4.2s/张自动循环、悬停暂停
- 站内 PDF 阅读器（pdf.js 本地化；翻页、页码、缩放、适宽、键盘与手势；无下载入口）
- 视频三态（本地文件 / 直链 / YouTube 页内播放），封面 + 灰色简介可改

## 结构速览

```
index.html            网站本体（DATA + 渲染 + 编辑 + 阅读器 + 导出）
assets/<项目>/        10 个资源目录，92 个媒体文件（1 图 1 份 CV 1 头像 6 PDF 89 张图/字体/库）
data/projects.json    全部内容与排版参数（路径已本地化，可对照 DATA）
data/media-manifest.json  媒体清单（原 URL ↔ 本地路径 ↔ 所在位置）
source/index-original-remote.html  线上原始副本（媒体仍为远程 URL），用于对照/回滚
README.md             技术说明（结构、部署、依赖、已知问题）
PROMPT.md             开新对话直接粘贴的提示词
```

## 已完成（历次迭代）

BOLL 项目新增与两轮重构（brief→Context→Research→Design development→Final outcome + 两个产品页）；St. Laurence Church 新增、轮播统一 3:2 帧、poster/zine 灯箱与拖动平移；Care Aware 视频卡与 PDF 内嵌预览、网站二维码；图片系统升级为「容器 / 图片」分离（`ratio`/`frame` + `zoom`/`tx`/`ty`）；团队标注简化为标题下灰色小字；首页标题加 (Ann) 与双语；W/Esc 快捷键；离线导出修复与 `.lightbox` 重复实例修复；People Make Glasgow 项目（12 张照片墙 + 13 页 brief）；本地视频上传与页内播放；站内 PDF 阅读器（含本地 PDF 上传）。

## 尚未完成 / 需注意

1. Care Aware 第 04 阶段两个空视频占位待补或删除
2. Phone-Centred Design 阶段编号从 02 起（01 早期被删），是否重编待定
3. 站内上传的视频/PDF 仅存本机浏览器（IndexedDB），跨设备需改直链
4. 13 页 brief PDF 弱网首屏 7–20 秒；思源黑体全字库 14MB，可子集化提速
5. iOS Safari 仅模拟环境验证，真机待测
6. 导出 HTML 仍引用 `assets/` 相对路径 —— 部署时要连资源一起上传
7. 平台预览页右下角的「登录 / 豆包 AI 生成」角标由豆包容器绘制，不在本包代码中，导出文件里也没有

## 继续开发

打开 `PROMPT.md` 整段粘贴到新对话即可；本地预览用 `python3 -m http.server`（不要用 file://）。