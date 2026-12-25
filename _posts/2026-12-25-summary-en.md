---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Zero‑click AirDrop exploit chain using TLS bug on iOS](#item-tech-news-1) ⭐️ 8.0/10
2. [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI launches text-to-audio generation for ChatGPT and Codex, available to Go-tier paid users](#item-tech-news-3) ⭐️ 8.0/10
4. [Microsoft to Add Native NVMe Driver to Windows 11 with ~34% Read Boost](#item-tech-news-4) ⭐️ 8.0/10
5. [Claude Code Projects Adds Inter‑Project Messaging for Pro Users](#item-tech-news-5) ⭐️ 7.0/10
6. [US Tightens AI Chip Export Rules, Flooding Used Nvidia GPU Market](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [JD.com Bails Out Dreame After State Funding Collapse](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Zero‑click AirDrop exploit chain using TLS bug on iOS](https://calif.io/research/airdrop) ⭐️ 8.0/10

Researchers have publicly demonstrated a complete zero‑click AirDrop exploit chain that leverages a TLS vulnerability to impersonate the iPhone’s owner. The forged TLS identity causes AirDrop to automatically accept a malicious PDF, which then triggers kernel‑level code execution without any user interaction. This is a demonstrated capability, not merely a claim, and affects all iOS devices that support AirDrop.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop authenticates peers with TLS certificates; a flaw in the TLS implementation allows an attacker’s laptop to present a certificate that the iPhone treats as belonging to its owner. Zero‑click exploits, which require no user action, have previously been built around iOS’s PDF viewer, and the new chain combines that PDF‑based code execution with the TLS impersonation to reach the kernel. The five‑stage chain—TLS spoofing, AirDrop acceptance, PDF parsing, sandbox escape, and kernel payload—was detailed in the researchers’ report.

**「Impact」** iOS devices can be remotely compromised without any user interaction, so users should apply any forthcoming iOS updates that address the TLS bug and consider enabling Lockdown Mode, which forces manual approval of incoming AirDrop files. Developers of AirDrop and PDF handling components need to audit their TLS verification and sandboxing mechanisms to prevent similar chains.

**「Community discussion」** Commenters noted that iOS’s PDF viewer has long been a frequent attack surface and questioned why it isn’t more tightly sandboxed. One user asked whether the researchers had disclosed three additional critical iOS exploits, including a sandbox escape, to Apple.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#zero‑click exploit`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has ordered Meta to immediately stop selling its camera‑equipped smart glasses, such as the Ray‑Ban Stories, in the Netherlands, citing that the devices pose a disproportionate risk to personal privacy. The injunction applies to all current and future sales within the country and takes effect as soon as the ruling is published.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta&\#x27;s smart glasses embed outward‑facing cameras that can record video and audio, raising privacy concerns that have prompted regulatory scrutiny in Europe. Similar privacy‑related challenges have been raised for other wearable cameras, leading courts to examine whether such devices violate existing data‑protection and surveillance laws.

**「Impact」** Meta must withdraw the glasses from Dutch retail channels, suspend online listings, and halt any planned shipments, which could delay the company&\#x27;s broader European AR hardware rollout and affect revenue forecasts for the product line.

**「Community discussion」** Commenters noted that the ruling forces bystanders to constantly assess whether ordinary‑looking glasses might be recording, highlighting practical privacy anxieties beyond the legal arguments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.politico.com/news/2026/12/24/dutch-court-bans-sales-of-meta-smartglasses">Dutch court bans sales of Meta smartglasses - POLITICO</a></li>

</ul>
</details>

**Tags**: `#augmented-reality`, `#privacy`, `#regulation`, `#hardware`

---

<a id="item-tech-news-3"></a>
### [OpenAI launches text-to-audio generation for ChatGPT and Codex, available to Go-tier paid users](https://deploymentsafety.openai.com/sound) ⭐️ 8.0/10

OpenAI has added a text‑to‑audio feature to ChatGPT and Codex that can generate sound effects, ambient noises, musical instruments, and spoken voice from textual prompts. The capability is powered by a newly trained model and is offered to users on the Go plan and higher paid subscriptions; it does not support editing existing recordings. Safety checks are applied before and after generation, and each audio file is watermarked with Google DeepMind&\#x27;s SynthID. OpenAI reports that the combined interception rates for self‑harm and sexual content are 96.3% and 96.6%, respectively, the lowest among its safety filters.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** ChatGPT and Codex have previously supported text‑only interactions and, in the case of ChatGPT, basic text‑to‑speech output, but they lacked the ability to synthesize original audio content such as sound effects or music. OpenAI’s recent rollout builds on its multimodal expansion that introduced image generation \(DALL·E\) and speech recognition \(Whisper\).

**「Impact」** Developers can now embed on‑demand audio generation into applications without building their own models, but must use a Go‑tier or higher subscription and accommodate the automatic safety reviews and SynthID watermark, which may affect downstream processing or licensing of the generated audio.

**Tags**: `#OpenAI`, `#Audio Generation`, `#Developer Tools`, `#AI Safety`

---

<a id="item-tech-news-4"></a>
### [Microsoft to Add Native NVMe Driver to Windows 11 with ~34% Read Boost](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 8.0/10

Microsoft announced that a native NVMe storage driver will be added to consumer Windows 11. In server tests using four enterprise‑grade SSDs, 4 KB read IOPS rose from about 10 million to 13.4 million – roughly a 34% increase – because the driver bypasses the SCSI command translation layer. Microsoft aims to ship a preview by the end of 2026, with broader availability expected in January or February 2027.

telegram · zaihuapd · Dec 25, 01:28

**「Background」** Windows has traditionally accessed NVMe SSDs through a SCSI‑based storage stack, which adds overhead. Microsoft introduced a native NVMe driver to Windows Server 2025, eliminating that translation and improving performance. The same architecture is now being extended to Windows 11, as confirmed by Microsoft storage engineer Greg Garbern at the Future of Memory and Storage 2026 conference.

**「Impact」** Systems that enable the native driver in the upcoming preview can expect up to a 34% read‑throughput gain and lower CPU usage for SSD workloads, so IT teams should plan to test compatibility and performance before rolling it out to production environments.

<details><summary>References</summary>
<ul>
<li><a href="https://videocardz.com/newz/microsoft-confirms-native-nvme-driver-for-windows-11">Microsoft confirms Native NVMe driver for Windows 11</a></li>
<li><a href="https://www.dealntech.com/windows-11-native-nvme-driver/">Windows 11 to Get Native NVMe SSD Driver | Deal N Tech</a></li>

</ul>
</details>

**Tags**: `#Windows`, `#NVMe`, `#StoragePerformance`, `#Drivers`, `#OperatingSystems`

---

<a id="item-tech-news-5"></a>
### [Claude Code Projects Adds Inter‑Project Messaging for Pro Users](https://x.com/ClaudeDevs/status/2135828462955081861) ⭐️ 7.0/10

Claude Code Projects now lets users send messages directly between separate projects, a capability currently available to Pro, Max, and Ultra tier subscribers. The feature lets Claude forward a request from one project to another and return the response into the original conversation, enabling coordinated multi‑project workflows.

telegram · zaihuapd · Dec 24, 09:31

**「Background」** Claude Code Projects is Anthropic&\#x27;s environment for organizing code‑related interactions with the Claude assistant, where each project maintains its own isolated context. Prior to this update, projects could not exchange information without manual copying.

**「Impact」** Developers can now automate cross‑project tasks—such as reusing analysis or code generation results—without leaving the Claude interface, reducing context‑switching and speeding up multi‑project development pipelines.

**Tags**: `#Claude`, `#AI assistants`, `#software development tools`, `#product updates`

---

<a id="item-tech-news-6"></a>
### [US Tightens AI Chip Export Rules, Flooding Used Nvidia GPU Market](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

After Congress passed a new law tightening U.S. export restrictions on AI chips to China, many used Nvidia AI GPUs can no longer be shipped to Chinese buyers. Resellers such as GPU Mart report a sudden “supply shock” as inventory piles up, and analysts note that the secondary‑market for these chips is only about $1 billion a year. The backlog also raises financial risk because institutional investors and pension funds hold billions of dollars of debt collateralized by the same GPUs.

telegram · zaihuapd · Dec 25, 02:17

**「Background」** The United States has recently expanded its export controls on advanced AI processors, specifically targeting Nvidia’s data‑center GPUs that power large‑language‑model training. Those controls prohibit sales to China and require exporters to obtain licenses, a policy shift that began with the recent congressional bill.

**「Impact」** Resellers now face excess inventory that cannot be legally exported, forcing them to lower prices or hold stock longer, while lenders with GPU‑backed loans risk a decline in collateral value.

<details><summary>References</summary>
<ul>
<li><a href="https://www.moonofalabama.org/2026/12/congress-restricts-chips-to-china-which-will-hit-back.html">Congress Restricts Chips To China – Which Will Hit Back – Moon of...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#export restrictions`, `#Nvidia GPUs`

---

## Financial News

<a id="item-finance-news-1"></a>
### [JD.com Bails Out Dreame After State Funding Collapse](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Dreame \(Zhuimi\) shelved its planned 2027 Hong Kong IPO after 142 billion yuan of local‑government funding pledges stalled, prompting JD.com to step in with a bailout.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** The company had counted on the Sky Factory venture arm, whose 29 funds included 23 with local‑government investment, to finance its expansion and support a pre‑IPO valuation of roughly 700 billion yuan.

<details><summary>References</summary>
<ul>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-23/exclusive-how-chinas-dreame-went-from-2-billion-in-state-pledges-to-bailout">Exclusive-How China&#x27;s Dreame Went From $2 Billion in State ...</a></li>

</ul>
</details>

**Tags**: `#China`, `#State-owned capital`, `#Tech sector`, `#JD.com`, `#IPO`

---
{% endraw %}
