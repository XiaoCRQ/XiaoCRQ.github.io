---
title: Fuwari 简明指南
published: 2024-04-01
description: "如何使用这个博客模板。"
image: "./cover.jpeg"
tags: ["Fuwari", "博客", "自定义"]
category: 指南
draft: false
---

> 封面图来源：[Source](https://image.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/208fc754-890d-4adb-9753-2c963332675d/width=2048/01651-1456859105-(colour_1.5),girl,_Blue,yellow,green,cyan,purple,red,pink,_best,8k,UHD,masterpiece,male%20focus,%201boy,gloves,%20ponytail,%20long%20hair,.jpeg)

这个博客模板基于 [Astro](https://astro.build/) 构建。本指南没有提到的问题，可以在 [Astro 文档](https://docs.astro.build/) 里找到答案。

## 文章的 Front-matter

```yaml
---
title: 我的第一篇文章
published: 2023-09-09
description: 这是我的新 Astro 博客的第一篇文章。
image: ./cover.jpg
tags: [Foo, Bar]
category: 前端
draft: false
---
```

| 属性          | 说明                                                                                                                   |
|---------------|------------------------------------------------------------------------------------------------------------------------|
| `title`       | 文章标题。                                                                                                             |
| `published`   | 文章发布时间。                                                                                                         |
| `description` | 文章的简短描述，显示在首页。                                                                                           |
| `image`       | 文章封面图路径。<br/>1. 以 `http://` 或 `https://` 开头：使用网络图片<br/>2. 以 `/` 开头：使用 `public` 目录中的图片<br/>3. 没有以上前缀：相对于 Markdown 文件所在目录 |
| `tags`        | 文章标签。                                                                                                             |
| `category`    | 文章分类。                                                                                                             |
| `draft`       | 如果文章还是草稿，则不会显示。                                                                                         |

## 文章文件放在哪里

文章文件应放在 `src/content/posts/` 目录下。也可以创建子目录，更好地组织文章和资源。

```
src/content/posts/
├── post-1.md
└── post-2/
    ├── cover.png
    └── index.md
```

本目录下就放着几篇测试文章，可以直接对照它们的地址看上面的规则：

- [子目录文章示例](/posts/guide/subdir-basics/) —— `guide/subdir-basics.md`
- [多层嵌套 + 同目录封面图](/posts/guide/nested/) —— `guide/nested/index.md`
- [同一目录的第二篇文章](/posts/guide/nested/second-post/) —— `guide/nested/second-post.md`
