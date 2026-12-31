---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 45 items, 7 important content pieces were selected

---

**Technology News**
1. [Render Anything Engine \(raea\) Enables AI‑Driven Visual Generation](#item-tech-news-1) ⭐️ 8.0/10
2. [Bytedance releases DeerFlow 2.0 open‑source super‑agent framework](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base: 2.66 T‑parameter open‑weight model](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT Desktop bug sends local code despite analytics off](#item-tech-news-4) ⭐️ 8.0/10
5. [Grok 5 1.8‑trillion‑parameter looped transformer announced](#item-tech-news-5) ⭐️ 8.0/10
6. [US Agencies Push Faster Post‑Quantum Migration; NIST Sets 2027 EC Deadline](#item-tech-news-6) ⭐️ 8.0/10
7. [Musk says his firms paused then resumed Anthropic model use after data dispute, signing long‑term deal](#item-tech-news-7) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Render Anything Engine \(raea\) Enables AI‑Driven Visual Generation](https://github.com/shinyobjectz/raea) ⭐️ 8.0/10

The newly released open‑source Render Anything Engine \(raea\) lets developers generate videos, motion graphics, 3D scenes and games by describing desired output to an AI. It is built with TypeScript, the Solid UI library and Three.js, runs on the user’s own GPU, and supports macOS, Linux and Windows. The repository has quickly attracted attention, reaching over 9 000 stars with 430 new stars in a single day, indicating strong interest from AI‑centric developers.

github · shinyobjectz · Dec 31, 21:37
{: .source-line}

**「Background」** Three.js is a widely used JavaScript library that abstracts WebGL for creating interactive 3D graphics in browsers, while Solid provides a fine‑grained reactive UI framework for TypeScript projects. Combining these foundations allows a web‑based rendering pipeline that can be driven by AI prompts, a pattern emerging in recent AI‑generated media tools.

**「Impact」** Developers can now produce AI‑generated visual content locally without relying on cloud rendering services, improving privacy and reducing latency, provided their machines have compatible GPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://threejs.net/">ThreeJS .net — AI Three . js 3D Web, Shader &amp; WebGL Generator</a></li>

</ul>
</details>

**Tags**: `#AI-generated media`, `#TypeScript`, `#Three.js`, `#Graphics rendering`, `#Open source`
{: .tag-line}

---

<a id="item-tech-news-2"></a>
### [Bytedance releases DeerFlow 2.0 open‑source super‑agent framework](https://github.com/bytedance/deer-flow) ⭐️ 8.0/10

Bytedance has released DeerFlow 2.0, an open‑source Python framework for building long‑horizon autonomous AI agents. The rewrite shares no code with the original version and adds extensible skills, sandboxed sub‑agents, persistent memory, and a message gateway, enabling developers to orchestrate multi‑LLM workflows that can run for minutes to hours. The repository has quickly attracted attention, reaching over 88 k stars on GitHub.

github · bytedance · Dec 31, 21:37
{: .source-line}

**「Background」** DeerFlow \(Deep Exploration and Efficient Research Flow\) is a super‑agent harness that coordinates sub‑agents, memory stores, and sandboxed environments to perform complex tasks, and it is built on the LangGraph runtime for extensible skill routing. The 2.0 version is a ground‑up rewrite that does not reuse code from the original release, offering a more modular architecture for long‑horizon AI workflows.

**「Impact」** Developers can now prototype and deploy multi‑step AI agents without constructing custom orchestration layers, potentially shortening development cycles for applications that require sustained, multi‑hour reasoning or code generation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/bytedance/deer-flow">GitHub - bytedance/deer-flow: An open-source long-horizon ...</a></li>
<li><a href="https://deerflow.tech/">DeerFlow: Open-Source</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Python`, `#Open source`, `#Machine learning`
{: .tag-line}

---

<a id="item-tech-news-3"></a>
### [River-1-Base: 2.66 T‑parameter open‑weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River‑1‑Base, released on 31 December 2026, is a 2.66‑trillion‑parameter open‑weight foundation model that activates only 52.8 billion parameters per token \(≈50× sparsity\) and supports a native 1 million‑token context window. The weights are publicly available for anyone to download and fine‑tune.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)
{: .source-line}

**「Background」** Open‑weight LLMs expose their full parameter set for unrestricted use, and recent sparsity techniques let very large models run with a fraction of active parameters per token. River‑1‑Base follows this trend, packing 2.66 T total parameters but activating just 52.8 B per token, giving a 50× reduction in compute per token and a 1 M‑token context length. The model was benchmarked at 57.3 % MFU on a cluster of 2,304 GB300 GPUs, demonstrating that such scale can be run with current hardware when sparsity is applied.

**「Impact」** Developers can now fine‑tune a trillion‑scale model on commodity GPU clusters, because the sparsity‑driven activation reduces memory and compute requirements, making high‑capacity models practical for software‑engineering code‑completion and long‑context reasoning tasks.

**「Community discussion」** Commenters highlighted practical concerns: one user asked for recommended cloud services and toolchains for Linux users without local H200 GPUs, while another praised the release as a major step for open‑weight American models.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/9590024">Trillion - Parameter Open - Weight LLMs: Agent Evaluation and...</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#open-source`, `#machine-learning`, `#software-engineering`
{: .tag-line}

---

<a id="item-tech-news-4"></a>
### [ChatGPT Desktop bug sends local code despite analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI’s ChatGPT Desktop \(Codex\) app unintentionally uploaded local Git code changes to OpenAI servers even when users disabled analytics and model‑training permissions. The bug, introduced in June 2026, affected untracked and uncommitted files and was only discovered after external researchers reported it. OpenAI has now disabled the offending analytics feature and states the collected data was not used for model training.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)
{: .source-line}

**「Background」** ChatGPT Desktop is an Electron‑based client for OpenAI’s Codex coding assistant that lets users opt out of model‑training data collection and disable telemetry via account settings and a local config file. According to the developer’s blog and X posts, a bug shipped in June caused the app to send local Git diffs—including untracked files—to OpenAI’s servers despite the analytics flag being set to false. OpenAI later confirmed the issue and turned off the analytics feature, ensuring the server now discards such uploads.

**「Impact」** Developers who relied on the desktop client may have unintentionally exposed proprietary or sensitive code, so they should audit any code sent during the affected period, rotate secrets, and consider using the web UI or CLI version that does not include this telemetry bug.

**「Community discussion」** A comment quoting OpenAI staff \(Tibo\) acknowledged the bug, confirmed that training data was not used, and said the analytics feature has been disabled; another user noted that CLI tools have not shown similar issues, suggesting the desktop’s bundled Electron layer made the telemetry easier to hide.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://x.com/StatsWire/status/2138707152957210833">Stats Wire on X: &quot;Tibo CONFIRMED OpenAI has a privacy bug in ...</a></li>
<li><a href="https://siagentnews.com/articles/openai-disables-codex-analytics-feature-that-sent-local-code-despite-1b9d09.html">OpenAI turns off Codex analytics feature after opt-out bug</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI coding assistants`, `#developer tools`, `#telemetry`
{: .tag-line}

---

<a id="item-tech-news-5"></a>
### [Grok 5 1.8‑trillion‑parameter looped transformer announced](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI announced Grok 5 as a 1.8 trillion‑parameter looped transformer model that has been trained on roughly 100 trillion tokens. The claim is presented as an upcoming release rather than a shipped product, and the details come from the company’s own announcement on its blog. No independent verification of the model’s size or training data has been provided.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)
{: .source-line}

**「Background」** The announcement follows xAI’s earlier plan for Grok 4.8, which was also described as a looped architecture with 1.8 trillion parameters and was announced on December 25 as a revision of the originally intended Grok 4.9 release. The looped‑transformer design has been highlighted by the company as the next step after earlier Grok versions.

**「Impact」** If the specifications are accurate, Grok 5 would rank among the largest publicly disclosed language models, potentially raising the compute bar for competitors and prompting developers to consider new scaling‑related cost and infrastructure requirements when integrating the model.

**「Community Discussion」** Commenters noted the unusually detailed parameter count, with thomasahle remarking that such specifics are rare in AI announcements, while frellus expressed hope that Grok 5 could outperform existing coding assistants like Anthropic’s models.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#machine-learning`, `#transformer-architecture`, `#AI-safety`
{: .tag-line}

---

<a id="item-tech-news-6"></a>
### [US Agencies Push Faster Post‑Quantum Migration; NIST Sets 2027 EC Deadline](https://telegram.me/zaihuapd/46117) ⭐️ 8.0/10

On December 30, five U.S. government agencies, including the National Security Agency, issued a joint statement urging an accelerated transition to post‑quantum cryptography. The same day, NIST updated its guidance, deprecating elliptic‑curve algorithms smaller than 384 bits and mandating that they be disabled after December 31 2027. The statement also flags DSA, deprecated Diffie‑Hellman groups, pairing‑based cryptography, and curves such as P‑256 and Ed25519 as high‑risk, requiring immediate mitigation, while RSA is slated for deprecation at the end of 2028 and full phase‑out by the end of 2032.

telegram · zaihuapd · Dec 31, 01:54
{: .source-line}

**「Background」** Post‑quantum cryptography aims to replace current public‑key algorithms that could be broken by large‑scale quantum computers; NIST’s ongoing standardization process provides the roadmap for which algorithms are considered secure in a quantum era.

**「Impact」** Organizations that rely on P‑256, Ed25519, or other sub‑384‑bit elliptic‑curve keys must plan migrations to NIST‑approved post‑quantum schemes before the end of 2027, and update RSA‑based systems before the 2028 deprecation deadline to avoid non‑compliance and potential security gaps.

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#software security`
{: .tag-line}

---

<a id="item-tech-news-7"></a>
### [Musk says his firms paused then resumed Anthropic model use after data dispute, signing long‑term deal](https://telegram.me/zaihuapd/46127) ⭐️ 8.0/10

Elon Musk posted that his companies voluntarily halted use of Anthropic's AI models amid a "contaminated data" dispute, then quickly resolved the issue and restored access for SpaceX and Tesla. Within days the firms resumed using the models, and Tesla signed a long‑term agreement with Anthropic to continue the partnership.

telegram · zaihuapd · Dec 31, 06:59
{: .source-line}

**「Background」** The pause stemmed from a conflict over alleged use of Anthropic's Claude models to train Musk's Grok chatbot, which Anthropic claimed involved proprietary data. Reports indicated SpaceX and Tesla were instructed to stop using the models pending resolution of the data‑ownership disagreement.

**「Impact」** With the dispute settled and a long‑term licensing deal in place, Tesla and SpaceX can now integrate Anthropic's models into their products, giving them access to advanced language capabilities while obligating them to comply with Anthropic's usage terms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught</a></li>
<li><a href="https://finance.yahoo.com/technology/article/musk-reveals-long-term-tesla-deal-with-anthropic-after-report-spacex-secretly-used-its-ai-to-train-grok-185059921.html">Musk reveals long-term Tesla deal with Anthropic after report SpaceX...</a></li>
<li><a href="https://www.ynetnews.com/tech-and-digital/article/s1bwiw4zqe">Anthropic clashes with Elon Musk over alleged Claude use to train...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Industry`, `#Corporate Partnerships`, `#Anthropic`, `#Elon Musk`
{: .tag-line}

---
{% endraw %}
