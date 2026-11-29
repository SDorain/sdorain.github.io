# Dorain's blog

基于 **Jekyll + Chirpy** 的博客，通过 GitHub Actions 自动构建并部署到 GitHub Pages。

- 站点地址：<https://sdorain.github.io>
- 主题：[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)（支持暗色模式、站内搜索、分类、标签、归档、文章目录）

## 写新文章

在 `_posts/` 目录下新建 Markdown 文件，**文件名必须是** `YYYY-MM-DD-短标题.md`，例如：

```
_posts/2026-11-28-hello-world.md
```

文件开头的 front matter（Chirpy 不需要写 `layout: post`，已在 `_config.yml` 里统一指定）：

```yaml
---
title: 文章标题
date: 2026-11-28 21:00:00 +0800
categories: [随笔]
tags: [标签一, 标签二]
---
```

可选项：`pin: true` 置顶，`image: /img/cover.jpg` 设置封面图。

正文用 Markdown 写。仓库里已有两篇参考文章，照着改就行：

- `_posts/2026-11-28-markdown-guide.md` —— 完整语法指南（标题、列表、代码块、表格、提示块等）
- `_posts/2026-11-28-sample.md` —— 排版效果示例

## 部署

push 到 `master` 分支后，GitHub Actions（`.github/workflows/jekyll.yml`）会自动构建并部署到 Pages，通常 1 分钟内生效。

查看构建状态：仓库的 Actions 页面，或本地执行 `gh run list`。

## 目录说明

| 路径 | 作用 |
|---|---|
| `_config.yml` | 站点配置（标题、语言、侧栏、分页、归档等） |
| `_posts/` | 文章目录 |
| `_tabs/` | 侧边栏导航的独立页面（关于、分类、标签、归档） |
| `_data/contact.yml` | 侧边栏底部的联系方式图标 |
| `_data/share.yml` | 文章底部的分享按钮 |
| `index.html` | 首页（文章列表） |
| `.github/workflows/jekyll.yml` | 自动构建部署流水线 |
| `img/` | 放图片（需自己新建） |

## 常见修改

- **改站点标题/副标题**：`_config.yml` 里的 `title` / `tagline` / `description`
- **改语言/时区**：`_config.yml` 里的 `lang` / `timezone`
- **加头像**：把图片放进 `img/`，然后设置 `_config.yml` 的 `avatar: /img/avatar.jpg`
- **开评论**：`_config.yml` 的 `comments.provider` 填 `giscus` 或 `disqus`，再补对应字段
- **改配色**：在仓库根目录新建 `assets/css/jekyll-theme-chirpy.scss` 覆盖主题变量
