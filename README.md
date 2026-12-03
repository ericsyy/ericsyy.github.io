# 技术手记

个人博客：技术笔记为主，也记录工具折腾、工作琐事和零散想法。基于 [AstroPaper](https://github.com/satnaing/astro-paper) 中文改造版，源码托管在 GitHub，使用 GitHub Actions 自动构建并部署到 GitHub Pages，可选通过 Cloudflare 代理加速。

- 当前地址：<https://blog.erics.pp.ua/>（原 <https://ericsyy.github.io/> 会自动跳转过来）
- 博客内的写作/发布备忘：`/posts/how-to-write-and-publish-posts/`

---

## 1. 写文章

文章全部放在：

```bash
src/content/posts/
```

复制 `_template.md`（下划线开头，不会发布），改成英文文件名，例如 `k8s-pod-pending.md`。文件名就是网址：`k8s-pod-pending.md` → `/posts/k8s-pod-pending/`。

开头必须写 frontmatter：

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

- `title`：把设备/问题/动作写进去，方便以后搜
- `description`：一句话摘要，关键词写进来，搜索靠它
- `pubDatetime`：北京时间用 `+08:00`
- `tags`：一行一个，复用旧标签才能点标签串起来
- 没写完就加 `draft: true`，不会发布
- 正文不要写 `# 大标题`，页面上方已自动显示；从 `##` 开始

截图放 `src/content/posts/images/`，正文写 `![说明](./images/截图.png)`。

---

## 2. 本地预览

```bash
npm install
npm run dev
```

打开 <http://localhost:4321>，保存文件后自动刷新。发布前可以先跑：

```bash
npm run build
npm run preview
```

---

## 3. 发布到线上

在项目根目录执行三行：

```bash
git add .
git commit -m "写了篇新文章"
git push
```

推送后 `.github/workflows/deploy.yml` 会自动构建并部署到 `gh-pages`。可以在仓库的 **Actions** 页看「Deploy to GitHub Pages」的运行状态，一两分钟后线上生效。

> 仓库 Settings → Pages → Build and deployment → Source 必须选 **GitHub Actions**。

---

## 4. 自定义域名 + Cloudflare 代理（可选）

**前提：必须有一个属于你自己的域名。** Cloudflare 不能直接代理 `ericsyy.github.io`，因为你并不拥有 `github.io` 这个域。本站已配置的子域名是 `blog.erics.pp.ua`，下面的示例都用它。

用子域名（如 `blog.erics.pp.ua`）配置最简单，也符合 GitHub Pages 官方要求。

### 4.1 先让 GitHub Pages 认下域名（灰云阶段）

1. 进 Cloudflare → DNS → Records，先添加一条 **DNS only（灰云）** 记录：

   | Type | Name | Content | Proxy status |
   | --- | --- | --- | --- |
   | CNAME | `blog` | `ericsyy.github.io` | DNS only（灰云） |

   > 根域（`erics.pp.ua`）则用 4 条 A 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`，同样先灰云。

2. 进 GitHub 仓库 → **Settings → Pages → Custom domain**，填 `blog.erics.pp.ua`，点 Save。保存后 GitHub 会自动在仓库根目录创建 `CNAME` 文件，内容就是该域名。
3. 等 DNS check 通过（可能几分钟到几十分钟），勾选 **Enforce HTTPS**。
4. 注意：本项目发布源是 GitHub Actions，按 GitHub 官方文档，部署时不需要依赖仓库里的 `CNAME` 文件；自定义域名以 Pages 设置里的值为准。GitHub 网页端生成 `CNAME` 属于正常现象，合并远端提交时不要删掉它。

### 4.2 再切到 Cloudflare 代理（小黄云）

1. 确认上面访问正常后，把 Cloudflare 里那条 CNAME/A 记录的 Proxy status 改成 **Proxied（橙云/小黄云）**。
2. Cloudflare → **SSL/TLS → Overview**，加密模式选 **Full (strict)**。
   - 如果源站证书还没签下来，先选 **Full** 过渡；
   - **不要用 Flexible**，GitHub Pages 端的 HTTPS 强制跳转会和它形成重定向循环。
3. Cloudflare → **SSL/TLS → Edge Certificates**，打开 **Always Use HTTPS** 和 **Automatic HTTPS Rewrites**。
4. 修改 `astro-paper.config.ts` 的站点地址，让 sitemap、RSS、canonical 都指向新域名：

   ```ts
   url: "https://blog.erics.pp.ua/",
   ```

   然后 `git add . && git commit -m "更换自定义域名" && git push`。

5. 验证：

   ```bash
   dig blog.erics.pp.ua +short
   curl -I https://blog.erics.pp.ua/
   ```

   切橙云后 DNS 会返回 Cloudflare 的 Anycast IP，这是正常的；浏览器看到的是 Cloudflare 边缘证书，回源这一段由 Cloudflare 走 HTTPS 到 GitHub Pages。

```mermaid
flowchart LR
    A[访客] -->|HTTPS| B[Cloudflare 边缘]
    B -->|HTTPS Full/strict| C[GitHub Pages]
    C --> D[Actions 生成的静态文件]
```

常见故障：

| 现象 | 处理 |
| --- | --- |
| GitHub 一直提示 DNS check 失败 | 先把记录切回灰云，确认 CNAME 值是 `ericsyy.github.io`（不要带仓库名） |
| 525 / SSL 握手失败 | 从 Full (strict) 临时改回 Full，等 GitHub 证书签发后再切回 |
| 重定向次数过多 | 检查是否用了 Flexible；改成 Full 或 Full (strict) |
| 换了域名但 sitemap/RSS 还是 github.io | 改 `astro-paper.config.ts` 的 `site.url` 并重新推送 |

---

## 5. 项目结构

```bash
/
├── .github/workflows/deploy.yml  # 推送后自动构建部署到 Pages
├── public/
│   ├── .nojekyll                 # 避免 _astro 被 Jekyll 忽略
│   ├── favicon.svg
│   └── default-og.jpg
├── src/
│   ├── content/
│   │   ├── pages/about.md        # 关于页
│   │   └── posts/                # 所有文章（.md）
│   ├── custom/                   # Head / BodyEnd / PostEnd 等注入点
│   ├── i18n/lang/zh-CN.ts        # 中文语言包
│   ├── styles/
│   └── ...
├── astro-paper.config.ts         # 站点名、描述、社交链接、site.url
└── astro.config.ts               # Astro 构建配置
```

功能：中文 i18n、深色模式、Pagefind 搜索、标签页、归档页、文章目录、Shiki 代码高亮、KaTeX 数学公式、Mermaid 图表、Sitemap、RSS。

---

## 6. 常用命令

| 命令 | 作用 |
| --- | --- |
| `npm install` | 安装依赖 |
| `npm run dev` | 本地预览，`localhost:4321` |
| `npm run build` | 类型检查 + 构建 + Pagefind 索引 |
| `npm run preview` | 本地预览构建产物 |
| `git status -sb` | 看本地和远端的差异 |
| `git push` | 推送文章，触发自动部署 |

---

## 7. 来源与许可

主题基于 [AstroPaper](https://github.com/satnaing/astro-paper)（MIT License，© Sat Naing），已做中文化、GitHub Pages 部署、公式/图表/暗色适配等改造。
