# Security Research Portfolio

**Yankun Zhang (张延坤)** · Also known as **Yanxiang Ma (燕相马)** · [@Zykis1024](https://github.com/Zykis1024) · [简体中文](README.md) · [Evidence register](EVIDENCE-REGISTER.md) · [Sources](SOURCES.md)

**41 credited issue reports** · **8 hardening contributions** · **12 accepted Reporter credits** · **6 CVE cases**

Upstream projects publicly credited **49 contributions**, each counted once. Twelve GitHub advisories list me as Reporter for 18 issues. [HTMLProofer][htmlProofer] acknowledges one more report in the advisory text. CVE records also cite [three of my public Gists][gists].

![49 credits cover 41 reports and 8 hardening contributions. Sources include 19 advisory credits, 12 commit credits, 8 release or changelog credits, 5 pull request credits and 5 issue credits. The 16 injection-related reports cover XSS (2), command injection (3), code injection (1) and other injection including output escaping (10). The other 25 cover SSRF, redirects and trust boundaries (8), denial of service and availability (7), access control and CSRF (5), and path traversal and file security (5).](assets/contributions.en.svg)

**16 injection-related reports** cover XSS (2), command injection (3), code injection (1) and other injection (10). Two command injection reports concern OS commands and one concerns GitHub Actions workflow commands. Other injection includes reports where upstream documented only improper output escaping.

[Reports by category](EVIDENCE-REGISTER.md#issue-types) · [Counting rules](EVIDENCE-REGISTER.md#counts) · [Other reports](#reports) · [Hardening](#hardening) · [CVE reports](#cases)

## GitHub advisories with my Reporter credit

| Project | Advisory | Summary | Severity | Issues |
| --- | --- | --- | --- | ---: |
| HTTP.rb | [GHSA-8wcq-jcmr-x237][httpHigh] | Credential leaks, CRLF injection and cache confusion | High | 4 |
| Roo | [GHSA-xjmc-gr5x-4gr7][rooZip] | Path traversal when opening ZIP-packed spreadsheets | Moderate 6.5 | 1 |
| Roo | [GHSA-fqgg-3rpf-g2rj][rooYaml] | YAML injection in `to_yaml` output | Moderate 4.8 | 1 |
| SimpleCov | [GHSA-22cm-mw22-5p4v][covXss] | Stored XSS in HTML coverage reports | Moderate | 1 |
| Thredded | [GHSA-965v-qm8r-37w3][threddedPosts] | Unauthenticated access to read, edit or delete private posts after author deletion | Moderate 4.8 | 1 |
| Thredded | [GHSA-pcm6-95r6-wg8g][threddedFlags] | Registered users can lock or pin topics without moderator privileges | Moderate 4.3 | 1 |
| parallel_tests | [GHSA-g4p8-x73g-cww2][parallelTests] | Ruby code injection via test file names | Low | 1 |
| HTTP.rb | [GHSA-q3w3-fq3x-rhmc][httpLow] | Retry errors, resource exhaustion and CRLF injection | Low | 4 |
| SimpleCov | [GHSA-4cj5-hmwx-r888][covCmd] | GitHub workflow command injection | Low | 1 |
| SimpleCov | [GHSA-v34c-wjr3-v6v9][covPath] | Path traversal in coverage results | Low | 1 |
| Upright | [GHSA-q3r2-rf24-9rj7][report90] | CSRF in monitoring proxies | Low | 1 |
| Upright | [GHSA-28vc-xxc6-jprh][report93] | Login CSRF | Low | 1 |

![Severity by record type. Reporter advisories — 1 high, 5 moderate, 6 low. CVE cases — 4 high, 0 moderate, 2 low.](assets/cve-overview.en.svg)

Each HTTP.rb advisory covers four issues. The left chart counts advisories by maintainer severity. The right chart counts distinct CVE IDs. Only the two Upright advisories list CVE IDs as of January 1, 2027.

<a name="reports"></a>

## 23 other publicly credited reports

| Project | Upstream record and issue | Credited as | Count |
| --- | --- | --- | ---: |
| Asciidoctor Diagram | SERVER mode settings for [tool paths][diagram521] and [rendering server URLs][diagram522], [input limits for the optional Sinatra server][diagram523], [SVG script handling][diagram524], and [line breaks in headers sent to the Java renderer][diagram525] | 张延坤 (Yankun Zhang, @Zykis1024) | 5 |
| HTMLProofer | The [advisory][htmlProofer] credits my report of a PDF processing failure. A path issue I reported also helped the maintainers uncover a local file read. | Yanxiang Ma | 1 |
| Fastlane | [PR #30909][fastPR] credits the report of HTML injection in documentation. [2.243.1][fastRel] includes the fix. | @Zykis1024 | 1 |
| Hashie | [PR #688][hashPR] addresses a stack overflow when converting self-referential data. | @Zykis1024 | 1 |
| Bridgetown | [PR #1140][bridgePR] corrected absolute path handling in `RepoOrigin`. The fix shipped in [2.2.3][bridgeRel]. | Yanxiang Ma (@Zykis1024) | 1 |
| BinData | The [changelog][binLog] credits a report of a hang during buffer parsing. A fixed release is unconfirmed. | Yankun Zhang | 1 |
| X CLI | [Link destination selection][xLink] and [terminal control characters][xOut]. The latter counts once across two clients. | 张延坤 (Yankun Zhang, @Zykis1024) | 2 |
| Lobsters | [Open redirect][lobRedirect] and [TLS certificate verification][lobTls] | Yanxiang Ma | 2 |
| Vernier | [HTML filename escaping][vernHtml] and [download filename handling][vernName], both included in [1.13.1][vernRel] | Yanxiang Ma | 2 |
| Sequel | [Adapter loading path restrictions][seqPath] | Yankun Zhang | 1 |
| Gollum | Output escaping in the Overview page and RSS feed in [6.1.1][gollum611] | 张延坤 (Yankun Zhang, @Zykis1024) | 2 |
| Thredded | [Blocked users could start private topics][thredded1036], addressed in [2.1.1][thredded211] | Yanxiang Ma | 1 |
| AnyStyle | Command injection during PDF text extraction in [1.7.0][anyStyle170] | Yanxiang Ma | 1 |
| md2key | The [0.10.3 changelog][md2keyLog] credits two reports covering command injection in code block language tags and unsafe YAML configuration loading on older Ruby versions. | 张延坤 (Yankun Zhang, @Zykis1024) | 2 |

Asciidoctor Diagram credited each report in [five separate issues](EVIDENCE-REGISTER.md#diagram). The [3.3.0 release notes][diagram330] list two fixes (#523 and #525) and two new warnings (#521 and #522). They do not mention #524.

I submitted some reports under my nickname, **Yanxiang Ma (燕相马)**. The [SimpleCov release notes][simplecov133] link that name to @Zykis1024. Two other Thredded reports already appear in the advisory table. These counts reflect public acknowledgements. Projects may differ in whether they consider a report a distinct vulnerability or assign a CVE.

<a name="hardening"></a>

## 8 security hardening contributions

| Project | Upstream change | Credited as | Count |
| --- | --- | --- | ---: |
| Sequel | SQL quoting for [H2 transaction IDs][seqH2], [SQL Anywhere table names][seqSA], [MySQL stored procedure names][seqProc] and [prepared statement names][seqPrep] | Yankun Zhang | 4 |
| CarrierWave | [PR #2838][cwPR] restricts metadata filenames to the storage directory. The [merge commit][cwCommit] counts with the PR as one change. | Yankun Zhang | 1 |
| Hashie | [Cycle handling in recursive lookups][hashLocate] and [consistent key checks after transformation][hashKeys] | @Zykis1024 | 2 |
| SmarterCSV | The [1.19.1 changelog][csvOptions] credits improvements to validation of invalid option values. | 张延坤 (Yankun Zhang, @Zykis1024) | 1 |

These eight entries cover changes described as hardening or credited only as robustness improvements. I reported the issues and upstream implemented the fixes. I count these separately from issue reports, advisories and CVEs.

<a name="cases"></a>

## CVE case studies

| CVE · Report | Project | Vulnerability type | CVSS v3.1 | My contribution |
|---|---|---|---|---|
| [CVE-2026-67990](advisories/CVE-2026-67990.md) | Upright | CSRF in monitoring proxies | [Low 3.1][report90] | **[Reporter][report90]** + [Gist][gist90] |
| [CVE-2026-67993](advisories/CVE-2026-67993.md) | Upright | Login CSRF | [Low 3.1][report93] | **[Reporter][report93]** |
| [CVE-2026-67986](cases/CVE-2026-67986.md) | amazing_print | Ruby code injection | [High 8.4][db86] | [Public Gist][gist86] |
| [CVE-2026-67991](cases/CVE-2026-67991.md) | RubyLLM | ReDoS in name normalization | [High 7.5][db91] | [Public Gist][gist91] |
| [CVE-2026-67987](cases/CVE-2026-67987.md) | RubyLLM | ReDoS in response parsing | [High 7.5][db87] | Team research¹ |
| [CVE-2026-67989](cases/CVE-2026-67989.md) | RubyLLM | ReDoS in model matching | [High 7.5][db89] | Team research¹ |

¹ Of these six, **4 distinct CVEs** have public evidence of my contribution. CVE-2026-67990 has both a credit and a Gist. My role in the remaining two cases is self-reported.

**Scoring** · The two Upright CVEs use the maintainers’ ratings. The other four use the GitHub Advisory Database. Its separate records rate [67990 at 5.4 (Moderate)][db90] and [67993 at 8.8 (High)][db93]. Each CVE counts once.

## Two reports on Upright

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

Three CVE records link directly to my Gists. [67986][json86], [67990][json90] and [67991][json91] each list the corresponding note in their references.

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
| Dec 20 | Fastlane merged [#30909][fastPR] and Hashie merged [#688][hashPR], [#689][hashLocate] and [#690][hashKeys]. All four credit @Zykis1024. |
| Dec 22 | HTTP.rb published a [high-severity advisory][httpHigh] and a [low-severity advisory][httpLow]. SimpleCov published advisories on [stored XSS][covXss], [workflow command injection][covCmd] and [path traversal][covPath]. |
| Dec 23 | Bridgetown thanked Yanxiang Ma (@Zykis1024) for the disclosure in [PR #1140][bridgePR] and listed the account in the [2.2.3 release notes][bridgeRel]. |
| Dec 25 | parallel_tests published an [advisory on Ruby code injection via test file names][parallelTests]. Versions through 5.9.0 are affected. The fix is available in 5.10.0 and later. |
| Dec 26 | [Thredded 2.1.1][thredded211] credited all three reports, including [private post access][threddedPosts] and [topic moderation][threddedFlags]. The [AnyStyle 1.7.0 changelog][anyStyle170] credited the PDF conversion report. |
| Dec 27 | [Gollum 6.1.1][gollum611] credited the Overview and RSS reports in its Security section. |
| Dec 29 | HTMLProofer thanked Yanxiang Ma in its [security advisory][htmlProofer]. [Fastlane 2.243.1][fastRel] included [#30909][fastPR]. CarrierWave merged the hardening change in [#2838][cwPR]. |
| Dec 30 | md2key added individual credits for both reports to the [0.10.3 changelog][md2keyLog]. |
| Dec 31 | Asciidoctor Diagram published [five reports](SOURCES.md#diagram) and documented changes for four of them in [3.3.0][diagram330]. Roo published advisories on [path traversal][rooZip] and [YAML injection][rooYaml]. SmarterCSV credited option validation improvements in its [1.19.1 changelog][csvOptions]. |

Both Upright acceptance events display `Oct 7` in the screenshots. The [evidence register](EVIDENCE-REGISTER.md) records them separately because the interface does not specify a year or time zone.

## Research methods and attribution

I am a master’s student at the School of Cyberspace Security, Beijing University of Posts and Telecommunications (BUPT). I study application security in open-source software through code review and vulnerability verification.

- [Vulnerability analysis](methodology/vulnerability-analysis.md) compares advisories, patches and release tags to separate documented facts, technical inferences and observed results.
- [Evidence validation](methodology/evidence-validation.md) distinguishes project Reporter credit (**A**), a public note I published (**B**) and my role in team research (**C**). For the six CVEs, I count A and B once per CVE. I count Reporter credits separately by project advisory ID.
- [AI-assisted analysis](methodology/ai-assisted-analysis.md) helps me organize questions. I check technical conclusions and attribution against the original material.

The methods, evidence register and source index are in Chinese.

## License

Original text and diagrams by Yankun Zhang (@Zykis1024) are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including for commercial use. Credit the author, link to the [source](https://github.com/Zykis1024/Security-Research-Portfolio) and the license, and indicate any changes.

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
