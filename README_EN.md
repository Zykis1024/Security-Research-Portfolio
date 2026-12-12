# Security Research Portfolio

[简体中文](README.md) · [Evidence register](EVIDENCE-REGISTER.md) · [Sources](SOURCES.md)

**Yankun Zhang (@Zykis1024)** · Master’s student, School of Cyberspace Security, Beijing University of Posts and Telecommunications (BUPT)

I study application security in open-source software through source code analysis, vulnerability verification and AI-assisted research.

| Public record | Count | Evidence |
|---|---:|---|
| Accepted Reporter credits | **2** | [Proxies][report90] · [Sign-in][report93] |
| Public Gists I published | **3** | [Gist index][gists] |
| CVEs citing my Gists directly | **3** | [67986][json86] · [67990][json90] · [67991][json91] |
| Documented CVEs | **6** | [Case register](EVIDENCE-REGISTER.md) |

**4** distinct CVEs have a Reporter credit in my name or a Gist I published. The counts overlap. 67990 has both, and the citations refer to the same three Gists.

## Featured Reporter Contributions

SiWen Jin (@q7256) and I co-reported two cross-site request forgery (CSRF) issues in [Basecamp’s Upright][up]. Both project advisories list us as **Reporters**. I accepted both credits, as documented in the [verification notes based on redacted screenshots](EVIDENCE-REGISTER.md).

### [CVE-2026-67990][cve90] · CSRF in monitoring proxies

**A + B** · Reporter (Accepted) · [Public Gist][gist90]

How can a proxy tell whether a signed-in user intended a monitoring change? The report examines how session cookie policy and the management APIs enabled upstream affect exposure.

[English report](advisories/CVE-2026-67990.md) · [简体中文](advisories/CVE-2026-67990.zh-CN.md) · [GHSA-q3r2-rf24-9rj7][report90]

### [CVE-2026-67993][cve93] · Login CSRF

**A** · Reporter (Accepted)

Which account does the browser session represent after sign-in? The report examines checks on the `static_credentials` callback and compares a single shared account with multiple distinct accounts.

[English report](advisories/CVE-2026-67993.md) · [简体中文](advisories/CVE-2026-67993.zh-CN.md) · [GHSA-28vc-xxc6-jprh][report93]

Section 10 of each report lists the maintainers’ scores and vectors separately from those in the GitHub Advisory Database.

## Four additional public cases

These cases cover amazing_print and RubyLLM. They are grouped by the source of evidence for my contribution.

### Technical notes I published · B

- **[CVE-2026-67986][cve86]** · Ruby code injection in amazing_print. The patched version remains unconfirmed.\
  [English report](cases/CVE-2026-67986.md) · [简体中文](cases/CVE-2026-67986.zh-CN.md) · [Public Gist][gist86]
- **[CVE-2026-67991][cve91]** · Regular expression denial of service (ReDoS) in RubyLLM name normalization.\
  [English report](cases/CVE-2026-67991.md) · [简体中文](cases/CVE-2026-67991.zh-CN.md) · [Public Gist][gist91]

### Team research · C (self-reported)

For both cases, I contributed to the original research, technical analysis, verification, report writing and CVE requests. This account of my work cannot be independently verified from public records. Each case is in Chinese with a short English contribution statement.

- [CVE-2026-67987](cases/CVE-2026-67987.md) · ReDoS in RubyLLM response parsing
- [CVE-2026-67989](cases/CVE-2026-67989.md) · ReDoS in RubyLLM model capability matching

## Public disclosure timeline

| 2026 (UTC) | Event |
|---|---|
| Aug 13 | I published [three Gists][gists]. The CVE Program published [67986][cve86], [67990][cve90] and [67991][cve91] that day. |
| Aug 17 | RubyLLM committed separate fixes for [67987][fix87], [67989][fix89] and [67991][fix91]. |
| Sep 7 | Upright released [0.4.0][uprelease] with both CSRF fixes. |
| Sep 8 and 18 | RubyLLM shipped its three Aug 17 fixes in [2.0.0.rc1][rc] and then in the [stable 2.0.0 release][stable]. |
| Sep 29 and Oct 2 | The CVE Program published [67987][cve87] and [67993][cve93] on Sep 29 and [67989][cve89] on Oct 2. |
| Oct 6 | Upright published the [proxy advisory][report90] and the [sign-in advisory][report93]. |

Both acceptance events display `Oct 7` in the screenshots. The [evidence register](EVIDENCE-REGISTER.md) records them separately because the interface does not specify a year or time zone.

## Research methods and attribution

- [Vulnerability analysis](methodology/vulnerability-analysis.md) compares advisories, patches and release tags to separate documented facts, technical inferences and observed results.
- [Evidence validation](methodology/evidence-validation.md) distinguishes project Reporter credit (**A**), a public note I published (**B**) and my role in team research (**C**). The public evidence count includes only A and B, counted once per CVE.
- [AI-assisted analysis](methodology/ai-assisted-analysis.md) helps me organize questions. I check technical conclusions and attribution against the original material.

The methods, evidence register and source index are in Chinese.

## License

Original text and Mermaid diagrams by Yankun Zhang (@Zykis1024) are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including for commercial use. Credit the author, link to the [source](https://github.com/Zykis1024/Security-Research-Portfolio) and the license, and indicate any changes.

Third-party quotations, code excerpts and linked materials retain their respective terms. See the [full license](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md).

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
