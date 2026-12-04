---
title: 多层嵌套 + 同目录封面图
published: 2025-01-02
description: 演示 guide/nested/ 这种两层子目录，以及封面图的相对路径写法。
image: "../cover.jpeg"
tags: [示例, 目录结构, 图片]
category: 指南
draft: false
---

文件位置：`src/content/posts/guide/nested/index.md`，所以地址是 `/posts/guide/nested/`。

## 嵌套后的目录结构

```
src/content/posts/guide/
├── index.md            → /posts/guide/
├── subdir-basics.md    → /posts/guide/subdir-basics/
└── nested/
    ├── index.md        → /posts/guide/nested/
    └── second-post.md  → /posts/guide/nested/second-post/
```

`index.md` 适合「一篇总览 + 若干子文章」的结构，比如现在这个 guide 目录。层级想加多深都行，地址就是目录路径。

## 封面图的三种写法

| 写法 | 含义 |
|---|---|
| `image: "../cover.jpeg"` | 相对当前 markdown 文件解析，`../` 可以往上一级找 |
| `image: "/images/foo.png"` | 以 `/` 开头：去 `public/` 目录找 |
| `image: "https://..."` | 网络图片，原样输出 |

本文用的是第一种：复用上一级 `guide/cover.jpeg`，不用把图片复制一份。写相对路径的图片会在构建时交给 Astro 优化成 webp。

## 图片和 markdown 放一起

封面、正文插图都可以和 markdown 放在同一个目录，然后用相对路径引用：

```
src/content/posts/guide/nested/
├── index.md
├── cover.png     ← 正文或封面用 ![](./cover.png) / image: "./cover.png"
└── second-post.md
```

删除文章时记得连同它的资源一起删，否则构建会报 `Image file not found`。
