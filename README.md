# 开源安全研究作品集

[English](README_EN.md) · [证据登记表](EVIDENCE-REGISTER.md) · [原始来源](SOURCES.md)

**Yankun Zhang（@Zykis1024）** · 北京邮电大学网络空间安全学院硕士研究生

我研究开源软件的应用安全，关注源代码分析、漏洞验证和 AI 辅助研究。

| 公开记录 | 数量 | 核验入口 |
|---|---:|---|
| 已接受的 Reporter 署名 | **2** | [代理][report90] · [登录][report93] |
| 个人公开 Gist | **3** | [原文目录][gists] |
| 直接引用本人 Gist 的 CVE | **3** | [67986][json86] · [67990][json90] · [67991][json91] |
| 收录的公开 CVE | **6** | [逐项核验](EVIDENCE-REGISTER.md) |

按编号去重，**4** 项有个人公开证据。67990 同时有署名和 Gist，三条引用也对应这三篇 Gist，各行不能相加。

## 共同报告的两项漏洞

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

两项署名的接受事件在截图中均显示为 `Oct 7`。界面未明确年份和时区，单独记入[证据登记表](EVIDENCE-REGISTER.md)。

## 研究方法与贡献边界

- [漏洞分析](methodology/vulnerability-analysis.md) · 对照公告、修复提交与发布标签，区分公开事实、技术推断与实际运行结果。
- [证据核验](methodology/evidence-validation.md) · **A** 表示项目公告中的 Reporter 署名，**B** 表示本人发布的公开材料，**C** 记录团队研究中的具体分工。个人公开证据仅统计 A、B 两类，按 CVE 编号去重。
- [AI 辅助分析](methodology/ai-assisted-analysis.md) · AI 用于整理问题，技术结论和贡献归属由我对照原始材料复核。

## 内容许可

Yankun Zhang（@Zykis1024）的原创正文和自制 Mermaid 图示采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)。你可以转载、改编和商用。使用时请注明作者与[作品来源](https://github.com/Zykis1024/Security-Research-Portfolio)，附上许可链接，并标明所做的修改。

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
