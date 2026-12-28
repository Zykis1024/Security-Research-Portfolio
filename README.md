# 开源安全研究作品集

**Yankun Zhang**（[@Zykis1024](https://github.com/Zykis1024)） · [English](README_EN.md) · [证据登记表](EVIDENCE-REGISTER.md) · [原始来源](SOURCES.md)

**20 个问题获上游公开致谢** · **10 项 GitHub Reporter 署名（已接受）** · **6 项公开 CVE 案例** · **[3 篇个人 Gist][gists] 获 CVE 记录引用**

![按风险等级统计。Reporter 署名公告共 10 份，高危 1、中危 3、低危 6。CVE 案例共 6 项，高危 4、中危 0、低危 2。](assets/cve-overview.zh-CN.svg)

## GitHub 安全公告署名 · Reporter

| 项目 | GitHub 安全公告 | 问题类型 | 公告评级 | 问题数 |
| --- | --- | --- | --- | ---: |
| HTTP.rb | [GHSA-8wcq-jcmr-x237][httpHigh] | 凭据泄露、CRLF 注入与缓存混淆 | 高危 | 4 |
| SimpleCov | [GHSA-22cm-mw22-5p4v][covXss] | 覆盖率报告中的存储型 XSS | 中危 | 1 |
| Thredded | [GHSA-965v-qm8r-37w3][threddedPosts] | 作者账号删除后，未登录者可读写或删除私帖 | 中危 4.8 | 1 |
| Thredded | [GHSA-pcm6-95r6-wg8g][threddedFlags] | 普通用户可越权锁定或置顶主题 | 中危 4.3 | 1 |
| parallel_tests | [GHSA-g4p8-x73g-cww2][parallelTests] | 测试文件名引发的 Ruby 代码注入 | 低危 | 1 |
| HTTP.rb | [GHSA-q3w3-fq3x-rhmc][httpLow] | 重试处理、解压资源消耗与 CRLF 注入 | 低危 | 4 |
| SimpleCov | [GHSA-4cj5-hmwx-r888][covCmd] | GitHub 工作流命令注入 | 低危 | 1 |
| SimpleCov | [GHSA-v34c-wjr3-v6v9][covPath] | 覆盖率结果文件路径遍历 | 低危 | 1 |
| Upright | [GHSA-q3r2-rf24-9rj7][report90] | 监控代理 CSRF | 低危 | 1 |
| Upright | [GHSA-28vc-xxc6-jprh][report93] | 登录 CSRF | 低危 | 1 |

这 10 份公告覆盖 **16 个问题**。HTTP.rb 的两份公告各列 4 个问题。图表按公告统计，每份只计一次，等级取自维护者公告。截至 2026-12-28，仅两份 Upright 公告列有 CVE 编号。

## 发布说明与变更日志中另获致谢的 4 个问题

| 修复版本 | 问题 | 上游署名 |
| --- | --- | --- |
| [Gollum 6.1.1][gollum611] | Overview 页面输出转义不完整 | 张延坤（Yankun Zhang，@Zykis1024） |
| [Gollum 6.1.1][gollum611] | RSS 订阅内容输出转义不完整 | 张延坤（Yankun Zhang，@Zykis1024） |
| [Thredded 2.1.1][thredded211] | [被封禁用户仍可发起私密话题][thredded1036] | Yanxiang Ma |
| [AnyStyle 1.7.0][anyStyle170] | PDF 文本提取过程中的命令注入 | Yanxiang Ma |

我也使用 **Yanxiang Ma** 报告问题。[SimpleCov 发布说明][simplecov133]将这个名字与 @Zykis1024 并列。Thredded 对 3 个问题一并致谢，其中 2 个已列入上方公告表，这里只计第 3 个。本表 4 项单独统计，不计入 Reporter 署名或 CVE 数量。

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
| 12-22 | HTTP.rb 发布[高危公告][httpHigh]和[低危公告][httpLow]。SimpleCov 发布[存储型 XSS][covXss]、[工作流命令注入][covCmd]和[路径遍历][covPath]三份公告。 |
| 12-25 | parallel_tests 发布[测试文件名引发的 Ruby 代码注入公告][parallelTests]，列出受影响版本（≤ 5.9.0）和修复版本（≥ 5.10.0）。 |
| 12-26 | [Thredded 2.1.1][thredded211] 对 3 个问题一并致谢，其中[私帖访问控制][threddedPosts]和[主题管理权限][threddedFlags]有独立公告。[AnyStyle 1.7.0 更新日志][anyStyle170]记录了 PDF 转换问题的报告者。 |
| 12-27 | [Gollum 6.1.1][gollum611] 在安全修复部分为 Overview 和 RSS 两项报告署名。 |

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
[thredded211]: https://github.com/thredded/thredded/releases/tag/v2.1.1
[thredded1036]: https://github.com/thredded/thredded/pull/1036
[anyStyle170]: https://github.com/inukshuk/anystyle/blob/v1.7.0/HISTORY.md
[simplecov133]: https://github.com/simplecov-ruby/simplecov/releases/tag/v1.3.3
