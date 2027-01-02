# 开源安全研究作品集

**张延坤（Yankun Zhang）** · 昵称 **燕相马（Yanxiang Ma）** · [@Zykis1024](https://github.com/Zykis1024) · [English](README_EN.md) · [证据登记表](EVIDENCE-REGISTER.md) · [原始来源](SOURCES.md)

**41 项获致谢的问题报告** · **8 项安全加固** · **12 项 Reporter 署名（已接受）** · **6 个 CVE 案例**

上游公开致谢共 **49 项贡献**，每项只计一次。12 份 GitHub 安全公告将我列为 Reporter，覆盖 18 项报告。[HTMLProofer 公告正文][htmlProofer]另致谢了 1 项报告。CVE 官方记录还引用了我的 [3 篇公开 Gist][gists]。

![49 项公开致谢包括 41 项问题报告和 8 项安全加固。按出处分为公告 19、提交说明 12、发布说明或变更日志 8、合并请求 5、GitHub Issue 5。16 项注入相关报告包括 XSS 2、命令注入 3、代码注入 1、其他注入 10（含输出转义）。其余 25 项包括 SSRF、重定向与信任边界 8、拒绝服务与可用性 7、访问控制与 CSRF 5、路径遍历与文件安全 5。](assets/contributions.zh-CN.svg)

**16 项注入相关报告**包括跨站脚本（XSS）2 项、命令注入 3 项、代码注入 1 项、其他注入 10 项。命令注入中有 2 项涉及系统命令，1 项涉及 GitHub Actions 工作流命令。其他注入也涵盖上游仅确认输出转义不当的报告。

[按类型查看报告](EVIDENCE-REGISTER.md#issue-types) · [查看统计依据](EVIDENCE-REGISTER.md#counts) · [其他公开报告](#reports) · [安全加固](#hardening) · [CVE 技术报告](#cases)

## GitHub 安全公告署名 · Reporter

| 项目 | GitHub 安全公告 | 问题类型 | 公告评级 | 问题数 |
| --- | --- | --- | --- | ---: |
| HTTP.rb | [GHSA-8wcq-jcmr-x237][httpHigh] | 凭据泄露、CRLF 注入与缓存混淆 | 高危 | 4 |
| Roo | [GHSA-xjmc-gr5x-4gr7][rooZip] | 打开 ZIP 打包的电子表格时发生路径遍历 | 中危 6.5 | 1 |
| Roo | [GHSA-fqgg-3rpf-g2rj][rooYaml] | `to_yaml` 输出中的 YAML 注入 | 中危 4.8 | 1 |
| SimpleCov | [GHSA-22cm-mw22-5p4v][covXss] | 覆盖率报告中的存储型 XSS | 中危 | 1 |
| Thredded | [GHSA-965v-qm8r-37w3][threddedPosts] | 作者账号删除后，未登录者可读写或删除私帖 | 中危 4.8 | 1 |
| Thredded | [GHSA-pcm6-95r6-wg8g][threddedFlags] | 普通用户可越权锁定或置顶主题 | 中危 4.3 | 1 |
| parallel_tests | [GHSA-g4p8-x73g-cww2][parallelTests] | 测试文件名引发的 Ruby 代码注入 | 低危 | 1 |
| HTTP.rb | [GHSA-q3w3-fq3x-rhmc][httpLow] | 重试处理、解压资源消耗与 CRLF 注入 | 低危 | 4 |
| SimpleCov | [GHSA-4cj5-hmwx-r888][covCmd] | GitHub 工作流命令注入 | 低危 | 1 |
| SimpleCov | [GHSA-v34c-wjr3-v6v9][covPath] | 覆盖率结果文件路径遍历 | 低危 | 1 |
| Upright | [GHSA-q3r2-rf24-9rj7][report90] | 监控代理 CSRF | 低危 | 1 |
| Upright | [GHSA-28vc-xxc6-jprh][report93] | 登录 CSRF | 低危 | 1 |

![按风险等级统计。Reporter 署名公告共 12 份，高危 1、中危 5、低危 6。CVE 案例共 6 项，高危 4、中危 0、低危 2。](assets/cve-overview.zh-CN.svg)

HTTP.rb 的两份公告各列 4 个问题。上方左图按公告计数，采用维护者评级。右图按 CVE 编号计数。截至 2027-01-01，仅两份 Upright 公告列有 CVE 编号。

<a name="reports"></a>

## 其他公开致谢的 23 项报告

| 项目 | 上游记录与问题 | 署名 | 项数 |
| --- | --- | --- | ---: |
| Asciidoctor Diagram | SERVER 模式下的[工具路径来源][diagram521]与[渲染服务器地址来源][diagram522]、[可选 Sinatra 服务的输入大小限制][diagram523]、[SVG 脚本处理][diagram524]、[Java 渲染服务请求头中的换行符][diagram525] | 张延坤（Yankun Zhang，@Zykis1024） | 5 |
| HTMLProofer | [公告正文][htmlProofer]致谢我报告的 PDF 检查中断问题。我提供的路径线索还帮助维护者发现了本地文件读取问题。 | Yanxiang Ma | 1 |
| Fastlane | [PR #30909][fastPR] 记录文档页面 HTML 注入，[2.243.1][fastRel] 收录修复 | @Zykis1024 | 1 |
| Hashie | [PR #688][hashPR] 处理自引用数据转换时的栈溢出 | @Zykis1024 | 1 |
| Bridgetown | [PR #1140][bridgePR] 修正了 `RepoOrigin` 对绝对路径的处理，随 [2.2.3][bridgeRel] 发布 | Yanxiang Ma（@Zykis1024） | 1 |
| BinData | [变更日志][binLog] 记录缓冲区解析卡住的问题，正式发版待核实 | Yankun Zhang | 1 |
| X CLI | [链接目标选择][xLink]、[终端控制字符处理][xOut]。后者覆盖两个客户端，只计一次 | 张延坤（Yankun Zhang，@Zykis1024） | 2 |
| Lobsters | [开放重定向][lobRedirect]、[TLS 证书校验][lobTls] | Yanxiang Ma | 2 |
| Vernier | [HTML 文件名转义][vernHtml]、[下载文件名处理][vernName]，均已进入 [1.13.1][vernRel] | Yanxiang Ma | 2 |
| Sequel | [适配器加载路径限制][seqPath] | Yankun Zhang | 1 |
| Gollum | [6.1.1][gollum611] 中 Overview 页面和 RSS 内容的输出转义 | 张延坤（Yankun Zhang，@Zykis1024） | 2 |
| Thredded | [2.1.1][thredded211] 中[被封禁用户发起私密话题][thredded1036]的权限问题 | Yanxiang Ma | 1 |
| AnyStyle | [1.7.0][anyStyle170] 中 PDF 文本提取过程的命令注入 | Yanxiang Ma | 1 |
| md2key | [0.10.3 变更日志][md2keyLog] 分别致谢代码块语言标记的命令注入和旧版 Ruby 上的 YAML 配置加载问题 | 张延坤（Yankun Zhang，@Zykis1024） | 2 |

Asciidoctor Diagram 在 [5 个 Issue](EVIDENCE-REGISTER.md#diagram) 中逐项致谢。[3.3.0 发行说明][diagram330]列出两项修复（#523、#525）和两项新增警告（#521、#522），未提及 #524。

部分报告使用我的昵称 **燕相马（Yanxiang Ma）**。[SimpleCov 发布说明][simplecov133]将这个名字与 @Zykis1024 并列。Thredded 另外两项已计入公告表。报告数以公开致谢为依据，不代表各项目都认定了独立漏洞或分配了 CVE。

<a name="hardening"></a>

## 安全加固 · 8 项

| 项目 | 维护者记录的改进 | 公开署名 | 项数 |
| --- | --- | --- | ---: |
| Sequel | 为四类 SQL 名称或标识添加引号，涉及 [H2 事务标识][seqH2]、[SQL Anywhere 表名][seqSA]、[MySQL 存储过程名][seqProc]和[预处理语句名][seqPrep] | Yankun Zhang | 4 |
| CarrierWave | [PR #2838][cwPR] 防止元数据中的文件名指向存储目录之外，与[合并提交][cwCommit]计为同一项 | Yankun Zhang | 1 |
| Hashie | [递归查找中的循环引用处理][hashLocate]与[键名转换后的一致性检查][hashKeys] | @Zykis1024 | 2 |
| SmarterCSV | [1.19.1 变更日志][csvOptions]致谢无效选项值的校验改进 | 张延坤（Yankun Zhang，@Zykis1024） | 1 |

这 8 项包括上游明确归为加固的改动，以及只说明了健壮性改进的致谢。我报告了相关问题，修复由上游完成。这里单独统计，不计入漏洞报告、公告或 CVE 数量。

<a name="cases"></a>

## CVE 案例与技术报告

| CVE · 技术报告 | 项目 | 漏洞类型 | CVSS v3.1 | 我的贡献 |
|---|---|---|---|---|
| [CVE-2026-67990](advisories/CVE-2026-67990.zh-CN.md) | Upright | 监控代理 CSRF | [低危 3.1][report90] | **[Reporter][report90]** + [Gist][gist90] |
| [CVE-2026-67993](advisories/CVE-2026-67993.zh-CN.md) | Upright | 登录 CSRF | [低危 3.1][report93] | **[Reporter][report93]** |
| [CVE-2026-67986](cases/CVE-2026-67986.zh-CN.md) | amazing_print | Ruby 代码注入 | [高危 8.4][db86] | [个人 Gist][gist86] |
| [CVE-2026-67991](cases/CVE-2026-67991.zh-CN.md) | RubyLLM | 名称规范化 ReDoS | [高危 7.5][db91] | [个人 Gist][gist91] |
| [CVE-2026-67987](cases/CVE-2026-67987.md) | RubyLLM | 对话响应解析 ReDoS | [高危 7.5][db87] | 团队研究¹ |
| [CVE-2026-67989](cases/CVE-2026-67989.md) | RubyLLM | 模型能力匹配 ReDoS | [高危 7.5][db89] | 团队研究¹ |

¹ 这 6 项中，**4 项 CVE 有个人公开证据**。67990 同时有署名和 Gist。另 2 项团队研究的分工依据本人陈述，公开资料无法独立核实。

**评分口径** · 两项 Upright CVE 采用维护者评分，其余四项采用 GitHub 全局库评分。全局库另将 [67990 评为中危 5.4][db90]、[67993 评为高危 8.8][db93]，图中每个 CVE 只统计一次。

## 共同报告的两项 Upright 漏洞

我与 SiWen Jin（@q7256）共同报告了 [Basecamp Upright][up] 的两项跨站请求伪造（CSRF）问题。两份项目公告都将我们列为 **Reporter**。我已接受两项署名，接受状态依据[脱敏截图核验记录](EVIDENCE-REGISTER.md)。

### [CVE-2026-67990][cve90] · 监控代理 CSRF

**A + B** · Reporter（Accepted） · [个人 Gist][gist90]

用户已经登录时，代理如何判断监控操作是否出自用户本意？报告分析了会话 Cookie 策略和上游开放的管理接口如何影响风险。

[中文报告](advisories/CVE-2026-67990.zh-CN.md) · [English](advisories/CVE-2026-67990.md) · [GHSA-q3r2-rf24-9rj7][report90]

### [CVE-2026-67993][cve93] · 登录 CSRF

**A** · Reporter（Accepted）

登录时，浏览器建立的会话属于哪个账号？报告分析了 `static_credentials` 回调的校验方式，以及单个共享账号与多个独立账号下的影响差异。

[中文报告](advisories/CVE-2026-67993.zh-CN.md) · [English](advisories/CVE-2026-67993.md) · [GHSA-28vc-xxc6-jprh][report93]

两篇报告的第 10 节分别列出项目维护者和 GitHub 全局公告库的评分与向量。

## 其他四项公开案例

这四项涉及 amazing_print 和 RubyLLM，按个人贡献的证据来源分组。

### 已发布个人技术说明 · B

[67986][json86]、[67990][json90] 和 [67991][json91] 的 CVE 官方记录均直接引用了我发布的对应 Gist。

- **[CVE-2026-67986][cve86]** · amazing_print 中的 Ruby 代码注入。修复版本尚未确认。\
  [中文报告](cases/CVE-2026-67986.zh-CN.md) · [English](cases/CVE-2026-67986.md) · [个人 Gist][gist86]
- **[CVE-2026-67991][cve91]** · RubyLLM 名称规范化中的正则表达式拒绝服务（ReDoS）。\
  [中文报告](cases/CVE-2026-67991.zh-CN.md) · [English](cases/CVE-2026-67991.md) · [个人 Gist][gist91]

### 参与团队研究 · C（本人确认）

以下两项研究中，我都参与了原始研究、技术分析、验证、报告撰写和 CVE 申请。分工依据本人陈述，公开记录无法独立核实。两篇案例均为中文，附英文贡献说明。

- [CVE-2026-67987](cases/CVE-2026-67987.md) · RubyLLM 对话响应解析中的 ReDoS
- [CVE-2026-67989](cases/CVE-2026-67989.md) · RubyLLM 模型能力匹配中的 ReDoS

## 公开披露时间线

| 2026 年（UTC） | 事件 |
|---|---|
| 08-13 | 我发布了[三篇 Gist][gists]。CVE Program 同日公开 [67986][cve86]、[67990][cve90] 和 [67991][cve91]。 |
| 08-17 | RubyLLM 分别提交了 [67987][fix87]、[67989][fix89] 和 [67991][fix91] 的修复。 |
| 09-07 | Upright 发布 [0.4.0][uprelease]，包含两项 CSRF 修复。 |
| 09-08、09-18 | RubyLLM 发布[候选版 2.0.0.rc1][rc] 和[正式版 2.0.0][stable]，均含 08-17 的三项修复。 |
| 09-29、10-02 | CVE Program 于 09-29 公开 [67987][cve87] 和 [67993][cve93]，于 10-02 公开 [67989][cve89]。 |
| 10-06 | Upright 发布[监控代理公告][report90]和[登录回调公告][report93]。 |
| 12-20 | Fastlane 合并 [#30909][fastPR]，Hashie 合并 [#688][hashPR]、[#689][hashLocate] 和 [#690][hashKeys]，四份 PR 均列出 @Zykis1024。 |
| 12-22 | HTTP.rb 发布[高危公告][httpHigh]和[低危公告][httpLow]。SimpleCov 发布[存储型 XSS][covXss]、[工作流命令注入][covCmd]和[路径遍历][covPath]三份公告。 |
| 12-23 | Bridgetown 在 [PR #1140][bridgePR] 中致谢 Yanxiang Ma（@Zykis1024），并在 [2.2.3 发布说明][bridgeRel] 中列出该账号。 |
| 12-25 | parallel_tests 发布[测试文件名引发的 Ruby 代码注入公告][parallelTests]，列出受影响版本（≤ 5.9.0）和修复版本（≥ 5.10.0）。 |
| 12-26 | [Thredded 2.1.1][thredded211] 对 3 个问题一并致谢，其中[私帖访问控制][threddedPosts]和[主题管理权限][threddedFlags]有独立公告。[AnyStyle 1.7.0 更新日志][anyStyle170]记录了 PDF 转换问题的报告者。 |
| 12-27 | [Gollum 6.1.1][gollum611] 在安全修复部分为 Overview 和 RSS 两项报告署名。 |
| 12-29 | HTMLProofer 在[安全公告][htmlProofer]中致谢 Yanxiang Ma。[Fastlane 2.243.1][fastRel] 收录 [#30909][fastPR]。CarrierWave 合并加固改动 [#2838][cwPR]。 |
| 12-30 | md2key 在 [0.10.3 变更日志][md2keyLog]中为两项报告分别补充署名。 |
| 12-31 | Asciidoctor Diagram 公开[五项报告](SOURCES.md#diagram)，并在 [3.3.0][diagram330] 中记录其中四项的处理进展。Roo 发布[路径遍历][rooZip]与 [YAML 注入][rooYaml]两份公告。SmarterCSV 在 [1.19.1 变更日志][csvOptions]中致谢选项校验改进。 |

两项 Upright 署名的接受事件在截图中均显示为 `Oct 7`。界面未明确年份和时区，单独记入[证据登记表](EVIDENCE-REGISTER.md)。

## 研究方法与贡献边界

我是北京邮电大学网络空间安全学院硕士研究生，研究开源软件的应用安全，关注源代码分析、漏洞验证和 AI 辅助研究。

- [漏洞分析](methodology/vulnerability-analysis.md) · 对照公告、修复提交与发布标签，区分公开事实、技术推断与实际运行结果。
- [证据核验](methodology/evidence-validation.md) · **A** 表示项目公告中的 Reporter 署名，**B** 表示本人发布的公开材料，**C** 记录团队研究中的具体分工。CVE 个人公开证据仅统计 A、B 两类，按 CVE 编号去重。Reporter 署名另按项目公告编号统计。
- [AI 辅助分析](methodology/ai-assisted-analysis.md) · AI 用于整理问题，技术结论和贡献归属由我对照原始材料复核。

## 内容许可

Yankun Zhang（@Zykis1024）的原创正文和自制图示采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)。你可以转载、改编和商用。使用时请注明作者与[作品来源](https://github.com/Zykis1024/Security-Research-Portfolio)，附上许可链接，并标明所做的修改。

第三方引文、代码摘录及外部链接所指材料保留各自的权利与许可。详见[许可全文](LICENSE)和[第三方声明](THIRD_PARTY_NOTICES.md)。

[report90]: https://github.com/basecamp/upright/security/advisories/GHSA-q3r2-rf24-9rj7
[report93]: https://github.com/basecamp/upright/security/advisories/GHSA-28vc-xxc6-jprh
[gists]: https://gist.github.com/Zykis1024
[json86]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67986.json
[json90]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67990.json
[json91]: https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67991.json
[up]: https://github.com/basecamp/upright
[cve90]: https://www.cve.org/CVERecord?id=CVE-2026-67990
[gist90]: https://gist.github.com/Zykis1024/cec690012eecac53f408e78d2b569f06
[cve93]: https://www.cve.org/CVERecord?id=CVE-2026-67993
[cve86]: https://www.cve.org/CVERecord?id=CVE-2026-67986
[gist86]: https://gist.github.com/Zykis1024/21b13ddabf1a7d9707fd573518cefa71
[cve91]: https://www.cve.org/CVERecord?id=CVE-2026-67991
[gist91]: https://gist.github.com/Zykis1024/9f2d68fa3fd4e3a0ab83063bbe61a8e2
[fix87]: https://github.com/crmne/ruby_llm/commit/5e88411f171721b381853fa77d254e266dcf6ad8
[fix89]: https://github.com/crmne/ruby_llm/commit/dd3c84812598def03d4aff77b5447c41d8f5c34e
[fix91]: https://github.com/crmne/ruby_llm/commit/9d75b033d7d00c4e1baa9b0afb4828faa8bd6602
[uprelease]: https://github.com/basecamp/upright/releases/tag/v0.4.0
[rc]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0.rc1
[stable]: https://github.com/crmne/ruby_llm/releases/tag/v2.0.0
[cve87]: https://www.cve.org/CVERecord?id=CVE-2026-67987
[cve89]: https://www.cve.org/CVERecord?id=CVE-2026-67989
[db86]: https://github.com/advisories/GHSA-4fc2-r6x5-wm8p
[db87]: https://github.com/advisories/GHSA-5m38-526f-3498
[db89]: https://github.com/advisories/GHSA-57hg-jgw4-wcqw
[db90]: https://github.com/advisories/GHSA-q9r6-h8cx-q7qp
[db91]: https://github.com/advisories/GHSA-42r3-x6vx-x49x
[db93]: https://github.com/advisories/GHSA-87h2-rxqx-gq78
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
[fastPR]: https://github.com/fastlane/fastlane/pull/30909
[hashPR]: https://github.com/hashie/hashie/pull/688
[rooZip]: https://github.com/roo-rb/roo/security/advisories/GHSA-xjmc-gr5x-4gr7
[diagram330]: https://github.com/asciidoctor/asciidoctor-diagram/releases/tag/v3.3.0
[diagram521]: https://github.com/asciidoctor/asciidoctor-diagram/issues/521
[diagram522]: https://github.com/asciidoctor/asciidoctor-diagram/issues/522
[diagram523]: https://github.com/asciidoctor/asciidoctor-diagram/issues/523
[diagram524]: https://github.com/asciidoctor/asciidoctor-diagram/issues/524
[diagram525]: https://github.com/asciidoctor/asciidoctor-diagram/issues/525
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
