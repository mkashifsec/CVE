# Published CVEs

<p align="left">
  <img src="https://img.shields.io/badge/Research-Public%20CVE%20Archive-111827?style=for-the-badge&logo=github&logoColor=white" alt="Public CVE Archive" />
  <img src="https://img.shields.io/badge/Records-9-2563eb?style=for-the-badge" alt="9 CVE records" />
  <img src="https://img.shields.io/badge/Year-2026-7c3aed?style=for-the-badge" alt="2026" />
</p>

A technical archive of nine published CVE records. Each record has a dedicated directory and report covering the affected component, security impact, reproduction procedure, and remediation references.

> Browse the [CVE-2026 index](CVE-2026/README.md) for a year-specific overview.

## Research overview

| Project | Published records | Focus |
|---|---:|---|
| **ProcessWire** | 7 | Authorization, information disclosure, code injection, and stored XSS |
| **Tiny Tiny RSS (tt-rss)** | 2 | Authorization and IDOR |

## ProcessWire

| CVE | GitHub Advisory | Finding |
|---|---|---|
| [CVE-2026-147272](CVE-2026/CVE-2026-147272/report.md) | [GHSA-hfxh-vxjv-hmx6](https://github.com/processwire/processwire/security/advisories/GHSA-hfxh-vxjv-hmx6) | Blind Disclosure via ProcessPageSearchLive <img src="https://img.shields.io/badge/Information%20Disclosure-2563eb?style=flat-square" alt="Information Disclosure" /> |
| [CVE-2026-147273](CVE-2026/CVE-2026-147273/report.md) | [GHSA-9pr9-q2f6-hccv](https://github.com/processwire/processwire/security/advisories/GHSA-9pr9-q2f6-hccv) | PHP Eval Injection via Template Import <img src="https://img.shields.io/badge/PHP%20Code%20Injection-b91c1c?style=flat-square" alt="PHP Code Injection" /> |
| [CVE-2026-147274](CVE-2026/CVE-2026-147274/report.md) | [GHSA-6vpq-4h2j-mcph](https://github.com/processwire/processwire/security/advisories/GHSA-6vpq-4h2j-mcph) | Restricted Data Disclosure via PageFrontEditSave <img src="https://img.shields.io/badge/Information%20Disclosure-2563eb?style=flat-square" alt="Information Disclosure" /> |
| [CVE-2026-147275](CVE-2026/CVE-2026-147275/report.md) | [GHSA-3cx8-c792-xmqw](https://github.com/processwire/processwire/security/advisories/GHSA-3cx8-c792-xmqw) | Unauthorized Page Cloning via ProcessPageClone <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> |
| [CVE-2026-147276](CVE-2026/CVE-2026-147276/report.md) | [GHSA-gc98-rjf7-xvhx](https://github.com/processwire/processwire/security/advisories/GHSA-gc98-rjf7-xvhx) | Secure Pagefile Derivative Access Bypass <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> |
| [CVE-2026-147277](CVE-2026/CVE-2026-147277/report.md) | [GHSA-9hgf-342c-vh8w](https://github.com/processwire/processwire/security/advisories/GHSA-9hgf-342c-vh8w) | Stored XSS in AdminThemeUikit Navigation Labels <img src="https://img.shields.io/badge/Stored%20XSS-7c3aed?style=flat-square" alt="Stored XSS" /> |
| [CVE-2026-147278](CVE-2026/CVE-2026-147278/report.md) | [GHSA-xpcq-6mr9-7376](https://github.com/processwire/processwire/security/advisories/GHSA-xpcq-6mr9-7376) | Shared Page Lister Bookmark Authorization Bypass <img src="https://img.shields.io/badge/IDOR-b91c1c?style=flat-square" alt="IDOR" /> |

## Tiny Tiny RSS (tt-rss)

| CVE | GitHub Advisory | Finding |
|---|---|---|
| [CVE-2026-143970](CVE-2026/CVE-2026-143970/report.md) | [GHSA-jp5f-hphf-vrwp](https://github.com/tt-rss/tt-rss/security/advisories/GHSA-jp5f-hphf-vrwp) | Incorrect Authorization via is_cat Parameter <img src="https://img.shields.io/badge/Authorization%20Bypass-d97706?style=flat-square" alt="Authorization Bypass" /> |
| [CVE-2026-143971](CVE-2026/CVE-2026-143971/report.md) | [GHSA-62wp-j9w3-4vrv](https://github.com/tt-rss/tt-rss/security/advisories/GHSA-62wp-j9w3-4vrv) | API Feed Ownership Authorization Bypass <img src="https://img.shields.io/badge/IDOR-b91c1c?style=flat-square" alt="IDOR" /> |

## Scope

These write-ups are based on the supplied original research archive and published advisories. Reproduction is intended only for isolated, authorized test environments. Severity and affected-version data are identified as source-report values; consult the linked CNA advisory for the canonical published record.
