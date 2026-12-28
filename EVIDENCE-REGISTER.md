# 公开证据登记表 · Security Research Portfolio

[中文首页](README.md) · [English](README_EN.md) · [公开来源](SOURCES.md) · [核验方法](methodology/evidence-validation.md)

**Yankun Zhang（@Zykis1024）** · 署名复核 2026-12-28 · CVE 资料核验 2026-12-12 · 公告日期使用 UTC

| 核验项目 | 数量 |
|---|---:|
| 获公开致谢的问题（按问题去重） | **20** |
| 已接受的 Reporter 署名（按项目 GHSA） | **10** |
| 收录的公开 CVE（按 CVE 编号） | **6** |
| 有个人公开证据的 CVE（A 或 B） | **4** |
| [个人公开 Gist][gists] | **3** |
| 直接引用本人 Gist 的 CVE | **3** |

## 已接受的项目公告署名

以下十份公开公告均将 @Zykis1024 列为 Reporter，署名状态均为 **Accepted**。逐条核对 GitHub 仓库安全公告 API 的 `state=published`、`withdrawn_at=null`，并核对 `credits_detailed` 中该账号的 `type=reporter` 和 `state=accepted`。该状态来自 GitHub，CVE JSON 不记录接受操作。

| 项目 | 公告及署名 | 风险等级 | 公告修复版本 | 关联 CVE | 发布日期 |
| --- | --- | --- | --- | --- | --- |
| HTTP.rb | [GHSA-8wcq-jcmr-x237][httpHigh] | High | 6.0.7 | 未列出 | 2026-12-22 |
| SimpleCov | [GHSA-22cm-mw22-5p4v][covXss] | Moderate | 1.3.3 | 未列出 | 2026-12-22 |
| Thredded | [GHSA-965v-qm8r-37w3][threddedPosts] | Moderate 4.8 | 2.1.1 | 未列出 | 2026-12-26 |
| Thredded | [GHSA-pcm6-95r6-wg8g][threddedFlags] | Moderate 4.3 | 2.1.1 | 未列出 | 2026-12-26 |
| parallel_tests | [GHSA-g4p8-x73g-cww2][parallelTests] | Low | ≥ 5.10.0 | 未列出 | 2026-12-25 |
| HTTP.rb | [GHSA-q3w3-fq3x-rhmc][httpLow] | Low | 6.0.7 | 未列出 | 2026-12-22 |
| SimpleCov | [GHSA-4cj5-hmwx-r888][covCmd] | Low | 1.3.3 | 未列出 | 2026-12-22 |
| SimpleCov | [GHSA-v34c-wjr3-v6v9][covPath] | Low | 1.3.3 | 未列出 | 2026-12-22 |
| Upright | [GHSA-q3r2-rf24-9rj7][report90] | Low | 0.4.0 | [67990][cve90] | 2026-10-06 |
| Upright | [GHSA-28vc-xxc6-jprh][report93] | Low | 0.4.0 | [67993][cve93] | 2026-10-06 |

- **署名统计**　每份项目公告计一次，合并多个问题的 HTTP.rb 公告不拆分。按维护者给出的公告等级统计，高危 1 份、中危 3 份、低危 6 份。除 Upright 外，其余八份公告均未列出 CVE 编号。[私帖访问控制][threddedPosts]和[主题管理权限][threddedFlags]两份公告的 CVSS 3.1 评分分别为 4.8 和 4.3。其他六份未列出分数。
- **CVE 统计**　两项 Upright 同时出现在两张表内。六个 CVE 中，67990 同时有署名和 Gist，按编号去重后四项具备个人公开证据，另两项为本人确认的团队参与。按下文评分口径，高危 4 项、中危 0 项、低危 2 项。
- **接受时间**　Upright 两张脱敏截图分别显示 CVE 编号和 `Zykis1024 accepted credit on Oct 7`，未标明年份或时区。parallel_tests 的署名于 2026-12-25 接受。Thredded 两份公告的署名均于 2026-12-28 接受，已通过 GitHub 回读确认。HTTP.rb 和 SimpleCov 仅记录接受状态，公告发布日期不作为接受日期。截图未随仓库发布。

## 公开致谢覆盖的问题

截至 2026-12-28，按上游列出的问题核对署名。两份 HTTP.rb 公告的 Summary 各列四项，其余八份公告各列一项，共 16 项。下表仅增加未与上述公告重复的 4 项。

