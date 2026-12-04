---
title: 子目录文章示例
published: 2025-01-01
description: 放在 guide/ 目录下的一篇普通文章，用来演示子目录里的文章会生成什么地址。
tags: [示例, 目录结构]
category: 指南
draft: false
---

这篇文章的文件是 `src/content/posts/guide/subdir-basics.md`。

## 生成什么地址

| 文件路径 | 文章地址 |
|---|---|
| `src/content/posts/markdown.md` | `/posts/markdown/` |
| `src/content/posts/guide/index.md` | `/posts/guide/` |
| `src/content/posts/guide/subdir-basics.md` | `/posts/guide/subdir-basics/` |
| `src/content/posts/guide/nested/index.md` | `/posts/guide/nested/` |

规则很简单：**目录决定地址前缀，文件名（`index.md` 除外）决定最后一段**。想给文章分组，直接建子目录放进去即可，不需要任何额外配置。

## 关于 `index.md`

`index.md` 代表目录本身，和同目录下其他 `.md` 文件互不冲突。同一个目录里想放几篇就放几篇。

## 怎么访问

- 本地：`http://localhost:4321/posts/guide/subdir-basics/`
- 线上：`https://xiaocrq.github.io/posts/guide/subdir-basics/`

> 地址一律带尾斜杠（`trailingSlash: "always"`），少了尾斜杠会 404。
