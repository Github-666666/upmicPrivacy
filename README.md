# ADA 隐私政策 - 静态网页托管

本目录下的 4 个 HTML 文件是 ADA 隐私政策的**公网托管版**，用于满足 Google Play / App Store 商品详情页要求的「Privacy Policy URL」。

> **背景**：App 内嵌的隐私政策位于 `src/components/PrivacyAgreementModal/privacyHtml.js`，但商店审核员看不到 App 内的内容，只能访问 Console 后台填写的外部 URL。本目录的文件是把同一份政策"镜像"成静态网页，专供商店审核员访问。

---

## 文件清单

| 文件 | 用途 |
|---|---|
| `index.html` | **入口页**。打开后用 JavaScript 检测浏览器语言，自动重定向到对应语言版本；JS 禁用时提供 3 个语言手动入口；带 `?stay` 参数时不会跳转 |
| `en.html` | 英文版（Google 审核员默认看的） |
| `zh-CN.html` | 简体中文版 |
| `zh-TW.html` | 繁体中文版 |

每个语言版本顶部都有 sticky 的语言切换栏，三个语言互通。

## 内容来源

3 个语言版本的正文内容（章节结构、文案、数据列表、第三方服务表、联系方式等）**完全镜像**自项目内 `src/components/PrivacyAgreementModal/privacyHtml.js`。

> ⚠️ **同步规则**：以后任何对 App 内嵌隐私政策（`privacyHtml.js`）的实质性修改（数据类型、保留期限、第三方服务、联系方式等），**必须同步更新本目录的对应 HTML**，否则会出现「商店外链版本」与「App 内版本」内容不一致 → 商店审核可能要求整改。
>
> 推荐做法：每次改完 `privacyHtml.js` 后，把更新后的 `<body>` 部分同步覆盖到本目录对应文件的 `<div class="container">` 段落。

---

## 部署到 GitHub Pages（推荐：免费、海外可达、5 分钟搞定）

### 方案 A：单独建一个 GitHub 仓库托管（最简单）

1. 在 GitHub 上**新建一个 public 仓库**，比如 `ada-privacy`
2. 把本目录（`privacy-pages/`）里的 4 个 HTML 文件复制到该仓库根目录
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch` → Branch 选 `main` / `(root)` → Save
4. 等 1-2 分钟后访问：`https://<你的 GitHub 用户名>.github.io/ada-privacy/`
5. 验证三件事：
   - `https://<user>.github.io/ada-privacy/` 应该自动跳转到 `en.html`（如果浏览器语言是英文）
   - `https://<user>.github.io/ada-privacy/?stay` 应该停在入口页不跳转
   - `https://<user>.github.io/ada-privacy/en.html` 直达英文版
6. 把这个 URL 填到 **Google Play Console → 应用内容 → 隐私权政策** 字段（建议直接填 `https://<user>.github.io/ada-privacy/` 让审核员体验自动语言识别），保存并提交审核

### 方案 B：用本仓库的 `docs/` 目录托管

如果不想新建独立仓库，也可以：

1. 把本目录改名为 `docs/privacy/`（GitHub Pages 默认从 `docs/` 根目录托管）
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch` → Branch 选 `main` → Folder 选 `/docs`
3. 访问：`https://<user>.github.io/<repo-name>/privacy/`
4. 同样填到 Console

> ⚠️ 注意：方案 B 会把本主仓库变成有 GitHub Pages 部署的状态，所有 push 到 main 都会触发重新部署。如果对仓库公开性敏感，**强烈推荐方案 A**（独立仓库，更隔离）。

---

## 部署到 Cloudflare Pages（备选，更快、有 CDN）

1. 注册 Cloudflare（免费）→ Pages → Create a project → 关联同一个独立仓库 / 直接上传文件夹
2. Build command 留空、Output directory 填 `/`
3. 点 Deploy → 等 30 秒 → 拿到 `https://<project>.pages.dev` URL
4. 把 URL 填到 Console

---

## 提交后注意事项

- Google Play 重新审核一般 **1-3 天**，审核通过后正式版「无效」状态会变为「已通过」
- 审核期间不要再 push 新版 AAB，避免审核员上次跑到一半重置
- 审核员若再次拒绝，会在邮件里说明具体哪一段不合规，按邮件指引继续修

---

## 常见拒绝原因 self-check

| 项 | 检查方法 |
|---|---|
| URL 海外不可达 | https://check-host.net/check-http?host=YOUR_URL 选美国/德国/新加坡节点测 |
| 不是真正的隐私政策页面 | 浏览器无痕模式打开，看 `<title>` 和正文是不是「Privacy Policy / 隐私政策」 |
| 缺少英文版 | 必须有英文版（GitHub Pages 上 `en.html` 直接覆盖） |
| 数据条目和 Console「数据安全」表单不一致 | App 申请了 Calendar 权限就必须在政策里提 Calendar；删 / 加权限时同步更新政策 |
| 缺联系邮箱 / 邮箱失效 | 政策末尾的邮箱必须真实可达 |
| robots.txt 屏蔽爬虫 | GitHub Pages / Cloudflare Pages 默认无屏蔽，自建服务器需检查 |

---

## 内部维护

- 当前版本：v1.0
- 生效日期：2026-05-14
- 同步源：`src/components/PrivacyAgreementModal/privacyHtml.js`
- 修改本目录前请先同步 `privacyHtml.js`，确保「App 内」与「外网托管」两版完全一致