| 公开出处 | 署名与范围 | 已计入公告的问题数 | 另计问题数 |
| --- | --- | ---: | ---: |
| [SimpleCov 1.3.3][simplecov133] | Yanxiang Ma（@Zykis1024），对应三份公告 | 3 | 0 |
| [Thredded 2.1.1][thredded211] | Yanxiang Ma，覆盖三项。另计[被封禁用户发起私密话题][thredded1036] | 2 | 1 |
| [AnyStyle 1.7.0][anyStyle170] | Yanxiang Ma，PDF 文本提取命令注入 | 0 | 1 |
| [Gollum 6.1.1][gollum611] | 张延坤（Yankun Zhang，@Zykis1024），Security 下的 Overview 与 RSS 两项转义修复 | 0 | 2 |

Yanxiang Ma 是本人报告问题时使用的名字。SimpleCov 将其与 GitHub 账号并列，Gollum 将同一账号与中英文姓名并列。Thredded 和 AnyStyle 的版本说明仅列该名字。这里保留上游的署名形式，单独记录致谢，不推定补丁作者、独立发现者或 CVE 署名。没有单独项目公告的四项不计入 Reporter 统计或公告风险分布。

## CVE 核验总表

点击 CVE 编号查看官方页面，点击发布日期查看 CVE Program 的原始 JSON。六条记录的 `cveMetadata.state` 均为 `PUBLISHED`。

| CVE 与发布日期 | 项目与个人证据 | 可公开表述 |
| --- | --- | --- |
| [CVE-2026-67990][cve90] · [2026-08-13][json90] | [Upright][up] · [Reporter][report90] · [Gist][gist90] | **A + B** · 共同报告、发布说明 |
| [CVE-2026-67993][cve93] · [2026-09-29][json93] | [Upright][up] · [Reporter][report93] · 未见 Gist | **A** · 共同报告 |
| [CVE-2026-67986][cve86] · [2026-08-13][json86] | [amazing_print][amazing] · 未见署名 · [Gist][gist86] | **B** · 发布说明 |
| [CVE-2026-67991][cve91] · [2026-08-13][json91] | [RubyLLM][ruby] · 未见署名 · [Gist][gist91] | **B** · 发布说明 |
| [CVE-2026-67987][cve87] · [2026-09-29][json87] | [RubyLLM][ruby] · 未见署名 · 未见 Gist | **C** · 团队研究（本人确认） |
| [CVE-2026-67989][cve89] · [2026-10-02][json89] | [RubyLLM][ruby] · 未见署名 · 未见 Gist | **C** · 团队研究（本人确认） |

- **A · 仓库公告署名**。项目公告 Credits 明列账号及 Reporter 角色，接受状态另核对 GitHub 记录。署名证明报告角色，具体分工另需证据。
- **B · 个人公开材料**。本人账号发布的 Gist 须公开可读，文件和正文须明确对应本编号。另查 CNA 的 `references`，仅在其中列有该 Gist 链接时记录官方直接引用。仅凭发布记录无法认定独立发现、独立验证或编写修复。
- **C · 团队参与记录**。依据可靠的团队记录或本人逐项确认的分工说明。67987 和 67989 依据本人陈述登记，公开资料无法独立核实具体分工。C 级不增加公开署名、Gist 或官方引用数量。

## 两项共同报告

| 案例 | 技术报告 | @Zykis1024 接受状态 |
| --- | --- | --- |
| 67990 · 监控代理 | [English](advisories/CVE-2026-67990.md) · [简体中文](advisories/CVE-2026-67990.zh-CN.md) | Accepted · Oct 7 |
| 67993 · 登录回调 | [English](advisories/CVE-2026-67993.md) · [简体中文](advisories/CVE-2026-67993.zh-CN.md) | Accepted · Oct 7 |

两份公告均由 [basecamp/upright][up] 于 **2026-10-06** 发布。正文 Credit 写明 Yankun Zhang（@Zykis1024）与 SiWen Jin（@q7256），页末 Credits 分别标注两名 Reporter。两项均为 **CWE-352**，项目评分均为 **CVSS v3.1 · 3.1/10 · Low**。

