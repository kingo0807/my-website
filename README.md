# my-website

kingo 的个人网站源码。用 Jekyll 构建静态站，部署在 Cloudflare Pages。

在线地址：<https://wangyuyue.xyz/> · [技术文章](https://wangyuyue.xyz/guides/) · [更新记录](https://wangyuyue.xyz/updates/)

[![CI](https://github.com/kingo0807/my-website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kingo0807/my-website/actions/workflows/ci.yml)
[![verify-live](https://github.com/kingo0807/my-website/actions/workflows/verify-live.yml/badge.svg?branch=main)](https://github.com/kingo0807/my-website/actions/workflows/verify-live.yml)

## 这里有什么

- 首页：个人简介 + 5 个服务入口（技术文章、工单系统、KVM USB、Sipeed 落地页、服务状态）+ 最近文章
- 技术文章：`_guides/` 里的 10 篇实操笔记（Git、域名与上线、Nginx/Caddy、证书、自动部署、书签后端等）
- [更新记录](https://wangyuyue.xyz/updates/)：只记录外部可见的变化
- [七牛上传与刷新工具](https://wangyuyue.xyz/tools/qiniu/)：浏览器直传 + CDN 刷新，后端在 `_worker/qiniu/`
- 404 页

首页服务入口里的工单、KVM USB、Sipeed、服务状态等服务由家里的虚拟机提供，**这部分不在本仓库**，大多数只有局域网能访问。旧的 `home.wangyuyue.xyz` 已 301 到主站首页。

## 目录

```text
index.html                  首页
guides/index.md             技术文章目录
_guides/                    文章源文件（Jekyll collection: guides）
_layouts/article.html       文章 / 目录 / 更新记录 / 404 的共用布局
_includes/                  共用页头、页脚
assets/css/site.css         全站样式（首页与文章页共用）
assets/js/article.js        主题切换、目录高亮、代码复制、阅读进度
updates.md                  更新记录
404.md                      404 页
tools/qiniu/index.html      七牛上传工具页
_worker/qiniu/              七牛工具的后端（Cloudflare Worker）
_tools/check.mjs            模板、front matter、站内链接自检
_tools/verify-live.mjs      部署后的线上体检
.github/workflows/          CI 与 verify-live
_config.yml                 Jekyll 配置
_data/projects.yml          旧首页项目卡数据（当前首页未使用）
NOTES.md                    开发过程笔记（README 和它都不会发布到网站上）
```

## 写一篇新文章

在 `_guides/` 新建 `<slug>.md`：

```markdown
---
layout: article
title: "文章标题"
date: 2026-12-16
description: "一句话摘要，会显示在文章目录里"
guide_order: 10
---

# 文章标题

正文……
```

- 访问地址自动为 `/guides/<slug>/`
- `/guides/` 按 `guide_order` 排序；日期、摘要和估算阅读时间直接从 front matter / 正文生成
- 发布前在 `updates.md` 顶部补一条更新；若新增的是手写静态页（没有 front matter），记得同步 `sitemap.xml`
- 提交信息用 Conventional Commits，例如 `docs(guides): 新增某篇指南`

## 本地预览

需要 Ruby 和 Jekyll（仓库没有 Gemfile，本项目在 Jekyll 4.4.1 下构建通过）：

```bash
gem install jekyll
jekyll serve
```

默认打开 <http://localhost:4000>。只构建不启动服务：`jekyll build`（输出到 `_site/`）。

## 检查与发布

```bash
# 仓库内自检：Liquid、front matter、站内链接 —— 需要 Node.js
node _tools/check.mjs

# 部署后的线上体检：等 Cloudflare Pages 生效后检查线上页面和链接
node _tools/verify-live.mjs --wait 300
```

推送到 `main` 会同时触发：

- **Cloudflare Pages**：自动构建并发布 <https://wangyuyue.xyz/>
- **CI**（`.github/workflows/ci.yml`）：跑 `node _tools/check.mjs`
- **verify-live**（`.github/workflows/verify-live.yml`）：等部署生效后跑线上体检

`site.css` 的链接带了 `?v={{ site.time | date: '%s' }}` 构建时间参数，用来避免 Cloudflare Pages 的 CSS 缓存（`max-age=14400`）让用户继续用旧样式。

## 七牛上传工具

`tools/qiniu/index.html` 是前端页面，`_worker/qiniu/` 是 Cloudflare Worker 后端：负责签发上传凭证、刷新 CDN 缓存和回读校验。密钥用 `wrangler secret` 设置（`QN_AK`、`QN_SK`、`TOOL_TOKEN`），本地开发用 `.dev.vars` —— 两者都不能提交进仓库；具体命令见 `_worker/qiniu/wrangler.toml` 顶部注释。
