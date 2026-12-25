# Victor Travel — 项目备忘录

`https://travel.victor42.work/`

## 1. 硬约束（违反前必读）

1. **`guides/*.md` 是行程事实的唯一源头**。`data.json` 只附加 md 里没有的门户字段（slug/emoji/英译/summary/互链/排序），**无权覆盖**正文事实。生成脚本检测到 data.json 写入 `title.zh` / `duration.zh` 会直接报错退出。
2. **脱敏规则不可松动**：发布前按脱敏规范处理——具体酒店名脱为城市/区域级，行程日写为 `xx日`（月保留）；住宿仅到城市/区域级时星期可保留；飞书行李清单模板链接为例内保留项。
   - **data.json 顶层是 `{"guides": [...]}`（dict 包 list）**，不是裸数组——脚本操作条目要取 `d['guides']` 再 append（2026-11-01 实测，裸 list 假设直接崩）。
3. **餐行格式以攻略真相源为准**：度假篇与 `templates/vacation.md` 一致——一块加粗（`**午餐：…\n晚餐：…**`，或单行 `**晚餐：…**`）。门户解析适配源格式，不为渲染改 md。游览加粗行为 `**景点：…**`。解析器另兼容旧式 `**午餐：** 内容`（标签单独加粗）。
4. **guide 内禁止出现**：YAML frontmatter、游记/相册外链、内嵌图片。互链只放在 data.json，由页面渲染成卡片。
5. **中文标题取自文件名**（去 `.md`），中文「几天几晚」从正文解析 `（N天N晚）`——这两个字段 data.json 写了就是违规。
6. 改中文稿后必须同步更新对应 `guides/en/<slug>.md`，无自动同步机制。

## 2. 日常维护（最高频操作）

### 改一篇 / 新增一篇

1. 编辑或新增 `guides/<中文名>.md`；同步维护 `guides/en/<slug>.md`
2. 在 `data.json` 补/改对应条目（`file` 对上文件名；只写附加字段）
3. `python3 scripts/generate_site.py`
4. 本地预览：`python3 -m http.server 8765`

### Guide 正文版式

- **中文**（`guides/*.md`）：`## 行程`、`**时间：**`、`### Dn`、任务列表等固定结构。天编号严格 `D\d+`（渲染器按此正则匹配，其他写法静默丢弃）；`D0` = 抵达夜（晚间抵达不安排游玩，不计游玩日），游玩日从 D1 起
- **游览加粗行**：`**景点：A(xh) - B(yh)**`（整行一块加粗）
- **度假餐行**：与 `templates/vacation.md` 同形——`**午餐：…\n晚餐：…**`（一块加粗、行间可硬换行）；仅一餐时 `**晚餐：…**` / `**午餐：…**`
- **检查清单**：`行李清单可使用[Excel表格](https://my.feishu.cn/wiki/R7EAwcYX1ikNlukteCdcVhdinhb?from=from_copylink)管理。`
- **英文**（`guides/en/<slug>.md`）：与中文版同结构、同事实，标签英文化（见 `scripts/guide_i18n.py`）
  - 常用标签：`## Itinerary`、`## Checklist`、`## Tips`、`## POI Shortlist`、`## References`；`**Dates:**`；`Intercity transport:` / `Local transport:` / `Transport:` / `Accommodation:`；`**Sights:**`；度假餐行 `**Lunch: …\nDinner: …**`（同中文一块加粗）
  - 检查清单：`Manage your packing list with an [Excel spreadsheet](…).`
- **页面呈现**：餐行与景点行同为黑色加粗（`.day-spots`）；HTML/Word 由 `guide_render.py` / `guide_docx.py` 结构化产出

## 3. 构建与依赖

```bash
python3 scripts/generate_site.py   # 站点生成（必跑）
python3 -m http.server 8765        # 本地预览
```

静态资源引用带 `?v=` 版本号，版本号为 `assets/` 下 css/js 内容的哈希，生成时自动计算——资源改动后缓存自动失效，无需手动维护版本号。

**部署链路（重要）**：`git push main` → **GitHub Pages**（仓库 agent-vik/victor-travel，build_type=legacy，CNAME=travel.victor42.work）→ Cloudflare DNS 橙云代理对外提供 HTTPS。**没有 CF Pages**——门户站与 CF 的关系仅是 DNS/CDN 代理层。仓库根的 `.nojekyll` 必须保留：无它时 legacy Jekyll 构建会对纯静态站间歇性报 "Page build failed"（2026-10-08 晚 7 连败实测），加 `.nojekyll` 后走纯文件发布，稳定且更快。

**改动「不生效」排查分层**：① 浏览器缓存（持有旧 index.html/css，普通刷新未必换）→ ② GH Pages 构建（push 后 1-3 分钟，构建历史查 `api.github.com/repos/agent-vik/victor-travel/pages/builds`）→ ③ GH CDN 缓存（HTML `max-age=600`，验证时 URL 加随机 query 绕过）。验证线上改动 rg 完整规则串，勿用短数字（会误命中相似透明度值）。构建失败诊断用 `x-github-request-id` 响应头识别 GH 来源——CF 代理不改变响应头里的 GH 指纹。

