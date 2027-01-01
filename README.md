<!-- PROFILE GUARD: The Mr Robot GIF (./banner.gif) and banner.gif file must remain in jennofrie/README.md on every update. Never remove. -->
<div align="center">
  <img src="./banner.gif" width="100%"/>
</div>

<br/>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&pause=900&color=F85149&center=true&vCenter=true&width=680&lines=Offensive+Security+Practitioner+%7C+Penetration+Tester;Independent+Vulnerability+Researcher;37+Published+CVEs+%7C+5+Critical+%26+22+High+%28CVSS+v4.0%29;Red+Team+Operations+%7C+Web+%26+API+Application+Security;Profex0r+%E2%80%94+Vulnerability+Research+%26+Responsible+Disclosure)](https://github.com/jennofrie)

<br/>

<img src="https://komarev.com/ghpvc/?username=jennofrie&style=flat-square&label=profile+views&labelColor=0d1117&color=f85149"/>
&nbsp;
<img src="https://img.shields.io/github/followers/jennofrie?style=flat-square&labelColor=0d1117&color=f85149&logo=github&label=followers"/>
&nbsp;
<img src="https://img.shields.io/badge/published_CVEs-37-f85149?style=flat-square&labelColor=0d1117&color=f85149"/>
&nbsp;
<img src="https://img.shields.io/badge/CNA-VulnCheck-58a6ff?style=flat-square&labelColor=0d1117"/>

</div>

<br/>

<div align="center">

**[ WHOAMI ](#who-am-i) · [ FIXES ](#maintainer-responses--upstream-fixes) · [ CVES ](#published-cve-contributions) · [ DOMAINS ](#technical-focus--certifications) · [ IMPACT ](#research-impact) · [ WRITE-UPS ](#full-write-ups-and-poc) · [ CONNECT ](#connect)**

</div>

---

## Who am I

I'm **Jennofrie Daguil** (**Profex0r**) — an offensive security practitioner, penetration tester and independent vulnerability researcher based in **Australia**.

I focus on identifying, validating and responsibly disclosing security vulnerabilities across modern software and enterprise technologies. My research has produced **37 published CVEs**, all assigned and published through the **VulnCheck CVE Numbering Authority (CNA)**.

> *"Life is but a walking shadow — so I make sure mine is the one standing behind your firewall."*

<br/>

---

## Vulnerability Research Highlights

- **37 published CVEs** (all through the VulnCheck CNA); official cveawg credits: **35 finder** and **2 reporter** (credited name **Jennofrie Daguil** on all 37).
- **5 Critical**, **22 High**, **9 Medium** and **1 Low** by CVSS v4.0 (**73.0%** High or Critical).
- Highest CVSS scores: **9.8 (v3.1)** and **9.3 (v4.0)**.
- Research spanning **web/API applications**, **authentication frameworks**, **ICS/SCADA**, **IoT & smart-home gateways**, **VoIP/PBX** systems, and **AI/ML and scientific model loaders**.
- **PoC policy:** PoCs live on **`profexer.cloud` only** — open without password on maintainer-patched and Convex pages, AES-256-GCM password-protected elsewhere; GitHub repos link there.

Full technical write-ups: **[profexer.cloud/blog](https://profexer.cloud/blog/)** · Live index: **[WebCracy researcher index](https://cve.webcracy.ch/researcher/jennofrie-daguil)**

<br/>

---

## Maintainer Responses & Upstream Fixes

PoC code is published on **`profexer.cloud` only** (never as runnable exploit scripts in my GitHub repositories). Where the maintainer replied and applied a fix upstream — and for all three Convex Auth advisories — the PoC walkthrough, script and reproduction steps are **open on `profexer.cloud` without a password**. Unpatched findings keep password-protected PoCs on site.

| CVE | Product | Maintainer engagement & fix | PoC on profexer.cloud |
|---|---|---|---|
| [`CVE-2026-159417`](https://www.cve.org/CVERecord?id=CVE-2026-159417) | Convex Auth | Fixed in `@convex-dev/auth` **0.0.99** ([`a0474d3`](https://github.com/convex/convex-auth/commit/a0474d3b8fa2757fb2c24915603e65aaea94c88a), `GHSA-v5f6-vr9p-5pr6`; Nicolas Ettlin remediation developer) | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-159417/#exploitation) |
| [`CVE-2026-159420`](https://www.cve.org/CVERecord?id=CVE-2026-159420) | Convex Auth | Fixed in `@convex-dev/auth` **0.0.100** ([`7a5faf91`](https://github.com/convex/convex-auth/commit/7a5faf91323a411acb3cfea4faa96c74cc480769), `GHSA-2rvq-qw9x-f762`; Nicolas Ettlin) | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-159420/#exploitation) |
| [`CVE-2026-159421`](https://www.cve.org/CVERecord?id=CVE-2026-159421) | Convex Auth | Fixed in **0.0.98**, complete fix in **0.0.100** (follow-up [GHSA-jrf4-9rqv-jq54](https://github.com/convex/convex-auth/security/advisories/GHSA-jrf4-9rqv-jq54); Nicolas Ettlin) | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-159421/#exploitation) |
| [`CVE-2026-160840`](https://www.cve.org/CVERecord?id=CVE-2026-160840) | FS PBX | Maintainer `nemerald-voip` **replied on issue #752** and shipped fix in **v2.4.0** ([`1d2afe17`](https://github.com/nemerald-voip/fspbx/commit/1d2afe1759ceda4ff0426311235bc2c200bb9ed3), [release](https://github.com/nemerald-voip/fspbx/releases/tag/v2.4.0); remediation developer credit) | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-160840/#exploitation) |
| [`CVE-2026-160845`](https://www.cve.org/CVERecord?id=CVE-2026-160845) | kafe2 | [`JohannesGaessler`](https://github.com/JohannesGaessler) **replied on #267** ("Fixed on dev via 5d8e771") and closed issue — `yaml.SafeLoader` fix on `dev` ([`5d8e771`](https://github.com/PhiLFitters/kafe2/commit/5d8e771a774c1d5353c90f271477f90d42f41e33)), no tagged release yet | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-160845/#exploitation) |
| [`CVE-2026-163525`](https://www.cve.org/CVERecord?id=CVE-2026-163525) | Anchr | Maintainer [`muety`](https://github.com/muety) **replied on #94** and committed [`364ce181`](https://github.com/muety/anchr/commit/364ce181ae19d58c86d00d64a16123a5b81067a2) + [`2f403f5c`](https://github.com/muety/anchr/commit/2f403f5cd7910f4a679838c9fd1392d533de6880) on `master` (Ferdinand Mütsch remediation developer); no tag after 3.7.3 yet | [Public PoC — no password](https://profexer.cloud/blog/cve-2026-163525/#exploitation) |

Also documented with fix status on `profexer.cloud`: `madong-code` closed `CVE-2026-160838` and `CVE-2026-160839` with fix commits on the default branch (no text comment; PoC remains password-gated), and `CloudPaste` `CVE-2026-163524` has a referenced fix commit (`36f1df79`) not yet merged into `main`.

<br/>

---

## Published CVE Contributions

**37 published CVEs** through the VulnCheck CNA, credited to **Jennofrie Daguil** (handle: Profex0r). Scores, CWEs and credit types are from official cveawg records. Sorted by CVSS v4.0. Status checked 1 Jan 2027.

**By technology domain:** [Web & API Applications (15)](https://profexer.cloud/blog/?domain=web-api) · [Authentication & Identity (3)](https://profexer.cloud/blog/?domain=auth-identity) · [ICS / SCADA & Industrial (5)](https://profexer.cloud/blog/?domain=ics-scada) · [IoT & Embedded Systems (5)](https://profexer.cloud/blog/?domain=iot-embedded) · [Network & Communication Services (2)](https://profexer.cloud/blog/?domain=network-comms) · [Scientific & ML Software (7)](https://profexer.cloud/blog/?domain=scientific-data)

| CVE (Official Record) | Finding (links to write-up) · CWE · CVSS v4.0 · Fix status | Technology Domain | Repo · PoC |
|---|---|---|---|
| [CVE-2026-159417](https://www.cve.org/CVERecord?id=CVE-2026-159417) | [Convex Auth](https://profexer.cloud/blog/cve-2026-159417/) — Cross-channel OTP account takeover (`CWE-287` · **9.3 Critical**) · Fixed in 0.0.99 | [Auth & Identity](https://profexer.cloud/blog/?domain=auth-identity) | [GitHub](https://github.com/jennofrie/CVE-2026-159417) · [PoC](https://profexer.cloud/blog/cve-2026-159417/#exploitation) |
| [CVE-2026-160551](https://www.cve.org/CVERecord?id=CVE-2026-160551) | [SadFile](https://profexer.cloud/blog/cve-2026-160551/) — islogin() execution-after-redirect auth bypass (`CWE-698` · **9.3 Critical**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160551) |
| [CVE-2026-160555](https://www.cve.org/CVERecord?id=CVE-2026-160555) | [brook-web](https://profexer.cloud/blog/cve-2026-160555/) — Unauthenticated OS command injection (`CWE-78` · **9.3 Critical**) · No fix listed on record | [Network & Comms](https://profexer.cloud/blog/?domain=network-comms) | [GitHub](https://github.com/jennofrie/CVE-2026-160555) |
| [CVE-2026-159420](https://www.cve.org/CVERecord?id=CVE-2026-159420) | [Convex Auth](https://profexer.cloud/blog/cve-2026-159420/) — Sign-in rate-limit key bypass (`CWE-307` · **9.1 Critical**) · Fixed in 0.0.100 | [Auth & Identity](https://profexer.cloud/blog/?domain=auth-identity) | [GitHub](https://github.com/jennofrie/CVE-2026-159420) · [PoC](https://profexer.cloud/blog/cve-2026-159420/#exploitation) |
| [CVE-2026-159421](https://www.cve.org/CVERecord?id=CVE-2026-159421) | [Convex Auth](https://profexer.cloud/blog/cve-2026-159421/) — Verification-code brute force (unbound lookup) (`CWE-307` · **9.1 Critical**) · Fixed in 0.0.98; complete in 0.0.100 ² | [Auth & Identity](https://profexer.cloud/blog/?domain=auth-identity) | [GitHub](https://github.com/jennofrie/CVE-2026-159421) · [PoC](https://profexer.cloud/blog/cve-2026-159421/#exploitation) |
| [CVE-2026-160556](https://www.cve.org/CVERecord?id=CVE-2026-160556) | [omxremote](https://profexer.cloud/blog/cve-2026-160556/) — Path traversal file deletion (`CWE-22` · **8.8 High**) · No fix listed on record | [IoT & Embedded](https://profexer.cloud/blog/?domain=iot-embedded) | [GitHub](https://github.com/jennofrie/CVE-2026-160556) |
| [CVE-2026-160237](https://www.cve.org/CVERecord?id=CVE-2026-160237) | [PwnDrop](https://profexer.cloud/blog/cve-2026-160237/) — WebDAV PUT file truncation, missing authorisation (`CWE-862` · **8.8 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160237) |
| [CVE-2026-160445](https://www.cve.org/CVERecord?id=CVE-2026-160445) | [Mouthful](https://profexer.cloud/blog/cve-2026-160445/) — Password login bypass on OAuth-only instances (`CWE-287` · **8.8 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160445) |
| [CVE-2026-160553](https://www.cve.org/CVERecord?id=CVE-2026-160553) | [Gossa](https://profexer.cloud/blog/cve-2026-160553/) — Hidden dotfile protection bypass via /rpc (`CWE-41` · **8.8 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160553) |
| [CVE-2026-160560](https://www.cve.org/CVERecord?id=CVE-2026-160560) | [iot-master](https://profexer.cloud/blog/cve-2026-160560/) — Arbitrary account password reset (`CWE-862` · **8.7 High**) · No fix listed on record | [IoT & Embedded](https://profexer.cloud/blog/?domain=iot-embedded) | [GitHub](https://github.com/jennofrie/CVE-2026-160560) |
| [CVE-2026-160446](https://www.cve.org/CVERecord?id=CVE-2026-160446) | [L-Shop](https://profexer.cloud/blog/cve-2026-160446/) — Payment callback forgery (`CWE-345` · **8.7 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160446) |
| [CVE-2026-160552](https://www.cve.org/CVERecord?id=CVE-2026-160552) | [canSnippet](https://profexer.cloud/blog/cve-2026-160552/) — Blind SQL injection via tags (`CWE-89` · **8.7 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160552) |
| [CVE-2026-160554](https://www.cve.org/CVERecord?id=CVE-2026-160554) | [ZanborPanel](https://profexer.cloud/blog/cve-2026-160554/) — SQL injection in Zarinpal callback (`CWE-89` · **8.7 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160554) |
| [CVE-2026-160558](https://www.cve.org/CVERecord?id=CVE-2026-160558) | [OSHMI](https://profexer.cloud/blog/cve-2026-160558/) — Local file read via file: scheme bypass (`CWE-180` · **8.7 High**) · No fix listed on record | [ICS / SCADA](https://profexer.cloud/blog/?domain=ics-scada) | [GitHub](https://github.com/jennofrie/CVE-2026-160558) |
| [CVE-2026-160839](https://www.cve.org/CVERecord?id=CVE-2026-160839) | [madong-admin](https://profexer.cloud/blog/cve-2026-160839/) — Unauthenticated config secret read (`CWE-862` · **8.7 High**) · Closed with fix commit on default branch (record <= 5.1.6) | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160839) |
| [CVE-2026-162535](https://www.cve.org/CVERecord?id=CVE-2026-162535) | [piflow](https://profexer.cloud/blog/cve-2026-162535/) — Unauthenticated workspace file download (`CWE-306` · **8.7 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-162535) |
| [CVE-2026-160845](https://www.cve.org/CVERecord?id=CVE-2026-160845) | [kafe2](https://profexer.cloud/blog/cve-2026-160845/) — Code execution via unsafe YAML config loading (`CWE-502` · **8.5 High**) · Fix on dev, unreleased ³ | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-160845) · [PoC](https://profexer.cloud/blog/cve-2026-160845/#exploitation) |
| [CVE-2026-160846](https://www.cve.org/CVERecord?id=CVE-2026-160846) | [CellProfiler](https://profexer.cloud/blog/cve-2026-160846/) — Code execution via classifier model file (`CWE-502` · **8.5 High**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-160846) |
| [CVE-2026-161562](https://www.cve.org/CVERecord?id=CVE-2026-161562) | [ModelScope](https://profexer.cloud/blog/cve-2026-161562/) — Unsafe deserialisation of MTCNN .npy weights (`CWE-502` · **8.5 High**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-161562) |
| [CVE-2026-161564](https://www.cve.org/CVERecord?id=CVE-2026-161564) | [SpeechBrain](https://profexer.cloud/blog/cve-2026-161564/) — Unsafe deserialisation in k-means checkpoint loader (`CWE-502` · **8.5 High**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-161564) |
| [CVE-2026-161565](https://www.cve.org/CVERecord?id=CVE-2026-161565) | [OCELOT](https://profexer.cloud/blog/cve-2026-161565/) — Unsafe deserialisation of .npz field files (`CWE-502` · **8.5 High**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-161565) |
| [CVE-2026-163738](https://www.cve.org/CVERecord?id=CVE-2026-163738) | [SModelS](https://profexer.cloud/blog/cve-2026-163738/) — SLHA qnumbers eval() code execution (`CWE-95` · **8.5 High**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-163738) |
| [CVE-2026-160219](https://www.cve.org/CVERecord?id=CVE-2026-160219) | [ScadaBR](https://profexer.cloud/blog/cve-2026-160219/) — HTTP Retriever SSRF (`CWE-918` · **8.3 High**) · No fix listed on record | [ICS / SCADA](https://profexer.cloud/blog/?domain=ics-scada) | [GitHub](https://github.com/jennofrie/CVE-2026-160219) |
| [CVE-2026-160840](https://www.cve.org/CVERecord?id=CVE-2026-160840) | [FS PBX](https://profexer.cloud/blog/cve-2026-160840/) — Cross-tenant bulk domain deletion (`CWE-862` · **7.2 High**) · Fixed in 2.4.0 | [Network & Comms](https://profexer.cloud/blog/?domain=network-comms) | [GitHub](https://github.com/jennofrie/CVE-2026-160840) · [PoC](https://profexer.cloud/blog/cve-2026-160840/#exploitation) |
| [CVE-2026-160557](https://www.cve.org/CVERecord?id=CVE-2026-160557) | [PyScada](https://profexer.cloud/blog/cve-2026-160557/) — Group-permission write bypass (`CWE-862` · **7.1 High**) · No fix listed on record | [ICS / SCADA](https://profexer.cloud/blog/?domain=ics-scada) | [GitHub](https://github.com/jennofrie/CVE-2026-160557) |
| [CVE-2026-160838](https://www.cve.org/CVERecord?id=CVE-2026-160838) | [madong-admin-saas](https://profexer.cloud/blog/cve-2026-160838/) — Menu delete missing authorisation (`CWE-862` · **7.1 High**) · Closed with fix commits on default branch (record <= 5.2.1) | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-160838) |
| [CVE-2026-162534](https://www.cve.org/CVERecord?id=CVE-2026-162534) | [piflow](https://profexer.cloud/blog/cve-2026-162534/) — Skill package path traversal write (`CWE-22` · **7.1 High**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-162534) |
| [CVE-2026-160561](https://www.cve.org/CVERecord?id=CVE-2026-160561) | [iot-master](https://profexer.cloud/blog/cve-2026-160561/) — Unauthenticated file upload (`CWE-306` · **6.9 Medium**) · No fix listed on record | [IoT & Embedded](https://profexer.cloud/blog/?domain=iot-embedded) | [GitHub](https://github.com/jennofrie/CVE-2026-160561) |
| [CVE-2026-160559](https://www.cve.org/CVERecord?id=CVE-2026-160559) | [OSHMI](https://profexer.cloud/blog/cve-2026-160559/) — Blind SQL injection in tagfind (`CWE-89` · **6.9 Medium**) · No fix listed on record | [ICS / SCADA](https://profexer.cloud/blog/?domain=ics-scada) | [GitHub](https://github.com/jennofrie/CVE-2026-160559) |
| [CVE-2026-163739](https://www.cve.org/CVERecord?id=CVE-2026-163739) | [Mindee docTR](https://profexer.cloud/blog/cve-2026-163739/) — Dataset archive extraction path traversal (`CWE-22` · **6.8 Medium**) · No fix listed on record | [Scientific & ML](https://profexer.cloud/blog/?domain=scientific-data) | [GitHub](https://github.com/jennofrie/CVE-2026-163739) |
| [CVE-2026-158826](https://www.cve.org/CVERecord?id=CVE-2026-158826) | [Flextype CMS](https://profexer.cloud/blog/cve-2026-158826/) — Entries REST API incorrect authorisation (`CWE-863` · **5.3 Medium**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/cve-2026-158826) |
| [CVE-2026-163524](https://www.cve.org/CVERecord?id=CVE-2026-163524) | [CloudPaste](https://profexer.cloud/blog/cve-2026-163524/) — Paste URL proxy SSRF (`CWE-918` · **5.3 Medium**) · Unmerged fix commit referenced (not on main) | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-163524) |
| [CVE-2026-161563](https://www.cve.org/CVERecord?id=CVE-2026-161563) | [MyBibliotheca](https://profexer.cloud/blog/cve-2026-161563/) — SSRF via redirect in cover replacement (`CWE-918` · **5.3 Medium**) · No fix listed on record | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-161563) |
| [CVE-2026-163525](https://www.cve.org/CVERecord?id=CVE-2026-163525) | [Anchr](https://profexer.cloud/blog/cve-2026-163525/) — Remote page metadata SSRF (`CWE-918` · **5.3 Medium**) · Fix on master (364ce18), no tag yet | [Web & API](https://profexer.cloud/blog/?domain=web-api) | [GitHub](https://github.com/jennofrie/CVE-2026-163525) · [PoC](https://profexer.cloud/blog/cve-2026-163525/#exploitation) |
| [CVE-2026-163526](https://www.cve.org/CVERecord?id=CVE-2026-163526) | [WebThings Gateway](https://profexer.cloud/blog/cve-2026-163526/) — Cross-Thing action IDOR (`CWE-639` · **5.3 Medium**) · No fix listed on record | [IoT & Embedded](https://profexer.cloud/blog/?domain=iot-embedded) | [GitHub](https://github.com/jennofrie/CVE-2026-163526) |
| [CVE-2027-26554](https://www.cve.org/CVERecord?id=CVE-2027-26554) | [PyScada](https://profexer.cloud/blog/cve-2027-26554/) — form_read_all_task group permission bypass (`CWE-862` · **5.3 Medium**) · No fix listed on record | [ICS / SCADA](https://profexer.cloud/blog/?domain=ics-scada) | [GitHub](https://github.com/jennofrie/CVE-2027-26554) |
| [CVE-2026-163523](https://www.cve.org/CVERecord?id=CVE-2026-163523) | [WebThings Gateway](https://profexer.cloud/blog/cve-2026-163523/) — OAuth scope prefix collision bypass (`CWE-863` · **2.3 Low**) · No fix listed on record | [IoT & Embedded](https://profexer.cloud/blog/?domain=iot-embedded) | [GitHub](https://github.com/jennofrie/CVE-2026-163523) |

² [GHSA-jrf4-9rqv-jq54](https://github.com/convex/convex-auth/security/advisories/GHSA-jrf4-9rqv-jq54), a follow-up advisory credited to another researcher, found the `0.0.98` fix incomplete. Upgrade to **0.0.100 or later**.
³ Fix committed on `dev` on 28 Dec 2026 ([`5d8e771`](https://github.com/PhiLFitters/kafe2/commit/5d8e771a774c1d5353c90f271477f90d42f41e33)); latest tagged release `v2.11.0` remains affected.

<br/>

---

## Convex Auth Technical Write-ups

Technical write-ups and public reference PoCs (no password required on `profexer.cloud`) for my three published advisories in `@convex-dev/auth` — all fixed upstream by the maintainer (Nicolas Ettlin credited as remediation developer on all three records).

Three advisories in `@convex-dev/auth`, each fixed by the maintainer (Nicolas Ettlin, credited as remediation developer on all three CVE records).

### CVE-2026-159417: cross-channel parameter confusion account takeover (fixed in 0.0.99)

- **Package & scope:** `@convex-dev/auth` `< 0.0.99` (patched in `0.0.99`; official affected range per cveawg: `< 0.0.99`)
- **Weakness & score:** `CWE-287` Improper Authentication · CVSS v4.0 **9.3 Critical** · CVSS v3.1 **9.1 Critical**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159417) · [GHSA-v5f6-vr9p-5pr6](https://github.com/convex/convex-auth/security/advisories/GHSA-v5f6-vr9p-5pr6) · [Fix commit a0474d3](https://github.com/convex/convex-auth/commit/a0474d3b8fa2757fb2c24915603e65aaea94c88a) · [Full write-up](https://profexer.cloud/blog/cve-2026-159417/) · [Public PoC (no password)](https://profexer.cloud/blog/cve-2026-159417/#exploitation)

**Root cause**
In `src/server/implementation/mutations/createVerificationCode.ts` (tag `v0.0.98`), `createVerificationCodeImpl()` accepted `email` and `phone` as two independent optional parameters. Account lookup used `email ?? phone!` (line 48), but the code generator received the entire `{ email, phone }` object (line 72) and stored both values verbatim as `emailVerified` and `phoneVerified` columns on one verification-code row (lines 109–110).

On redemption, `verifyCodeOnly()` in `verifyCodeAndSignIn.ts` (lines 237–256) built the verification `profile` from both `emailVerified` and `phoneVerified` on the row without filtering either flag by the delivering channel's `methodProvider.type`. Because those columns store the identifier strings themselves, a code delivered through an email provider could also carry and assert an unverified phone identifier as verified (and symmetrically on a phone provider with an email flag). In an application configured with a phone (SMS) sign-in provider, that cross-channel flag confusion enabled unauthenticated account takeover or binding an arbitrary phone number as verified.

**Affected configurations**
- Affected: `@convex-dev/auth < 0.0.99` with a phone sign-in provider (`type: "phone"`) configured alongside email code sign-in.
- Not affected: applications without a phone sign-in provider, and `@convex-dev/auth` 2.x (no phone login support).

**Upstream fix & remediation**
Fix commit [`a0474d3`](https://github.com/convex/convex-auth/commit/a0474d3b8fa2757fb2c24915603e65aaea94c88a) (released in **`0.0.99`**) resolves a single channel-correct `identifier` (`provider.type === "email" ? email : phone`), rejects non-code providers, derives lookup, profile and stored verification fields solely from that identifier, and filters `emailVerified` / `phoneVerified` by `methodProvider.type` during redemption.

Upgrade with `npm install @convex-dev/auth@^0.0.99` and redeploy. Self-hosted and local deployments do not receive Convex cloud runtime mitigations and must upgrade the package dependency directly (modifying the library via patching tools also bypasses pattern mitigations).

### CVE-2026-159420: sign-in rate-limit key bypass (fixed in 0.0.100)

- **Package & scope:** `@convex-dev/auth` `< 0.0.100` (patched in `0.0.100`)
- **Weakness & score:** `CWE-307` Improper Restriction of Excessive Authentication Attempts · CVSS v4.0 **9.1 Critical** · CVSS v3.1 **7.4 High**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159420) · [GHSA-2rvq-qw9x-f762](https://github.com/convex/convex-auth/security/advisories/GHSA-2rvq-qw9x-f762) · [Fix commit 7a5faf91](https://github.com/convex/convex-auth/commit/7a5faf91323a411acb3cfea4faa96c74cc480769) · [Full write-up](https://profexer.cloud/blog/cve-2026-159420/) · [Public PoC (no password)](https://profexer.cloud/blog/cve-2026-159420/#exploitation)

**Root cause**
In `src/server/implementation/mutations/verifyCodeAndSignIn.ts` (tag `v0.0.99`, lines 45–74), `verifyCodeAndSignInImpl()` computed the rate-limit `identifier` directly from the raw client-supplied string `args.params.email ?? args.params.phone`. Both `isSignInRateLimited(ctx, identifier, config)` and `recordFailedSignIn(ctx, identifier, config)` operated on that client-controlled string.

Meanwhile, `verifyCodeOnly()` (lines 172–181) resolved and bound the verification code to the target account (`args.accountId` directly, skipping the `providerAccountId !== identifier` comparison whenever `args.accountId` was supplied) or used a profile email after normalization. Where an application's `profile` function normalized email (such as trimming or lowercasing) or in `accountId`-bound code flows, different client-supplied `params.email` strings mapped to the same underlying account while occupying separate rate-limit buckets — letting failed attempts accumulate on throwaway keys so the real account's limiter never tripped.

**Affected configurations**
- Requires `verify` or `reset` code flows on the credentials provider (or custom `ConvexCredentials` email/phone code flows) with a `profile` function returning a value that can differ from client `params.email`, or an account-bound `accountId` flow where `params.email` decouples from `accountId`, plus knowledge of the victim's email.
- Not affected per upstream GHSA: default credentials-provider usage returning `params.email` unchanged without `verify`/`reset`, OAuth/OIDC/Anonymous-only or standalone email/phone OTP-only setups, and `@convex-dev/auth` `2.0.0+`.

**Upstream fix & remediation**
Fix commit [`7a5faf91`](https://github.com/convex/convex-auth/commit/7a5faf91323a411acb3cfea4faa96c74cc480769) (released in **`0.0.100`**) derives the rate-limit `identifier` from the target account record itself — `(await ctx.db.get(args.accountId))?.providerAccountId` — whenever `args.accountId` is present, and adds type validation for `code`, `email` and `phone` parameters before computing the canonical identifier.

Upgrade with `npm install @convex-dev/auth@^0.0.100` and redeploy. Cloud, self-hosted and local deployments run this code inside their own Convex deployment, so all must update the package dependency. Upstream also suggests reviewing `auth:signIn` call volume for unusual spikes.

### CVE-2026-159421: unbound verification-code brute force via rate-limit skip (fixed in 0.0.98, completed in 0.0.100)

- **Package & scope:** `@convex-dev/auth` `0.0.25` up to `< 0.0.98` (first installable fixed release: `0.0.98`)
- **Weakness & score:** `CWE-307` Improper Restriction of Excessive Authentication Attempts · CVSS v4.0 **9.1 Critical** · CVSS v3.1 **7.4 High**
- **References:** [Official CVE record](https://www.cve.org/CVERecord?id=CVE-2026-159421) · [GHSA-hmvv-g278-4x95](https://github.com/convex/convex-auth/security/advisories/GHSA-hmvv-g278-4x95) · [Fix commit 5a14a6d](https://github.com/convex/convex-auth/commit/5a14a6df2ef68bf6eead2a00d1df76c957af13ad) · [Full write-up](https://profexer.cloud/blog/cve-2026-159421/) · [Public PoC (no password)](https://profexer.cloud/blog/cve-2026-159421/#exploitation)

> **Follow-up (added 30 Dec 2026):** the maintainer later published [GHSA-jrf4-9rqv-jq54](https://github.com/convex/convex-auth/security/advisories/GHSA-jrf4-9rqv-jq54), "incomplete fix for GHSA-hmvv-g278-4x95", credited to another researcher. It lists `>= 0.0.97, < 0.0.100` as vulnerable and `0.0.100` as patched. **Upgrade to 0.0.100 or later.** The original write-up below is unchanged.

**Root cause**
Three properties in `@convex-dev/auth` combined to allow unauthenticated brute force of low-entropy verification codes:
1. **Rate limiting skipped when identifier is undefined:** in `verifyCodeAndSignIn.ts` (tag `v0.0.96`, lines 41–70), both `isSignInRateLimited` and `recordFailedSignIn` sat inside `if (identifier !== undefined)`. Omitting both `email` and `phone` from `params` made `identifier === undefined` and bypassed rate-limit checks and failure recording. `signIn.ts:57–65` also routed `provider === null` calls with a `code` directly to code verification.
2. **Global lookup by code hash alone:** `verifyCodeOnly()` (lines 120–135) looked up the verification-code row solely by `sha256(code)` in the global `code` index, without an account or identifier predicate in the query.
3. **Pass-through verifier check and low-entropy codes:** the `verificationCode.verifier !== verifier` check (line 132) passed whenever `verifier` was unset on the row and omitted by the caller, and pre-fix code had no minimum-entropy guard for unbound codes. A matching live code was consumed and returned its owning `userId`, issuing a session for that account.

**Affected configurations**
- Applications using email/phone verification codes with custom short low-entropy `generateVerificationToken` codes and code rows without a separate `verifier` value.
- Not affected per upstream GHSA: OAuth, OIDC, `Anonymous`-only, or default non-`verify`/`reset` flows, `@convex-dev/auth` `2.0.0-alpha.1+`, and high-entropy default tokens when properly bound.

**Upstream fix & remediation**
Fix commit [`5a14a6d`](https://github.com/convex/convex-auth/commit/5a14a6df2ef68bf6eead2a00d1df76c957af13ad) (published in **`0.0.98`**) adds three defenses inside code verification: rejects low-entropy codes (`< 20` characters) when neither `accountId` nor `identifier` is supplied and no `verifier` protects the code; rejects `args.accountId` mismatch with the code row's `accountId`; and rejects `identifier` mismatch with `account.providerAccountId`. `accountId` is also threaded through from `signIn.ts`.

Upgrade with `npm install @convex-dev/auth@^0.0.98` and use high-entropy custom token generators. Do not pin `0.0.97` — upstream published that tag to npm without build output, making `0.0.98` the first installable fixed release.


---

## Full Write-ups and PoC

<div align="center">

[![Research Site](https://img.shields.io/badge/profexer.cloud-Visit_Research_Site-f85149?style=for-the-badge&labelColor=0d1117)](https://profexer.cloud)
&nbsp;
[![CVE Write-ups](https://img.shields.io/badge/37_CVE_Write--ups-Open_Blog-58a6ff?style=for-the-badge&labelColor=0d1117)](https://profexer.cloud/blog/)

</div>

> Complete technical write-ups are published on **[profexer.cloud](https://profexer.cloud/blog/)**. PoCs and reproduction steps are hosted on `profexer.cloud` only: **public (no password)** for maintainer-replied-and-fixed findings and Convex Auth, **password-protected (AES-256-GCM)** for unpatched CVEs. My GitHub write-up repositories contain root-cause analysis and diagrams only and link back to the corresponding `profexer.cloud` page.

<br/>

---

## Technical Focus & Certifications

My technical focus spans these complementary offensive security areas:

- **Red Team Operations & Active Directory**  
  Internal network security assessments, Active Directory attack-path analysis, multi-cloud security and practical enterprise adversary simulations.  
  `C-ADPenX` · `AD-RTS` · `eCPPT` · `CRTA` · `MCRTA`

- **Web & API Application Security**  
  In-depth application security assessments, focusing on authentication, authorisation, access control and business logic vulnerabilities.  
  `eWPTX` · `CAPen`

- **AI & Agentic AI Security**  
  Offensive security testing and adversarial evaluation of AI/ML applications and agentic systems.  
  `C-AgAIPen` · `OCO-AI`

- **Independent Vulnerability Research**  
  Source-code and bytecode auditing security research, isolated laboratory validation, reproducible proof-of-concept development, technical documentation and responsible vulnerability disclosure.

### Verified Certifications

Each entry links to the issuer's own verification page. Two issuers have no per-certificate URL. For SecOps Group certificates, enter the certificate ID and the first name **Jennofrie** at the validation page.

| Credential | Issuer | Verify |
|---|---|---|
| Certified Professional Penetration Tester (eCPPT) | INE Security | [certs.ine.com](https://certs.ine.com/89ec98fb-ee5b-4118-a032-20dbb3a9d171) |
| Web Application Penetration Tester eXtreme (eWPTX) | INE Security | [certs.ine.com](https://certs.ine.com/306cc982-e8bc-48ad-a600-4e530b4c1d80) |
| Certified Active Directory Pentesting eXpert v2 (C-ADPenX), passed with Merit | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12229879 |
| Certified AppSec Pentester (CAPen), passed with Merit | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12225617 |
| Certified Red Team Analyst (CRTA) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/69fd6f31bda8afb3718ce6f2) |
| Certified Active Directory Red Team Specialist (AD-RTS) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6b2153e1ac50ea85f6effa8d) |
| Certified Multi-Cloud Red Team Analyst (MCRTA) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6a0242691b56196d1f23a2c8) |

**AI security & red-team training**

| Credential | Issuer | Verify |
|---|---|---|
| Certified Agentic AI Pentester (C-AgAIPen) | The SecOps Group | [pentestingexams.com](https://pentestingexams.com/certificate-validation/), ID 12246112 |
| Offensive Cyber Operations with AI (OCO-AI) | CyberWarFare Labs | [labs.cyberwarfare.live](https://labs.cyberwarfare.live/credential/achievement/6b21ca21f35c64680ada0188) |


<br/>

---

## Tradecraft

<div align="center">

![Red Team Operations](https://img.shields.io/badge/Red_Team_Operations-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Active Directory](https://img.shields.io/badge/Active_Directory-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Web Application Security](https://img.shields.io/badge/Web_Application_Security-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![API Security](https://img.shields.io/badge/API_Security-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![AI Security](https://img.shields.io/badge/AI_Security-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Vulnerability Research](https://img.shields.io/badge/Vulnerability_Research-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Source Code Auditing](https://img.shields.io/badge/Source_Code_Auditing-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Windows Internals](https://img.shields.io/badge/Windows_Internals-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Payload Obfuscation](https://img.shields.io/badge/Payload_Obfuscation-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)
![ICS Security](https://img.shields.io/badge/ICS_Security-0d1117?style=flat-square&color=0d1117&labelColor=0d1117)

<br/>

![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=58a6ff)
![Rust](https://img.shields.io/badge/Rust-0d1117?style=flat-square&logo=rust&logoColor=f85149)
![Go](https://img.shields.io/badge/Go-0d1117?style=flat-square&logo=go&logoColor=00ADD8)
![C](https://img.shields.io/badge/C-0d1117?style=flat-square&logo=c&logoColor=58a6ff)
![C%23](https://img.shields.io/badge/C%23-0d1117?style=flat-square&logo=csharp&logoColor=9b59b6)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=flat-square&logo=gnubash&logoColor=58a6ff)
![PowerShell](https://img.shields.io/badge/PowerShell-0d1117?style=flat-square&logo=powershell&logoColor=58a6ff)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=3178c6)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-0d1117?style=flat-square&logo=kalilinux&logoColor=58a6ff)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=2496ED)

</div>

<br/>


---

## Research Impact

<div align="center">

<img src="https://img.shields.io/badge/Published_CVEs-37-f85149?style=flat-square&labelColor=0d1117&color=f85149" alt="37 Published CVEs"/>
&nbsp;
<img src="https://img.shields.io/badge/Critical_CVSS_v4-5-f85149?style=flat-square&labelColor=0d1117" alt="5 Critical CVSS v4.0"/>
&nbsp;
<img src="https://img.shields.io/badge/High_CVSS_v4-22-d29922?style=flat-square&labelColor=0d1117" alt="22 High CVSS v4.0"/>
&nbsp;
<img src="https://img.shields.io/badge/High_or_Critical-73.0%25-3fb950?style=flat-square&labelColor=0d1117" alt="73.0% High or Critical"/>
&nbsp;
<img src="https://img.shields.io/badge/Max_CVSS_v3.1-9.8-58a6ff?style=flat-square&labelColor=0d1117" alt="Max CVSS v3.1 9.8"/>

</div>

| Domain | Verified Research Impact |
|---|---|
| **Authentication & Identity Frameworks** | **3 Critical advisories** in `@convex-dev/auth` (CVSS v4.0 `9.3`, `9.1`, `9.1`) — fixed upstream by Convex; public reference PoCs on site. [Browse domain →](https://profexer.cloud/blog/?domain=auth-identity) |
| **Web & API Applications** | **15 published CVEs** including Critical auth bypass in SadFile (CVSS v3.1 `9.8`, CVSS v4.0 `9.3`), payment callback forgery in L-Shop, Mouthful OAuth login bypass, SSRFs and access-control flaws. [Browse domain →](https://profexer.cloud/blog/?domain=web-api) |
| **ICS / SCADA & Industrial** | **5 published CVEs** across ScadaBR, PyScada (2) and OSHMI (2) — HTTP retriever SSRF, group-permission read/write bypasses, local file read and blind SQL injection. [Browse domain →](https://profexer.cloud/blog/?domain=ics-scada) |
| **IoT & Embedded Systems** | **5 published CVEs** spanning iot-master password-reset/upload, WebThings Gateway OAuth scope and action IDOR flaws, and omxremote traversal deletion. [Browse domain →](https://profexer.cloud/blog/?domain=iot-embedded) |
| **Network & Communication Services** | **2 published CVEs** — brook-web unauthenticated OS command injection (`9.3` v4.0 / `9.8` v3.1) and FS PBX cross-tenant bulk domain deletion (fixed in v2.4.0). [Browse domain →](https://profexer.cloud/blog/?domain=network-comms) |
| **Scientific & ML Software** | **7 published CVEs** in scientific and ML software — ModelScope, SpeechBrain, OCELOT, CellProfiler, kafe2, SModelS `eval()` and Mindee docTR dataset extraction. [Browse domain →](https://profexer.cloud/blog/?domain=scientific-data) |

<br/>

---

## Independent Indexes & Disclosure

- **Live researcher index (WebCracy):** [cve.webcracy.ch/researcher/jennofrie-daguil](https://cve.webcracy.ch/researcher/jennofrie-daguil) — updates independently as new CVEs publish.
- **GCVE / CIRCL Vulnerability-Lookup:** [GCVE — Jennofrie Daguil](https://db.gcve.eu/credits/Jennofrie%20Daguil) · [CIRCL — Jennofrie Daguil](https://cve.circl.lu/credits/Jennofrie%20Daguil)
- **Research blog & full CVE index:** [profexer.cloud/blog](https://profexer.cloud/blog/) · [profexer.cloud/cves](https://profexer.cloud/cves) · [Model files are code](https://profexer.cloud/research/model-files-are-code/) · [Rescana analysis of Convex advisories](https://www.rescana.com/post/convex-auth-account-takeover-phone-sign-in-verification-code-brute-force-upgrade-now)
- **Disclosure:** I report vulnerabilities privately first where a maintainer contact exists, with a 90-day default window. Full policy: [profexer.cloud/disclosure](https://profexer.cloud/disclosure). Official CVE credit types (`finder` / `reporter`) and credited names above come verbatim from cveawg (`Jennofrie Daguil`: 35 `finder`, 2 `reporter`).

<br/>

---

## Connect

<div align="center">

[![Website](https://img.shields.io/badge/profexer.cloud-0d1117?style=flat-square&logo=googlechrome&logoColor=f85149)](https://profexer.cloud)
&nbsp;
[![Portfolio](https://img.shields.io/badge/profexor2.netlify.app-0d1117?style=flat-square&logo=netlify&logoColor=f85149)](https://profexor2.netlify.app)
&nbsp;
[![Web3](https://img.shields.io/badge/refyn.eth-0d1117?style=flat-square&logo=ethereum&logoColor=58a6ff)](https://www.refyn.eth)
&nbsp;
[![GitHub](https://img.shields.io/badge/jennofrie-0d1117?style=flat-square&logo=github&logoColor=ffffff)](https://github.com/jennofrie)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=58a6ff)](https://www.linkedin.com/in/jennofrie-daguil-194198398)

</div>

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:f85149&height=100&section=footer" width="100%"/>
</div>
