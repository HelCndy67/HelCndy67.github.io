---
layout: post
title: "Markdown 写作指南与效果演示"
date: 2026-12-10 12:00:00 +0800
categories: [博客]
tags: [博客, Markdown]
---

这是一篇示例文章，用来展示本站支持的各种 Markdown 与扩展元素。你可以把它当作写作模板，也可以随时删除。

<!--more-->

## 基础语法

支持 **加粗**、*斜体*、~~删除线~~、<mark>高亮标记</mark>、`行内代码`，以及 [链接](https://jekyllrb.com/)。

键盘按键：<kbd>Ctrl</kbd> + <kbd>C</kbd> 复制，<kbd>Ctrl</kbd> + <kbd>V</kbd> 粘贴。

剧透效果（鼠标悬停显示）：<span class="spoiler"><span class="spoiler-blur">这里是一段被模糊的剧透内容</span></span>。

## 列表与任务

- 无序列表项
- 另一项
  - 嵌套子项

1. 有序列表
2. 第二项

- [x] 搭建博客
- [ ] 持续更新

## 代码块

Python：

```python
def fib(n):
    """返回斐波那契数列的第 n 项"""
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print([fib(i) for i in range(10)])
```

Bash：

```bash
# 修改后推送，GitHub Actions 会自动构建发布
git add . && git commit -m "new post" && git push
```

C++：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, HelCndy67!" << std::endl;
    return 0;
}
```

## 表格

| 语法 | 用途 |
| ---- | ---- |
| `# 标题` | 各级标题 |
| `> 引用` | 引用块 |
| `- [x]` | 任务列表 |

## 引用

普通引用：

> 写博客的意义，在于把学过的东西真正讲清楚。

居中引用（适合诗词）：

> 浮云一别后，流水十年间。
{: .blockquote-center}

## 醒目提示块

> **注意**：这是一个 warning 提示块，适合标记需要小心谨慎的内容。
{: .blockquote-note .blockquote-note__warning}

> **提示**：这是一个 info 提示块，用于补充说明。
{: .blockquote-note .blockquote-note__info}

可选样式：`info`、`tip`、`important`、`caution`、`warning`。

## 图片

![示例图片](/assets/favicon.svg)

点击图片可以放大查看（medium-zoom 效果）。

---

写作愉快！
