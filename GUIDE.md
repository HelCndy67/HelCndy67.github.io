# 博客使用指南

本文件是本博客的日常使用手册：如何发布文章、修改页面、本地预览与排查部署问题。
项目简介与功能列表见 [README.md](README.md)。

---

## 一、发布一篇博客

### 方式 A：在 GitHub 网页上直接发布（不需要装任何环境）

1. 打开仓库页面 <https://github.com/HelCndy67/HelCndy67.github.io>
2. 点击 **Add file → Create new file**
3. 文件名输入（注意必须以 `_posts/` 开头）：

   ```text
   _posts/2026-12-12-my-first-post.md
   ```

4. 填入内容后点击 **Commit changes**，约 1~2 分钟后自动上线

### 方式 B：本地写好再推送

在 `_posts/` 目录新建 `YYYY-MM-DD-文章名.md` 文件：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-12 12:00:00 +0800
categories: [分类]        # 可选
tags: [标签1, 标签2]       # 可选
thumbnail: /assets/images/xx.png   # 可选：首页卡片顶部缩略图
---

摘要部分（会显示在首页卡片上）。

<!--more-->

正文从这里开始。
```

然后：

```bash
git add . && git commit -m "new post" && git push
```

### 规则说明

| 事项 | 规则 |
| ---- | ---- |
| 文件名 | 必须是 `YYYY-MM-DD-名称.md`，名称建议用英文/拼音，它会成为文章链接的一部分 |
| 文章链接 | `/articles/文件名中的名称/`，例如 `_posts/2026-12-12-hello.md` → `/articles/hello/` |
| 摘要 | `<!--more-->` 之前的内容显示在首页卡片；不写则截取第一段 |
| 图片 | 放到 `assets/images/` 目录，正文中用 `![说明](/assets/images/xx.png)` 引用，点击可放大 |
| 草稿 | 不想发布的文章不要放进 `_posts/`，或文件名不以日期开头 |
| 未来日期 | `date` 写成未来的文章会等到那天才显示（Jekyll 默认行为） |
| 标题含冒号 | `title` 里如果有英文冒号 `:`，整个标题必须用引号包起来，否则构建报错 |

---

## 二、写作扩展元素速查

| 效果 | 写法 |
| ---- | ---- |
| 高亮标记 | `<mark>文字</mark>` |
| 键盘按键 | `<kbd>Ctrl</kbd>` + `<kbd>C</kbd>` |
| 剧透模糊（悬停显示） | `<span class="spoiler"><span class="spoiler-blur">隐藏内容</span></span>` |
| 居中引用（适合诗词） | `> 引用内容`，下一行写 `{: .blockquote-center}` |
| 醒目提示块 | `> **注意**：内容`，下一行写 `{: .blockquote-note .blockquote-note__warning}` |

提示块可选样式：`info`、`tip`、`important`、`caution`、`warning`。
代码块直接用 \``` 语言名 \``` 包裹即可，支持高亮。完整演示见 `_posts/2026-12-10-markdown-guide.md`。

---

## 三、编辑站点的各个页面

所有页面都是普通文本文件，改完推送即生效（网页端或本地均可）。

| 想改什么 | 改哪个文件 |
| -------- | ---------- |
| 关于我（个人介绍） | `about.md` |
| 留言方式 / 邮箱 | `msg.md` |
| 首页封面大标题、副标题、头像 | `_config.yml` 中的 `cover:` 和 `avatar:` |
| 站点名称（左上角 Logo、SEO） | `_config.yml` 中的 `title` |
| 站点描述（搜索引擎摘要） | `_config.yml` 中的 `description` |
| 导航栏菜单项 | `_includes/header.html`（`navbar__menus` 和 `dropdown-menus` 两处要同步改） |
| 页脚版权起始年份 | `_config.yml` 中的 `since` |
| 文章底部版权声明文字 | `_config.yml` 中的 `license`（留空则不显示该块） |
| 访问统计开关 | `_config.yml` 中的 `busuanzi`（`false` 关闭） |
| 全站配色 / 字体 | `assets/css/style.scss` 顶部 `:root` 变量区（深色主题变量在同文件 `@mixin dark-vars`） |
| 指针特效跟随速度 | `_includes/footer.html` 中的 `SPEED`（数值越小跟随越慢） |
| 首页每页文章数 | `_config.yml` 中的 `paginate` |

---

## 四、本地预览（可选）

需要先安装 [Ruby](https://www.ruby-lang.org/)，然后：

```bash
gem install github-pages
jekyll serve
```

浏览器打开 <http://localhost:4000> 即可实时预览，确认没问题再推送。

> 不装本地环境也完全没问题——推上去看线上效果就行，构建失败时 GitHub Actions 里会有日志。

---

## 五、部署机制与排错

- 推送到 `main` 分支 → GitHub Actions 自动执行 Jekyll 构建 → 发布到 GitHub Pages
- 构建状态见仓库的 **Actions** 标签页；绿色对勾即发布成功，每次构建约 1~2 分钟
- 部署后浏览器可能有缓存，强刷（Ctrl + F5）即可看到新内容

常见问题：

| 现象 | 原因与解决 |
| ---- | ---------- |
| 推送后文章没出现 | 检查文件名是否为 `YYYY-MM-DD-名称.md`；检查 `date` 是否写成了未来时间；等 1~2 分钟再强刷 |
| Actions 构建失败（红叉） | 点进该次构建看日志，多数是 front matter 格式问题（如 `title` 含冒号没加引号、`date` 格式不对），修好后重新推送即可 |
| 样式没变化 | 浏览器缓存，Ctrl + F5 强刷；或等构建完成后再刷新 |
