# 证据核验方法 · Evidence validation

[中文首页](../README.md) · [English](../README_EN.md) · [证据登记表](../EVIDENCE-REGISTER.md) · [原始来源](../SOURCES.md)

漏洞是否公开、某人是否被署名、某人具体完成了哪些工作，需要分别核对。

## 按结论选择来源

| 要确认的事实 | 首选证据与核对重点 |
|---|---|
| CVE 状态与日期 | CVE Program JSON。核对 `cveId`、`state`、`datePublished`，避免混用保留或更新日期。 |
| 项目与版本 | 项目公告、发布标签、变更日志。记录适用配置，区分代码提交与已发布版本。 |
| CWE 与 CVSS | 仓库公告、全局条目、CVE 补充数据。分别保留 GHSA 编号、评分机构、版本、向量与分值。 |
| 公开报告角色 | 项目公告 Credit 和 Credits。匹配账号与 Reporter 角色，公告另列姓名时一并核对。 |
| 本人接受署名 | 核对 GitHub 项目公告 API 的 `credits_detailed`，匹配账号、角色和 `accepted` 状态。脱敏时间线截图可补充日期，邀请通知本身不足以确认接受。 |
| 个人技术说明 | 公开可读的 Gist 原文。匹配发布账号、文件名、创建时间、项目及编号。 |
| CVE 官方记录直接引用 | CVE JSON 中的 `containers.cna.references`。逐条核对 Gist 链接及对应编号。 |

## 处理证据重叠

按项目 GHSA 编号统计已公开、未撤回且本人已接受的 Reporter 署名。一份公告可能涉及多个问题或多个 CWE，仍只计一次。另按 CVE 编号统计已公开案例。未关联 CVE 的项目公告单独登记，关联后在两表交叉引用，两组总数不相加。等级取自项目公告，缺少 CVSS 数值时只列原始等级。

[67990](../advisories/CVE-2026-67990.zh-CN.md) 同时具备 A 级公开报告署名和 B 级公开技术材料。计算有个人公开证据的 CVE 案例时，按 CVE 编号去重。[67993](../advisories/CVE-2026-67993.zh-CN.md) 仅有 A 级证据，两项接受记录均只对应 @Zykis1024。

[67987](../cases/CVE-2026-67987.md) 和 [67989](../cases/CVE-2026-67989.md) 均已登记为 **C 级（团队参与）**。我已逐项确认自己在两项研究中的具体分工。公开资料无法独立核实这些分工。

每个案例单独核验。只有跟踪记录、缺少分工依据的案例保留“个人贡献待确认”，不能用同一项目中其他案例的署名作为依据。

## 处理来源差异

例如，67993 的[项目公告][report93]与[全局条目][db93]有不同的 GHSA 编号和评分。两者分别记录，影响描述采用维护者给出的配置条件。不能用分值高低选择事实。证据更新时同步核对案例、登记表、来源索引与双语首页。

[report93]: https://github.com/basecamp/upright/security/advisories/GHSA-28vc-xxc6-jprh
[db93]: https://github.com/advisories/GHSA-87h2-rxqx-gq78