- **67990** · [GHSA-q3r2-rf24-9rj7][report90] · Cross-site request forgery in the Prometheus/Alertmanager proxies\
  upright `<= 0.3.0`。修复于 [0.4.0][uprelease] · [af938dd][fix90]\
  涉及监控代理的跨站请求保护。项目方指出默认配置下影响有限，实际后果取决于上游开放的管理能力。修复增加了会话请求来源校验。[项目公告][report90]
- **67993** · [GHSA-28vc-xxc6-jprh][report93] · Login CSRF via the static_credentials sign-in callback\
  upright `<= 0.3.0`，使用 `static_credentials`。修复于 [0.4.0][uprelease] · [69d8937][fix93]\
  涉及登录会话与操作归属。多账号配置下可能发生身份混淆，项目方明确排除账户接管。修复恢复了静态凭据登录的请求校验。[项目公告][report93]

两条 CVE 描述均指向提交 `efe4f2e`。早期 [67990 Gist][gist90] 未确定发布范围，后续以项目公告及 [v0.4.0 变更日志][upchange] 为准。

## 三份公开原文

已逐篇阅读全文，并对照 [Gist 账号目录][gists]、原始文件名、项目、提交、组件和 CVE 编号。三条官方 JSON 的 `containers.cna.references` 均直接列出对应 Gist 链接。以下时间为创建时间。

- **[CVE-2026-67986.md][gist86]** · 2026-08-13 04:22:06 UTC · [CVE JSON][json86]\
  amazing_print · Ruby 代码注入 · `AwesomeMethodArray#grep`
- **[CVE-2026-67990.md][gist90]** · 2026-08-13 04:34:47 UTC · [CVE JSON][json90]\
  Upright · CSRF · Alertmanager 与 Prometheus 代理
- **[CVE-2026-67991.md][gist91]** · 2026-08-13 04:40:36 UTC · [CVE JSON][json91]\
  RubyLLM · ReDoS · `RubyLLM::Utils.underscore`

三篇文本均为简短的公开技术说明，原文均将发布版本范围列为尚未确定。它们可证明该账号发布了相应材料，未具体记载研究分工或独立复现过程。

## 其余四项的版本与归属

| B 级技术报告 | 原文与官方引用 | 版本及修复核验 |
|---|---|---|
| 67986 · [中文](cases/CVE-2026-67986.zh-CN.md) / [English](cases/CVE-2026-67986.md) | [Gist][gist86] · [CVE JSON][json86] | [dc890df][rev86] 只修改工作流。受影响发布区间、修复提交和首个修复版均未确认。 |
| 67991 · [中文](cases/CVE-2026-67991.zh-CN.md) / [English](cases/CVE-2026-67991.md) | [Gist][gist91] · [CVE JSON][json91] | [fa6f279][rev91] 为引用快照，[9d75b03][fix91] 为上游修复。[候选版][tag0]与[正式版][tag1]均含修复。 |

其他案例 · [67987](cases/CVE-2026-67987.md) · [67989](cases/CVE-2026-67989.md)

**amazing_print · 67986**　[官方记录][json86]与[原文][gist86]一致，指向提交 `dc890df`。本次查阅的[项目公告目录][amadv]、[变更日志][amchange]和[全局条目][db86]未能确定受影响的发布版本、修复提交或首个修复版本。仅登记为公开说明。

**RubyLLM · 67991**　[17a0ec4][extract] 抽取了既有的名称转换逻辑。该提交和 CVE 引用的快照都无法证明最初引入问题的时间。[RubySec][ruby91] 给出软件包版本边界。修复后的方法在两个发布标签中位于 `lib/ruby_llm/support/utils.rb`。[全局评分][db91]的向量为 `C:H/I:N/A:N`（影响指标），与拒绝服务的文字描述存在差异，原因未确认。报告保留两者。

**RubyLLM · 67987、67989、67991**　三条 CVE 描述均指向提交 `fa6f279` 和 Ruby 3.1.x 运行环境。下表按上游修复提交区分三个问题，修复工作归属于上游项目。

| CVE 与功能 | 上游修复与 RubySec | 个人贡献 |
| --- | --- | --- |
| [67987][json87] · 对话响应中的思考标签解析 | [5e88411][fix87] · [版本记录][ruby87] | **C** · 本人确认 |
| [67989][json89] · Mistral 模型能力匹配 | [dd3c848][fix89] · [版本记录][ruby89] | **C** · 本人确认 |
| [67991][json91] · 工具和代理名称规范化 | [9d75b03][fix91] · [版本记录][ruby91] | [公开说明][gist91] |

