---
layout: post
title: "Markdown 写作与代码高亮示例"
date: 2026-12-10 12:00:00 +0800
tags: [博客, Markdown]
---

这是一篇示例文章，用来展示博客支持的各种 Markdown 元素。你可以把它当作写作模板，也可以随时删除。

<!--more-->

## 基础语法

支持 **加粗**、*斜体*、~~删除线~~、`行内代码`，以及 [链接](https://jekyllrb.com/)。

## 列表

- 无序列表项
- 另一项
  - 嵌套子项

1. 有序列表
2. 第二项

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

> 写博客的意义，在于把学过的东西真正讲清楚。

## 其他

任务列表：

- [x] 搭建博客
- [ ] 持续更新

图片（把图片放进 `assets/` 目录后引用）：

![示例图片](/assets/favicon.svg)

---

写作愉快！
