---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

{% raw %}
> From 23 items, 5 important content pieces were selected

---

**Technology News**
1. [Optimizely vulnerability used to inject malicious code into 178 websites](#item-tech-news-1) ⭐️ 8.0/10
2. [Emby Server Subtitle Conversion API Unauthenticated Parameter Injection Enables RCE](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Study Finds 43% of Codex Sessions Leave Employees Unclear on Agent Actions](#item-tech-news-3) ⭐️ 8.0/10
4. [US AI Chip Export Controls Fail to Slow China, Undermine US Lead](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Qualcomm to cut about 7% of global workforce](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Optimizely vulnerability used to inject malicious code into 178 websites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

China’s Ministry of State Security disclosed that attackers exploited a vulnerability in the Optimizely web‑experimentation platform to inject malicious JavaScript into the homepages of 178 high‑profile organisations—including the BBC, CNN, HSBC, Zoom and IKEA. The malicious script was delivered through Optimizely’s official CDN without the victim servers being directly compromised, and the payload was rewritten 26 times on the day of the attack.

telegram · zaihuapd · Dec 20, 03:02

**「Background」** Optimizely provides a CDN‑based script that sites embed to run A/B tests and personalization; compromising that script gives attackers a supply‑chain foothold. Similar compromises of Optimizely‑served scripts were reported earlier in 2026, such as the HSBC Australia incident and a broader 178‑site campaign uncovered by researcher Scott Helme.

**「Impact」** Organizations using Optimizely must audit the integrity of the platform’s CDN script, apply any vendor‑issued patches, and consider additional runtime integrity checks to prevent malicious code from being served to visitors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ally.security/incidents/hsbc-australia-optimizely-script-compromise-2026">HSBC Australia Optimizely website-script... | Ally Incident Briefings</a></li>
<li><a href="https://www.helpnetsecurity.com/2026/11/17/optimizely-vulnerability-malicious-javascript/">Malware spread through Optimizely hits 178... - Help Net Security</a></li>
<li><a href="https://dev.to/anointed_6b54581b93b80677/how-were-178-websites-hacked-who-was-behind-the-optimizely-cyberattack-and-when-did-it-happen-529c">How Were 178 Websites Hacked? Who Was Behind the Optimizely ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#web`, `#supply-chain`, `#Optimizely`

---

<a id="item-tech-news-2"></a>
### [Emby Server Subtitle Conversion API Unauthenticated Parameter Injection Enables RCE](http://4.10.2.0/) ⭐️ 8.0/10

Emby Server 4.10.2.0’s subtitle conversion endpoint can be accessed without authentication and allows attackers to inject arbitrary ffmpeg arguments, leading to remote code execution. The flaw lets an unauthenticated user write files in any writable path of the service account, reset the configuration wizard, gain administrator rights, and execute code as the service user. All deployments reachable on the HTTP port are affected.

telegram · zaihuapd · Dec 20, 11:18

**「Background」** The subtitle conversion feature in Emby forwards media files to an embedded ffmpeg fork \(version 5.1‑emby\_2023\_06\_25\_p6\) for processing. Because the API does not validate the arguments passed to ffmpeg, an attacker can supply crafted parameters that are executed by the ffmpeg process, resulting in arbitrary argument injection and subsequent code execution. This behavior is documented in the official Emby security advisory \(GHSA‑vfxf‑qh5w‑fjfw\).

**「Impact」** Operators should immediately apply the vendor‑released fix or disable the subtitle conversion endpoint until a patch is available, and verify that no unauthorized files have been created in service‑writable directories. Failure to remediate could allow attackers to take full control of the server.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/EmbySupport/Emby.Security/security/advisories/GHSA-vfxf-qh5w-fjfw">Unauthenticated argument injection in subtitle conversion → ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#Emby`, `#ffmpeg`, `#remote code execution`

---

<a id="item-tech-news-3"></a>
### [OpenAI Study Finds 43% of Codex Sessions Leave Employees Unclear on Agent Actions](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 8.0/10

OpenAI’s internal study “Staying in the loop” found that employees were unable to identify what the Codex code‑generation agent was doing in 43 % of test sessions. The study involved 94 researchers who answered 540 multiple‑choice questions about Codex’s decisions, achieving an overall correctness rate of 45 %. Researchers examined 150 000 internal context windows from April to November, noting that Codex mentioned fewer than half of its design decisions in its final answers. The findings highlight a transparency gap for AI coding assistants, though OpenAI notes that many low‑risk experiments received additional review.

telegram · zaihuapd · Dec 20, 16:56

**「Background」** Codex is OpenAI’s AI model that generates code from natural‑language prompts, and prior to this work there was little systematic measurement of how well humans could supervise its outputs. The “Staying in the loop” report was the first attempt to quantify human oversight of AI agents, surveying internal staff on their understanding of the model’s actions.

**「Impact」** Organizations that deploy Codex‑like assistants should assume that developers may misinterpret the model’s reasoning and therefore incorporate explicit verification steps or secondary review processes to mitigate hidden‑logic errors.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/a/aydr2gVFOykEu7XH">OpenAI признала, что сотрудники не понимают половину... | Дзен</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#code generation`, `#human-in-the-loop`, `#OpenAI`

---

<a id="item-tech-news-4"></a>
### [US AI Chip Export Controls Fail to Slow China, Undermine US Lead](https://www.theatlantic.com/international/2026/12/nvidia-huang-selling-chips/689862/) ⭐️ 7.0/10

The Atlantic reports that recent U.S. export restrictions on advanced AI chips to China have not slowed Chinese AI development and have not preserved the United States&\#x27; lead in the field. The article argues that the curbs, intensified after the Nvidia CEO controversy, have reduced chip shipments but have not impeded China’s progress nor protected U.S. dominance.

telegram · zaihuapd · Dec 20, 07:08

**「Background」** The United States began imposing unprecedented limits on semiconductor and AI‑chip exports to China in October 2022, expanding the rules in subsequent years to cover more advanced components and broader AI applications. These controls were intended to restrict China’s access to cutting‑edge hardware and preserve U.S. strategic advantage, but analysts note they have fallen short of those goals.

**「Impact」** Chinese AI firms continue to obtain advanced chips through indirect channels, allowing their projects to stay on schedule while U.S. chip makers lose potential sales and see their leverage in the global AI race diminish.

<details><summary>References</summary>
<ul>
<li>US Export Controls on AI and Semiconductors - International Center for Law &amp; Economics</li>
<li>Understanding U.S. Allies’ Current Legal Authority to Implement AI and Semiconductor Export Controls | CSIS</li>

</ul>
</details>

**Tags**: `#AI hardware`, `#export controls`, `#geopolitics`, `#semiconductor industry`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Qualcomm to cut about 7% of global workforce](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 8.0/10

Qualcomm confirmed it will reduce its global workforce by about 7%, affecting roughly 7% of employees, as mobile chip revenue fell 26% year‑over‑year to $5.137 billion.

telegram · zaihuapd · Dec 20, 09:08

**「Background」** The reduction, scheduled to run until February 2027, follows a 26% YoY drop in mobile‑chip sales to $5.137 billion in the last quarter and earlier reports of 517 job cuts in California.

**Tags**: `#Qualcomm`, `#layoffs`, `#semiconductor`, `#earnings decline`

---
{% endraw %}
