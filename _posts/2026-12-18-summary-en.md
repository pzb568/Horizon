---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

{% raw %}
> From 43 items, 4 important content pieces were selected

---

**Technology News**
1. [Keycloak authentication bypass \(CVE‑2026‑127227\) enables account takeover](#item-tech-news-1) ⭐️ 8.0/10
2. [1Password browser extension autofill leak exposes personal data](#item-tech-news-2) ⭐️ 8.0/10
3. [CVE-2026-128988: PHP shell‑escaping bypass in legacy charsets enables command injection](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux kernel “Dirty Wrap” \(CVE‑2026‑145930\) enables local root escalation](#item-tech-news-4) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Keycloak authentication bypass \(CVE‑2026‑127227\) enables account takeover](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A vulnerability \(CVE‑2026‑127227\) in the open‑source Keycloak identity server allows an attacker to bypass authentication and assume any user’s account. The flaw affects all Keycloak deployments, including non‑RedHat builds, and is rated high severity. Exploitation can occur through passkey or federated login mechanisms. Users should apply the security advisory’s patch immediately.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Prerequisite concepts」** Keycloak is an open‑source identity‑and‑access management platform that can act as a broker for external identity providers \(e.g., Google, Apple\) during login. In a brokered login flow Keycloak records the completion of the flow in the authentication session but, prior to this vulnerability, it did not record which user actually completed it. This omission lets an attacker who controls a valid brokered account alter the active user in the session and bypass authentication, effectively logging in as any local user, including administrators.

**「Impact」** Organizations that run Keycloak must install the provided fix or disable the vulnerable login methods, otherwise attackers can gain unauthorized access to protected applications and data.

**「Community discussion」** A commenter noted that upgrading to the patched version may stall because the migration adds an index to the large EVENT\_ENTITY table, potentially locking the database for hours; they suggest truncating the table or setting an expiration policy before upgrading.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#security`, `#authentication`, `#open-source`, `#identity-management`

---

<a id="item-tech-news-2"></a>
### [1Password browser extension autofill leak exposes personal data](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 8.0/10

A bug in the 1Password browser extension’s autofill feature can leak a user’s name, email address, and partial credit‑card numbers when filling forms, affecting users of the extension on Chromium‑based browsers such as Chrome, Edge, and Brave. The issue stems from the extension exposing autofill data to the page’s JavaScript context, and it is currently demonstrated in a public proof‑of‑concept but has not yet been patched by 1Password.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** 1Password’s browser extension shows autofill suggestions \(names, email addresses, and partial card numbers\) when a user’s vault is unlocked, and these suggestions are rendered in the page’s DOM. Prior to the recent fix, malicious webpages could read that DOM content and infer the user’s personal data without any interaction. The issue was patched for name and card leaks in versions 8.12.50.20 and 8.12.48.25, while email leakage remains unless users disable email/username suggestions.

**「Impact」** Affected users may have sensitive personal information exposed to malicious sites; they should temporarily disable 1Password’s autofill or uninstall the extension until a fix is released, and monitor accounts for suspicious activity.

**「Community Discussion」** Commenters argue that browser extensions are inherently risky, with one user noting that the shift to a full‑extension model \(driven by Manifest V2 deprecation\) worsened security, while another points out that the problem reflects broader browser security model limitations rather than a 1Password‑specific flaw.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1Password Autofill Leaked Name, Email &amp; Card Digits</a></li>
<li><a href="https://tldr.tech/story/f57d45b8-e9ac-4c21-89b5-d1a140505e74">1Password Autofill Leaked Name, Email &amp; Card Digits | TLDR</a></li>

</ul>
</details>

**Tags**: `#security`, `#password-managers`, `#browser-extensions`

---

<a id="item-tech-news-3"></a>
### [CVE-2026-128988: PHP shell‑escaping bypass in legacy charsets enables command injection](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

A critical vulnerability \(CVE‑2026‑128988\) in PHP’s core shell‑escaping logic allows attackers to bypass escaping when legacy, non‑UTF‑8 character sets are used, leading to arbitrary command injection. The flaw affects all PHP versions that support these legacy charsets and is classified as critical, prompting immediate patching for any applications that execute shell commands with user‑controlled input.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Shell escaping and locale handling in PHP」** PHP provides functions such as escapeshellcmd\(\) and escapeshellarg\(\) to sanitize strings before they are passed to the operating system. These functions rely on the current locale’s character set to determine which byte sequences constitute safe characters. When a legacy multibyte charset \(e.g., certain CJK encodings\) is active, a byte that is part of a multibyte character can be mis‑interpreted as a shell metacharacter, allowing an attacker to inject commands if the data originates from a request and is later used with functions like mail\(\) or a manual exec call. The CVE‑2026‑128988 advisory reports that PHP fails to correctly escape such bytes, creating a command‑injection risk. \[tool-1-3\] The issue is classified as CWE‑78 \(Improper Neutralization of Special Elements used in an OS Command\) and has been documented by security databases such as Rapid7 and Red Hat. \[tool-1-1\]\[tool-1-2\]

**「Immediate security impact」** PHP versions prior to the fix allow an attacker to bypass shell‑escaping when a legacy multibyte charset is active, so data passed to mail\(\)’s fifth argument or to escapeshellcmd\(\) can lead to arbitrary command execution with the PHP process’s privileges; administrators must patch to the released version \(e.g., PHP 8.6\) or disable those functions on affected systems.

**「Community discussion」** One commenter noted they patched six servers in about five minutes, indicating that the fix is already available and can be applied quickly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-128988/">CVE-2026-128988: PHP Group PHP: Shell escaping bypass with ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">CVE-2026-128988: PHP shell escaping bypass legacy charsets ...</a></li>
<li><a href="https://access.redhat.com/errata/RHSA-2026:118078">RHSA-2026:118078 - Security Advisory - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#php`, `#vulnerability`, `#command-injection`

---

<a id="item-tech-news-4"></a>
### [Linux kernel “Dirty Wrap” \(CVE‑2026‑145930\) enables local root escalation](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini released public exploit code for a new Linux kernel TLS subsystem \(kTLS\) flaw dubbed “Dirty Wrap” \(CVE‑2026‑145930\). The bug lets a local unprivileged user overwrite read‑only file pages in memory, granting root privileges on kernels from v4.20 through v7.4‑rc6 that have the tls module loaded. It has been confirmed on the default configurations of six major distro families—including RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8‑10, Debian 12/13 and Ubuntu 24.04—while RHEL/CentOS 6‑7 are unaffected and Ubuntu 26.04 is harder to exploit due to default module restrictions. Although not directly remotely exploitable, the vulnerability can be leveraged to escape Docker containers if the host kernel loads the tls module.

telegram · zaihuapd · Dec 17, 03:32

**「Linux kernel kTLS and page‑cache privilege‑escalation background」** The Linux kernel’s kernel TLS \(kTLS\) subsystem offloads TLS record handling to the kernel and relies on the page‑cache to store file data. Prior research has shown that if an unprivileged process can alter the page‑cache contents of a read‑only file, it can gain elevated privileges, a technique used in earlier kernel privilege‑escalation bugs. CVE‑2026‑145930 \(“Dirty Wrap”\) is a new flaw in the kTLS code path that lets a local user modify the cached pages of read‑only files, enabling a root‑level escalation on affected kernel versions.

**「Impact」** Administrators must apply kernel updates that disable or patch the kTLS module, or otherwise mitigate the issue, to prevent local privilege escalation and potential container‑escape attacks on affected systems.

<details><summary>References</summary>
<ul>
<li><a href="https://ubuntu.com/security/CVE-2026-145930">CVE - 2026 - 145930 | Ubuntu</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-145930">CVE - 2026 - 145930 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#container security`

---
{% endraw %}
