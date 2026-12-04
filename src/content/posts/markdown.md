---
title: Markdown 示例
published: 2023-10-01
description: 一个简单的 Markdown 博客文章示例。
tags: [Markdown, 博客, 示例]
category: 示例
draft: false
---

# 一级标题

段落之间用空行分隔。

第二段。_斜体_、**粗体**、`等宽字体`。无序列表
长这样：

- 这一项
- 那一项
- 另一项

注意——不考虑星号的话——正文内容
从第 4 列开始。

> 引用块
> 是这样写的。
>
> 如果愿意，引用可以
> 跨多个段落。

用 3 个连字符表示破折号，用 2 个连字符表示范围（例如「都写在
第 12--14 章」）。三个点 ... 会转换成省略号。
支持 Unicode。☺

## 二级标题

下面是一个有序列表：

1. 第一项
2. 第二项
3. 第三项

再次注意，正文从第 4 列开始（距左侧 4 个字符）。
下面是一段代码示例：

    # 让我再强调一遍……
    for i in 1 .. 10 { do-something(i) }

你大概猜到了，这里缩进了 4 个空格。顺便说一句，除了缩进，
也可以使用围栏代码块：

```
define foobar() {
    print "欢迎来到 Flavor 之乡！";
}
```

（这样更方便复制粘贴。）还可以给围栏代码块标注语言，
让 Pandoc 做语法高亮：

```python
import time
# 快，数到十！
for i in range(10):
    # （但别 *太* 快）
    time.sleep(0.5)
    print i
```

### 三级标题

现在来看嵌套列表：

1. 首先，准备这些食材：

    - 胡萝卜
    - 芹菜
    - 小扁豆

2. 烧一锅水。

3. 把所有东西倒进锅里，然后执行
   下面的步骤：

        find wooden spoon
        uncover pot
        stir
        cover pot
        balance wooden spoon precariously on pot handle
        wait 10 minutes
        goto first step (or shut off burner when done)

    别碰木勺，否则它会掉。

再次注意，文本始终对齐在 4 个空格缩进处（包括
接着上面第 3 项的那最后一行）。

这是一个[网站链接](http://foo.bar)、一个[本地
文档](local-doc.html)，以及指向[当前文档某个
小节](#二级标题)的链接。这里还有一个脚注 [^1]。

[^1]: 脚注内容写在这里。

表格可以长这样：

size material color

---

9 leather brown
10 hemp canvas natural
11 glass transparent

Table: 鞋子、尺码以及它们的材质

（上面这段是表格标题。）Pandoc 也支持
多行表格：

---

keyword text

---

red Sunsets, apples, and
other red or reddish
things.

green Leaves, grass, frogs
and other things it's
not easy being.

---

下面是一条水平分隔线。

---

这是一个定义列表：

apples
: 适合做苹果酱。
oranges
: 柑橘类！
tomatoes
: tomatoe 里没有「e」。

同样，文本缩进 4 个空格。（在每个术语和定义之间加一个空行，
可以让排版更宽松。）

这是一个「行块」：

| 第一行
| 第二行
| 第三行

图片可以这样指定：

[//]: # (![example image]&#40;./demo-banner.png "An exemplary image"&#41;)

行内数学公式这样写：$\omega = d\phi / dt$。独立公式
应该单独占一行，并用双美元符号包裹：

$$I = \int \rho R^{2} dV$$

$$
\begin{equation*}
\pi
=3.1415926535
 \;8979323846\;2643383279\;5028841971\;6939937510\;5820974944
 \;5923078164\;0628620899\;8628034825\;3421170679\;\ldots
\end{equation*}
$$

另外，任何标点字符都可以用反斜杠转义，让它们按字面显示，
例如：\`foo\`、\*bar\* 等。
