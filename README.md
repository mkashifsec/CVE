<div align="center">

# CVE Research Archive | Security Vulnerability Research

**Published vulnerability research · 2027 focus**

<img src="https://img.shields.io/badge/CVE%20records-9-2563eb?style=for-the-badge" alt="9 CVE records" />
<img src="https://img.shields.io/badge/Projects-2-0f766e?style=for-the-badge" alt="2 projects" />

A curated archive of CVE vulnerability research, security advisories, technical reports, remediation analysis, and responsible disclosures by mkashifsec.

[Browse 2027 CVE research](2027-CVE-Research/README.md) · [Browse 2026 CVE archive](2026-CVE-Research/README.md) · [Repository](https://github.com/mkashifsec/CVE)

</div>

---

## 2026 published CVE records

The following nine CVE records were published in 2026. New 2027 research will be indexed separately in the [CVE-2027 archive](2027-CVE-Research/README.md).

## Research at a glance

| Project | Records | Areas covered |
|---|---:|---|
| **ProcessWire** | 7 | Authorization, information disclosure, eval injection, stored XSS |
| **Tiny Tiny RSS** | 2 | Incorrect authorization, feed ownership checks |

## ProcessWire

| CVE | Finding | Classification | Public records |
|---|---|---|---|
| [CVE-2026-147272](2026-CVE-Research/CVE-2026-147272/report.md) | Blind disclosure through ProcessPageSearchLive | <img src="https://img.shields.io/badge/Information%20Disclosure-2563eb?style=flat-square" alt="Information Disclosure" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-hfxh-vxjv-hmx6) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-missing-authorization-via-processpagesearchlive) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147272) |
| [CVE-2026-147273](2026-CVE-Research/CVE-2026-147273/report.md) | Eval injection through template import / findPagesCode | <img src="https://img.shields.io/badge/PHP%20Code%20Injection-b91c1c?style=flat-square" alt="PHP Code Injection" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-9pr9-q2f6-hccv) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-eval-injection-via-template-import-findpagescode) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147273) |
| [CVE-2026-147274](2026-CVE-Research/CVE-2026-147274/report.md) | Restricted field disclosure through PageFrontEditSave | <img src="https://img.shields.io/badge/Information%20Disclosure-2563eb?style=flat-square" alt="Information Disclosure" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-6vpq-4h2j-mcph) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-missing-authorization-via-pagefronteditsave-response) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147274) |
| [CVE-2026-147275](2026-CVE-Research/CVE-2026-147275/report.md) | Unauthorized page cloning through ProcessPageClone | <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-3cx8-c792-xmqw) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-incorrect-authorization-via-processpageclone-page-cloning) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147275) |
| [CVE-2026-147276](2026-CVE-Research/CVE-2026-147276/report.md) | Restricted pagefile derivative access | <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-gc98-rjf7-xvhx) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-3.0.166-before-3.0.260-incorrect-authorization-in-secure-pagefile-serving) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147276) |
| [CVE-2026-147277](2026-CVE-Research/CVE-2026-147277/report.md) | Stored XSS in AdminThemeUikit navigation labels | <img src="https://img.shields.io/badge/Stored%20XSS-7c3aed?style=flat-square" alt="Stored XSS" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-9hgf-342c-vh8w) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-stored-xss-via-adminthemeuikit-navigation-labels) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147277) |
| [CVE-2026-147278](2026-CVE-Research/CVE-2026-147278/report.md) | Private Page Lister bookmark access | <img src="https://img.shields.io/badge/IDOR-b91c1c?style=flat-square" alt="IDOR" /> | [GHSA](https://github.com/processwire/processwire/security/advisories/GHSA-xpcq-6mr9-7376) · [VulnCheck](https://www.vulncheck.com/advisories/processwire-before-3.0.260-authorization-bypass-via-page-lister-bookmarks) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-147278) |

## Tiny Tiny RSS

| CVE | Finding | Classification | Public records |
|---|---|---|---|
| [CVE-2026-143970](2026-CVE-Research/CVE-2026-143970/report.md) | Category-scope bypass through is_cat | <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> | [GHSA](https://github.com/tt-rss/tt-rss/security/advisories/GHSA-jp5f-hphf-vrwp) · [VulnCheck](https://www.vulncheck.com/advisories/tiny-tiny-rss-before-commit-ca8a496-incorrect-authorization-via-is-cat-parameter) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143970) |
| [CVE-2026-143971](2026-CVE-Research/CVE-2026-143971/report.md) | Feed ownership bypass through API updateFeed | <img src="https://img.shields.io/badge/IDOR-b91c1c?style=flat-square" alt="IDOR" /> | [GHSA](https://github.com/tt-rss/tt-rss/security/advisories/GHSA-62wp-j9w3-4vrv) · [VulnCheck](https://www.vulncheck.com/advisories/tiny-tiny-rss-before-commit-321d846-authorization-bypass-via-api-updatefeed) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143971) |

## How to use this archive

- **Technical report:** Each CVE links to its dedicated report, including the vulnerability summary, impact, reproduction steps, and remediation.
- **Vendor advisory:** The GHSA link points to the project's published security advisory.
- **Third-party record:** VulnCheck links provide the CNA advisory details.
- **CVE record:** CVE.org links provide the canonical CVE record when available.

## Research and testing scope

The reports document security issues affecting the listed software versions. Reproduction should be performed only in a controlled lab or on systems for which explicit authorization has been granted. Consult the linked vendor/CNA records for authoritative affected-version, severity, and scoring metadata.

---

<sub>Maintained as a technical research archive. Report contents and external records may be updated as vendors and CVE databases revise their disclosures.</sub>
