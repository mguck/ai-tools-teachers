# EdTech Tools Data — 站点维护指南

教师资源站，纯静态 HTML + CSS，零构建。

- **线上地址**：https://ai.webtools3.com/
- **GitHub 仓库**：`mguck/ai-tools-teachers`（main 分支）
- **部署**：Cloudflare Pages，GitHub 源自动构建（已配置完成，无需手动操作）
- **本地预览**：`python3 -m http.server 8000`，然后打开 `http://localhost:8000`

---

## 站点结构（20 个页面）

```
/                                  首页（hero + 数据条 + 三大栏目 + 精选 + 最新文章）
/ai-tools/                         AI 工具栏目页
  /ai-tools-for-teachers-statistics.html   数据页（Gallup 采用率 + 定价 + 功能矩阵）
  /ai-tools/best-ai-tools-for-teachers.html  决策页（转化入口）
  /ai-tools/chatgpt-vs-gemini-for-teachers.html 对比页
/lesson-plans/                     教案模板栏目页
  /lesson-plans/5e-lesson-plan-template.html       5E 模板（可复制）
  /lesson-plans/differentiated-instruction-template.html  差异化教学模板
  /lesson-plans/unit-plan-template.html             UbD 单元计划模板
  /lesson-plans/daily-lesson-plan-template.html     一页纸每日计划模板
/education-data/                   教育信息栏目页
  /education-data/teacher-shortage-2026.html        教师短缺数据
  /education-data/student-teacher-ratio.html       师生比（50 州全表）
  /education-data/how-teachers-spend-time.html     教师时间分配 + AI 节省
/about.html  /methodology.html  /authors/editor.html  /contact.html
/privacy.html  /terms.html
/robots.txt  /sitemap.xml  /ads.txt  /style.css
```

**三大栏目定位**：
- **AI Tools** — 数据页 + 决策页，靠工具联盟转化（主要变现）
- **Lesson Plans** — 免费可复制模板，负责引流 + 建立信任 + 未来卖模板包
- **Education Data** — 真实数据页，负责被 Google/Bing 收录 + 被 AI 引用 + 拿外链

---

## 日常更新流程

### 加一篇新文章/模板

1. 复制同类页面作为起点（模板页复制 `lesson-plans/` 下的，数据页复制 `education-data/` 下的）
2. 改 `<title>`、`<meta description>`、JSON-LD、正文
3. 模板页要更新复制按钮的 `data-target` 和 `<pre id>` 保持一致
4. 在对应栏目页加一张 `.card`，在首页"From the library"区按需加卡片
5. 更新 `sitemap.xml`（加一条 `<url>`）
6. 推送：

```bash
git add .
git commit -m "Add: 页面标题"
git push
```

Cloudflare 自动构建，几分钟后生效。免费额度 500 次构建/月，完全够用。

### 发布前检查（每篇必过）

- [ ] 数字都链接到一手来源，无来源的写 "Not publicly disclosed"
- [ ] 披露段落（disclosure）在引言之后，不在页脚
- [ ] JSON-LD 的 headline/description 与页面一致
- [ ] 内部链接全部有效（用下面的校验脚本）
- [ ] 没有 `[VERIFY]`、`your-domain`、`Example Name` 等占位符
- [ ] 移动端实测（按钮 ≥44px）

一键校验：

```bash
python3 -c "
import os,re,glob,json
missing=[]
for f in glob.glob('**/*.html',recursive=True):
    s=open(f,encoding='utf-8').read()
    for link in re.findall(r'href=\"/([^\"#]*)\"',s):
        if link and not link.startswith('http') and not os.path.exists(link.split('?')[0] or 'index.html'):
            missing.append((f,link))
print('缺失链接:',missing if missing else '无')
"
```

---

## 内容标准（避免被判垃圾站）

1. **数据必须有源**：每个数字链接到 NCES / Gallup / LPI 等一手来源；查不到就写 "Not publicly disclosed"，绝不编造。
2. **框架要署名**：模板基于公认框架（5E→BSCS、UbD→ASCD、差异化→Tomlinson），页面里注明出处。
3. **人工核查**：AI 起草后逐条核对数字来源。Google 2026-10 更新要求发布前核查所有 AI 内容。
4. **署名统一**：编辑部署名，链接到作者页。 supplementation：长远看补一个真实可查的具名作者会明显加分。
5. **变现透明**：联盟披露在前，排名不受佣金影响（methodology 页已说明）。

---

## 上线后待办（增长）

- [ ] 提交 `https://ai.webtools3.com/sitemap.xml` 到 [Bing Webmaster Tools](https://www.bing.com/webmasters)（AI 内容站的主要流量来源）
- [ ] 提交到 [Google Search Console](https://search.google.com/search-console)
- [ ] 验证 `curl https://ai.webtools3.com/ads.txt` 返回 200 纯文本
- [ ] 拿到 AdSense ID 后填 `ads.txt`，再申请 AdSense
- [ ] 建 5–10 个外链触发点（Quora 引用、教育论坛、目录站）
- [ ] 持续加内容到 50–100 篇（当前 13 篇正文 + 7 篇支撑页）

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

⚠️ **安全提醒**：Cloudflare / GitHub 令牌曾以明文出现在对话中。部署完成后请去后台撤销并重新生成。
