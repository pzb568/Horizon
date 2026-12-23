---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

{% raw %}
> From 41 items, 11 important content pieces were selected

---

**Technology News**
1. [Aurora Linux supports Apple Silicon M1‑M6](#item-tech-news-1) ⭐️ 8.0/10
2. [Git 2.98 released, paving way for 3.0](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 patches 13‑year‑old uhttpd root RCE vulnerability](#item-tech-news-3) ⭐️ 8.0/10
4. [Bosch releases official heat pump APIs for local and remote integration](#item-tech-news-4) ⭐️ 7.0/10
5. [Google releases Gemini 4 Argon with post‑training improvements](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare removes claim it doesn&\#x27;t train LLMs on customer data](#item-tech-news-6) ⭐️ 7.0/10
7. [Meta launches Muse Network for AI‑to‑AI collaborative scheduling](#item-tech-news-7) ⭐️ 7.0/10
8. [IETF Draft Proposes Deprecating TLS 1.2 for Post‑Quantum TLS 1.3](#item-tech-news-8) ⭐️ 7.0/10
9. [Kansas Declares Emergency After AI-Powered Attack on Unemployment System](#item-tech-news-9) ⭐️ 7.0/10
10. [SpaceX Starship Flight 16 achieves first full launch‑system recovery](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [2027 Insurers Outlook: Lower Catastrophe Losses and Rising War‑Risk Premiums](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Aurora Linux supports Apple Silicon M1‑M6](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Linux has released a beta that runs on Apple Silicon Macs from the M1 through the M6 chips, delivering a functional Linux distribution for those devices with working display, Wi‑Fi, audio, battery management and deep‑sleep support.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Apple Silicon Macs use ARM‑based processors, and until recently Linux support was limited to projects like Asahi Linux that provided early kernel and driver adaptations.

**「Impact」** Users can now install Aurora Linux on M1‑M6 Macs for daily use or dual‑boot, gaining a high‑performance, open‑source OS that fully utilizes the hardware, as reported by early adopters who note fast performance and good battery life.

**「Community Discussion」** One commenter \(erikwb\) says the beta runs &quot;excellent&quot; on multiple M1‑M5 devices with all core features working, while another \(frostbyte64\) prefers to wait for other forks before adopting the Omarchy‑based build.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple-silicon`, `#open-source`, `#operating-systems`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [Git 2.98 released, paving way for 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98 has been released, adding speed improvements for pushes to large repositories and better performance when repositories share objects via alternates. The release also introduces a new “git squash” subcommand to the history command and contains 707 non‑merge commits. The version number jumps from 2.56.1 to 2.98 to signal that the next major release, Git 3.0, is planned after 2.99. Git 3.0 is expected to default to SHA‑256 hashing, use the reftable reference format, and require Rust to build, though no date has been set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git currently stores objects using SHA‑1 hashes and the packfile format for references. The upcoming Git 3.0 will change the default hash algorithm to SHA‑256 and replace the traditional ref‑log storage with the more efficient reftable format, and it will require Rust for building the source code.

**「Impact」** Developers working with very large repositories should notice noticeably faster push operations and improved performance when using alternates after upgrading to Git 2.98.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.imseankim.com/git-3-0-sha-256-reftable-rust-mandatory-build-breaking-changes/">Git 3 . 0 Is Coming Late 2026: SHA - 256 , Reftable , and Mandatory...</a></li>

</ul>
</details>

**Tags**: `#git`, `#version-control`, `#software-engineering`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 patches 13‑year‑old uhttpd root RCE vulnerability](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt released version 25.12.7, which fixes a pre‑authentication remote code execution flaw in the uhttpd web server that received a CVSS 9.8 rating. The vulnerability, present in all builds that include the uhttpd‑mod‑ubus package, allowed anyone who could reach the router’s web interface to execute commands as root without logging in. The vulnerable code dates back to 2013, and the older 24.10 release is no longer supported and receives no fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is the lightweight HTTP server bundled with OpenWrt and used by the LuCI web interface; a flaw in its handling of unauthenticated requests let an attacker run arbitrary commands as the root user. The issue was publicly disclosed when the OpenWrt project announced the 25.12.7 service release, noting the 13‑year‑old code path that enabled the exploit.

**「Impact」** Devices running any OpenWrt version with uhttpd‑mod‑ubus that have not been upgraded to 25.12.7 remain vulnerable to unauthenticated root command execution, so administrators should promptly flash the new release and verify that the firewall continues to block external access to the web UI.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html">OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can...</a></li>

</ul>
</details>

**Tags**: `#openwrt`, `#security`, `#networking`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Bosch releases official heat pump APIs for local and remote integration](https://developer.bosch-homecomfortgroup.com/) ⭐️ 7.0/10

Bosch has launched official APIs for its heat‑pump products, providing a read‑only Open Local API that works over a LAN and a Cloud Write API for remote control. The interfaces are documented on the Bosch Home Comfort Group developer portal and are aimed at IoT and home‑automation developers who want to integrate the pumps without reverse‑engineering the proprietary app.

hackernews · n03dic0de3 · Dec 22, 11:36 · [Discussion](https://news.ycombinator.com/item?id=51005157)

**「Background」** Previously, Bosch heat‑pump units did not expose any public developer interfaces, and most appliance makers lock devices behind proprietary apps. The new developer portal now offers an Open Local API that returns live sensor values on the local network and a cloud‑enabled API for remote commands, as described in recent coverage of the launch.

**「Impact」** Home‑automation platforms can now natively monitor and control Bosch heat pumps, eliminating the need for unofficial hacks; developers must register on the portal to obtain API keys and should consider the added attack surface when exposing remote control functions.

**「Community Discussion」** Commenters note the security trade‑off, with one warning that exposing APIs creates an attack surface and another recommending that users restrict internet access and operate the pump behind a VPN.

<details><summary>References</summary>
<ul>
<li>Bosch Opens Heat Pump Ecosystem With New Developer Portal — TechNewsReel</li>
<li>Bosch Home Comfort Group Developer Portal</li>

</ul>
</details>

**Tags**: `#IoT`, `#Home Automation`, `#APIs`, `#Smart Home`, `#Security`

---

<a id="item-tech-news-5"></a>
### [Google releases Gemini 4 Argon with post‑training improvements](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) ⭐️ 7.0/10

Google announced Gemini 4 Argon, the newest Gemini model that incorporates post‑training refinements to improve safety, real‑world engineering performance, and agent behavior; the model is now available to Google AI Pro and Ultra subscribers.

hackernews · xnx · Dec 22, 19:47 · [Discussion](https://news.ycombinator.com/item?id=51012173)

**「Background」** Gemini’s post‑training process, explained by Melvin Johnson, rebuilds the model after its initial training phase, adds safe‑agent capabilities, employs rubric‑based grading and isolated evaluation environments, and is tested daily by roughly 100,000 Google engineers.

**「Impact」** Because Gemini 4 Argon is offered through the Pro and Ultra subscription tiers, power users, developers, and creators can immediately leverage its advanced features for workflow acceleration, but must pay for the higher‑level access.

**「Community discussion」** Commenters argue that Google’s public Gemini models remain mid‑tier compared to competitors and point out the company’s tiered access system \(Neon, Carbon\) that differentiates users by subscription level rather than offering a single premium model.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/">How Google got Gemini back to the frontier</a></li>
<li><a href="https://kblip.com/social/post-training-gemini-4-for-real-engineering-work-melvin-x1P3qbt">Post - Training Gemini 4 for Real Engineering Work — Melvin ...</a></li>
<li><a href="https://podwise.ai/blog/how-google-took-the-ai-lead">Google Was &#x27;Cooked.&#x27; Then Neon Happened: Inside... - Podwise</a></li>
<li><a href="https://deepmind.google/models/gemini/">Gemini — Google DeepMind | Our next era of frontier intelligence</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Large Language Models`, `#Google`, `#Gemini`, `#Industry News`

---

<a id="item-tech-news-6"></a>
### [Cloudflare removes claim it doesn&\#x27;t train LLMs on customer data](https://news.ycombinator.com/item?id=51016411) ⭐️ 7.0/10

On December 15, 2026 Cloudflare removed the sentence on its Responsible AI page that said it does not train large language models \(LLMs\) on customer data, a statement that had been present on December 8. The deletion follows the October 2026 launch of Cloudflare’s own decision models, Clef and Clef‑flash, and a reinforcement‑learning fine‑tuning platform, suggesting the company may now use traffic passing through its services to train or improve its internal models.

hackernews · brushfoot · Dec 23, 00:28

**「Background」** Cloudflare’s AI offerings, including Workers AI and AI Gateway, previously emphasized that customer data would not be used to train LLMs. In October 2026 the company announced Clef and Clef‑flash, the first models trained by the Cloudflare Workers AI team, along with a reinforcement‑learning platform that lets developers fine‑tune decision models using their own data. These releases make the earlier “no training on customer data” claim factually inaccurate.

**「Impact」** Developers and enterprises that rely on Cloudflare’s AI services should assume that traffic may be used for model training or fine‑tuning, and may need to review data‑handling policies, request opt‑outs where possible, or consider alternative providers for sensitive workloads.

**「Community Discussion」** Commenters noted that the October release of Clef models rendered the original claim untrue and expressed interest in clarification about whether the new reinforcement‑learning fine‑tuning on AI Gateway traffic is limited to a user’s own data or includes broader customer traffic.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clef-decision-models/">Introducing Clef: our open-source decision models, and new RL ...</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/">Introducing Clef: Cloudflare&#x27;s first open-source decision ...</a></li>

</ul>
</details>

**Tags**: `#cloudflare`, `#responsible AI`, `#data privacy`, `#LLM training`, `#infrastructure`

---

<a id="item-tech-news-7"></a>
### [Meta launches Muse Network for AI‑to‑AI collaborative scheduling](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

On December 21, 2026 Meta released Muse Network, enabling users’ personal AI agents, called Muse, to directly collaborate with the Muses of friends, family, or coworkers for tasks such as scheduling, itinerary changes, and follow‑up, while keeping messages encrypted and under user‑controlled privacy settings.

telegram · zaihuapd · Dec 22, 04:58

**「Background」** Muse Network builds on Meta’s earlier Muse personal AI agent, announced in September 2026, which acts as a proactive assistant that can execute tasks and manage goals. The new network extends this by allowing Muse‑to‑Muse conversations to travel over end‑to‑end encrypted channels that bypass Meta’s central servers, with read‑only agents and independent review before replies are sent.

**「Impact」** Users can coordinate meetings and other collaborative tasks without manual back‑and‑forth messaging, reducing coordination friction and keeping the exchanged information private by default.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=VGLH4p7oODk">Muse Network : Plans Without 50 Messages - YouTube</a></li>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for Everyone</a></li>

</ul>
</details>

**Tags**: `#AI assistants`, `#collaboration tools`, `#privacy`, `#Meta`

---

<a id="item-tech-news-8"></a>
### [IETF Draft Proposes Deprecating TLS 1.2 for Post‑Quantum TLS 1.3](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

On December 12, 2026, Muhammad Usama Sardar of the Dresden University of Technology submitted IETF draft‑usama‑tls‑1‑2‑deprecated‑00, which calls for new applications to stop using TLS 1.2 and to adopt TLS 1.3 that includes post‑quantum cryptography. The proposal is currently an IETF draft and has not been adopted, so its requirements are not yet enforceable.

telegram · zaihuapd · Dec 22, 07:10

**「Background」** TLS 1.2 is defined in RFC 5246 and, after the release of RFC 9851, was not extended with post‑quantum algorithms, though emergency patches remain possible. Recent cryptanalytic advances and an NSA advisory urging migration to post‑quantum cryptography have prompted the draft’s authors to argue that the TLS working group should cease emergency fixes for TLS 1.2 and require TLS 1.3 with PQC for future deployments. The draft references these developments as justification.

**「Impact」** If the draft were eventually adopted, developers of new services would need to ensure their stacks support TLS 1.3 with post‑quantum cipher suites and would be prohibited from deploying TLS 1.2 for any new application, potentially requiring library upgrades and configuration changes.

<details><summary>References</summary>
<ul>
<li><a href="https://datatracker.ietf.org/doc/html/draft-usama-tls-1-2-deprecated">draft-usama-tls-1-2-deprecated-00 - datatracker.ietf.org</a></li>
<li><a href="https://media.defense.gov/2021/Jan/05/2002560140/-1/-1/0/ELIMINATING_OBSOLETE_TLS_UOO197443-20.PDF">Eliminating Obsolete Transport Layer Security (TLS) Protocol ...</a></li>

</ul>
</details>

**Tags**: `#TLS`, `#security`, `#post‑quantum cryptography`, `#internet standards`

---

<a id="item-tech-news-9"></a>
### [Kansas Declares Emergency After AI-Powered Attack on Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a state of disaster on Dec. 21, 2026 and signed an executive order temporarily extending the unemployment‑benefits filing deadline after an AI‑driven cyberattack forced the state’s unemployment insurance system offline. The Labor Department warned that Social Security numbers, bank account details, and other personal data for applicants who filed between July 1 2018 and Dec. 9 2026 may have been exposed, and the agency has not yet determined when the system will be fully restored.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** The Kansas incident is part of a broader wave of AI‑powered cyberattacks that have targeted state unemployment benefits systems across the United States, with at least 17 states reporting outages and forced portal shutdowns in the week preceding Kansas’s emergency declaration.

**「Impact」** Affected claimants must monitor their credit and banking activity for potential identity theft, and employers and workers in Kansas will need to use the extended filing window to submit or correct unemployment claims before the original deadline expires.

<details><summary>References</summary>
<ul>
<li><a href="https://www.breitbart.com/tech/2026/12/10/ai-powered-attacks-disrupt-unemployment-systems-in-at-least-17-states/">AI -Powered Cyberattacks Disrupt Unemployment Systems in At...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cyberattack`, `#public policy`

---

<a id="item-tech-news-10"></a>
### [SpaceX Starship Flight 16 achieves first full launch‑system recovery](https://www.spacex.com/launches/starship-flight-16) ⭐️ 7.0/10

On December 21‑22, 2026 SpaceX launched Starship Flight 16 from Starbase Pad 2 and successfully recovered both the Super Heavy booster and the Starship upper stage, marking the first complete recovery of an orbital launch system. The booster was caught by the launch‑tower’s mechanical arm after a six‑minute return, and the Starship was captured after a 22‑hour flight that deployed 24 Starlink V3 satellites.

telegram · zaihuapd · Dec 23, 00:58

**「Background」** Starship Flight 16 used the Block 3 Super Heavy booster B23 and upper stage Ship 43, the latest iteration of SpaceX’s fully reusable launch vehicle. Prior flights had recovered either the booster or the upper stage, but this mission was the first to catch both components at the launch site, as documented in the flight’s official page and Wikipedia entry.

**「Impact」** The dual‑catch demonstrates that a fully reusable orbital launch system is operational, which could shorten turnaround times and lower launch costs for future missions, according to SpaceX’s stated goals for Starship’s reusability.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_16">Starship flight 16 - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Reusable rockets`, `#Aerospace technology`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2027 Insurers Outlook: Lower Catastrophe Losses and Rising War‑Risk Premiums](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 8.0/10

Swiss Re Institute estimates global insured natural disaster losses fell to $90 billion in 2026, down from $112 billion in 2025, while war‑risk premiums for high‑risk vessels surged to 7.5‑12.5% of vessel value in 2026.

rss · CNBC Finance · Dec 22, 05:53

**「Background」** The drop in losses reflects an unusually quiet North Atlantic hurricane season, which kept 2026 insured catastrophe losses below $100 billion for the first time in seven years \(Swiss Re Institute\)【tool-3-1】; at the same time, heightened geopolitical tensions in the Middle East pushed war‑risk premiums for some vessels from the usual 0.15‑0.25% of value to 7.5‑12.5% in 2026【tool-1-1】.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nautilusshipping.com/news-and-insights/war-risk-insurance-in-2026-what-ship-owners-need-to-know">War Risk Insurance in 2026: What Ship Owners Need to Know</a></li>
<li><a href="https://www.swissre.com/press-release/Global-insured-natural-catastrophe-losses-in-2026-fall-below-USD-100-billion-for-first-time-in-seven-years/d46ec198-1fd7-43d6-91e9-ece88dc58fde">Global insured natural catastrophe losses in 2026 fall below ...</a></li>

</ul>
</details>

**Tags**: `#Insurance`, `#Catastrophe Risk`, `#War Risk`, `#Market Outlook`, `#Reinsurance`

---
{% endraw %}
