# 原始公开来源 · Public sources

[中文首页](README.md) · [English](README_EN.md) · [证据登记表](EVIDENCE-REGISTER.md)

张延坤（Yankun Zhang）是本人姓名，燕相马（Yanxiang Ma）是本人昵称。下表沿用各上游的原始署名。

下表将 GitHub 全局公告与项目维护者发布的公告分列。查证 Reporter 身份时，请查看项目公告的 **Credits**。查证 Gist 引用时，请在 JSON 的 `containers.cna.references` 中查找原文链接。

## 按项目核查 Reporter 署名

[GitHub 仓库安全公告 API 说明](https://docs.github.com/en/rest/security-advisories/repository-advisories#get-a-repository-security-advisory) · [署名核验记录](EVIDENCE-REGISTER.md)

点击编号查看维护者公告与 Credits。API 链接用于核对项目公告元数据，部分字段可能需要登录。HTTP.rb 的两份公告各自合并了多项问题。

| 项目 | 项目公告 | 主要问题 | 公告列出的 CWE | 原始数据 |
| --- | --- | --- | --- | --- |
| HTTP.rb | [GHSA-8wcq-jcmr-x237][httpHigh] | 凭据泄露、CRLF 注入与缓存混淆 | CWE-93, CWE-522, CWE-524, CWE-918 | [API](https://api.github.com/repos/httprb/http/security-advisories/GHSA-8wcq-jcmr-x237) |
| Roo | [GHSA-xjmc-gr5x-4gr7][rooZip] | ZIP 电子表格路径遍历 | CWE-22, CWE-674 | [API](https://api.github.com/repos/roo-rb/roo/security-advisories/GHSA-xjmc-gr5x-4gr7) |
| Roo | [GHSA-fqgg-3rpf-g2rj][rooYaml] | YAML 注入 | CWE-74, CWE-116 | [API](https://api.github.com/repos/roo-rb/roo/security-advisories/GHSA-fqgg-3rpf-g2rj) |
| SimpleCov | [GHSA-22cm-mw22-5p4v][covXss] | 覆盖率报告中的存储型 XSS | CWE-79 | [API](https://api.github.com/repos/simplecov-ruby/simplecov/security-advisories/GHSA-22cm-mw22-5p4v) |
| Thredded | [GHSA-965v-qm8r-37w3][threddedPosts] | 作者账号删除后，未登录者可读写或删除私帖 | CWE-639 | [API](https://api.github.com/repos/thredded/thredded/security-advisories/GHSA-965v-qm8r-37w3) |
| Thredded | [GHSA-pcm6-95r6-wg8g][threddedFlags] | 普通用户可越权锁定或置顶主题 | CWE-915 | [API](https://api.github.com/repos/thredded/thredded/security-advisories/GHSA-pcm6-95r6-wg8g) |
| parallel_tests | [GHSA-g4p8-x73g-cww2][parallelTests] | 测试文件名引发的 Ruby 代码注入 | CWE-94 | [API](https://api.github.com/repos/grosser/parallel_tests/security-advisories/GHSA-g4p8-x73g-cww2) |
| HTTP.rb | [GHSA-q3w3-fq3x-rhmc][httpLow] | 重试处理、解压资源消耗与 CRLF 注入 | CWE-93, CWE-248, CWE-400, CWE-409 | [API](https://api.github.com/repos/httprb/http/security-advisories/GHSA-q3w3-fq3x-rhmc) |
| SimpleCov | [GHSA-4cj5-hmwx-r888][covCmd] | GitHub 工作流命令注入 | CWE-74 | [API](https://api.github.com/repos/simplecov-ruby/simplecov/security-advisories/GHSA-4cj5-hmwx-r888) |
| SimpleCov | [GHSA-v34c-wjr3-v6v9][covPath] | 覆盖率结果文件路径遍历 | CWE-22 | [API](https://api.github.com/repos/simplecov-ruby/simplecov/security-advisories/GHSA-v34c-wjr3-v6v9) |
| Upright | [GHSA-q3r2-rf24-9rj7][report90] | 监控代理 CSRF | CWE-352 | [API](https://api.github.com/repos/basecamp/upright/security-advisories/GHSA-q3r2-rf24-9rj7) |
| Upright | [GHSA-28vc-xxc6-jprh][report93] | 登录 CSRF | CWE-352 | [API](https://api.github.com/repos/basecamp/upright/security-advisories/GHSA-28vc-xxc6-jprh) |

## 安全公告正文中的公开致谢

[HTMLProofer · GHSA-3fxh-2qc6-vg99][htmlProofer]（2026-12-29）的 **Credit** 段以 Yanxiang Ma 致谢 PDF 问题及帮助定位本地文件读取问题的路径线索。[公告 API](https://api.github.com/repos/gjtorikian/html-proofer/security-advisories/GHSA-3fxh-2qc6-vg99) 的 `credits` 为空。按一项报告收录，未计入 Reporter 署名。

<a name="diagram"></a>

## Asciidoctor Diagram 公开 Issue

项目成员 @pepijnve 于 2026-12-31 发布下列记录。每条正文末尾均以张延坤（Yankun Zhang，@Zykis1024）署名。五项的分类、适用范围和状态见[证据登记表](EVIDENCE-REGISTER.md#diagram)。

- [#521 · 工具路径配置][diagram521] 和 [#522 · 渲染服务器地址配置][diagram522]
- [#523 · Sinatra 服务输入大小限制][diagram523]
- [#524 · SVG 脚本处理][diagram524]
- [#525 · Java 渲染服务请求头校验][diagram525]

[3.3.0 发行说明][diagram330]将 #523、#525 列入 Bugfixes，将 #521、#522 列入 Deprecations。署名依据仍为上面五个 Issue。

## 版本说明中的公开致谢

| 项目 | 一手来源 | 核对位置 |
| --- | --- | --- |
| SimpleCov | [v1.3.3 发布说明][simplecov133] | 三项报告的致谢将 Yanxiang Ma 与 @Zykis1024 并列。 |
| Thredded | [v2.1.1 发布说明][thredded211] · [变更日志][threddedLog] · [PR #1036][thredded1036] | 发布说明末尾对三项报告一并致谢。PR 仅用于定位其中的私密话题创建权限修复。 |
| AnyStyle | [v1.7.0 HISTORY.md][anyStyle170] | 1.7.0 首条变更在 PDF 文本提取修复旁注明报告者。 |
| Gollum | [v6.1.1 发布说明][gollum611] | Security 栏中英文姓名及账号下方列出 Overview 和 RSS 两项。 |
| md2key | [v0.10.3 变更日志][md2keyLog] | 第 4、6 行分别列出两项报告的中英文姓名和 GitHub 账号。 |

## 其他上游署名与加固记录

以下仅引用上游已公开的 PR、提交、变更日志及版本。每项的归属、分类和去重说明见[登记表](EVIDENCE-REGISTER.md#counts)。

| 项目 | 公开原始证据 | 核对位置 |
| --- | --- | --- |
| Fastlane | [PR #30909][fastPR] · [2.243.1][fastRel] | PR 的 Problem 段列出 @Zykis1024。发布说明以 PR 编号对应，修复作者另列。 |
| Hashie | [PR #688][hashPR] | 说明正文的报告者账号。 |
| Hashie | [PR #689][hashLocate] · [PR #690][hashKeys] | 两份 PR 分别致谢递归查找与键名检查问题的报告者。 |
| SmarterCSV | [1.19.1 变更日志][csvOptions] | Improvements 下的选项校验条目列明姓名和账号。 |
| Bridgetown | [PR #1140][bridgePR] · [2.2.3 发布说明][bridgeRel] | PR 正文致谢 Yanxiang Ma（@Zykis1024）的披露，发布说明将账号与同一 PR 关联。 |
| BinData | [ChangeLog.rdoc 第 5 行][binLog] | 以固定提交为准，列明 Yankun Zhang。该条目不证明版本已发布。 |
| X CLI | [链接目标][xLink] · [终端输出][xOut] | 两份提交末尾均含双语姓名及 GitHub 主页，第二份覆盖两个客户端。 |
| Lobsters | [重定向][lobRedirect] · [证书校验][lobTls] | 提交说明以 Yanxiang Ma 致谢。 |
| Vernier | [HTML 文件名][vernHtml] · [下载文件名][vernName] · [1.13.1][vernRel] | 两份提交的 Reported-by 行列出 Yanxiang Ma。发行标签包含两份提交。 |
| Sequel | [适配器路径][seqPath] | 提交末尾列出 Yankun Zhang。 |
| Sequel | [H2][seqH2] · [SQL Anywhere][seqSA] · [MySQL 存储过程][seqProc] · [MySQL 预处理语句][seqPrep] | 四份提交均写明报告者及维护者的安全定性，单列加固。 |
| CarrierWave | [合并提交][cwCommit] · [PR #2838][cwPR] | 两处对应同一加固，提交说明明确区分加固与独立漏洞。 |

<a name="cross-checks"></a>

## 公开致谢的交叉证据

下列十处记录可与已有主证据相互核对，不增加贡献数量。变更日志中标为 Unreleased 的条目仅用于核对改动和署名。

| 项目 | 补充来源 | 对应关系 |
| --- | --- | --- |
| X CLI | [主客户端变更日志][xLog] · [旧版客户端变更日志][xLegacy] | 两份日志都致谢终端输出处理，合计一项。旧版另列链接目标问题。 |
| SimpleCov | [变更日志][covLog] · [统计数据校验][covStatsFix] · [结果路径][covPathFix] · [工作流命令][covCmdFix] | 三份提交各列报告者，变更日志与 [1.3.3 发布说明][simplecov133]合并致谢这三项。 |
| SmarterCSV | [贡献者名单][csvContrib] | 中英文姓名指向同一 GitHub 账号。贡献内容以[选项校验的变更记录][csvOptions]为准。 |
| Hashie | [变更日志][hashLog] | #688、#689、#690 对应已登记的一项问题报告和两项加固，保留上游共同署名。 |
| Bridgetown | [变更日志][bridgeLog] | #1140 同时列出项目成员与报告者，具体分工见 [PR 正文][bridgePR]。 |
| Asciidoctor Diagram | [3.3.0 发行说明][diagram330] | [五项报告](#diagram)中，#523、#525 列为修复，#521、#522 仅增加警告。 |

## CVE、公告与个人原文

| CVE 与原始数据 | GitHub 全局库 · Unreviewed | 项目署名与个人材料 |
| --- | --- | --- |
| [CVE-2026-67990][cve90] · [JSON][json90] | [GHSA-q9r6-h8cx-q7qp][db90] | Reporter · [GHSA-q3r2-rf24-9rj7][report90] · [Gist][gist90] |
| [CVE-2026-67993][cve93] · [JSON][json93] | [GHSA-87h2-rxqx-gq78][db93] | Reporter · [GHSA-28vc-xxc6-jprh][report93] · 未见 Gist |
| [CVE-2026-67986][cve86] · [JSON][json86] | [GHSA-4fc2-r6x5-wm8p][db86] | 未见对应署名 · [Gist][gist86] |
| [CVE-2026-67991][cve91] · [JSON][json91] | [GHSA-42r3-x6vx-x49x][db91] | 未见对应署名 · [Gist][gist91] |
| [CVE-2026-67987][cve87] · [JSON][json87] | [GHSA-5m38-526f-3498][db87] | 未见对应署名 · 未见 Gist |
| [CVE-2026-67989][cve89] · [JSON][json89] | [GHSA-57hg-jgw4-wcqw][db89] | 未见对应署名 · 未见 Gist |

[个人公开 Gist 目录][gists]收录三篇原文。“未见”指本次核验未找到对应材料。接受署名的时间线截图仅用于核验，详见[登记表](EVIDENCE-REGISTER.md)。

## Upright

[项目仓库][up] · [0.4.0 项目说明][intro] · [版本发布][uprelease] · [变更日志][upchange]

| 案例 | 修复提交 | 0.4.0 发布代码 | 上游测试 |
|---|---|---|---|
| [67990](advisories/CVE-2026-67990.zh-CN.md) | [af938dd][fix90] | [代理认证][proxy] | [代理回归测试][proxytests] |
| [67993](advisories/CVE-2026-67993.zh-CN.md) | [69d8937][fix93] | [会话控制器][login] · [登录表单][form] · [安装模板][template] | [登录回归测试][logintests] |

## RubyLLM

[项目仓库][ruby] · [项目公告目录][rubyadv] · [2.0.0.rc1][rc] · [2.0.0][stable]

| 案例 | 上游提交 | RubySec 版本记录 |
|---|---|---|
| [67987 · 响应解析](cases/CVE-2026-67987.md) | [5e88411][fix87] | [67987][ruby87] |
| [67989 · 能力匹配](cases/CVE-2026-67989.md) | [dd3c848][fix89] | [67989][ruby89] |
| [67991 · 名称规范化](cases/CVE-2026-67991.md) | [9d75b03][fix91] | [67991][ruby91] |

### 67987 与 67989 的归属核验

这两项的 C 级分工说明来自[本人陈述](EVIDENCE-REGISTER.md)。下列公开来源可核实案例及上游修复，无法独立核实个人分工。

| 待核事实 | 公开来源及用途 |
|---|---|
| 哪条记录对应哪项功能 | [67987 的 CNA 描述和引用][json87]对应对话响应解析，[67989 的 CNA 描述和引用][json89]对应 Mistral 模型能力匹配。两者都以 [fa6f279][snapshot] 定位快照。 |
| 外部评分和版本 | [67987 全局条目][db87]与[67989 全局条目][db89]用于核对 CVSS、CWE 及审核状态。版本边界按上表各自的 RubySec 字段推导。[发布记录][releases]和标签历史用于确认候选版与正式版包含修复。 |
| 个人公开署名和文档 | 2026-12-12 分别核对[项目公告目录][rubyadv]、[个人公开 Gist][gists]及两个编号的 CNA 引用。均未查到对应的本人 Reporter 署名或个人 Gist。 |

### CVE-2026-67991 · [中文报告](cases/CVE-2026-67991.zh-CN.md) / [English](cases/CVE-2026-67991.md)

| 核验目的 | 原始资料 |
|---|---|
| 发布状态、个人公开材料与外部评分 | [CVE 页面][cve91] · [CNA 引用与 CISA-ADP 评分][json91] · [原始 Gist][gist91] · [全局公告][db91] |
| 项目用途与辅助方法历史 | [项目说明][readme91] · [17a0ec4 抽取既有逻辑][extract] · [fa6f279 的提交差异][rev91] · [该快照下的原始实现][srcfile91] |
| 修复内容、命名语义与性能回归的测试范围 | [9d75b03 完整差异][fix91] · [修复后实现][fixed91] · [上游测试][test91] |
| 对照数据库版本边界、发布时间和发布代码 | [RubySec][ruby91] · [候选版发布][rc] / [源码][tag0] · [正式版发布][stable] / [源码][tag1] |

## amazing_print

[项目仓库][amazing] · [项目公告目录][amadv] · [变更日志][amchange]

### CVE-2026-67986 · [中文报告](cases/CVE-2026-67986.zh-CN.md) / [English](cases/CVE-2026-67986.md)

| 核验目的 | 原始资料 |
|---|---|
| 发布状态、个人公开材料与外部评分 | [CVE 页面][cve86] · [CNA 引用与 CISA-ADP 评分][json86] · [原始 Gist][gist86] · [全局公告][db86] |
| 项目用途、组件职责与预期功能 | [项目说明][readme86] · [方法数组实现][srcfile86] · [既有功能测试][test86] |
| 区分快照与具体变更 | [2010 年早期实现][hist1] · [2011 年模式处理调整][hist2] · [dc890df 的工作流变更][rev86] |
| 受影响版本与修复状态 | [项目公告目录][amadv] · [变更日志][amchange] · [全局条目][db86]。尚未核实完整版本范围、修复提交或首个修复版本。 |

[cve90]: https://www.cve.org/CVERecord?id=CVE-2026-67990
[json90]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67990.json
[db90]: https://github.com/advisories/GHSA-q9r6-h8cx-q7qp
[report90]: https://github.com/basecamp/upright/security/advisories/GHSA-q3r2-rf24-9rj7
[gist90]: https://gist.github.com/Zykis1024/cec690012eecac53f408e78d2b569f06
[cve93]: https://www.cve.org/CVERecord?id=CVE-2026-67993
[json93]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67993.json
[db93]: https://github.com/advisories/GHSA-87h2-rxqx-gq78
[report93]: https://github.com/basecamp/upright/security/advisories/GHSA-28vc-xxc6-jprh
[cve86]: https://www.cve.org/CVERecord?id=CVE-2026-67986
[json86]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67986.json
[db86]: https://github.com/advisories/GHSA-4fc2-r6x5-wm8p
[gist86]: https://gist.github.com/Zykis1024/21b13ddabf1a7d9707fd573518cefa71
[cve91]: https://www.cve.org/CVERecord?id=CVE-2026-67991
[json91]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67991.json
[db91]: https://github.com/advisories/GHSA-42r3-x6vx-x49x
[gist91]: https://gist.github.com/Zykis1024/9f2d68fa3fd4e3a0ab83063bbe61a8e2
[cve87]: https://www.cve.org/CVERecord?id=CVE-2026-67987
[json87]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67987.json
[db87]: https://github.com/advisories/GHSA-5m38-526f-3498
[cve89]: https://www.cve.org/CVERecord?id=CVE-2026-67989
[json89]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67989.json
[db89]: https://github.com/advisories/GHSA-57hg-jgw4-wcqw
[gists]: https://gist.github.com/Zykis1024
[up]: https://github.com/basecamp/upright
[intro]: https://github.com/basecamp/upright/blob/v0.4.0/README.md
[uprelease]: https://github.com/basecamp/upright/releases/tag/v0.4.0
[upchange]: https://github.com/basecamp/upright/blob/v0.4.0/CHANGELOG.md
[fix90]: https://github.com/basecamp/upright/commit/af938dd148c3fa8d148c51fb664f4e34e6a8ef42
[proxy]: https://github.com/basecamp/upright/blob/v0.4.0/app/controllers/concerns/upright/proxy_authentication.rb
[proxytests]: https://github.com/basecamp/upright/blob/v0.4.0/test/integration/proxy_csrf_test.rb
[fix93]: https://github.com/basecamp/upright/commit/69d8937f1c278ede6c77f1a51faa1355ac975e4c
[login]: https://github.com/basecamp/upright/blob/v0.4.0/app/controllers/upright/sessions_controller.rb
[form]: https://github.com/basecamp/upright/blob/v0.4.0/app/views/upright/sessions/new.html.erb
[template]: https://github.com/basecamp/upright/blob/v0.4.0/lib/generators/upright/install/templates/omniauth.rb
[logintests]: https://github.com/basecamp/upright/blob/v0.4.0/test/integration/login_csrf_test.rb
[ruby]: https://github.com/crmne/ruby_llm
[rubyadv]: https://github.com/crmne/ruby_llm/security/advisories
[rc]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0.rc1
[stable]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0
[fix87]: https://github.com/crmne/ruby_llm/commit/5e88411f171721b381853fa77d254e266dcf6ad8
[ruby87]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67987.yml
[fix89]: https://github.com/crmne/ruby_llm/commit/dd3c84812598def03d4aff77b5447c41d8f5c34e
[ruby89]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67989.yml
[fix91]: https://github.com/crmne/ruby_llm/commit/9d75b033d7d00c4e1baa9b0afb4828faa8bd6602
[ruby91]: https://github.com/rubysec/ruby-advisory-db/blob/master/gems/ruby_llm/CVE-2026-67991.yml
[amazing]: https://github.com/amazing-print/amazing_print
[amadv]: https://github.com/amazing-print/amazing_print/security/advisories
[amchange]: https://github.com/amazing-print/amazing_print/blob/main/CHANGELOG.md

[readme91]: https://github.com/crmne/ruby_llm/blob/fa6f279847d6d7027814539d9c0dfc3bbdfd2a83/README.md
[extract]: https://github.com/crmne/ruby_llm/commit/17a0ec4f01c2ac1186599551b9ba0c13fad54334
[rev91]: https://github.com/crmne/ruby_llm/commit/fa6f279847d6d7027814539d9c0dfc3bbdfd2a83
[srcfile91]: https://github.com/crmne/ruby_llm/blob/fa6f279847d6d7027814539d9c0dfc3bbdfd2a83/lib/ruby_llm/utils.rb#L11-L16
[fixed91]: https://github.com/crmne/ruby_llm/blob/9d75b033d7d00c4e1baa9b0afb4828faa8bd6602/lib/ruby_llm/utils.rb#L5-L16
[test91]: https://github.com/crmne/ruby_llm/blob/9d75b033d7d00c4e1baa9b0afb4828faa8bd6602/spec/ruby_llm/utils_spec.rb#L20-L33
[tag0]: https://github.com/crmne/ruby_llm/blob/v2.0.0.rc1/lib/ruby_llm/support/utils.rb#L3-L29
[tag1]: https://github.com/crmne/ruby_llm/blob/v2.0.0/lib/ruby_llm/support/utils.rb#L3-L29
[readme86]: https://github.com/amazing-print/amazing_print/blob/dc890dfafdf07088ea901df53c19c2710e5c5234/README.md
[srcfile86]: https://github.com/amazing-print/amazing_print/blob/dc890dfafdf07088ea901df53c19c2710e5c5234/lib/amazing_print/core_ext/awesome_method_array.rb#L30-L83
[test86]: https://github.com/amazing-print/amazing_print/blob/dc890dfafdf07088ea901df53c19c2710e5c5234/spec/methods_spec.rb#L405-L461
[hist1]: https://github.com/amazing-print/amazing_print/commit/d401b1471d26f9468734fc9645b0e26e97682e6d
[hist2]: https://github.com/amazing-print/amazing_print/commit/437810bff542a8e103637e9cdeb1a02f39e436a5
[rev86]: https://github.com/amazing-print/amazing_print/commit/dc890dfafdf07088ea901df53c19c2710e5c5234
[snapshot]: https://github.com/crmne/ruby_llm/commit/fa6f279847d6d7027814539d9c0dfc3bbdfd2a83
[releases]: https://github.com/crmne/ruby_llm/releases
[httpHigh]: https://github.com/httprb/http/security/advisories/GHSA-8wcq-jcmr-x237
[covXss]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-22cm-mw22-5p4v
[httpLow]: https://github.com/httprb/http/security/advisories/GHSA-q3w3-fq3x-rhmc
[covCmd]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-4cj5-hmwx-r888
[covPath]: https://github.com/simplecov-ruby/simplecov/security/advisories/GHSA-v34c-wjr3-v6v9
[threddedPosts]: https://github.com/thredded/thredded/security/advisories/GHSA-965v-qm8r-37w3
[threddedFlags]: https://github.com/thredded/thredded/security/advisories/GHSA-pcm6-95r6-wg8g
[parallelTests]: https://github.com/grosser/parallel_tests/security/advisories/GHSA-g4p8-x73g-cww2
[gollum611]: https://github.com/gollum/gollum/releases/tag/v6.1.1
[md2keyLog]: https://github.com/k0kubun/md2key/blob/046f06715ec5b4f59082a351d9835bd33fff1774/CHANGELOG.md#L1-L6
[thredded211]: https://github.com/thredded/thredded/releases/tag/v2.1.1
[thredded1036]: https://github.com/thredded/thredded/pull/1036
[anyStyle170]: https://github.com/inukshuk/anystyle/blob/v1.7.0/HISTORY.md
[simplecov133]: https://github.com/simplecov-ruby/simplecov/releases/tag/v1.3.3
[threddedLog]: https://github.com/thredded/thredded/blob/v2.1.1/CHANGELOG.md
[fastPR]: https://github.com/fastlane/fastlane/pull/30909
[hashPR]: https://github.com/hashie/hashie/pull/688
[rooZip]: https://github.com/roo-rb/roo/security/advisories/GHSA-xjmc-gr5x-4gr7
[diagram330]: https://github.com/asciidoctor/asciidoctor-diagram/releases/tag/v3.3.0
[diagram521]: https://github.com/asciidoctor/asciidoctor-diagram/issues/521
[diagram522]: https://github.com/asciidoctor/asciidoctor-diagram/issues/522
[diagram523]: https://github.com/asciidoctor/asciidoctor-diagram/issues/523
[diagram524]: https://github.com/asciidoctor/asciidoctor-diagram/issues/524
[diagram525]: https://github.com/asciidoctor/asciidoctor-diagram/issues/525
[xLog]: https://github.com/sferik/x-cli/blob/e2022e3d7c1d05c6ebd30dc523460f80ff44c411/CHANGELOG.md#L12-L15
[xLegacy]: https://github.com/sferik/x-cli/blob/e2022e3d7c1d05c6ebd30dc523460f80ff44c411/legacy/CHANGELOG.md#L12-L13
[covLog]: https://github.com/simplecov-ruby/simplecov/blob/44a42928919edfb2dda8865825ca344d96b1b66c/CHANGELOG.md#L70
[csvContrib]: https://github.com/tilo/smarter_csv/blob/caab8c26f518d3e14aa249e6b7347396ce2bde4a/CONTRIBUTORS.md#L72
[hashLog]: https://github.com/hashie/hashie/blob/f2beb5c42510743a5a03ada6e737345294bf4a5a/CHANGELOG.md#L39-L41
[bridgeLog]: https://github.com/bridgetownrb/bridgetown/blob/e8c08d3ab6f536ffa9d2f1b8fe3369e40467b213/CHANGELOG.md#L14
[covStatsFix]: https://github.com/simplecov-ruby/simplecov/commit/ba8ebe560eb70bda94cc866a72ab98f3e8a58337
[covPathFix]: https://github.com/simplecov-ruby/simplecov/commit/f0cdb24fdba0fa69985710b093db7e1e18928925
[covCmdFix]: https://github.com/simplecov-ruby/simplecov/commit/dd07614ad14b604e04e99b7746b994e50eaf2c7e
[htmlProofer]: https://github.com/gjtorikian/html-proofer/security/advisories/GHSA-3fxh-2qc6-vg99
[rooYaml]: https://github.com/roo-rb/roo/security/advisories/GHSA-fqgg-3rpf-g2rj
[hashLocate]: https://github.com/hashie/hashie/pull/689
[hashKeys]: https://github.com/hashie/hashie/pull/690
[csvOptions]: https://github.com/tilo/smarter_csv/blob/caab8c26f518d3e14aa249e6b7347396ce2bde4a/CHANGELOG.md#L13
[bridgePR]: https://github.com/bridgetownrb/bridgetown/pull/1140
[bridgeRel]: https://github.com/bridgetownrb/bridgetown/releases/tag/v2.2.3
[binLog]: https://github.com/dmendel/bindata/blob/0bd6aa10d087190b02e6db38687ae07439ede228/ChangeLog.rdoc#L5
[seqPath]: https://github.com/jeremyevans/sequel/commit/995c5683552fbe1ee15be005456368cad6078060
[seqH2]: https://github.com/jeremyevans/sequel/commit/99aa56cf54acd38217af06091197ccd35f647627
[seqSA]: https://github.com/jeremyevans/sequel/commit/d9fad0e052797812c363679886ebb59eae64ba8c
[seqProc]: https://github.com/jeremyevans/sequel/commit/7215da72a87f521e442327fd271899ab75198c17
[seqPrep]: https://github.com/jeremyevans/sequel/commit/bfec0c99c2e29cfc8787b80b62f16867fef4a575
[xLink]: https://github.com/sferik/x-cli/commit/9f52a2b54e5ad9a6e5b9b93f3240350b1f7f0024
[xOut]: https://github.com/sferik/x-cli/commit/1de1076ecffbba9a267c7d137d2568142ed9a37a
[cwCommit]: https://github.com/carrierwaveuploader/carrierwave/commit/9276e3f8bca2263fac07aee4f81d86eead442b07
[lobRedirect]: https://github.com/lobsters/lobsters/commit/774bc08f12c41b77bdbc7622efcee1c388ae9f62
[lobTls]: https://github.com/lobsters/lobsters/commit/9ca4a7da277b6a5401c1662c9f0ece73db57be1a
[vernHtml]: https://github.com/jhawthorn/vernier/commit/1430a705596c12553179fea36e62333520203675
[vernName]: https://github.com/jhawthorn/vernier/commit/c00d44618e7df3ec9521fe7516bffe598ca6b946
[cwPR]: https://github.com/carrierwaveuploader/carrierwave/pull/2838
[fastRel]: https://github.com/fastlane/fastlane/releases/tag/2.243.1
[vernRel]: https://github.com/jhawthorn/vernier/releases/tag/v1.13.1
