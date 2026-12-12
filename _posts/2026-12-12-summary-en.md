---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

{% raw %}
> From 35 items, 6 important content pieces were selected

---

**Technology News**
1. [Evolution Strategies Proposed for Scalable LLM Fine‑Tuning](#item-tech-news-1) ⭐️ 8.0/10
2. [Hotd0g iOS sandbox‑escape bug disclosed, affecting iOS 15.0‑27.3 RC and unpatched](#item-tech-news-2) ⭐️ 8.0/10
3. [Huawei reports Ascend AI chip shipments exceed 1 million and targets 2026 revenue over 1 trillion RMB](#item-tech-news-3) ⭐️ 7.0/10
4. [Former Microsoft Adviser Accuses Company of Using AI Safety Push to Suppress Open-Weight Models](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China and Macau to launch cross‑border payment service on Dec 14](#item-finance-news-1) ⭐️ 8.0/10
2. [OpenAI eyes early‑2027 IPO with $1.25 trillion valuation target](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Evolution Strategies Proposed for Scalable LLM Fine‑Tuning](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

The paper \(arXiv:2509.24372, posted Dec 11 2026\) proposes using evolution strategies as a scalable alternative to reinforcement‑learning‑based fine‑tuning of large language models, arguing that ES can reduce interconnect bandwidth and memory demands compared with traditional RLHF pipelines. The authors present the approach as a conceptual replacement rather than a reported experimental result.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Fine‑tuning large language models \(LLMs\) is typically performed with reinforcement learning from human feedback \(RLHF\), which depends on back‑propagation and high inter‑connect bandwidth. Evolution strategies \(ES\) are gradient‑free optimization methods that have historically been limited to models with only a few million parameters because they were believed not to scale to the billions of parameters in modern LLMs.

**「Community Discussion」** Commenters note that ES‑based fine‑tuning could lower data‑center interconnect requirements and VRAM usage, potentially enabling distributed training on commodity GPUs, though the paper does not provide hardware specifications to confirm these claims.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... A New Fine-Tuning Approach for LLMs Using Evolution Strategies Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... EVOLUTION STRATEGIES AT SCALE: LLM FINE TUNING BEYOND ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... A New Fine-Tuning Approach for LLMs Using Evolution Strategies</a></li>

</ul>
</details>

**Tags**: `#LLM fine-tuning`, `#Evolution Strategies`, `#AI infrastructure`, `#Machine Learning optimization`

---

<a id="item-tech-news-2"></a>
### [Hotd0g iOS sandbox‑escape bug disclosed, affecting iOS 15.0‑27.3 RC and unpatched](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researchers released the Hotd0g iOS sandbox‑escape vulnerability on GitHub, stating it works on iOS 15.0 through the 27.3 RC candidate releases. The bug lets a malicious app read and write portions of other apps’ data, and Apple has not issued a patch despite being notified on July 24 2026.

telegram · zaihuapd · Dec 12, 01:13

**「iOS sandbox isolation basics」** iOS enforces a per‑app sandbox that isolates each application’s file system, keychain and inter‑process communication, preventing one app from reading or writing another app’s data without explicit system‑provided APIs. Historically, researchers have occasionally broken this isolation through kernel or system‑level exploits, demonstrating that a flaw in the sandbox enforcement can allow cross‑app data access.

**「Impact」** Devices running any of the affected iOS versions remain vulnerable to cross‑app data theft until Apple releases a fix, so developers and security teams should monitor upcoming iOS updates and consider additional data‑encryption or runtime integrity checks as interim mitigations.

**Tags**: `#iOS`, `#security`, `#sandbox escape`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Huawei reports Ascend AI chip shipments exceed 1 million and targets 2026 revenue over 1 trillion RMB](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei’s rotating chairman Xu Zhijun said at the 2026 Global Core Supplier Partner Conference that Ascend AI chip shipments have already surpassed one million units, exceeding the company’s early‑year forecast. He also projected the company’s 2026 revenue could break the 1 trillion RMB mark for the first time. Xu outlined a plan to double Ascend’s compute performance each generation, aiming for a ten‑fold increase in shipments over the next five years, with a new generation released roughly every year. These statements are forward‑looking company announcements, not independently verified results.

telegram · zaihuapd · Dec 12, 06:17

**「Context on Huawei&\#x27;s Ascend AI chips」** Huawei’s Ascend \(昇腾\) series is the company’s line of AI‑accelerator processors that it markets for data‑center and edge AI workloads. The chips are a core component of Huawei’s broader strategy to build an end‑to‑end AI ecosystem, leveraging its ICT infrastructure business. Until the 2026 Global Core Supplier Partner Conference, Huawei had not disclosed exact shipment volumes, so the reported milestone of more than one million units shipped indicates a substantial increase in production.

**「Impact」** If Huawei’s schedule holds, partners and developers using Ascend chips will need to prepare for annual hardware refreshes and potentially redesign software to exploit the expected doubling of compute power each generation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.huawei.com/en/">Huawei - Building a Fully Connected, Intelligent World</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#Huawei`, `#Semiconductor`, `#Industry news`

---

<a id="item-tech-news-4"></a>
### [Former Microsoft Adviser Accuses Company of Using AI Safety Push to Suppress Open-Weight Models](https://www.windowslatest.com/2026/12/12/as-long-as-they-never-get-powerful-enough-to-compete-satya-nadellas-ex-adviser-says-thats-microsofts-real-intention-for-open-ai-models-25-years-after-ballmer-called-linux-a-cancer/) ⭐️ 7.0/10

Mat Velloso, a former adviser to Microsoft CEO Satya Nadella and now Docker’s chief product officer, alleges that Microsoft is leveraging its AI safety agenda to marginalise open‑weight models, saying the company only tolerates them while they remain &quot;never powerful enough to compete&quot; with closed‑source systems. On December 8, Microsoft President Brad Smith urged the U.S. Congress to enact AI‑safety legislation in the first half of 2027 that would require cloud providers to verify the identities of model users, while explicitly exempting non‑frontier open‑weight models from the new rules.

telegram · zaihuapd · Dec 12, 10:29

**「Open‑weight models and Microsoft’s AI safety push」** Open‑weight models are AI models whose weights can be freely downloaded, inspected, modified, and run on any infrastructure, a concept Microsoft highlighted as part of its broader AI accessibility strategy in mid‑2026. At the same time, Microsoft’s president Brad Smith has been lobbying U.S. Congress to adopt comprehensive AI‑safety legislation in early 2027, proposing that cloud providers verify model users and exempt non‑frontier open‑weight models from the new rules. Mat Velloso, a former advisor to Satya Nadella and now Docker’s chief product officer, has publicly claimed that the safety initiative is being used to marginalize such open‑weight models.

**「Impact」** Developers of open‑weight AI models may face reduced backing from Microsoft’s cloud platform and could be subject to stricter verification requirements if their models are later classified as &quot;frontier,&quot; potentially limiting deployment and market reach.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/in/matvelloso?miniProfileUrn=urn:li:fs_miniProfile:ACoAAAC2DQIBv8npUa3poEuQTuNr3dZS2WVQ8yg">Mat Velloso - Chief Product Officer @ Docker. Advisor/Board ... Mat Velloso - Docker Docker Strengthens Leadership Team With Appointments of Mat ... Mat Velloso, Chief Product Officer, Docker | Anchor Terminal Mat Velloso - Chief Product Officer @ Docker - Crunchbase Mat Velloso Bio – Docker Product - The Official Board Mat Velloso - Docker | Data Science Dojo</a></li>
<li><a href="https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/">AI safety can&#x27;t wait—We need bold action now to protect the ...</a></li>
<li><a href="https://www.microsoft.com/en-us/corporate-responsibility/topics/open-weight/">Open Weights and American AI Leadership - microsoft.com</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#Open-source AI`, `#Microsoft`, `#AI safety`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China and Macau to launch cross‑border payment service on Dec 14](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 8.0/10

China&\#x27;s central bank and the Macau Financial Services Bureau announced that the cross‑border payment service linking the mainland&\#x27;s online interbank clearing system with Macau&\#x27;s fast payment system will go live on Dec 14 2026, offering real‑time RMB and MOP transfers for residents.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The People&\#x27;s Bank of China and the Macau Monetary Authority signed a memorandum of understanding in October 2025 to establish a framework for cross‑border payment interconnection between mainland China and Macau.

<details><summary>References</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E8%B7%A8%E5%A2%83%E6%94%AF%E4%BB%98%E9%80%9A/69777218">跨境支付通（澳门计划于2026年第四季度推出的跨境支付服务）_百度百科</a></li>

</ul>
</details>

**Tags**: `#Cross‑border payments`, `#China‑Macau finance`, `#Payment infrastructure`, `#Regulatory announcement`

---

<a id="item-finance-news-2"></a>
### [OpenAI eyes early‑2027 IPO with $1.25 trillion valuation target](https://www.businessinsider.com/openai-to-aim-for-a-first-half-of-2027-2026-12) ⭐️ 8.0/10

OpenAI is reportedly planning an IPO in the first half of 2027 with a target valuation of more than $1.25 trillion, according to industry sources.

telegram · zaihuapd · Dec 12, 02:49

**「Background」** OpenAI’s CFO Sarah Friar and president Greg Brockman have previously indicated that a 2027 IPO is plausible, and the company’s most recent funding round valued it at roughly $1.25 trillion, establishing the baseline for the planned listing valuation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cryptopolitan.com/openai-11-billion-1-25-trillion-valuation/">OpenAI closes $11 billion at $ 1 . 25 trillion valuation ... - Cryptopolitan</a></li>

</ul>
</details>

**Tags**: `#IPO`, `#OpenAI`, `#AI industry`, `#Technology sector`

---
{% endraw %}
