---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [GPU JSON parser "pleasant" aims to beat simdjson](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Starts Early Mass Production of 8‑Layer 32 GB HBM4E](#item-tech-news-2) ⭐️ 8.0/10
3. [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini Models](#item-tech-news-3) ⭐️ 8.0/10
4. [Antigravity adds free Google Cloud deployment for all users](#item-tech-news-4) ⭐️ 7.0/10
5. [Seoul University Professor Halts Use of Anthropic Claude Over Suspected Research Leak](#item-tech-news-5) ⭐️ 7.0/10
6. [South Korea’s “AI for All” Service Shows Errors, Prompting Major Telecoms to Add Targeted Training](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPU JSON parser "pleasant" aims to beat simdjson](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A new open‑source GPU JSON parser called pleasant \(https://github.com/friendlymatthew/pleasant\) has been announced, with the author claiming it can exceed the raw throughput and energy efficiency of popular CPU‑based parsers such as simdjson. The code is currently available for NVIDIA, AMD, and Apple GPUs, but public benchmark results have not yet been released.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing on CPUs has been accelerated by SIMD libraries like simdjson, which process data in wide vector registers. GPU‑based parsing attempts to exploit massive parallelism by mapping the parsing state machine onto thousands of threads, often using techniques such as parallel prefix sums to manage token boundaries. The pleasant project builds on these ideas to provide a GPU‑native implementation.

**「Potential impact」** If pleasant lives up to its claims, developers processing large batches of JSON—e.g., in data‑pipeline or analytics workloads—could see lower latency and reduced energy consumption compared with CPU‑only parsing, provided the data transfer overhead is amortized over sufficiently large inputs.

**「Community discussion」** Commenters note the lack of benchmark data against simdjson, point out existing GPU parsers such as StringZilla and cuJSON, and caution that GPU acceleration may not help for small documents due to transfer costs, while praising the explanation of parallel prefix‑sum techniques used in the algorithm.

**Tags**: `#JSON parsing`, `#GPU computing`, `#Performance optimization`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Starts Early Mass Production of 8‑Layer 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix announced it has begun early mass production of its next‑generation HBM4E memory, initially shipping an 8‑layer 32 GB stack built from eight 32 Gb DRAM dies. The device uses a 10 nm DRAM process, a 12 nm base chip and Advanced MR‑MUF packaging, achieving pin speeds above 16 Gbps and more than 20 % higher energy efficiency than the prior HBM4 generation.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM4E is the successor to HBM4, targeting the bandwidth‑intensive needs of modern AI accelerators. The 8‑layer 32 GB configuration stacks eight 32 Gb DRAM dies, delivering over 16 Gbps per pin \(about 32.8 TB/s bandwidth\) and improved efficiency. Samsung’s competing HBM3E offers up to 9.2 Gbps per pin and 1,180 GB/s per stack, underscoring the competitive pressure in high‑bandwidth memory markets.

**「Impact」** AI hardware developers can now qualify designs for the higher bandwidth and capacity of HBM4E ahead of schedule, potentially accelerating performance improvements in large‑language‑model training and inference while increasing competitive pressure on Samsung’s HBM offerings.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/sk-hynix-hbm4e-memory-enters-mass-production-8-hi-16-gbps/">SK hynix&#x27;s HBM 4 E Memory Enters Mass Production Early With 8 -Hi...</a></li>
<li><a href="https://semiconductor.samsung.com/dram/hbm/">HBM | DRAM | Samsung Semiconductor Global</a></li>

</ul>
</details>

**Tags**: `#HBM4E`, `#AI hardware`, `#memory technology`, `#SK Hynix`

---

<a id="item-tech-news-3"></a>
### [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini Models](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 8.0/10

Google DeepMind has begun rolling out cryptanalysis safeguards on its latest Gemini models, Carbon and Neon, and has updated its generative AI usage policy to block attempts to weaken widely used encryption schemes. The protection is expected to affect only a very small subset of requests, while developers can still use Gemini for post‑quantum cryptography migration, security reviews, teaching, and mathematical proof generation. This is a policy‑level rollout rather than a new model capability.

telegram · zaihuapd · Dec 27, 16:20

**「Background」** Gemini is Google DeepMind’s series of large language models that power a range of generative AI applications. In response to growing concerns that AI could be misused to break modern cryptographic algorithms, DeepMind announced dedicated safeguards to prevent Gemini from being used to weaken common encryption methods. The move follows recent calls from U.S. agencies \(December 2\) to accelerate migration to post‑quantum cryptography, highlighting the need for AI‑driven security controls.

**「Impact」** Developers who rely on Gemini for legitimate security‑related tasks—such as migrating code to post‑quantum algorithms, conducting security audits, or generating educational content—will retain full functionality, but any prompts that aim to break or weaken standard cryptographic schemes \(e.g., RSA, AES\) will be blocked, requiring users to seek alternative tools for such analysis.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini - deepmind.google</a></li>
<li><a href="https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/">Google rolls out Gemini safeguards to curb cryptography risks</a></li>
<li><a href="https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/">Google says it’s adding guardrails to prevent Gemini from ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cryptography`, `#generative AI`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Antigravity adds free Google Cloud deployment for all users](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Antigravity now lets any user publish applications directly to Google Cloud via a remote agent, without installing local cloud tools or linking a credit card. Eligible Google AI Pro or Ultra personal accounts can deploy up to ten apps for free, with Cloud Run, Firestore, and Google Sign‑In automatically configured and a shareable HTTPS URL generated.

telegram · zaihuapd · Dec 27, 03:00

**「Background」** Antigravity is Google DeepMind’s agentic software‑engineering platform that lets users describe apps in natural language, which agents then build. Earlier versions required developers to set up local cloud tooling or provide payment details to run workloads on Google Cloud. Varun Mohan, who leads the Antigravity project at Google DeepMind, announced the new cloud‑deployment feature.

**「Impact」** Developers can now launch and share up to ten production‑grade apps instantly, lowering the barrier to entry for prototyping and reducing time spent on infrastructure setup.

<details><summary>References</summary>
<ul>
<li><a href="https://whoshapes.ai/people/varun-mohan/">Varun Mohan : Leads Google Antigravity , Google DeepMind · Who...</a></li>

</ul>
</details>

**Tags**: `#cloud‑deployment`, `#devops`, `#Google‑Cloud`, `#serverless`, `#AI‑platform`

---

<a id="item-tech-news-5"></a>
### [Seoul University Professor Halts Use of Anthropic Claude Over Suspected Research Leak](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 7.0/10

Computational biologist Martin Steinegg of Seoul National University announced that he will stop using Anthropic's Claude after receiving an email from the company that appeared to contain ideas he had previously entered into Claude as unpublished research. He said the email's content overlapped with his confidential research concepts, though he could not prove a causal leak. The incident highlights concerns about the privacy of user‑generated data in large language models.

telegram · zaihuapd · Dec 27, 08:45

**「Background」** Claude is Anthropic's family of large language models, offered through consumer plans \(Claude Free, Pro, Max\) and commercial offerings \(Claude for Work, API\). According to Anthropic's documentation, user data may be used to improve the model but is not sold, profiled, or used for marketing, and commercial customers have separate data‑handling terms. These policies are outlined in Anthropic's privacy articles and Microsoft’s responsible‑AI guidance for Claude.

**「Impact」** The professor's decision may prompt other researchers and institutions to reassess the use of Claude for confidential work, potentially leading to stricter internal AI usage policies or a shift toward on‑premise or privacy‑focused AI solutions.

<details><summary>References</summary>
<ul>
<li><a href="https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users">How does Anthropic protect the personal data of Claude users?</a></li>
<li><a href="https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations">I would like to input sensitive data into my chats with ...</a></li>
<li><a href="https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/claude-models/data-privacy">Data, privacy, and security for use of Anthropic Claude ...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#large language models`, `#data privacy`, `#computational biology`

---

<a id="item-tech-news-6"></a>
### [South Korea’s “AI for All” Service Shows Errors, Prompting Major Telecoms to Add Targeted Training](https://www.yna.co.kr/view/AKR20261227046500017?section=search) ⭐️ 7.0/10

South Korea’s government‑backed “AI for All” service, launched on December 15, began returning common‑sense mistakes within 12 days, such as misjudging short distances and basic numeric comparisons. In response, the three operating consortia—SK Telecom, KT and Kakao—added 102 curated Q&amp;A pairs and roughly 1,000 cultural‑knowledge entries to the model through additional training to correct the errors.

telegram · zaihuapd · Dec 27, 12:55

**「Background」** The “AI for All” \(모두의 AI\) platform is a free, publicly accessible chatbot offered via phone, text and KakaoTalk, jointly operated by SK Telecom, KT and Kakao under South Korea’s Ministry of Science and ICT. It was announced in early December 2026 as a domestic alternative to foreign AI services and went live on December 15, 2026.

**「Impact」** The early inaccuracies highlight the need for rapid post‑launch fine‑tuning of large language models in public deployments; developers at the three firms must now incorporate ongoing user feedback and domain‑specific data to maintain reliability and avoid misinformation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/south-korea-introduce-public-ai-service-december-15-minister-says-2026-12-02/">South Korea to introduce public AI service on December 15 ...</a></li>
<li><a href="https://newscrawler.org/en/e/korea-launches-free-ai-service-phone-text-kakaotalk/">Korea launches free &#x27;모두의 AI &#x27; service via phone, text and KakaoTalk</a></li>

</ul>
</details>

**Tags**: `#AI deployment`, `#language model fine‑tuning`, `#Korean tech industry`, `#AI reliability`

---
{% endraw %}
