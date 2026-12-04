---
title: Markdown 扩展功能
published: 2024-05-01
updated: 2024-11-29
description: '了解 Fuwari 支持的那些 Markdown 扩展语法'
image: ''
tags: [演示, 示例, Markdown, Fuwari]
category: '示例'
draft: false 
---

## GitHub 仓库卡片
可以添加链接到 GitHub 仓库的动态卡片，页面加载时会从 GitHub API 拉取仓库信息。

::github{repo="Fabrizz/MMM-OnSpotify"}

用 `::github{repo="<owner>/<repo>"}` 即可创建 GitHub 仓库卡片。

```markdown
::github{repo="saicaca/fuwari"}
```

## 提示框（Admonitions）

支持以下几种提示框：`note` `tip` `important` `warning` `caution`

:::note
强调用户即使只是快速浏览也应该注意的信息。
:::

:::tip
帮助用户更顺利完成操作的补充信息。
:::

:::important
用户想要成功必须知道的关键信息。
:::

:::warning
由于存在潜在风险，需要用户立即关注的重要内容。
:::

:::caution
某个操作可能带来的负面后果。
:::

### 基本语法

```markdown
:::note
强调用户即使只是快速浏览也应该注意的信息。
:::

:::tip
帮助用户更顺利完成操作的补充信息。
:::
```

### 自定义标题

提示框的标题可以自定义。

:::note[我的自定义标题]
这是一个带自定义标题的提示框。
:::

```markdown
:::note[我的自定义标题]
这是一个带自定义标题的提示框。
:::
```

### GitHub 语法

> [!TIP]
> 也支持 [GitHub 的写法](https://github.com/orgs/community/discussions/16925)。

```
> [!NOTE]
> 也支持 GitHub 的写法。

> [!TIP]
> 也支持 GitHub 的写法。
```

### 折叠（Spoiler）

可以在文字中加入折叠内容，文字同样支持 **Markdown** 语法。

内容 :spoiler[被隐藏了 **嘿嘿**]！

```markdown
内容 :spoiler[被隐藏了 **嘿嘿**]！

```
