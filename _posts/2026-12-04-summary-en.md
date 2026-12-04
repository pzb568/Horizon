---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 9 important content pieces were selected

---

**Technology News**
1. [DeepSeek‑v4.1‑Flash runs unmodified on a single RTX 4090](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare plans full post‑quantum cryptography rollout by 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Faces Funding Shortfall as Capital Raising Falters](#item-tech-news-3) ⭐️ 8.0/10
4. [Open-weight AI models lag behind closed counterparts by several months](#item-tech-news-4) ⭐️ 8.0/10
5. [MiniMax M4: 2.74‑trillion‑parameter MoE model with 1 million‑token context](#item-tech-news-5) ⭐️ 8.0/10
6. [Tailscale v1.106 adds post‑quantum key exchange](#item-tech-news-6) ⭐️ 7.0/10
7. [Intellectual Debt After Generative AI – Risks of Delegating Decision‑Making](#item-tech-news-7) ⭐️ 7.0/10
8. [macOS 27.3 Adds New Accessibility Permission Warning](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Apple Q3 2026 global laptop share climbs to 20%](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [DeepSeek‑v4.1‑Flash runs unmodified on a single RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 8.0/10

The post shares real‑world inference measurements showing that the 748‑billion‑parameter DeepSeek‑v4.1‑Flash model can be run without modification on a single NVIDIA RTX 4090, detailing token‑per‑second throughput and the large system‑memory requirements needed for the run. It explains the trade‑offs between keeping the model in GPU memory versus offloading portions to several hundred gigabytes of RAM, and notes that the author experimented with different offloading strategies to achieve the reported performance.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek‑v4.1‑Flash is a 748‑billion‑parameter large language model whose released checkpoint is about 510 GB, so running it normally requires multiple high‑memory GPUs or a server with hundreds of gigabytes of RAM. Prior demonstrations of the model have used multi‑GPU clusters or heavy off‑loading to achieve inference, making a single‑GPU setup uncommon. Axel’s recent experiment runs the unmodified model on a single 24 GB RTX 4090 together with an AMD EPYC 9534 CPU, using roughly 468 GB of host RAM to hold the model.

**「Impact」** Practitioners can consider deploying the full‑size DeepSeek‑v4.1‑Flash on a single high‑end GPU, but must budget for substantial RAM \(often several hundred gigabytes\) or implement aggressive offloading, which affects hardware costs and system design for medium‑scale inference deployments.

**「Community discussion」** Commenters point out the heavy RAM usage, citing setups with 300 tok/s using around 300 GB of RAM and others pushing RAM offloading to 500 GB. One user reported only 40 tok/s decode speed with a quantized version on a multi‑GPU system, and several participants suggested that NVMe offloading would be a useful optimization. A suggestion was made that achieving full‑quality performance with only 128 GB of RAM would be a breakthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#inference-optimization`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [Cloudflare plans full post‑quantum cryptography rollout by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced that it intends to replace all RSA and elliptic‑curve cryptography used in its services with post‑quantum algorithms by the end of 2027, making its entire platform quantum‑resistant. The timeline is a public roadmap, not a shipped capability, and no specific algorithms or version numbers were disclosed.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Prerequisite: Post‑Quantum Cryptography and Cloudflare’s Prior Roadmap」** Post‑quantum cryptography \(PQC\) refers to algorithms designed to remain secure against attacks by quantum computers, which can break widely used RSA and elliptic‑curve schemes via Shor’s algorithm. Cloudflare has been promoting PQC for nearly a decade and previously announced a target to complete its transition by 2029. Accelerated AI‑driven cryptanalysis research has prompted the company to move that deadline up to 2027, as detailed in its Project Quantum Leap announcement.

**「Impact」** Customers will eventually need to ensure their browsers, APIs, and other client software support the forthcoming post‑quantum TLS handshakes, otherwise they may encounter compatibility issues when Cloudflare fully switches over.

**「Community Discussion」** Commenter beala questioned the relevance of &quot;post‑quantum&quot; in an era of advanced AI, noting that the new algorithms are designed to resist quantum attacks like Shor’s algorithm but not necessarily attacks powered by AI‑driven cryptanalysis.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cloud infrastructure`, `#security`

---

<a id="item-tech-news-3"></a>
### [OpenAI Faces Funding Shortfall as Capital Raising Falters](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐️ 8.0/10

OpenAI has failed to meet its latest fundraising target, signaling a slowdown in venture capital for large AI firms. The shortfall suggests the company will have to rely more heavily on its existing partnership with Microsoft and may curtail spending on new model development. No specific amount or timeline was disclosed, but the report indicates a broader tightening of credit for AI startups.

hackernews · ryan\_j\_naughton · Dec 4, 04:14 · [Discussion](https://news.ycombinator.com/item?id=50756365)

**「Funding context for OpenAI&\#x27;s current raise」** OpenAI’s latest fundraising effort follows a pattern of massive capital raises that have underpinned the rapid expansion of large AI models. In September, the company announced a $30 billion target at a valuation above $1.4 trillion, but it later trimmed the goal as demand softened. The current $20 billion round reflects investor skepticism about the firm’s valuation, operating losses, and the broader slowdown in AI‑related credit markets that have cooled the sector’s earlier funding frenzy.

**「Impact」** The funding gap could delay OpenAI&\#x27;s rollout of next‑generation models and force the firm to prioritize enterprise customers over consumer‑focused projects, potentially affecting developers who rely on upcoming APIs and services.

**「Community Discussion」** Commenters noted that the AI credit market has tightened, with CoolestBeans observing that OpenAI missed its raise target while the broader credit window closed, and voidfunc speculated that Microsoft might eventually absorb OpenAI to secure its position.

<details><summary>References</summary>
<ul>
<li><a href="https://futurism.com/artificial-intelligence/openai-financial-trouble">OpenAI Is Hitting Serious Financial Trouble</a></li>
<li><a href="https://www.reuters.com/legal/transactional/openai-struggles-close-20-billion-fundraise-investor-doubts-grow-ft-reports-2026-12-01/">OpenAI struggles to close $20 billion fundraise as investor ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/openai-reportedly-reduces-funding-target-110658413.html?fr=sycsrp_catchall">OpenAI Reportedly Reduces Funding Target to $20 Billion as ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI Funding`, `#Tech Industry`, `#Business News`

---

<a id="item-tech-news-4"></a>
### [Open-weight AI models lag behind closed counterparts by several months](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

The December 3 2026 article evaluates the performance gap between open‑weight AI models and their closed‑weight rivals, concluding that open models typically trail top commercial systems by a few months in benchmark scores while offering lower compute costs. It highlights trade‑offs in speed, accuracy, and resource requirements, noting that older open models can still be adequate for many tasks when paired with appropriate safeguards.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Prerequisite concepts」** Open‑weight \(open‑source\) LLMs are models whose trained parameters are publicly released, allowing anyone to run or fine‑tune them, while closed‑weight models keep their weights proprietary to commercial labs. Their relative performance is tracked on public leaderboards such as the Open Source LLM Leaderboard, which lists benchmark scores for models released after April 2024, and other benchmarking sites that compare dozens of models across many tasks. Understanding these leaderboards and the open‑vs‑closed weight distinction is essential to evaluate the performance gap discussed in the article.

**「Impact」** Practitioners seeking cost‑effective solutions may opt for open‑weight models, accepting a modest lag in state‑of‑the‑art performance for reduced hardware and cloud expenses, but they must assess whether the performance shortfall matters for their specific applications.

**「Community Discussion」** Commenters note that the lag is often around 6–7 months for leading Chinese open models compared to top closed offerings, while some report extreme cost efficiency \(e.g., Deepseek Flash 1017 delivering about 100 million tokens per dollar\). Others argue that benchmark scores can be misleading and that older open models remain sufficient for many use cases.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vellum.ai/open-llm-leaderboard">Open Source LLM Leaderboard 2026 — Compare Open-Weight Models</a></li>

</ul>
</details>

**Tags**: `#open-source AI`, `#model benchmarking`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [MiniMax M4: 2.74‑trillion‑parameter MoE model with 1 million‑token context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released a technical report on 3 December 2026 announcing the M4 multimodal mixture‑of‑experts model. M4 has a total of 2.74 trillion parameters, activates 660 billion parameters per token, and supports a 1 million‑token context window. The model weights have not been published, so the model is not yet publicly downloadable. MiniMax claims the model runs on Huawei Ascend 950DT chips at 1 589 decode tps \(100 tps per user\), outperforming smaller open‑source models on NVIDIA GB300 hardware.

telegram · zaihuapd · Dec 3, 15:09

**「Technical context for MiniMax M4」** The MiniMax M4 uses a Mixture‑of‑Experts \(MoE\) architecture, in which a massive 2.74 trillion‑parameter model activates only about 66 billion parameters for each token, allowing the model to scale without a proportional increase in inference cost. This design also enables an unusually long 1 million‑token context window, far beyond the few‑thousand‑token limits of typical dense transformer models, making it capable of handling extremely long inputs.

**「Impact」** AI developers seeking open‑source models with extremely long context will have to wait for the weight release, and to achieve the advertised throughput they will need Huawei Ascend 950DT hardware, limiting immediate practical use.

**「Community discussion」** Commenters noted the performance claim, with throwa356262 highlighting a quoted 3× throughput advantage over Kimi K3.1 on NVIDIA GB300, while jiraiyasarutobi praised the cost efficiency on Huawei chips; ianlevesque cautioned that previous MiniMax models over‑fit benchmarks and may not deliver real‑world performance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#multimodal`, `#Mixture-of-Experts`, `#context-window`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Tailscale v1.106 adds post‑quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale version 1.106, released in early December 2026, adds a post‑quantum \(PQ\) key‑exchange mechanism to its WireGuard‑based mesh VPN. The new PQ exchange is optional and works alongside the existing Noise handshake, providing quantum‑resistant confidentiality for the initial session key while keeping the rest of the protocol unchanged.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Prerequisite concepts」** Tailscale is a mesh VPN that builds on WireGuard&\#x27;s secure tunnel protocol, using WireGuard&\#x27;s Noise handshake for key exchange. Post‑quantum \(PQ\) cryptography, such as the ML‑KEM‑768 algorithm, provides key‑exchange mechanisms that are believed to resist attacks from future quantum computers, addressing &quot;harvest‑now, decrypt‑later&quot; threats. Tailscale v1.106 adds a hybrid handshake that combines the existing WireGuard exchange with an ephemeral ML‑KEM‑768 key agreement, automatically used when both peers run the new version.

**「Impact」** Administrators and developers can upgrade to v1.106 to obtain quantum‑resistant protection for the VPN’s key‑exchange stage, mitigating future “harvest‑now‑decrypt‑later” threats for traffic that remains inside the Tailscale tunnel. The change requires no configuration changes beyond updating the client and server binaries.

**「Community discussion」** Commenter tptacek noted that the PQ addition secures only the ephemeral key exchange and does not make the full WireGuard Noise handshake quantum‑resistant, leaving it theoretically vulnerable to man‑in‑the‑middle attacks outside the scope of HNDL attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#networking`, `#security`, `#Tailscale`, `#WireGuard`

---

<a id="item-tech-news-7"></a>
### [Intellectual Debt After Generative AI – Risks of Delegating Decision‑Making](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

The article argues that while using generative AI to write code can speed implementation, delegating technical decision‑making to AI creates an “intellectual debt” that erodes developers&\#x27; understanding and ownership of systems. It urges teams to keep reasoning and design work in human hands, even if the code itself is AI‑generated. No new tool, policy, or feature is announced; the piece is a commentary on current AI‑assisted development practices.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** The article builds on the notion of &quot;intellectual debt,&quot; a term coined by James O&\#x27;Sullivan in a December 2026 Noema Magazine essay that extends Ward Cunningham&\#x27;s classic &quot;technical debt&quot; metaphor to the cognitive cost of using generative AI without fully understanding its outputs. The concept was earlier linked to Jonathan Zittrain&\#x27;s work on AI‑induced knowledge gaps and discussed in the MIT Media Lab preprint \*Your Brain on ChatGPT\* \(arXiv:2506.08872\).

**「Impact」** Development teams may introduce stricter code‑review policies that require authors to explain the rationale behind AI‑generated changes, helping preserve domain knowledge and maintainability.

**「Community discussion」** Overdrivr emphasizes that delegating coding tasks to AI is acceptable, but delegating technical decision‑making is not, reinforcing the article’s central warning about intellectual debt.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#software-engineering`, `#developer-productivity`, `#ai-ethics`

---

<a id="item-tech-news-8"></a>
### [macOS 27.3 Adds New Accessibility Permission Warning](https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/) ⭐️ 7.0/10

macOS 27.3 \(released in December 2026\) adds a new system dialog that appears when an app requests the Accessibility permission, explicitly warning that the app will gain full control over the screen, keyboard, and other input devices. The warning is shown for any app that attempts to enable the Accessibility entitlement, regardless of whether the app previously had the permission.

hackernews · latexr · Dec 3, 21:41 · [Discussion](https://news.ycombinator.com/item?id=50752861)

**「Background」** macOS has long offered an Accessibility \(also called Automation\) permission that, when granted, allows an app to control the user interface, simulate input and otherwise act with system‑wide privileges. Historically this broad permission was used by assistive‑technology tools, but recent AI agents have begun leveraging it to automate tasks, raising security concerns. The macOS 27.3 beta adds a new warning dialog that explicitly lists the powers granted, reflecting Apple’s move to make users more aware of the risks of granting such all‑or‑nothing access.

**「Impact」** Developers of macOS applications—and AI agents that rely on Accessibility APIs—must now anticipate that users will see a prominent security warning and may refuse the request, so they should provide clearer onboarding and fallback functionality.

**「Community Discussion」** Commenters note that the dialog helps non‑technical users understand the risks of granting such broad privileges, but some criticize the all‑or‑nothing nature of the permission, arguing that finer‑grained controls would reduce friction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.macrumors.com/2026/11/16/macos-27-3-full-desk-access/">macOS 27 . 3 Warns Against Giving AI Apps Full Mac ... - MacRumors</a></li>
<li><a href="https://dzen.ru/b/axIXnrycHirLp0nZ">В macOS 27 . 3 разрешение на автоматизацию требует... | Дзен</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#security`, `#accessibility`, `#permissions`, `#AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Apple Q3 2026 global laptop share climbs to 20%](https://9to5mac.com/2026/12/03/report-apples-global-shipment-share-grew-across-three-major-product-categories-in-q3/) ⭐️ 8.0/10

Apple’s Q3 2026 global laptop shipment share rose to 20%, up from 11% a year earlier, according to Counterpoint Research.

telegram · zaihuapd · Dec 4, 04:50

**「Context」** Counterpoint Research’s quarterly Apple 360 series tracks Apple’s hardware market shares, and in Q2 2026 the company held about 11% of global laptop shipments, 18% of smartphones and 34% of tablets.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/03/report-apples-global-shipment-share-grew-across-three-major-product-categories-in-q3/">Report: Apple’s global shipment share grew across ... - 9to5Mac</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Market Share`, `#Consumer Electronics`

---