依赖见 `requirements.txt`：`python-docx`（Word 生成）、`markdown`（正文渲染）等。

## 3.5 SEO 现状与策略

**英文可爬策略：方案 A**——同一 URL 双份 body（`data-lang`/`hidden`），爬虫默认只索引中文；英文仅作为页面内切换的 UX。hreflang 三个变体（zh-CN / en / x-default）均指向同一 URL。**不做独立英文 URL**，除非明确要冲英文流量（那需要重构生成器、sitemap、hreflang）。

已落地的 SEO 措施（全部由 `generate_site.py` 生成，改这里不改产物）：

| 措施 | 首页 | 详情页 |
|------|------|--------|
| title / description / canonical | ✅ 差异化 | ✅ 差异化（用 summary） |
| hreflang（zh-CN/en/x-default） | ✅ | ✅ |
| OG / Twitter Card（`summary_large_image`） | ✅ 站点默认图 | ✅ 站点默认图 |
| JSON-LD | `CollectionPage` + `WebSite` | `Article` + `BreadcrumbList` |
| GA4 | ✅（`assets/analytics.js`，`defer` 异步加载、仅生产域名触发） | ✅ |
| sitemap.xml | ✅ 含首页与全部攻略 URL + lastmod | ✅ |
| robots.txt | ✅ Allow + Sitemap 行 | — |
| `html lang="zh-CN"` | ✅ | ✅ |

**明确不做**：不为 SEO 把飞书字样写回攻略；不把 docx 放进 sitemap；不伪造英文 hreflang 指向不存在的 URL。

生成产物：`index.html`、`sitemap.xml`、`trip/{slug}/`（详情页 + `{slug}.docx` / `{slug}_en.docx`，单篇 Word 末尾带浅灰细分隔线与整站链接 `https://travel.victor42.work/`）。详情页自上而下：标题摘要天数 → 互链卡片（博客单张头图 / 相册前 5 张等宽 5 列，均通过 `cdn.victor42.work` Cloudflare Image Transformations 复用与相册站一致的 `width=640,quality=82,format=auto,onerror=redirect` 缩略图，首屏直载并在 `<head>` 预连接 CDN）→ 结构化正文（中英 `data-lang` 切换）→ Word 下载 → 引流至博客《手把手教你制作旅行攻略》（中 `post/3642/` / 英 `post-en/3642/`，随页面语种切换）。

首页在卡片网格之后另有「空白攻略模板」区块（链接随页面语种切换）：游览版 / 度假版各提供 Word 与 Markdown 两种下载。模板是静态资源，不进 `data.json`、不当成攻略篇目；源与发布物同在 `templates/`（英文版在 `templates/en/`），md 即源即发布，docx 由生成器在构建时产出到同目录（空白模板不附带站点链接）。

## 4. 架构参考（低频）

### 数据流与字段归属

```
guides/*.md       ──────────────┐
guides/en/*.md    ─────────────┼── generate_site.py → 静态页 + Word（中/英）
data/data.json    ─────────────┘
```

| 字段 | 来源 |
|------|------|
| 中文标题 / 天数 | guide 文件名 / 正文解析（data.json 禁写） |
| 中/英文正文 | `guides/<中文名>.md` / `guides/en/<slug>.md` |
| `slug` / `emoji` / `updated` / `title.en` / `duration.en` / `summary.{zh,en}` / `album` / `blog` | data.json |
| 博客头图 / 相册缩略图 | `data/covers-cache.json` / `data/album-thumbs-cache.json`（生成时由 `fetch_covers.py` 更新） |

### 目录

```
victor-travel/
├── guides/*.md             # 中文攻略正文（发布源头）
├── guides/en/<slug>.md     # 英文攻略正文（与 slug 对齐）
├── data/
│   ├── data.json               # 附加元数据（人工维护）
│   ├── covers-cache.json       # 博客头图外链缓存（生成时更新）
│   └── album-thumbs-cache.json # 相册五列缩略图外链缓存（生成时更新）
├── templates/              # 空白攻略模板（游览/度假 × 中英；en/ 子目录同 guides/en/ 约定；md 即发布物，docx 构建时生成）
├── trip/{slug}/            # 详情页 + Word（生成物）
├── index.html, sitemap.xml # 首页与站点地图（生成物）
├── assets/                 # 样式与脚本
├── scripts/
│   ├── generate_site.py    # 站点生成（必跑）
│   ├── guide_i18n.py       # 中英区块名与 UI 标签
│   ├── guide_render.py     # 结构化行程 HTML 渲染（含度假餐行块解析）
│   ├── guide_docx.py       # 结构化行程 Word 渲染
│   └── fetch_covers.py     # 解析 blog/album 外链图
└── notes.md
```

`fetch_covers.py` 在生成时访问 data.json 中的 `blog` / `album` URL：博客取单张头图（优先 `og:image`，否则首张 `cdn.victor42.work` 图）；相册取前 5 张不重复 CDN 图。无图时卡片退回纯文字（标签 + URL）。
