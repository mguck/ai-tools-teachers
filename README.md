# 部署指南 — EdTech Tools Data

这套文件是纯静态站，零构建。推送到 GitHub 后在 Cloudflare Pages 点几下即可上线。

---

## 发布前必须替换的占位符（重要）

先用编辑器全局搜索 `your-domain.com`、`your-profile`、`Your Name`、`[VERIFY`、`[Source` 并替换。清单：

| 文件 | 要替换的内容 |
|------|------------|
| 所有 `.html` | `your-domain.com` → 你的真实域名 |
| `index.html`, `ai-tools-...html`, `authors/editor.html` | `Your Name` → 你的真实署名 |
| `ai-tools-...html`, `authors/editor.html` | `your-profile` → 你的 LinkedIn 路径 |
| `ai-tools-...html` | `[VERIFY — insert figure]` → 你核查过的真实数字 |
| `ai-tools-...html` | `example.com/source` → 真实来源链接 |
| `ai-tools-...html` | `[Reviewer Name], [credential]` → 真实审核人和资历 |
| `contact.html` | `hello@your-domain.com` → 真实邮箱 |
| `robots.txt`, `sitemap.xml` | `your-domain.com` → 真实域名 |
| `ads.txt` | 拿到 AdSense ID 后再填，没拿到前保持原样 |

**不要跳过这步**——占位符上线等于告诉 Google 这是垃圾站。

---

## 部署步骤

### 第 1 步：建 GitHub 仓库并推送

```bash
# 进入 site 目录
cd /path/to/site

# 初始化仓库
git init
git add .
git commit -m "Initial site"

# 在 GitHub 网页上新建一个空仓库（例如 edtech-tools-data）
# 然后关联并推送（替换 YOUR_USERNAME）
git remote add origin https://github.com/YOUR_USERNAME/edtech-tools-data.git
git branch -M main
git push -u origin main
```

### 第 2 步：Cloudflare Pages 连接仓库

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 左侧菜单 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
3. 授权 Cloudflare 访问你的 GitHub，选中 `edtech-tools-data` 仓库
4. 构建设置（关键，照填）：
   - **Project name**：任意
   - **Production branch**：`main`
   - **Framework preset**：`None`
   - **Build command**：**留空**
   - **Build output directory**：`/`
   - **Root directory**：留空
5. 点 **Save and Deploy**，等构建完成
6. 得到 `https://edtech-tools-data.pages.dev` 临时地址，打开检查

### 第 3 步：绑定自定义域名

1. 项目页 → **Custom domains** → **Set up a custom domain**
2. 输入你的域名（如 `edtechtoolsdata.com`）
3. 按提示操作：
   - **域名在 Cloudflare**：自动配置，直接生效
   - **域名在其他注册商**：改 NS 到 Cloudflare 给的两组地址，等 DNS 生效（几分钟到几小时）
4. Cloudflare 自动签发免费 SSL，HTTPS 生效

### 第 4 步：上线后必做

- [ ] **验证 ads.txt**：`curl https://你的域名/ads.txt` 返回 200 且是纯文本
- [ ] **提交 Bing**（AI 站的主要流量来源）：[Bing Webmaster Tools](https://www.bing.com/webmasters) 添加站点并提交 sitemap
- [ ] **提交 Google**：[Google Search Console](https://search.google.com/search-console) 添加站点并提交 `sitemap.xml`
- [ ] **加外链触发点**：Quora 回答引用、相关论坛、目录站——否则就是"28 篇只收录 6 篇"的结局

---

## 日常更新流程

加一篇文章 = 新建一个 `.html` 文件，然后：

```bash
git add .
git commit -m "Add article: [标题]"
git push
```

Cloudflare 自动构建部署，几分钟后生效。免费额度 500 次构建/月，这个更新频率完全够用。

---

## 检查清单（上线前逐项确认）

- [ ] 所有占位符已替换为真实内容
- [ ] 每篇 money page 至少有一个 L3/L4 证据（真实截图/自测数字/数据集）
- [ ] 联盟披露在引言之后，不在页脚
- [ ] 作者署名是真人，链接到作者页 + LinkedIn
- [ ] Reviewer 行有真实姓名和资历
- [ ] 数字都链接到一手来源，无来源的标注 "Not publicly disclosed"
- [ ] Privacy / Terms / Contact 页可访问
- [ ] 移动端实测（按钮 ≥44px，加载 <2 秒）
- [ ] ads.txt 返回 200

---

## 免费额度参考（2026）

| 项目 | 免费额度 |
|------|---------|
| 静态请求 / 带宽 | 无限 |
| 构建次数 | 500/月 |
| 项目数 | 100/账户 |
| 自定义域名 | 100/项目 |
| 文件数 | 20,000/站 |
| 单文件大小 | 25 MiB |
| 商业使用（广告/联盟） | Pages 限制页未禁止 |

来源见部署流程说明。Cloudflare 现推荐新项目用 Workers + static assets，但 Pages 继续可用，静态流量两者都免费无限。
