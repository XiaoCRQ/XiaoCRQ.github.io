# AGENTS.md

给在此仓库工作的 AI 助手的说明。

## 这是什么

基于 [Firefly](https://github.com/CuteLeaf/Firefly) 主题的 Astro 7 静态博客，部署在 GitHub Pages。

- 线上地址：https://xiaocrq.github.io/
- 仓库：`XiaoCRQ/XiaoCRQ.github.io`
- 这是**用户主页站**（仓库名等于 `<username>.github.io`），因此 `base` 必须是 `/`，不要改动。改了 `base` 会让图片、内链、Pagefind 索引全部 404。
- 2026-12 从 fuwari 迁移而来：旧代码在本地分支 `fuwari-backup`，旧主题文件备份在 `/home/XiaoCRQ/Work/Program/Project/Blog-fuwari-backup-*`。

## 环境

- Node ≥ 22.23.4（`package.json` 的 `engines`）。
- 包管理器**只能**用 pnpm：`preinstall` 有 `npx only-allow pnpm`，`packageManager` 锁 `pnpm@12.23.0`，`.npmrc` 开了 `manage-package-manager-versions`（本地 pnpm 9 会自动切到 12）。
- 国内装依赖慢时加镜像：`pnpm install --registry=https://registry.npmmirror.com`。
- 依赖已装在本地 `node_modules/`。

## 常用命令

```bash
pnpm dev        # 本地开发，http://localhost:4321
pnpm build      # 完整构建：GitHub 卡片 → LQIP → VNDB 封面 → astro build --force
                # → 精简 pio 资源 → 字体子集化 → 压缩内联脚本 → Pagefind 索引
pnpm preview    # 预览 dist/
pnpm check      # astro check 类型检查
pnpm new-post <文件名>   # 已废弃：往仓库写，会被 sync 当成「多余文件」删掉
```

改完必须跑一次 `pnpm build` 再交付——它同时验证 Astro 构建和 Pagefind 索引两步。

## 写文章流程（重要）

文章源目录是 `/home/XiaoCRQ/Work/Blog`（**不在本仓库里**）。**不要直接改 `src/content/posts/`**：`-p` 会把整个目录整体替换。

```bash
cd /home/XiaoCRQ/Work/Blog
./tool.sh -n 新文章名   # 建模板（published 用当前日期）
./tool.sh -p            # 用本目录内容整体替换仓库 posts（只复制，不提交）
./tool.sh -u            # 对比 posts 的 diff → pnpm build → commit → pull --rebase → push
./tool.sh -t            # 只打印将要用的 commit 信息，不构建/不提交/不推送
./tool.sh -d            # 在项目里启动 pnpm dev 预览（http://localhost:4321，Ctrl+C 退出）
```

- `-p` 用 `EXCLUDE=("tool.sh" ".example" "AGENTS.md")` 排除特殊文件，以 `.` 开头的路径也不参与；先校验每篇 `.md` 的 `title`/`published`；源目录为空而 posts 有文件时会中止（防误清空，`--allow-empty` 强制）；清空 posts 后全量复制，并把 `node_modules/.astro/data-store.json` 改名成 `.bak`（绕开 Astro 内容缓存坑）。
- `-u` 用 `git diff --cached --name-status` 分类，message 固定为 `chore(posts): 同步文章更新` + `新增: ...` / `修改: ...` / `删除: ...`，先打印到屏幕再提交；无变化就直说不用提交；构建失败不提交；提交后才 `git pull --rebase --autostash`，最后 push（`GIT_TERMINAL_PROMPT=1`，密码/口令终端输入）。
- 示例文章在 `/home/XiaoCRQ/Work/Blog/.example/`（目前是 Firefly 自带示例：guide、markdown-extended、mermaid、katex、加密文章等），不参与构建、不会上线。

## 关键文件

| 路径 | 作用 |
|---|---|
| `astro.config.mjs` | `site` 取 `siteConfig.site_url`；`base` 保持 `/`；`trailingSlash: "always"`（URL 一律带尾斜杠） |
| `src/config/siteConfig.ts` | 站点标题、副标题、`site_url`、描述、`SITE_LANG`、主题色、导航栏品牌、页面开关、文章分页/OG 等 |
| `src/config/profileConfig.ts` | 侧边栏头像、名字、签名、社交链接 |
| `src/config/navBarConfig.ts` | 导航栏菜单与搜索方式 |
| `src/config/backgroundWallpaper.ts` | 壁纸模式（当前 `none` 纯色）、横幅文字、背景视频 |
| `src/config/sidebarConfig.ts` | 左右侧边栏组件开关与顺序 |
| `src/config/musicConfig.ts` | 音乐播放器（当前导航栏/侧边栏/悬浮歌词全关） |
| `src/config/commentConfig.ts` | 评论系统（当前 `type: "none"`） |
| `src/config/galleryConfig.ts` | 相册；`src/content/dynamic/`、`src/content/projects/` 还留着 Firefly 示例内容，可按需清空 |
| `src/content.config.ts` | 集合 schema：posts 字段见下 |
| `src/content/posts/` | 文章，URL 是 `/posts/<目录>/<文件名>/`。仓库里由 `tool.sh` 同步，勿手改 |
| `src/content/spec/about.md` | About 页正文 |
| `src/assets/images/avatar.jpg` | 头像（构建时由 Astro 转 webp 优化） |
| `src/layouts/Layout.astro` | 全局布局；文件末尾是自定义鼠标光标（gsap + mouse-follower），只在 `hover: hover`、精细指针且非 `prefers-reduced-motion` 时启用 |
| `.github/workflows/deploy.yml` | 推送到 `main` 自动构建 + 部署到 Pages |

文章 frontmatter 字段（`src/content.config.ts`）：`title` `published` `updated` `description` `image` `tags` `category` `draft` `lang` `pinned` `author` `sourceLink` `licenseName` `licenseUrl` `comment` `password` `passwordHint` `series` `seriesOrder`。`draft: true` 的文章不会出现在构建产物里。

## 当前定制

- 标题 `XiaoCRQ`，副标题 `Code · Game · Linux`，`SITE_LANG = "zh_CN"`（界面中文）。
- 主题色 hue `250`（蓝），`defaultMode: "system"`。
- 壁纸 `mode: "fullscreen"`、`fullscreen.layout: "hero"`，背景视频 `public/assets/videos/wallpaper.mp4`（由 4K 原片压到 1080p，约 5.6 MB），静态壁纸是同目录第一帧 `src/assets/images/Wallpaper/wallpaper-first-frame.webp`；视频默认不自动播放，点导航栏播放按钮启动，循环播放。
- 首页横幅文字开启：标题 `Lovely XiaoCRQ`，副标题为 6 句英文开源名句，打字机循环；标题下方有 GitHub / Bilibili / RSS 链接。
- Bilibili 个人空间 `https://space.bilibili.com/449655435` 已加到侧边栏资料、首页横幅链接、About 页；导航栏「我的」也有追番页入口。
- 显示设置面板开启（导航栏调色板图标），只保留「外观」「壁纸」两个 tab，樱花特效关闭所以不显示「特效」tab。
- 功能页保留：归档、分类、标签、系列、动态、项目、相册、书签、B 站追番、关于；关闭友链、留言板、打赏、番组/VNDB/MAL。
- 评论关闭、音乐关闭、看板娘/樱花关闭。
- 导航栏：主页 / 文章（归档、分类、标签、系列）/ 我的（动态、项目、相册、书签、哔哩哔哩）/ 关于 / GitHub。
- 自定义鼠标光标缩放：默认 `0.2`、悬停 `0.3`、点击 `0.4`（`src/layouts/Layout.astro` 末尾）。
- 页脚保留 Firefly 主题署名（上游要求），不要删。

## 部署

- 推送 `main` → Actions 跑 pnpm 安装 + `pnpm build` → 上传 `dist/` → `actions/deploy-pages`。
- 也可以手动跑：GitHub → Actions → "Deploy to GitHub Pages" → Run workflow。
- **本机 SSH 对 GitHub 认证是失败的**（`git@github.com: Permission denied (publickey)`）。不要反复尝试 push，把命令交给用户执行：

  ```bash
  cd /home/XiaoCRQ/Work/Program/Project/Blog && git push origin main
  ```

- 迁移前的旧版本：本地分支 `fuwari-backup`；远程 `main_back` 是更早的旧 HTML 首页（只有 63 个文件的静态站，与当前代码无共同历史）。需要回滚：Pages 设置里把 Source 改回 `Deploy from a branch` 并选 `main_back`。

## 已知坑

- **本地删掉文章后，构建仍会生成旧文章页面并报 `Image file not found`**：Astro 内容缓存在 `node_modules/.astro/data-store.json`。清缓存：`mv node_modules/.astro /tmp/astro-cache-backup`，再重新 `pnpm build`。`tool.sh -p` 会自动处理。
- **CI 也要防旧缓存**：当前 `deploy.yml` 用 `pnpm install --no-frozen-lockfile` + 全新 runner，没有开 Astro 缓存；不要给 workflow 加 `node_modules/.astro` 缓存。
- **Pagefind 对 `zh-cn` 不做 stemming**：当前语言是 `zh_CN`，中文搜索是字面匹配，构建日志会出现 `Note: Pagefind doesn't support stemming for the language zh-cn.`，属正常现象。
- **中文/带点文件名会被 slug 化**：Astro glob loader 生成的 id 会去掉文件名里的点，例如 `1.集合.md` → `/posts/离散数学/1集合/`。新文章文件名建议英文小写 + 连字符；上线后不要改文件名。
- **禁用的页面仍会生成 404 跳转桩**：`src/pages/friends.astro` 等在 `siteConfig.pages.*` 为 false 时 `return Astro.redirect("/404/")`，dist 里仍有对应的 300 字节 HTML，属正常。
- **不要在 `markdown.css` 里 `@apply` `main.css` 定义的自定义类**：Tailwind 按文件独立处理，跨文件引用会**偶发**报 `The \`link\` class does not exist`。新增样式用等价工具类或直接写 CSS。
- `.gitignore` 已排除 `dist/`、`node_modules/`、`.astro/`、`.env`。不要把这些提交上去。
- 构建里 `npx tsx ...` 会打印 `npm warn Unknown project config "manage-package-manager-versions"`，只是 npm 的提示，无影响。
- 给用户的写作手册在 `usage.md`，改写作相关规则时两处一起更新。

## 协作偏好

用户是编程新手，中文交流。改配置时：先解释这一项是干什么的、有什么取舍，让用户选择后再动手；一次只推进一件事，改完报告验证结果（构建输出、线上状态）。

**不要擅自 commit**：除非用户在消息里明确要求提交，否则只改文件、构建、汇报，把改动留在工作区，由用户决定是否提交。
