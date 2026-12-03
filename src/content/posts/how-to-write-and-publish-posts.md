---
title: "AstroPaper 写作与发布流程：Markdown 放哪、Git 推送后怎么上线"
description: "给自己看的备忘：文章放哪个文件夹、frontmatter 怎么写、本地怎么看、推完 Git 怎么上线。"
pubDatetime: 2026-12-03T15:30:00+08:00
modDatetime: 2026-12-03T20:33:00+08:00
tags:
  - "博客"
  - "Astro"
  - "Markdown"
  - "Git"
  - "GitHub Pages"
---

这篇是给我自己备忘的。哪天又忘了文章往哪放、推完怎么上线，翻到这里就行。不用记太多，记住那个文件夹和三行命令。

## 文章放哪儿

项目在：

```
D:\userfile\Desktop\astro博客\astro-paper-blog\
```

文章统一放：

```
src\content\posts\
```

这个文件夹里现在有 `switch-network-migration-and-interconnect.md` 这些已经发出去的，还有 `_template.md`。下划线开头那个是我留的空白模板，不会发布，专门用来复制。

写新文章就复制 `_template.md`，粘贴到同一个文件夹，改个名字。文件名用英文、数字和横线，别用中文。文件名就是网址：

```
k8s-pod-pending.md   →   https://blog.erics.pp.ua/posts/k8s-pod-pending/
```

取名字的时候想想以后怎么搜到它，别只写“排障记录”。

## 开头那几行不能删

文件最上面两个 `---` 之间的是文章信息，删了构建不过。照着模板填就行：

```markdown
---
title: "Pod 一直 Pending 的排查记录"
description: "K8s 调度失败，从 Events、资源配额到节点污点的定位过程"
pubDatetime: 2026-12-04T10:00:00+08:00
tags:
  - "k8s"
  - "排障"
---
```

`title` 写具体点，`description` 是一句话摘要，`pubDatetime` 里 `+08:00` 是北京时间，`tags` 一行一个。没写完就加 `draft: true`，文章不会发。改过内容再补 `modDatetime`。

## 正文怎么写

别在正文里写 `# 大标题`，页面上方已经显示 `title` 了，从 `##` 开始。

命令用代码块，标上语言，`bash`、`yaml`、`json` 都行。流程图用 `mermaid` 代码块，本站已支持，明暗主题会自己切。数学公式用 `$...$`。截图放 `src/content/posts/images/`，正文里写 `![说明](./images/截图.png)`。

## 先看一眼再发

项目目录里跑：

```
npm run dev
```

浏览器开 `http://localhost:4321`。保存 md 文件之后页面会自动刷新，排版看着顺眼了再发。

## 发布就三行

在项目目录的 PowerShell 里依次执行：

```
git add .
git commit -m "写了篇新文章"
git push
```

`git add .` 是把改动放进待提交清单，`git commit` 是给这次改动起个名字，`git push` 是推到 GitHub。推完 GitHub Actions 会自动构建，等一两分钟，`https://blog.erics.pp.ua/` 就能看到新文章。

有一点要记住：如果我在 GitHub 网页上改过东西，比如设置域名，本地推之前先跑一次 `git pull --rebase origin main`。网页上的改动会生成一笔新提交，直接推会被拒。也别用 `--force`，那会把网页上的改动覆盖掉。

## 偶尔会卡住的地方

最常见的是 `nothing to commit`——文件没保存，或者改的根本不是 `posts` 里的文件。推送报网络错，就换自己电脑的 PowerShell 再推一次。推完网站没动，多半是 Actions 还在跑，等一两分钟，或者去仓库 Actions 页看一眼。

文章没出来，先检查 frontmatter 有没有 `draft: true`。构建直接报错，基本是 `title` / `description` / `pubDatetime` / `tags` 少了一个，对着 `_template.md` 看一遍。

## 不想敲命令的话

VS Code 里也能点：左边那个分支图标，改动文件前面点 `+`，上面写一句提交信息，点勾，再点右上角 `...` → `推送`。跟上面三行是一回事。

写文章只要会 Markdown；Git 那三步只是把文件送上去。