RubySec 对三项均标注 `< 0.1.0.pre42` 不受影响，`>= 2.0.0.rc1` 已修复。按该库的版本区间，受影响范围为 `>= 0.1.0.pre42` 且 `< 2.0.0.rc1`。这是生态数据库的范围，CVE 本身只指明提交和运行环境。Git 历史显示三笔修复均已包含在 [v2.0.0.rc1][rc] 和正式版 [v2.0.0][stable] 中。

**个人归属复核 · 2026-12-12**　[67987][json87] 和 [67989][json89] 的 CNA 数据均未列出 `credits`，引用列表均未指向个人 Gist。按两个 CVE 编号、各自的 GHSA、账号和姓名分别检索上游公开议题、PR 与提交说明，并核对了 [RubyLLM 公告目录][rubyadv]、发布说明、致谢和[个人公开 Gist 目录][gists]。未查到能将任一编号的原始研究或报告工作归于本人的公开材料。

**本人确认的分工 · 2026-12-12**　针对以下两个问题，我都参与了原始研究、技术分析、验证、报告撰写和 CVE 申请。两项均为团队研究，修复由 RubyLLM 上游完成。

- **[67987](cases/CVE-2026-67987.md)** · 对话响应中的思考标签解析。上游修复见 [5e88411][fix87]。
- **[67989](cases/CVE-2026-67989.md)** · Mistral 模型能力匹配。上游修复见 [dd3c848][fix89]。

## 全局公告库与评分差异

下列 GitHub Advisory Database 条目均为 **Unreviewed**，没有列出 Reporter，版本字段均为 Unknown。Upright 两项各有独立的项目公告和全局条目。核验署名、版本与项目影响时使用上方仓库公告，评分保留各自来源。

| 编号与分类 | GitHub 全局条目与评分 | 项目公告评分 |
| --- | --- | --- |
| [67990][json90] · CWE-352 | [GHSA-q9r6-h8cx-q7qp][db90] · 5.4 · Moderate | [3.1 · Low][report90] |
| [67993][json93] · CWE-352 | [GHSA-87h2-rxqx-gq78][db93] · 8.8 · High | [3.1 · Low][report93] |
| [67986][json86] · CWE-94 | [GHSA-4fc2-r6x5-wm8p][db86] · 8.4 · High | 未见 |
| [67991][json91] · CWE-1333 | [GHSA-42r3-x6vx-x49x][db91] · 7.5 · High | 未见 |
| [67987][json87] · CWE-1333 | [GHSA-5m38-526f-3498][db87] · 7.5 · High | 未见 |
| [67989][json89] · CWE-1333 | [GHSA-57hg-jgw4-wcqw][db89] · 7.5 · High | 未见 |

- **指标来源**　六条 CVE JSON 的 CISA-ADP 补充字段与全局条目的 CWE、CVSS v3.1 分值一致。两项 Upright 仓库公告使用不同评分向量。展示 Reporter 贡献时沿用项目方评分。
- **日期来源**　[67987][ruby87] 和 [67989][ruby89] 的 RubySec `date` 均为 2026-10-01。总表采用 CVE 的 `datePublished`，分别为 2026-09-29 和 2026-10-02。
- **标题与链接**　六条 CVE 的 CNA 数据均未提供独立标题。上表两项英文标题来自项目公告。仓库公告应从项目的 `security/advisories` 路径进入，直接将这两个项目编号放入全局公告路径本次均返回 404。
- **核验范围**　本表核对公开记录、原文、提交与发布信息。未进行漏洞复现。67991 仅在 Ruby 2.6.10 上检查了修复后表达式的四个普通转换样例。资料中未见的署名仅表示当前核验范围内未找到证据。

