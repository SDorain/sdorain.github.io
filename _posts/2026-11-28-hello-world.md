---
layout: post
title: "Hello World"
date: 2026-11-28 20:30:00 +0800
categories: 随笔
---

这是新站的第一篇文章。

## 怎么发新文章

在 `_posts/` 目录下新建一个 Markdown 文件，文件名必须是 `YYYY-MM-DD-标题.md` 的格式，头部写上：

```yaml
---
layout: post
title: "文章标题"
date: 2026-11-28 20:30:00 +0800
categories: 随笔
---
```

正文用 Markdown 写，push 之后 GitHub Actions 会自动构建并发布到线上。

## 一些排版示例

**加粗**、*斜体*、`行内代码`、[链接](https://sdorain.github.io)。

```python
def hello():
    print("Hello World")
```

> 引用块也可以。

- 列表项一
- 列表项二
