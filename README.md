# HelCndy67 的个人博客

> 在线访问：<https://HelCndy67.github.io>
> 日常使用手册（发文章、改页面、排错）见 **[GUIDE.md](GUIDE.md)**

基于 Jekyll + GitHub Pages 构建的个人博客，无服务器、无数据库：
推送代码后 GitHub Actions 自动构建发布，全站为纯静态页面。

## 功能特性

- **卡片式设计**：衬线字体排版（EB Garamond + Noto Serif SC）、白色内容卡片、极简页脚，视觉风格参考 xecades.xyz
- **深浅色主题**：跟随系统自动切换，也可手动切换并记忆
- **首页文章列表**：封面 + 卡片式列表，每页 10 篇自动分页，卡片悬停上浮、整卡可点
- **归档时间轴**：按年份分组浏览全部文章
- **标签 / 分类**：标签云 + 按条目归组，卡片与文章底部均可点击跳转
- **站内搜索**：纯前端实现，支持搜索标题、标签与正文
- **阅读体验**：宽屏自动生成文章侧边目录、图片点击放大（medium-zoom）、回到顶部
- **鼠标指针特效**：圆点替换系统指针 + 圆圈滞后跟随，悬停可点元素放大、按下缩小（触屏设备自动禁用）
- **其他**：不蒜子访问统计、RSS（`/feed.xml`）、Sitemap、SEO 元信息、自定义 404 页面

## 页面一览

| 路径 | 说明 |
| ---- | ---- |
| `/` | 首页：封面 + 分页文章列表 |
| `/archives/` | 归档时间轴 |
| `/tags/`、`/categories/` | 标签页、分类页 |
| `/search/` | 站内搜索 |
| `/about/`、`/msg/` | 关于、留言 |
| `/articles/…` | 文章页（含目录、版权信息块、上/下一篇导航） |

## 目录结构

```
├── _posts/               # 博客文章（一篇一个 YYYY-MM-DD-名称.md）
├── _config.yml           # 站点配置：标题、封面、版权、统计、分页等
├── _layouts/             # 页面骨架：default / home / post / archives / taxonomy …
├── _includes/            # 可复用组件：导航栏、页脚、文章卡片、分页
├── assets/css/style.scss # 全站样式：配色变量、深浅色主题、代码高亮
├── about.md / msg.md     # 关于页、留言页
├── GUIDE.md              # 使用手册（发布文章、修改页面、排错）
└── .github/workflows/    # GitHub Actions 自动构建部署
```

## 快速上手

在 `_posts/` 目录新建 `YYYY-MM-DD-名称.md`，写入：

```markdown
---
title: "文章标题"
date: 2026-12-12 12:00:00 +0800
---

正文支持 Markdown。`<!--more-->` 之前的内容会作为首页摘要。
```

推送到 `main` 分支，约 1~2 分钟后自动上线。

更多方式（GitHub 网页端发布、图片上传、扩展写作语法、页面与配置修改）见 **[GUIDE.md](GUIDE.md)**。

## 部署

推送到 `main` 分支 → [GitHub Actions](.github/workflows/jekyll-gh-pages.yml) 自动执行 Jekyll 构建 → 发布到 GitHub Pages。构建状态见仓库的 **Actions** 标签页。

---

## 风格来源与致谢（版权说明）

- 本站视觉风格（衬线字体排版、米白底 + 白色内容卡片、时间轴归档、封面 + 文章列表布局、深色模式等）**参考 / 灵感来源于 [Xecades](https://github.com/Xecades) 的博客 [blog.xecades.xyz](https://blog.xecades.xyz/) 与个人主页 [xecades.xyz](https://xecades.xyz/)**，在此向原作者致谢。
- 本站所有代码（Liquid 模板、SCSS 样式、脚本）均为针对 Jekyll 的**原创实现**，未复制、未移植原站的源代码、图片或其他素材文件；原站为 Hexo 实现，与本站技术栈不同。
- 字体：[EB Garamond](https://fonts.google.com/specimen/EB+Garamond)、[Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC)、[JetBrains Mono](https://www.jetbrains.com/lp/mono/)，均为 SIL Open Font License 开源字体，通过公共 CDN 加载。
- 第三方组件：[medium-zoom](https://github.com/francoischalifour/medium-zoom)（MIT License）、[不蒜子](https://busuanzi.ibruce.info/)（免费站点统计服务）。
- 鼠标指针特效：**样式与配色**来自 [fiammanda 的博客](https://fiammanda.github.io/)，交互实现参考 Xecades 的文章[《打造一款乖巧的鼠标指针特效》](https://blog.xecades.xyz/articles/cursor/)，本站在其思路上针对 Jekyll 改写并加入深浅色主题联动、减少动画偏好适配。
- 本站内容（文章、图片）版权归 HelCndy67 所有；如设计元素涉及原作者权益，请通过 [Issues](https://github.com/HelCndy67/HelCndy67.github.io/issues) 联系，将及时调整或移除。
