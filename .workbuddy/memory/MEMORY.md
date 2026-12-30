# 天宜机械独立站 — 长期项目备忘

## 项目背景
- 站点：Tianyi Machinery 独立站（散料输送设备 B2B 出口），部署于 Cloudflare Pages，GitHub Desktop 推送。
- 主域：www.tianyimachine.com；apex（tianyimachine.com）DNS 已指向 Cloudflare（A/AAAA 解析到 Cloudflare anycast IP），但 **apex 尚未作为自定义域绑定到 Cloudflare Pages 项目**。因此直接访问裸域会报 Cloudflare 522（Cloudflare 收到请求但不知道交给哪个 Pages 项目/源站响应），`_redirects` 中的 apex→www 301 规则尚未生效。修复方法：在 Cloudflare Pages 项目后台把 `tianyimachine.com` 也加为 Custom Domain，随后 Cloudflare 会自动配好 DNS，裸域即可进入 Pages 并由 `_redirects` 跳转到 www。
- 已接入：GA4（G-Z39HGKTTPV）、Google Search Console、Bing Webmaster、Yandex Webmaster（meta 验证 25835e1a228a8afb）。
- 站点为手写的静态多页 HTML（index / products/* / projects / blog / blog/* / factory 等），EN 根站 + /ru/ 镜像，全站 HTML 约 95–100 页。

## 用户目标 / 方向
- **俄语版本站点（/ru/ 子目录）**：让俄语客户在 Yandex 用俄语搜到网站。用户提出后已完成 pilot 实施。
  - 已建页面（共 17 页）：ru/index.html、11 个产品页（belt/chain/bucket/screw/apron/dust-collector/feeding-equipment/crushing-equipment/screening-equipment/valves/parts）、ru/contact.html、ru/blog.html、ru/projects.html、ru/factory.html、ru/certifications.html。
  - 每页：lang="ru" + 俄语 title/description/keywords/og:locale ru_RU + hreflang ru/en/x-default 互链 + 独立 canonical + GA4 + "EN" 切换。
  - 英文对应页（index + 11 产品 + blog + projects，共 14 页）已加 hreflang ru 互链 + "RU" 切换。
  - sitemap-ru.xml（17 条 RU URL，含 xhtml:link 互链），robots.txt 已引用；待用户提交 Yandex/Google。
  - 全站完全双语：17 个英文页（含 factory/certifications）与 17 个 RU 页语言切换对称，RU 站内链接均指向 /ru/*。
  - 注意：英文站无独立 contact.html（联系方式为 index.html#contact 锚点），故 ru/contact.html 的英文互链与 sitemap 均指向首页 /（而非 /contact.html）。其余 RU 页英文互链均指向对应英文页。

## 常用技术约定
- Cloudflare Pages 区分文件名大小写（Linux）→ 引用与文件名必须完全一致（曾因 main.JPG vs main.jpg 裂图）。
- 图片处理：Pillow 缩放至 max 1400px，JPG q85 / WebP q82；中文/空格文件名需重命名为 ASCII。
- 中文路径用 PowerShell 操作；rm/中文路径在 bash(MSYS) 易出编码/segfault 问题。
- git 在 Windows 默认大小写不敏感：`git rm --cached old.JPG` + `git add new.jpg` 才能正确暂存重命名。
- 推送必须用户手动在 GitHub Desktop 执行；我本地改完会给出 Summary 文案。

## GEO 产品页模板（已完成全部 11 EN + 11 RU）
- 全部产品页已落地 GEO 三件套：① 参数表（已有 `.spec-table` 真实 HTML 表）；② FAQ 区块 + FAQPage JSON-LD（每页 5 条，文字与 schema 逐字一致）；③ Product schema 加 `additionalProperty`（关键规格机器可读）。
- 复用脚本/技能：`.workbuddy/skills/tianyi-geo-product-template/`（SKILL.md + scripts/apply_geo_template.py），新增产品时编辑 CONFIG 重跑即可，脚本内置校验（JSON-LD 合法、FAQ 数==可见数）。
- GEO 第 2、3 项已完成（2026-09-02）：① 选型指南长文 `blog/bulk-material-handling-equipment-selection-guide.html`（EN+RU），含 Article+FAQPage schema、TOC、内链、hero 图（ImageGen 生成），已加 blog.html/ru/blog.html 卡片与两个 sitemap；② 全站 58 个 HTML 页注入 Organization schema（各 1 个，index.html 原本已有，其余 56 页脚本注入于 `</head>` 前）；③ 根目录 `llms.txt`（AI 版 robots.txt，列产品/案例/博客/公司链接 + /ru/ 镜像说明）。
- 复用脚本/技能已扩充：`.workbuddy/skills/tianyi-geo-product-template/`（apply_geo_template.py + inject_org_schema.py + SKILL.md 已记录完整 GEO 流程）。
- RU 全站链接对称性已修复（2026-09-01）：曾发现 RU 页面顶部下拉/页脚/正文里 dust-collector/feeding/crushing/screening/valves/parts + projects/blog 仍指向英文 `/products/*.html`、`/projects.html`、`/blog.html`、`/blog/...`，已全部改为 `/ru/...`；校验后 RU 站 0 处残留英文内部链接。

## 行业长文博客矩阵（EN + RU 双语）
- 除通用选型指南外，已建成"行业 / 项目案例"系列长文，每篇均为 EN + RU 双语、4 个 JSON-LD（Article / Organization / BreadcrumbList / FAQPage）、5 条 FAQ 且与 schema 逐字一致、TOC、内链、CTA、related-posts：
  - `blog/coal-fired-power-plant-conveying-equipment-selection.html` — 火电厂（燃煤）输送设备选型（2026-09-09）
  - `blog/alumina-conveying-system-indonesia.html` — 印尼氧化铝项目输送系统：氧化铝储运 + 石灰乳制备 + 燃气站输煤（2026-09-21）
  - `blog/eurochem-kazakhstan-fertilizer-conveying-system.html` — EuroChem 哈萨克斯坦（Zhambyl 州 Sarysu 区 Karatau 磷矿）化肥综合体输送系统：倾斜封闭皮带廊 + 转运塔 + 除尘 + 寒冷大陆性气候设计（2026-09-27）
  - `blog/wet-pulp-storage-conveying-system.html` — 某大型制浆造纸企业提质升级项目湿浆库输送系统：高湿黏性纤维浆 — 倾斜人字齿皮带 + 犁式/刮板卸料器 + 移动卸料车 + 多路分料溜槽 + 陡峭低摩擦衬里溜槽 + 皮带清扫 + 排水防腐 + 带料运行调试（2026-10-13）。**客户名已按用户要求隐去**（正文统一称 "a large pulp and paper enterprise in China" / "某大型制浆造纸企业"，slug/标题/FAQ/图片均不含客户公司名）。
  - `blog/belt-conveyor-installation-commissioning-manual.html` — 带式输送机安装与调试技术手册（EN+RU，2026-10-27）：以公司《带式输送机安装指导说明书》PPTX（33 页）为权威技术源，覆盖安装顺序、机架直线度公差、驱动/滚筒、托辊、张紧、空运转与分级负载试车、交付后一年维护计划。归入 Maintenance Guides 网格（与既有 belt-conveyor-installation-guide「Practical Checklist」并列）。属通用技术指南，Tianyi 品牌署名正常，无需隐去客户名。
  - `blog/en-masse-conveyor-installation-commissioning-manual.html` — 埋刮板输送机（en-masse / 埋刮板链式）安装与调试技术手册（EN+RU，2026-11-02）：以公司《埋刮板输送机培训指导说明书》PPTX（26 页）为权威技术源，覆盖安装顺序、纵/横向中心线公差（±3/±2mm）、支架公差、机槽对称度与直线度（≤30m 5mm / >30m 8mm）、刮板链条方向/侧间隙/张紧（未用行程≥1/2）、进料口与盖板、驱动装置、安全保护、空车 2h / 负载 8h 试车、润滑表与故障排除。归入 Maintenance Guides 网格（与带式输送机安装手册并列）。属通用技术指南，无需隐去客户名。
  - `blog/chain-bucket-conveyor-installation-maintenance-guide.html` — 链斗输送机（DS 链斗式）安装与维护技术指南（EN+RU，2026-11-13）：以公司《链斗输送机培训指导说明书》PPTX（13 页）为技术源，覆盖工作原理、五大总成（YE4+ZSY 传动 / 双列套筒滚子链+斗子 / 头部 ZG310-570 头轮 / 尾部螺旋弹簧张紧 / 中间段轨道与压轨）、经纬仪放线与每 10 m 标记、头尾找正（水平 0.3/1000、垂直 1/1000）、支撑/轨道公差（支架 1 mm、轨道直线度 0.5/1000 且 ≤3 mm、轨距 ±1 mm）、运行部分两种装机法与链条张紧（尾部轻微悬垂为适度、未用行程≥1/2）、空载 8h（轴承≤30℃/减速机≤45℃）、负载 8h（轴承≤40℃、2–3 次非正常停车验逆止器）、润滑表、电气过载保护曲线、易损件（22224/22219、SDB80.2-3/SDB80.3-2、齿块磨损>6mm）。归入 Maintenance Guides 网格。
  - `blog/tianyi-safety-emergency-drill.html` — 生产安全事故应急演练（公司新闻，EN+RU，2026-11-23）：来源为用户公众号文案（无 PPTX），8 个 H2 + FAQ×5 + 5 张现场图（main/rescue/response/firstaid/group）。内容：四项演练重点、行车遥控器被外来送货人员擅自操作致伤情景、三级响应 + 《应急预案启动通知书》、总指挥 + 8 个工作组（表格）、断电挂牌/封存遥控器/稳固悬空吊物、止血包扎骨折固定与 120 交接（RU 版紧急电话写 103）、演练验证与整改（遥控器上锁、入厂授权检查）。归入 Company News / Новости компании 网格顶部。
  - `blog/sanfeng-baiguoyuan-wte-conveying-system.html` — 重庆三峰百果园（重庆市第三垃圾焚烧发电厂）输送系统项目案例（EN+RU，2026-12-18）：9 个 H2 + FAQ×5 + 4 张现场图（main/drive/interior/overview）。公开事实已由三峰环境集团与江津区政府核实：江津区西湖镇、4500 t/d、6×750 t/d 焚烧线、3×35 MW 机组、全球一次性投产最大垃圾焚烧厂之一；天宜供应物料输送环节的输送系统。用户未提供设备型号/单机能力/具体物料流向，正文明确不擅自将图中设备归入垃圾给料、飞灰或炉灰系统，并附官方来源。归入 Industry Insights / Отраслевые обзоры 顶部。
  - `blog/mining-belt-conveyor-transfer-point-blockage.html` — 选矿厂皮带机转运点反复堵料诊断与改造指南（EN+RU，2026-12-24）：9 个 H2 + FAQ×5 + 3 张现场图（main/outdoor/integration）。核心观点是堵料为系统症状，区分峰值流量、流道几何、物料行为、部件磨损、控制顺序五类原因；含症状—机理—首查项诊断表、改造优先级和维护监控清单，强调不可靠提速或违规清堵。归入 Industry Insights / Отраслевые обзоры 顶部。
  - `blog/bucket-elevator-chain-break-warning-signs.html` — 斗提机断链前 4 个征兆巡检指南（EN+RU，2026-12-25）：以公司《斗式提升机培训指导说明书》PPTX（20 页）为技术源，4 大征兆为尾座张紧行程接近滑轨红线/两侧不一致、双链不同步与料斗歪斜刮擦、链板伸长 1–2 mm / 滚子磨损 / 料斗螺栓松动、下部积塞与喂料不均；含四征兆速查表、立即停机红线、整条成套更换禁新旧混用原则、安装公差与试车预防。9 个 H2 + FAQ×5 + 3 图（tower/silo/smelter），归入 Maintenance Guides / Руководства по обслуживанию 顶部。
  - `blog/belt-conveyor-mistracking-check-three-areas-first.html` — 皮带跑偏别只调滚筒先看 3 处（EN+RU，2026-12-28）：以公司《带式输送机培训指导说明书》PPTX（26 页，第 19 页官方调偏顺序）为技术源，3 处为①装载/转载点（落料对中、漏斗挡板、裙板、缓冲托辊）②托辊组与机架中心线（卡死托辊、相邻三组高低差 ≤2 mm / 每 100 m ≤5 mm、对称度 3 mm、机架直线度 10/30/50/80/150/200 mm 且任意 25 m ≤5 mm、可逆 2/3）③张紧力与输送带接头（左右平衡、防打滑渐进增张、斜接头重新硫化）；调偏阈值 >5% 带宽，调滚筒为最后微调步骤。9 个 H2 + FAQ×5 + 症状诊断表 + 8 步纠偏顺序 + 3 图（gallery/chute/loading），归入 Maintenance Guides 顶部。
  - `blog/compound-fertilizer-silo-bridging-causes.html` — 复合肥为什么架桥？从料仓结构讲起（EN+RU，2026-12-30）：10 个 H2 + FAQ×5 + 3 图（main 锥斗料仓+斗提+除尘 / feeding 排式封闭给料机 / gallery 封闭栈桥人字纹皮带）。区分架桥/结拱、鼠洞与结块；四大结构原因：锥斗壁角与壁摩擦（mass flow vs funnel flow，55–65° 参考区间需实测壁摩擦与流动函数、区分壁角与顶角）、出口尺寸与变径/缩径闸门、内部突出物与焊缝衬板台阶、给料机匹配（活底皮带/变螺距螺旋/封闭埋刮板）与漏风负压；叠加 CRH 约 55–75% 吸湿、细粉、压实与时间结块；含症状—结构原因—首查项诊断表、禁止事项与 6 步改造优先级。公司资料无专门料仓架桥说明书，工程区间均作设计参考并注明需按实测复核；图片 2、3 源自哈萨克斯坦化肥项目文件夹但本文为通用技术指南、未写客户名。归入 Industry Insights / Отраслевые обзоры 顶部。
  - `blog/tianyi-welder-skills-training.html` — 精进焊接知识 筑牢质量根基——天宜机械年度焊工技能培训（公司新闻，EN+RU，2026-12-30）：8 个 H2 + FAQ×5 + 4 张现场图（main 实操焊接火花 / safety 会议室安全授课 / workshop 车间钢架点评 / discussion 圆桌交流）。讲师杨昌兵（Yang Changbing / Ян Чанбин，高级技师、高级讲师、宜昌技能大师工作室领办人，20 余年教龄）。上午安全：多数事故源于人的不安全行为而非设备条件、三不违（不违章指挥/不违章作业/不违反劳动纪律）、动火许可与余火确认；下午不锈钢实操：表面钝化膜、保护气、坡口清理、收弧填满弧坑、延后停气；中心句「安全与手艺是同一种习惯：把别人看不见的那一步做到位」。归入 Company News / Новости компании 顶部。
- **案例博客隐去客户名（用户明确要求）**：用户曾要求「文章中不要出现公司名」。做法——以 "a large pulp and paper enterprise in China" / "某大型制浆造纸企业" / "large pulp and paper mill" 泛称；slug、标题、FAQ、图片文件名均不出现客户实名；交付前用 Grep 确认 `岳阳林纸|Yueyang Forest Paper|岳阳` 等实名 0 命中。后续同类案例博客默认沿用此约定，除非用户另说。
- **新增长文标准流程**（复用此顺序）：① 处理配图（Pillow，max 1400px，JPG q85 / WebP q82，ASCII 文件名，落到 `images/blog/<slug>/main.jpg`+`main.webp`；多图文章用 `process_blog_image.py` 的 `base_name` 参数再生成 `gallery`/`plant` 等）→ ② 写 EN 页（根级相对路径 `../images/`、`../products/`、CTA 指 `../index.html#contact`）→ ③ 写 RU 镜像（RU 页在 `ru/blog/`，图片须 `../../images/`、产品链接 `../products/`、CTA 指 `/ru/contact.html`）→ ④ 加 `blog.html` / `ru/blog.html` 卡片 → ⑤ 更新 `sitemap.xml`（+lastmod）与 `sitemap-ru.xml`（+xhtml:link）→ ⑥ 更新 `llms.txt` → ⑦ 跑校验脚本（JSON-LD 合法性、FAQ 逐字匹配、内链与图片可达、双语链接对称性、sitemap 可解析）。
- 校验脚本要点：正则 `<div class="faq-item">\s*<h4>(.*?)</h4>\s*<p>(.*?)</p>\s*</div>` 提取可见 FAQ 并与 FAQPage schema 逐条比对；链接解析需处理以 `/` 开头的站内绝对路径（映射回仓库根）与目录型 URL（补 `index.html`）。
- PowerShell 在本机通过本工具调用时**不回显 stdout**，需让 Python 脚本把结果写入 UTF-8 日志文件，再用 Read 工具读取。

## 双语链接对称性约定（强制）
- RU 页（nav/页脚/正文/related-card/面包屑等）所有内部链接必须指向 `/ru/...`；仅语言切换按钮 `class="lang-switch"` 指向 `/`（英文首页）。
- EN 页所有内部链接指向根级 `/...`；仅语言切换按钮 `RU` 指向 `/ru/...`。
- 资源类（`/favicon.ico`、`/images/*`）与 `mailto:`/`tel:`/外链不受此约束。
- 修复方法：扫描所有 `href="/..."`（排除 /ru/、http、mailto、tel、/、/#、/favicon.ico、/images/），将其 products/projects/blog 链接补 `/ru/` 前缀；注意 `<nav>` 内的嵌套 `<ul>` 易误判，按整文件字符串替换更稳。MSYS bash 处理中文路径 I/O 偶发 segfault，改用 PowerShell 跑脚本。
