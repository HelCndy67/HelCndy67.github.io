# HelCndy67 的个人博客

在线访问：<https://HelCndy67.github.io>

基于 Jekyll + GitHub Pages 构建的个人博客，推送代码后自动构建部署，无需手动操作。
主要特性：衬线字体卡片式设计、深浅色主题、时间轴归档、标签 / 分类、站内搜索、
文章目录、图片缩放、鼠标指针特效（触屏设备自动禁用）。设计来源见文末「风格来源与致谢」。

---

## 一、发布一篇博客（最常用）

### 方式 A：在 GitHub 网页上直接发布（不需要装任何环境）

1. 打开仓库页面 <https://github.com/HelCndy67/HelCndy67.github.io>
2. 点击 **Add file → Create new file**
3. 文件名输入（注意必须以 `_posts/` 开头）：

   ```text
   _posts/2026-12-11-my-first-post.md
   ```

4. 填入内容后点击 **Commit changes**，约 1~2 分钟后自动上线

### 方式 B：本地写好再推送

在 `_posts/` 目录新建 `YYYY-MM-DD-文章名.md` 文件：

```markdown
---
layout: post
title: "文章标题"
date: 2026-12-11 12:00:00 +0800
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
| 文章链接 | `/articles/文件名中的名称/`，例如 `_posts/2026-12-11-hello.md` → `/articles/hello/` |
| 摘要 | `<!--more-->` 之前的内容显示在首页卡片；不写则截取第一段 |
| 图片 | 放到 `assets/images/` 目录，正文中用 `![说明](/assets/images/xx.png)` 引用，点击可放大 |
| 草稿 | 不想发布的文章不要放进 `_posts/`，或文件名不以日期开头 |

### 正文扩展元素速查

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

## 二、编辑站点的各个页面

所有页面都是普通文本文件，改完推送即生效（方式 A/B 均可）。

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
| 全站配色 / 字体 | `assets/css/style.scss` 顶部的 `:root` 变量区 |
| 首页每页文章数 | `_config.yml` 中的 `paginate` |

---

## 三、目录结构

| 路径 | 说明 |
| ---- | ---- |
| `_posts/` | **博客文章**，一篇一个 `.md` 文件 |
| `_config.yml` | 站点配置（标题、封面、版权、统计、分页等） |
| `_layouts/` | 页面骨架：`default` / `home` / `post` / `page` / `archives` / `taxonomy` |
| `_includes/` | 可复用组件：导航栏、页脚、文章卡片、分页 |
| `assets/css/style.scss` | 全站样式：配色变量、深浅色主题、代码高亮都在这里 |
| `assets/images/`（自建） | 建议存放文章图片 |
| `index.html` / `archives.html` / `tags.html` / `categories.html` / `search.html` / `404.html` | 各功能页面入口（一般不用动） |
| `about.md` / `msg.md` | 关于页、留言页（经常要改） |
| `search.json` | 站内搜索索引（自动生成内容，不用动） |
| `.github/workflows/jekyll-gh-pages.yml` | 自动构建部署流程（不用动） |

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

## 五、部署机制

- 推送到 `main` 分支 → GitHub Actions 自动执行 Jekyll 构建 → 发布到 GitHub Pages
- 构建状态见仓库的 **Actions** 标签页；绿色对勾即发布成功
- 部署后浏览器可能有缓存，强刷（Ctrl + F5）即可看到新内容

---

## 六、风格来源与致谢（版权说明）

- 本站视觉风格（衬线字体排版、米白底 + 白色内容卡片、时间轴归档、封面 + 文章列表布局、深色模式等）**参考 / 灵感来源于 [Xecades](https://github.com/Xecades) 的博客 [blog.xecades.xyz](https://blog.xecades.xyz/) 与个人主页 [xecades.xyz](https://xecades.xyz/)**，在此向原作者致谢。
- 本站所有代码（Liquid 模板、SCSS 样式、脚本）均为针对 Jekyll 的**原创实现**，未复制、未移植原站的源代码、图片或其他素材文件；原站为 Hexo 实现，与本站技术栈不同。
- 字体：[EB Garamond](https://fonts.google.com/specimen/EB+Garamond)、[Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC)、[JetBrains Mono](https://www.jetbrains.com/lp/mono/)，均为 SIL Open Font License 开源字体，通过公共 CDN 加载。
- 第三方组件：[medium-zoom](https://github.com/francoischalifour/medium-zoom)（MIT License）、[不蒜子](https://busuanzi.ibruce.info/)（免费站点统计服务）。
- 鼠标指针特效：**样式与配色**来自 [fiammanda 的博客](https://fiammanda.github.io/)，交互实现参考 Xecades 的文章[《打造一款乖巧的鼠标指针特效》](https://blog.xecades.xyz/articles/cursor/)，本站在其思路上针对 Jekyll 改写并加入深浅色主题联动、减少动画偏好适配。
- 本站内容（文章、图片）版权归 HelCndy67 所有；如设计元素涉及原作者权益，请通过 [Issues](https://github.com/HelCndy67/HelCndy67.github.io/issues) 联系，将及时调整或移除。
