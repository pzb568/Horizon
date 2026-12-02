---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 41 items, 11 important content pieces were selected

---

**Technology News**
1. [NSA Urges Immediate Transition to Post‑Quantum Cryptography for National Security Systems](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral releases ty 1.0 with production‑ready performance gains](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private group data](#item-tech-news-3) ⭐️ 8.0/10
4. [Tencent, Alibaba, ByteDance Slash Nvidia Budgets, Boost Domestic AI Chip Use](#item-tech-news-4) ⭐️ 8.0/10
5. [Kling AI adds Dolby Vision HDR to its video generation platform](#item-tech-news-5) ⭐️ 7.0/10
6. [Zhipu launches GLM-5.4 API with same pricing as GLM-5.3](#item-tech-news-6) ⭐️ 7.0/10
7. [BOE Begins Risk Production of 11‑inch iPad Air OLED Panels Ahead of Apple Approval](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China to Restrict Exports of Large Humanoid Robots](#item-finance-news-1) ⭐️ 7.0/10
2. [Microsoft Outlook outage may cost up to $500 million](#item-finance-news-2) ⭐️ 7.0/10
3. [Shanghai inbound tourists exceed 10 million](#item-finance-news-3) ⭐️ 7.0/10
4. [U.S. Population May Decline in 2026](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA Urges Immediate Transition to Post‑Quantum Cryptography for National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

On December 2, 2026 the NSA issued a press release urging all federal agencies and contractors that operate National Security Systems to begin prioritizing a transition to post‑quantum cryptographic algorithms. The guidance does not call for an immediate shutdown of existing RSA/ECDSA or other classic schemes, but stresses that agencies should integrate quantum‑resistant primitives alongside the currently approved CNSA Suite 2.0 algorithms \(AES‑256, SHA‑384/512\).

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** Post‑quantum cryptography \(PQC\) refers to algorithms designed to remain secure against attacks from large‑scale quantum computers, which can break widely used public‑key schemes such as RSA and elliptic‑curve cryptography. The NSA, together with CISA and other partners, previously issued guidance in August 2023 urging agencies to begin preparing for a quantum‑ready transition and outlining recommended algorithms and migration steps. That earlier guidance underpins the agency’s current urgent call for immediate implementation.

**「Impact」** Federal procurement and compliance processes will now require vendors to support NIST‑selected post‑quantum algorithms, prompting software libraries and security products to add PQC implementations to meet upcoming contract requirements.

**「Community Discussion」** Commenters note that the NSA’s language stops short of banning current algorithms, indicating a push to accelerate adoption rather than an emergency ban, and point out that the existing CNSA 2.0 suite still permits AES‑256 and SHA‑384/512 while deprecating older ciphers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#cybersecurity`, `#software-engineering`, `#industry-news`

---

<a id="item-tech-news-2"></a>
### [Astral releases ty 1.0 with production‑ready performance gains](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral&\#x27;s ty type checker reached version 1.0 and is now officially recommended for production use. The release claims a median 24× speedup and a 73% reduction in peak memory usage compared with the previous checker, based on OpenAI&\#x27;s internal migration data. ty 1.0 is the default type checker at OpenAI and includes built‑in Django support when the django‑types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Python type checking basics」** A Python type checker analyzes code annotations to find type mismatches before runtime, improving reliability and developer productivity. Astral’s earlier releases of the &quot;ty&quot; checker \(pre‑1.0\) positioned it as a faster alternative to tools like mypy, but it was not yet recommended for production. The new 1.0 release builds on that foundation, adding performance gains and broader adoption such as at OpenAI.

**「Impact」** Python projects can switch to ty to dramatically cut type‑checking time and memory consumption, which can lower CI costs and speed up developer feedback loops, especially for large codebases like those at OpenAI.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checking`, `#django`, `#performance`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private group data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has opened the public beta of Spaces, a new feature that lets users store private or selectively shared data on their Personal Data Server \(PDS\) and grant read access to members of a defined group, or &quot;space.&quot; The beta makes it possible to create anything from a personal journal to a community of millions while keeping data off the public AT Protocol feed, and it is immediately available to developers building on the open protocol used by Bluesky.

rss · Simon Willison · Dec 1, 20:48

**「AT Protocol’s Public‑First Design」** AT Protocol is an open, decentralized social networking protocol that powers Bluesky, where all user‑generated content is publicly visible and replicated across the network and stored on a personal data server \(PDS\). Until now the protocol lacked any mechanism for private or selectively shared data, making the new Spaces beta—a model for group‑restricted data storage—a notable extension of its original public‑only architecture.

**「Impact」** Developers can now design applications that rely on private, permission‑based data sharing, requiring integration with the Spaces API and handling of group membership and access controls, while existing public‑only workflows remain unchanged.

**「Community discussion」** Commenters on Hacker News expressed enthusiasm, noting that early alpha use already enabled simple private apps for friend groups and that the feature could unlock more complex, interoperable applications on AT Protocol.

**Tags**: `#AT Protocol`, `#Bluesky`, `#Open Social Internet`, `#Privacy`, `#Protocol Development`

---

<a id="item-tech-news-4"></a>
### [Tencent, Alibaba, ByteDance Slash Nvidia Budgets, Boost Domestic AI Chip Use](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent plans to cut its 2027 Nvidia GPU spending by up to half, shifting as much as 150 billion yuan of the originally planned at‑least 300 billion‑yuan budget to domestic chips. Alibaba and ByteDance are making similar moves, redirecting portions of their larger Nvidia allocations toward home‑grown silicon such as Alibaba’s Pingtouge, ByteDance’s own designs, and Huawei, Cambricon and Suiyuan chips. The changes follow new U.S. restrictions on renting high‑end compute capacity for overseas data centers and come as domestic fab capacity remains constrained, meaning the Chinese firms’ total AI‑compute spend next year is expected to fall while their reliance on non‑Nvidia hardware rises.

telegram · zaihuapd · Dec 2, 05:34

**「US export curbs on Nvidia GPUs」** Chinese cloud providers have traditionally depended on Nvidia GPUs for AI training and inference, but recent U.S. export controls—tightened in 2024 and further expanded in 2025—restrict overseas data centers from accessing high‑end Nvidia hardware. Those restrictions compel firms such as Tencent, Alibaba and ByteDance to shift spending toward domestically produced AI chips \(e.g., Huawei’s Ascend, Cambricon, and other Chinese designs\).

**「Impact on Nvidia revenue and domestic chip demand」** Tencent plans to cut up to half of its roughly 300 billion‑yuan \(US$41 billion\) Nvidia GPU budget for 2027, redirecting the funds to domestic suppliers such as Huawei and Suiyuan, while Alibaba and ByteDance are making comparable shifts toward their own or other Chinese chips. This reallocation will reduce Nvidia’s China data‑center sales and accelerate demand for home‑grown AI processors, although limited domestic production capacity may constrain the Chinese firms’ data‑center expansion in the short term.

<details><summary>References</summary>
<ul>
<li><a href="https://www.spheron.network/blog/gpu-export-controls-2026-cloud-pricing/">GPU Export Controls 2026: What It Means for Cloud Pricing ...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#China tech policy`, `#Cloud computing`

---

<a id="item-tech-news-5"></a>
### [Kling AI adds Dolby Vision HDR to its video generation platform](https://36kr.com/newsflashes/4094349732872706) ⭐️ 7.0/10

On December 1, Kling AI announced a partnership with Dolby that brings Dolby Vision HDR into its AI video generation workflow. The integration is available globally, and users in overseas regions can generate Dolby Vision videos using Kling 4.0, which delivers brighter highlights, deeper shadows, richer colors, and more detailed imagery. This marks the first time Dolby Vision has been embedded in an AI‑generated video platform.

telegram · zaihuapd · Dec 2, 02:48

**「Prerequisite concepts」** Dolby Vision is an HDR \(high dynamic range\) format that expands brightness, contrast, and color gamut beyond standard video, requiring compatible encoding and display pipelines. AI video generators such as Kling have previously allowed text‑to‑video creation \(e.g., Kling 3.0 Turbo listed among available models\), but they did not support Dolby Vision output, limiting visual fidelity for HDR‑capable devices. Integrating Dolby Vision into the newer Kling 4.0 workflow therefore builds on existing AI video generation technology by adding HDR encoding capabilities.

**「Impact」** Creators can now export HDR‑enhanced videos directly from the AI platform, but they must use Dolby Vision‑compatible playback devices or pipelines to view the full quality benefits.

<details><summary>References</summary>
<ul>
<li><a href="https://leonardo.ai/ai-video-generator">Free AI Video Generator — Text to Video &amp; Image to... | Leonardo. Ai</a></li>

</ul>
</details>

**Tags**: `#AI video generation`, `#Dolby Vision`, `#HDR`, `#media technology`

---

<a id="item-tech-news-6"></a>
### [Zhipu launches GLM-5.4 API with same pricing as GLM-5.3](http://z.ai/) ⭐️ 7.0/10

Zhipu \(智谱\) has made the GLM-5.4 large‑language‑model available via its Z.ai API platform, with pricing identical to the earlier GLM-5.3 offering. The new model uses a Loop Transformer architecture and is claimed to deliver improved performance while remaining accessible through the same partner channels.

telegram · zaihuapd · Dec 2, 06:45

**「Loop Transformer basis for GLM‑5 series」** GLM‑5.4 is the newest model in Z.ai’s GLM‑5 line, succeeding the GLM‑5.3 API that developers could already access. It is built on the Loop Transformer architecture, which re‑processes the same 28 layers twice \(effectively layers 27‑54\) to achieve deeper reasoning without adding parameters, as explained in Z.ai’s blog and independent analyses.

**「Impact」** Developers can switch to the higher‑performing GLM-5.4 without incurring additional API fees, allowing immediate performance gains for existing applications.

<details><summary>References</summary>
<ul>
<li><a href="https://z.ai/blog/glm-5.4">GLM-5.4: Toward Generalized Coding with Our First Loop ...</a></li>
<li><a href="https://agentspulse.github.io/tutorials/glm-5-4-loop-transformer/">GLM-5.4 Loop Transformer: Architecture, Benchmarks, Limits ...</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#api`, `#machine-learning`, `#ai`

---

<a id="item-tech-news-7"></a>
### [BOE Begins Risk Production of 11‑inch iPad Air OLED Panels Ahead of Apple Approval](https://9to5mac.com/2026/12/02/chinas-boe-starts-making-oled-ipad-air-displays-without-waiting-for-apples-approval/) ⭐️ 7.0/10

BOE is reportedly conducting risk‑production of 11‑inch OLED panels for the next iPad Air before receiving Apple’s final approval. The Chinese supplier started using glass substrates in October and aims to have panels ready for a planned January 2027 shipment, with a possible March 2026 product launch. If Apple does not sign off, the pre‑produced panels would be scrapped. This early production reflects a supply‑chain shift but remains unconfirmed by Apple.

telegram · zaihuapd · Dec 2, 15:45

**「Prerequisite: Apple’s display‑approval process」** Apple normally requires its suppliers to obtain final design approval before beginning volume manufacturing of new display panels. In this case, BOE has started risk‑production of 11‑inch OLED panels for the upcoming iPad Air before Apple’s sign‑off, a step that could result in scrapped components if the panels are not approved.

**「Impact」** Apple’s launch schedule could be compressed or delayed depending on whether the OLED panels receive approval, and any rejection would result in wasted inventory and potential supply shortages for the 11‑inch iPad Air.

**Tags**: `#hardware`, `#supply-chain`, `#Apple`, `#OLED`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to Restrict Exports of Large Humanoid Robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China will begin restricting exports of large humanoid robots—those weighing ≥80 kg with a battery or ≥65 kg without—starting Dec 29, and Unitree’s shares fell more than 8% after the announcement.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The measure follows earlier September rules limiting tech‑related travel violations and cites national‑security concerns over hardware that could be used by civilian or military users abroad.

**「Impact」** Domestic robot makers saw immediate share declines, and the controls are expected to spur buyers to diversify away from Chinese suppliers.

**Tags**: `#China policy`, `#robotics export controls`, `#technology regulation`, `#stock impact`

---

<a id="item-finance-news-2"></a>
### [Microsoft Outlook outage may cost up to $500 million](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft said a near‑day Outlook outage in November could cut Microsoft 365 commercial cloud revenue growth by 1–2 percentage points and cost about $500 million.

telegram · zaihuapd · Dec 2, 07:30

**「Background」** The outage lasted almost a full day, hit European and Asian users most heavily, and Microsoft will honor service‑level‑agreement compensation.

**「Impact」** The incident is estimated to shave $500 million from revenue and helped cause a 2% drop in Microsoft’s share price that day, affecting investors.

**Tags**: `#Microsoft`, `#Outlook outage`, `#Cloud services`, `#Revenue impact`

---

<a id="item-finance-news-3"></a>
### [Shanghai inbound tourists exceed 10 million](https://m.thepaper.cn/newsDetail_forward_34606751) ⭐️ 7.0/10

Shanghai&\#x27;s inbound tourist arrivals topped 10 million for the first time, a 26.9% year‑on‑year rise, according to the Shanghai municipal culture and tourism bureau.

telegram · zaihuapd · Dec 2, 08:04

**「Context」** Shanghai had set a 2030 goal of over 10 million inbound tourists and recently extended a visa‑free stay for 49 countries, a policy that has driven recent visitor growth.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chinadaily.com.cn/a/202612/02/WS6b0fbc29e4b03ebf8519fe15.html">Shanghai &#x27;s annual inbound tourist arrivals top 10... - Chinadaily.com.cn</a></li>

</ul>
</details>

**Tags**: `#tourism`, `#Shanghai`, `#inbound visitors`, `#visa‑free policy`, `#economic data`

---

<a id="item-finance-news-4"></a>
### [U.S. Population May Decline in 2026](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

Think‑tank estimates from the American Enterprise Institute and the Brookings Institution project a net immigration outflow of 615,000 people in 2026, which could cause the first annual U.S. population decline since 1790.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** The U.S. Census Bureau’s 2023 projection had expected the population to keep growing until a decline begins around 2081, and prior net immigration had averaged about 1 million newcomers per year.

**「Impact」** The reduced immigration could lower U.S. GDP growth in 2026 by roughly 0.16‑0.21 percentage points, modestly slowing overall economic expansion.

**Tags**: `#demographics`, `#immigration`, `#GDP growth`, `#US economy`

---