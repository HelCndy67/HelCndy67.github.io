# HelCndy67 的个人博客

基于 Jekyll 的个人博客，部署在 GitHub Pages：<https://HelCndy67.github.io>

## 如何写新文章

在 `_posts/` 目录新建 `YYYY-MM-DD-文章名.md` 文件：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-10 12:00:00 +0800
tags: [标签1, 标签2]
---

正文支持 Markdown。`<!--more-->` 之前的内容会作为摘要显示在首页列表。
```

保存并推送到 `main` 分支，GitHub Actions 会自动构建并发布。

## 功能一览

- 首页文章列表（每页 8 篇，自动分页）
- 归档页 `/archive/`：按年份分组，支持标签筛选
- 站内搜索 `/search/`（基于 `search.json`，纯前端实现）
- 深色 / 浅色主题：跟随系统，右上角按钮手动切换并记忆
- RSS（`/feed.xml`）、Sitemap（`/sitemap.xml`）、SEO 元信息
- 自定义 404 页面

## 主要文件

| 路径 | 说明 |
| ---- | ---- |
| `_config.yml` | 站点配置：标题、作者、社交链接、分页等 |
| `_layouts/` / `_includes/` | 页面布局与公共组件 |
| `assets/css/style.scss` | 全站样式、配色（浅色 / 深色）与代码高亮 |
| `index.html` | 首页（分页文章列表） |
| `archive.html` + `_layouts/archive.html` | 归档页 |
| `search.html` + `search.json` | 站内搜索 |
| `about.md` / `contact.md` | 关于与联系页面 |
| `.github/workflows/jekyll-gh-pages.yml` | 自动构建部署流程 |

## 本地预览（可选）

需要 Ruby 环境：

```bash
gem install github-pages
jekyll serve
```

然后访问 <http://localhost:4000>。