[cve86]: https://www.cve.org/CVERecord?id=CVE-2026-67986
[json86]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67986.json
[db86]: https://github.com/advisories/GHSA-4fc2-r6x5-wm8p
[gist86]: https://gist.github.com/Zykis1024/21b13ddabf1a7d9707fd573518cefa71
[cve87]: https://www.cve.org/CVERecord?id=CVE-2026-67987
[json87]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67987.json
[db87]: https://github.com/advisories/GHSA-5m38-526f-3498
[fix87]: https://github.com/crmne/ruby_llm/commit/5e88411f171721b381853fa77d254e266dcf6ad8
[ruby87]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67987.yml
[cve89]: https://www.cve.org/CVERecord?id=CVE-2026-67989
[json89]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67989.json
[db89]: https://github.com/advisories/GHSA-57hg-jgw4-wcqw
[fix89]: https://github.com/crmne/ruby_llm/commit/dd3c84812598def03d4aff77b5447c41d8f5c34e
[ruby89]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67989.yml
[cve90]: https://www.cve.org/CVERecord?id=CVE-2026-67990
[json90]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67990.json
[db90]: https://github.com/advisories/GHSA-q9r6-h8cx-q7qp
[gist90]: https://gist.github.com/Zykis1024/cec690012eecac53f408e78d2b569f06
[cve91]: https://www.cve.org/CVERecord?id=CVE-2026-67991
[json91]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67991.json
[db91]: https://github.com/advisories/GHSA-42r3-x6vx-x49x
[gist91]: https://gist.github.com/Zykis1024/9f2d68fa3fd4e3a0ab83063bbe61a8e2
[fix91]: https://github.com/crmne/ruby_llm/commit/9d75b033d7d00c4e1baa9b0afb4828faa8bd6602
[ruby91]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67991.yml
[cve93]: https://www.cve.org/CVERecord?id=CVE-2026-67993
[json93]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67993.json
[db93]: https://github.com/advisories/GHSA-87h2-rxqx-gq78
[up]: https://github.com/basecamp/upright
[ruby]: https://github.com/crmne/ruby_llm
[amazing]: https://github.com/amazing-print/amazing_print
[gists]: https://gist.github.com/Zykis1024
[report90]: https://github.com/basecamp/upright/security/advisories/GHSA-q3r2-rf24-9rj7
[report93]: https://github.com/basecamp/upright/security/advisories/GHSA-28vc-xxc6-jprh
[fix90]: https://github.com/basecamp/upright/commit/af938dd148c3fa8d148c51fb664f4e34e6a8ef42
[fix93]: https://github.com/basecamp/upright/commit/69d8937f1c278ede6c77f1a51faa1355ac975e4c
[uprelease]: https://github.com/basecamp/upright/releases/tag/v0.4.0
[upchange]: https://github.com/basecamp/upright/blob/v0.4.0/CHANGELOG.md
[amchange]: https://github.com/amazing-print/amazing_print/blob/main/CHANGELOG.md
[rc]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0.rc1
[stable]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0
[rubyadv]: https://github.com/crmne/ruby_llm/security/advisories
[amadv]: https://github.com/amazing-print/amazing_print/security/advisories

[rev86]: https://github.com/amazing-print/amazing_print/commit/dc890dfafdf07088ea901df53c19c2710e5c5234
[rev91]: https://github.com/crmne/ruby_llm/commit/fa6f279847d6d7027814539d9c0dfc3bbdfd2a83
[tag0]: https://github.com/crmne/ruby_llm/blob/v2.0.0.rc1/lib/ruby_llm/support/utils.rb#L3-L29
[tag1]: https://github.com/crmne/ruby_llm/blob/v2.0.0/lib/ruby_llm/support/utils.rb#L3-L29
[extract]: https://github.com/crmne/ruby_llm/commit/17a0ec4f01c2ac1186599551b9ba0c13fad54334
[httpHigh]: https://github.com/httprb/http/security/advisories/GHSA-8wcq-jcmr-x237
[covXss]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-22cm-mw22-5p4v
[httpLow]: https://github.com/httprb/http/security/advisories/GHSA-q3w3-fq3x-rhmc
[covCmd]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-4cj5-hmwx-r888
[covPath]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-v34c-wjr3-v6v9
[threddedPosts]: https://github.com/thredded/thredded/security/advisories/GHSA-965v-qm8r-37w3
[threddedFlags]: https://github.com/thredded/thredded/security/advisories/GHSA-pcm6-95r6-wg8g
[parallelTests]: https://github.com/grosser/parallel_tests/security/advisories/GHSA-g4p8-x73g-cww2
[gollum611]: https://github.com/gollum/gollum/releases/tag/v6.1.1
[thredded211]: https://github.com/thredded/thredded/releases/tag/v2.1.1
[thredded1036]: https://github.com/thredded/thredded/pull/1036
[anyStyle170]: https://github.com/inukshuk/anystyle/blob/v1.7.0/HISTORY.md
[simplecov133]: https://github.com/simplecov-ruby/simplecov/releases/tag/v1.3.3
