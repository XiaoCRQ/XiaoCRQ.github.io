---
title: 同一目录的第二篇文章
published: 2025-01-03
description: 和 nested/index.md 放在同一个目录，演示一个子目录里可以有多篇文章。
tags: [示例, 目录结构]
category: 指南
draft: false
---

文件位置：`src/content/posts/guide/nested/second-post.md`，地址是 `/posts/guide/nested/second-post/`。

和它同级的 `index.md` 占用的是 `/posts/guide/nested/`，两者互不影响。

## 小结

- 新建子目录 = 新的地址前缀，不需要配置
- `index.md` = 目录首页
- 其他 `xxx.md` = `/目录/xxx/`
- 图片可以和 markdown 放同一目录，用相对路径引用

试试在 `src/content/posts/` 下新建一个目录，放一篇 `.md` 进去，`pnpm dev` 就能看到它出现在文章列表里。
