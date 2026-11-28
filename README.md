# Dorain's blog

基于 **Jekyll + Minima** 的博客，通过 GitHub Actions 自动构建并部署到 GitHub Pages。

- 站点地址：<https://sdorain.github.io>
- 主题：[minima](https://github.com/jekyll/minima)（Jekyll 官方默认主题）

## 写新文章

在 `_posts/` 目录下新建 Markdown 文件，**文件名必须是** `YYYY-MM-DD-标题.md`，例如：

```
_posts/2026-11-28-hello-world.md
```

文件开头需要 front matter：

```yaml
---
layout: post
title: "文章标题"
date: 2026-11-28 20:30:00 +0800
categories: 随笔
---
```

正文用 Markdown 写即可。

## 部署

push 到 `master` 分支后，GitHub Actions（`.github/workflows/jekyll.yml`）会自动：

1. 安装 Ruby 与依赖
2. 执行 `bundle exec jekyll build`
3. 把产物部署到 GitHub Pages

通常 1 分钟内生效。

## 目录说明

| 路径 | 作用 |
|---|---|
| `_config.yml` | 站点配置（标题、邮箱、插件等） |
| `_posts/` | 文章目录 |
| `index.md` | 首页 |
| `about.md` | 关于页 |
| `404.html` | 404 页面 |
| `.github/workflows/jekyll.yml` | 自动构建部署流水线 |

主题文件来自 `minima` gem，无需在仓库中维护；如需自定义，可在仓库根目录建立 `_layouts/`、`_includes/` 或 `assets/main.scss` 覆盖。
