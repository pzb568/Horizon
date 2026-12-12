---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [进化策略用于大模型微调：可替代 RL 的可扩展方案](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g，影响 iOS 15‑27.3 RC](#item-tech-news-2) ⭐️ 8.0/10
3. [华为 2026 年营收目标突破 1 万亿元，升腾芯片发货量超百万](#item-tech-news-3) ⭐️ 7.0/10
4. [前顾问指责微软借 AI 安全计划压制开放权重模型](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [央行与澳门金管局将于 12 月 14 日启动跨境实时支付服务](#item-finance-news-1) ⭐️ 8.0/10
2. [OpenAI 计划 2027 年初上市，估值目标超 1.25 万亿美元](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [进化策略用于大模型微调：可替代 RL 的可扩展方案](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

一篇 2026 年 12 月发布的 arXiv 论文提出使用进化策略（Evolution Strategies）在大语言模型（LLM）微调中取代强化学习（RL），声称可以显著降低训练过程中的互连带宽和显存需求。该方法通过并行采样和参数扰动进行优化，适用于已经经过预训练、权重接近目标的模型，面向 AI 工程师和大模型部署团队。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**「背景」** 在大语言模型（LLM）部署中，常用的后训练方式是基于强化学习的人类反馈（RLHF），它依赖反向传播并需要大量的互连带宽。进化策略（ES）是一种无梯度的优化方法，过去仅在几百万参数的模型上取得成功，人们普遍认为它难以扩展到数十亿参数的 LLM。该论文（arXiv:2509.24372）首次展示了 ES 能在大规模 LLM 上进行微调，从而挑战了上述认知。

**「影响」** 如果论文中的方法实现，微调 LLM 可能不再需要高带宽的专用互连或大容量显存，普通数据中心的网络或甚至分布在数万台消费级 GPU 上的计算资源即可完成，从而降低硬件成本并提升可部署性。

**「社区讨论」** 评论者指出论文未提供硬件需求细节，但普遍认为进化策略的并行特性会显著减少非局部数据传输，可能只需普通的互连即可运行，并且相比 RL 需要更少的显存，因为不需要存储优化器状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... A New Fine-Tuning Approach for LLMs Using Evolution Strategies Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... EVOLUTION STRATEGIES AT SCALE: LLM FINE TUNING BEYOND ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... A New Fine-Tuning Approach for LLMs Using Evolution Strategies</a></li>

</ul>
</details>

**标签**: `#LLM fine-tuning`, `#Evolution Strategies`, `#AI infrastructure`, `#Machine Learning optimization`

---

<a id="item-tech-news-2"></a>
### [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g，影响 iOS 15‑27.3 RC](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

安全研究员 lostfnm 于 12 月 11 日在 GitHub 公布了名为 Hotd0g 的 iOS 沙箱逃逸漏洞。该漏洞影响 iOS 15.0 至 27.3 RC 候选版，攻击者可利用其越权读取和写入其他应用的部分数据。研究员称已于 2026 年 7 月 24 日向苹果报告，但截至公开时漏洞仍未得到修复。

telegram · zaihuapd · 12月12日 01:13

**「背景」** iOS 通过沙箱机制将每个应用的文件系统、钥匙串和系统资源相互隔离，只有经过系统授权的进程才能跨应用访问数据。历史上已有研究者利用内核或系统服务的缺陷实现沙箱逃逸，例如 checkra1n 利用的 checkm8 漏洞，使得攻击者能够在受限环境之外执行代码。了解这些机制有助于理解 Hotd0g 漏洞为何能够让应用越权读写其他应用的数据。

**「影响」** 受影响的 iOS 版本仍在使用的组织和开发者应将此视为紧急安全风险，及时关注苹果后续的补丁发布，并在可能的情况下通过限制应用间数据共享、使用更严格的沙箱配置等措施降低风险。

**标签**: `#iOS`, `#security`, `#sandbox escape`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [华为 2026 年营收目标突破 1 万亿元，升腾芯片发货量超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上表示，华为预计 2026 年营收首次突破 1 万亿元人民币。与此同时，华为升腾（Ascend）AI 芯片的累计发货量已超过 100 万颗，超出年初预期。徐直军还预测，未来五年升腾芯片出货量将实现 10 倍增长，并计划每年推出新一代芯片，使每代算力翻倍。此信息为公司内部会议的公开表述，尚未由第三方独立验证。

telegram · zaihuapd · 12月12日 06:17

**「背景」** 升腾（Ascend）是华为自 2018 年起推出的 AI 加速器芯片系列，主要用于数据中心和边缘计算场景，已成为华为人工智能布局的核心硬件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.huawei.com/en/">Huawei - Building a Fully Connected, Intelligent World</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#Huawei`, `#Semiconductor`, `#Industry news`

---

<a id="item-tech-news-4"></a>
### [前顾问指责微软借 AI 安全计划压制开放权重模型](https://www.windowslatest.com/2026/12/12/as-long-as-they-never-get-powerful-enough-to-compete-satya-nadellas-ex-adviser-says-thats-microsofts-real-intention-for-open-ai-models-25-years-after-ballmer-called-linux-a-cancer/) ⭐️ 7.0/10

前微软顾问、现任 Docker 首席产品官 Mat Velloso 指出，微软利用 AI 安全计划打压开放权重模型，声称只有在这些模型“永远不够强大以与闭源模型竞争”时才会容忍它们。与此同时，微软总裁 Brad Smith 于 12 月 8 日呼吁美国国会在 2027 年上半年通过 AI 安全立法，主张云服务商核验模型使用者身份，并表示非前沿的开放权重模型暂不受新要求约束。

telegram · zaihuapd · 12月12日 10:29

**「背景」** 开放权重模型指任何人都可以下载、检查、修改并在自有基础设施上运行的 AI 模型，这类模型被视为提升 AI 可及性的重要组成部分（见 Microsoft 官方说明）。微软近期通过其 AI 安全计划，倡导在 2027 年上半年通过美国国会的 AI 安全立法，提出对模型使用者身份进行核验，并将非前沿的开放权重模型排除在新监管要求之外（Brad Smith 公开呼吁）。Mat Velloso 曾在微软担任顾问，现任 Docker 首席产品官，他因此指责微软利用安全议程压制这些模型的竞争力（其背景信息来源于其职业履历）。

**「影响」** 对开发开放权重 AI 模型的团队而言，若相关立法通过，可能面临身份验证合规义务并失去微软云服务的优先支持，从而限制其商业化渠道和市场竞争力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/in/matvelloso?miniProfileUrn=urn:li:fs_miniProfile:ACoAAAC2DQIBv8npUa3poEuQTuNr3dZS2WVQ8yg">Mat Velloso - Chief Product Officer @ Docker. Advisor/Board ... Mat Velloso - Docker Docker Strengthens Leadership Team With Appointments of Mat ... Mat Velloso, Chief Product Officer, Docker | Anchor Terminal Mat Velloso - Chief Product Officer @ Docker - Crunchbase Mat Velloso Bio – Docker Product - The Official Board Mat Velloso - Docker | Data Science Dojo</a></li>
<li><a href="https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/">AI safety can&#x27;t wait—We need bold action now to protect the ...</a></li>
<li><a href="https://www.microsoft.com/en-us/corporate-responsibility/topics/open-weight/">Open Weights and American AI Leadership - microsoft.com</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Open-source AI`, `#Microsoft`, `#AI safety`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [央行与澳门金管局将于 12 月 14 日启动跨境实时支付服务](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 8.0/10

中国人民银行与澳门金融管理局宣布，跨境支付通（内地‑澳门）将于 2026 年 12 月 14 日上线，提供实时人民币和澳门元跨境支付服务。

telegram · zaihuapd · 12月11日 14:32

**「背景」** 2025 年 10 月，中国人民银行与澳门金融管理局签署谅解备忘录，为内地‑澳门跨境支付互联互通奠定合作框架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/%E8%B7%A8%E5%A2%83%E6%94%AF%E4%BB%98%E9%80%9A/69777218">跨境支付通（澳门计划于2026年第四季度推出的跨境支付服务）_百度百科</a></li>

</ul>
</details>

**标签**: `#Cross‑border payments`, `#China‑Macau finance`, `#Payment infrastructure`, `#Regulatory announcement`

---

<a id="item-finance-news-2"></a>
### [OpenAI 计划 2027 年初上市，估值目标超 1.25 万亿美元](https://www.businessinsider.com/openai-to-aim-for-a-first-half-of-2027-2026-12) ⭐️ 8.0/10

据报道，OpenAI 正在推进 2027 年上半年首次公开募股（IPO），私下目标估值超过 1.25 万亿美元。

telegram · zaihuapd · 12月12日 02:49

**「背景」** OpenAI 在 2024 年完成约 110 亿美元融资，估值约 1.25 万亿美元，CFO Sarah Friar 与总裁 Greg Brockman 曾公开表示公司计划在 2027 年上半年上市。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cryptopolitan.com/openai-11-billion-1-25-trillion-valuation/">OpenAI closes $11 billion at $ 1 . 25 trillion valuation ... - Cryptopolitan</a></li>
<li><a href="https://www.linkedin.com/in/sarah-friar">Sarah Friar - OpenAI | LinkedIn</a></li>

</ul>
</details>

**标签**: `#IPO`, `#OpenAI`, `#AI industry`, `#Technology sector`

---
{% endraw %}
