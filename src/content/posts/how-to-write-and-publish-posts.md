---
title: "AstroPaper 写作与发布流程：Markdown 放哪、Git 推送后怎么上线"
description: "本站写文章的完整流程：src/content/posts 目录、frontmatter 字段、本地预览、git add/commit/push 三步发布，以及 GitHub Pages 自动更新的排错清单。"
pubDatetime: 2026-12-03T15:30:00+08:00
tags:
  - "博客"
  - "Astro"
  - "Markdown"
  - "Git"
  - "GitHub Pages"
---

> 本篇是给自己看的备忘：只记住「文件放哪个文件夹」和「发布时敲哪三行命令」就够了。

---

## 0. 一页速查

| 要做什么 | 在哪里 / 敲什么 |
| --- | --- |
| 写新文章 | 复制到 `src/content/posts/`，改成 `英文文件名.md` |
| 本地看效果 | `npm run dev`，浏览器开 `http://localhost:4321` |
| 发布上线 | `git add .` → `git commit -m "写了篇新文章"` → `git push` |
| 线上地址 | `https://ericsyy.github.io/posts/英文文件名/` |
| 没写完不想发布 | frontmatter 里加 `draft: true` |

```mermaid
flowchart LR
    A["复制 _template.md<br/>到 posts 目录"] --> B["改文件名 + 填 frontmatter + 写正文"]
    B --> C["npm run dev<br/>本地预览"]
    C --> D["git add . / commit / push"]
    D --> E["GitHub Actions 自动构建"]
    E --> F["ericsyy.github.io<br/>文章上线"]
```

---

## 一、文章放哪里

项目根目录：

```
D:\userfile\Desktop\astro博客\astro-paper-blog\
```

文章统一放在：

```
src\content\posts\
```

这个文件夹里：

- `switch-network-migration-and-interconnect.md` —— 已发布文章
- `_template.md` —— 我准备的空白模板，**下划线开头不会发布**，专门用来复制

**写新文章的正确姿势：复制 `_template.md`，粘贴到同一个文件夹，改个名字。**

文件名建议用英文、数字和横线，不要用中文：

```
k8s-pod-pending.md   →  https://ericsyy.github.io/posts/k8s-pod-pending/
```

文件名就是网址，尽量取概括内容、以后能搜到的名字。

---

## 二、frontmatter 怎么写

文件最开头两个 `---` 之间是文章信息，不能删：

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

字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | 是 | 标题写具体，设备 / 问题 / 动作都带上 |
| `description` | 是 | 一句话摘要，关键词写进来，搜索靠它 |
| `pubDatetime` | 是 | 发布时间，`+08:00` 是北京时间 |
| `tags` | 是 | 一行一个标签，用旧标签就能把同类文章串起来 |
| `draft: true` | 否 | 没写完就加，文章不会发布 |
| `modDatetime` | 否 | 修改时间，改过内容再补 |

---

## 三、正文怎么写

**不要在正文里写 `# 大标题`**，页面上方会自动显示 `title`。正文从 `##` 开始。

常用 Markdown：

````markdown
## 一、现象

描述问题。

## 二、处理步骤

```bash
kubectl describe pod xxx
```

## 三、结论
````

几个提醒：

- 代码块一定标语言：`bash`、`yaml`、`json`、`python`
- 流程图用 ` ```mermaid `，本站已支持，明暗主题都会自动适配
- 数学公式用 `$公式$` 或 `$$公式$$`
- 截图放到 `src/content/posts/images/`，正文写 `![说明](./images/截图.png)`

---

## 四、本地预览

在项目目录打开终端：

```
npm run dev
```

浏览器打开：

```
http://localhost:4321
```

保存 Markdown 文件后页面会自动刷新。确认排版没问题再发布。

---

## 五、推送到 Git 让网页生效

在项目目录的 PowerShell 里依次执行：

```
git add .
git commit -m "写了篇新文章"
git push
```

三行分别是什么意思：

- `git add .` —— 把改动的文件放进待提交清单
- `git commit -m "..."` —— 给这次改动起个名字，写清楚做了什么
- `git push` —— 推到 GitHub，触发网站更新

推送成功后，GitHub Actions 会自动构建，等一两分钟，`https://ericsyy.github.io/` 就能看到新文章。

---

## 六、发布失败怎么办

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `nothing to commit` | 没有实际改动，或新建的文件没保存 | 确认 `.md` 文件确实在 `src/content/posts/` |
| `git push` 报网络错误 | 执行环境连不上 GitHub | 换自己电脑的 PowerShell 再推一次 |
| 推送成功但网站没更新 | Actions 还在跑，或有缓存 | 等 1-2 分钟，或看仓库 Actions 页的构建状态 |
| 文章被跳过 | frontmatter 写了 `draft: true` | 删掉这一行再提交 |
| 构建报错 | frontmatter 少字段或格式错 | 对照 `_template.md` 检查 `title`/`description`/`pubDatetime`/`tags` |

---

## 七、不想敲命令的话

VS Code 也能完成同样的三步：

1. 左侧源代码管理图标（分支形状）
2. 改动文件前面点 `+`（相当于 `git add .`）
3. 上方输入框写提交信息，点勾（相当于 `git commit`）
4. 点右上角 `...` → `推送`（相当于 `git push`）

效果完全一样。

---

## 八、小结

记住这条链路就行：

```
复制模板 → 写 md → 本地预览 → git 三行命令 → 等自动部署
```

写文章只需要懂 Markdown；Git 那三步只是「把文件送到网上」的搬运动作。
