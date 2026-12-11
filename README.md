# HelCndy67 的个人博客

基于 Jekyll 的个人博客，部署在 GitHub Pages：<https://HelCndy67.github.io>

设计参考 [xecades.xyz](https://xecades.xyz/) / [blog.xecades.xyz](https://blog.xecades.xyz/)：
衬线字体排版、卡片式文章列表、时间轴归档、深浅色主题。

## 如何写新文章

在 `_posts/` 目录新建 `YYYY-MM-DD-文章名.md` 文件：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-10 12:00:00 +0800
categories: [分类]        # 可选
tags: [标签1, 标签2]       # 可选
thumbnail: /assets/xx.png  # 可选：首页卡片顶部缩略图
自定义 slug: 想自定义链接时，文件名即 slug（/articles/文章名/）
---

正文支持 Markdown。`<!--more-->` 之前的内容会作为摘要显示在首页列表。
```

保存并推送到 `main` 分支，GitHub Actions 会自动构建并发布。

## 功能一览

- 首页：封面 + 卡片式文章列表（每页 10 篇，自动分页），卡片悬停上浮、整卡可点
- 归档 `/archives/`：时间轴样式，按年份分组
- 标签 `/tags/`、分类 `/categories/`：标签云 + 按条目归组
- 站内搜索 `/search/`（基于 `search.json`，纯前端实现）
- 深色 / 浅色主题：跟随系统，右上角按钮手动切换并记忆
- 文章页：居中标题、版权信息块、上一篇 / 下一篇导航、宽屏侧边目录（≥3 个标题自动生成）
- 图片点击放大（medium-zoom）、回到顶部按钮
- 不蒜子访问统计（`_config.yml` 中 `busuanzi: false` 可关闭）
- RSS（`/feed.xml`）、Sitemap（`/sitemap.xml`）、SEO 元信息
- 自定义 404 页面；移动端汉堡下拉菜单

## 扩展写作元素

| 效果 | 写法 |
| ---- | ---- |
| 高亮标记 | `<mark>文字</mark>` |
| 键盘按键 | `<kbd>Ctrl</kbd>` |
| 剧透模糊 | `<span class="spoiler"><span class="spoiler-blur">隐藏内容</span></span>` |
| 居中引用 | `> 引用内容` 下一行写 `{: .blockquote-center}` |
| 醒目提示块 | `> **注意**：内容` 下一行写 `{: .blockquote-note .blockquote-note__warning}` |

提示块可选样式：`info`、`tip`、`important`、`caution`、`warning`。

## 主要文件

| 路径 | 说明 |
| ---- | ---- |
| `_config.yml` | 站点配置：标题、封面、版权、统计、分页等 |
| `_layouts/` / `_includes/` | 页面布局与公共组件 |
| `assets/css/style.scss` | 全站样式：配色变量、深浅色主题、代码高亮 |
| `index.html` + `_layouts/home.html` | 首页（封面 + 分页文章列表） |
| `_layouts/archives.html` + `archives.html` | 归档时间轴 |
| `_layouts/taxonomy.html` + `tags.html` / `categories.html` | 标签 / 分类页 |
| `search.html` + `search.json` | 站内搜索 |
| `about.md` / `msg.md` | 关于与留言页面 |
| `.github/workflows/jekyll-gh-pages.yml` | 自动构建部署流程 |

## 本地预览（可选）

需要 Ruby 环境：

```bash
gem install github-pages
jekyll serve
```

然后访问 <http://localhost:4000>。
