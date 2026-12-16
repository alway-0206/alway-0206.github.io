---
title: 博客使用说明
date: 2026-12-16 18:00:00
cover: /images/covers/code.svg
excerpt: 站点已经跑通：Hexo 7.3.0 + Reimu 1.12.6，和参考站用的是同一套版本。这里说明以后怎么发文章、怎么把占位内容换成你自己的。
categories:
  - 站点
tags:
  - Hexo
  - 使用说明
---

## 这是一篇占位的真实内容

站点已经跑通：Hexo 7.3.0 + Reimu 1.12.6，和参考站 `anyangblog.cn` 用的是同一套版本。

## 以后怎么发文章

在 `source/_posts/` 里新建一个 `.md` 文件，开头写：

```yaml
---
title: 文章标题
date: 2026-12-16 18:00:00
cover: /images/covers/study.svg
categories:
  - 分类名
tags:
  - 标签名
---
```

正文用 Markdown 写。保存后执行 `npx hexo g` 生成，或者 `npx hexo s` 边写边看。

## 换掉占位内容

- 站点名 / 副标题 / 简介：`_config.yml`
- 头像：`source/_data/avatar/`，然后改 `_config.reimu.yml` 里的 `avatar`
- 顶图：`source/images/banner.svg`，或把图片放进 `source/images/` 后改 `banner`
- 卡片封面：`source/images/covers/` 与 `source/_data/covers.yml`
- 关于页：`source/about/index.md`
- 友链：`source/friend/_data.yml`

部署配置在 `.github/workflows/deploy.yml`；上线步骤我在对话里写清楚了。
