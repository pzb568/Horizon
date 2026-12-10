---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

{% raw %}
> From 40 items, 13 important content pieces were selected

---

**Technology News**
1. [Critical Unauthenticated RCE in Legacy .NET Framework Affects IIS Sites](#item-tech-news-1) ⭐️ 8.0/10
2. [US Bill Proposes Federal Oversight and Strict Liability for Frontier AI Models](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic CEO Dario Amodei Allegedly Approved Torrenting 5M LibGen Books for AI Training](#item-tech-news-3) ⭐️ 8.0/10
4. [Datasette-llama-server plugin adds offline Qwen LLM support](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI releases textGrain watermarking with ~90% detection of unedited GPT‑5.4 output](#item-tech-news-5) ⭐️ 8.0/10
6. [Theta weight‑space foundation model released](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI reports ChatGPT query uses 0.97 mL water per request](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI adds violence‑intervention system to ChatGPT, enabling warnings and temporary bans](#item-tech-news-8) ⭐️ 7.0/10
9. [China ICT Academy Dec 2026 LLM Benchmark: Claude, GPT‑6.2 Lead; MiniMax M4 Only Chinese Top‑10](#item-tech-news-9) ⭐️ 7.0/10
10. [Kimi Announces First Lightweight Flash Model with Domestic Chip Inference Support](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Evergrande&\#x27;s cash covers only 0.036% of its &gt;1 trillion‑yuan debt](#item-finance-news-1) ⭐️ 9.0/10
2. [Gundlach flags credit deterioration as Fed hikes rates](#item-finance-news-2) ⭐️ 7.0/10
3. [Nvidia files delayed 10‑Q and cuts CEO salary to $1](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Critical Unauthenticated RCE in Legacy .NET Framework Affects IIS Sites](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A critical vulnerability in the legacy .NET Framework allows unauthenticated remote code execution against ASP.NET applications hosted on IIS. The flaw can be triggered without credentials and affects any site that still runs the .NET Framework runtime, while .NET Core and .NET 5+ are not impacted.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Background on .NET Framework runtime compilation pipeline」** The flaw targets the .NET Framework runtime compilation pipeline that ASP.NET on IIS uses to dynamically compile pages, a component that has historically been vulnerable to code‑generation attacks. Microsoft’s December 2026 cumulative update \(CVE‑2026‑142748\) patches this remote‑code‑execution issue, fixing the improper control of code generation in the framework runtime.

**「Impact」** Web servers that host .NET Framework‑based ASP.NET sites on IIS are exposed to arbitrary code execution and should be patched immediately or migrated to .NET Core/.NET 5+ to mitigate the risk.

**「Community Discussion」** Commenters note that the default IIS website often enables the .NET Framework even when applications run on .NET Core, and that the UK NCSC has reported active exploitation, confirming the urgency of remediation.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update">December 2026 cumulative update - . NET Framework | Microsoft Learn</a></li>
<li><a href="https://dbu.gs/vulnerability/PT-2026-174000">CVE- 2026 -142748 — Remote Code Execution in Microsoft... | dbugs</a></li>
<li><a href="https://watchtowr.com/intelligence/nemesiis-microsoft-iis-remote-code-execution-cve-2026-142748/">NemesIIS (CVE- 2026 -142748): Exploited RCE in Microsoft IIS</a></li>

</ul>
</details>

**Tags**: `#security`, `#.NET`, `#web`

---

<a id="item-tech-news-2"></a>
### [US Bill Proposes Federal Oversight and Strict Liability for Frontier AI Models](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 8.0/10

A new U.S. congressional bill, the Safe AI Act, would establish federal oversight of frontier artificial‑intelligence models and impose strict liability on developers for reasonably foreseeable harms caused by those models, except for defamation claims. The bill defines “artificial intelligence” broadly as any machine‑based system that makes predictions, recommendations, or decisions affecting real or virtual environments. Although the legislation is only proposed and not yet law, it creates a framework for a federal authority to enforce compliance.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**「Background」** Federal AI oversight in the United States has so far been limited to executive orders and the 2024 National AI Initiative Act, which focus on research coordination and voluntary standards rather than binding liability rules. The EU AI Act, which entered into force on 1 August 2024 and became applicable on 2 August 2026, is the first comprehensive legal framework that imposes risk‑based obligations and liability for high‑risk AI systems, providing a precedent for more detailed regulation of frontier models. Discussions among AI experts, such as Dario Amodei’s commentary, have highlighted that existing product‑liability law alone is insufficient and that specific statutory liability provisions are needed for frontier AI systems.

**「Impact」** If enacted, the strict‑liability provision could deter U.S. companies from releasing open‑weight frontier models, increasing legal risk for developers and potentially shifting competitive advantage toward foreign labs that are not subject to the same rules.

**「Community Discussion」** Commenters note that the bill’s definition of AI is extremely broad, potentially covering software that most people would not consider AI, and that the liability clause could have a chilling effect on U.S. open‑weight model releases.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai">AI Act | Shaping Europe’s digital future</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#regulation`, `#frontier models`, `#liability`

---

<a id="item-tech-news-3"></a>
### [Anthropic CEO Dario Amodei Allegedly Approved Torrenting 5M LibGen Books for AI Training](https://twitter.com/i/trending/2130681329087906197) ⭐️ 8.0/10

A lawsuit filing alleges that Dario Amodei, now CEO of Anthropic and formerly a safety researcher at OpenAI, approved the torrenting of roughly five million books from the Library Genesis \(LibGen\) repository for use in training artificial‑intelligence models. The claim is unverified and presented as part of legal proceedings, not as a confirmed corporate action.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**「Key figures and LibGen background」** Dario Amodei is an AI researcher who co‑founded Anthropic in 2021 after serving as a senior researcher at OpenAI. Library Genesis \(LibGen\) is a widely used shadow library that distributes millions of books and scientific papers via torrents, often without copyright clearance. The combination of Amodei’s leadership role and LibGen’s torrent‑based distribution explains why the alleged approval of a 5 million‑book torrent is noteworthy for AI training data practices.

**「Impact」** If the allegation is substantiated, Anthropic could face copyright infringement liability and may need to audit and possibly purge unlicensed data from its training pipelines, prompting other AI firms to scrutinize their own data‑collection practices.

**「Community Discussion」** Commenters questioned the accuracy of labeling Amodei as &quot;Anthropic CEO&quot; for actions that predate the company, compared the situation to Aaron Swartz’s case, and debated personal legal responsibility and whether five million books are sufficient to train a frontier model.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">Anna’s Archive: LibGen (Library Genesis), Sci-Hub, Z-Library in one...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#copyright law`, `#training data`

---

<a id="item-tech-news-4"></a>
### [Datasette-llama-server plugin adds offline Qwen LLM support](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 8.0/10

A new Datasette plugin called datasette-llama-server lets developers run local large language models via a llama-server subprocess. It currently supports Qwen 3.5 4B \(2.7 GB\) and Qwen 4 35B‑A3B \(58.8 GB\) and can be accessed through Datasette Agent to answer queries and build custom dashboards, all offline once the models are installed. The plugin is installed with uvx together with datasette-apps and datasette-agent, and the example command launches Datasette with the required internal databases.

rss · Simon Willison · Dec 9, 23:56

**「Prerequisite concepts」** Datasette is an open‑source platform that turns SQLite databases into interactive web applications, exposing data through a built‑in HTTP API. The llama.cpp project supplies a lightweight C++ inference engine that can run GGML‑format language models locally via a llama‑server subprocess, which Datasette can launch as a plugin. Models such as Qwen 3.5 4B \(2.7 GB\) and Qwen 4 35B‑A3B \(58.8 GB\) are published on Hugging Face in a format compatible with llama.cpp, allowing fully offline LLM inference when combined with the datasette‑llama‑server plugin.

**「Impact」** Developers can now perform AI‑assisted data exploration and create interactive dashboards inside Datasette without needing an internet connection or external API keys, but they must have enough local storage and RAM to host the chosen model \(e.g., the 35 B model requires ~60 GB of model files and substantial memory\).

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen3.5-4B">Qwen / Qwen 3 . 5 - 4 B · Hugging Face</a></li>
<li>datasette-llama-server · PyPI</li>

</ul>
</details>

**Tags**: `#Datasette`, `#LLM`, `#llama.cpp`, `#Qwen`, `#Data Analysis`

---

<a id="item-tech-news-5"></a>
### [OpenAI releases textGrain watermarking with ~90% detection of unedited GPT‑5.4 output](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 8.0/10

OpenAI, together with researchers from the University of Pennsylvania and Yale, published a paper describing a new text watermarking method called textGrain. In tests, unedited text generated by GPT‑5.4 equipped with the watermark was detected about 90% of the time, while removing 20% of the words reduced detection to 47.26%, outperforming existing methods such as SynthID‑Text and TextSeal. The technique is already deployed for eligible ChatGPT and Codex outputs in the European Union, and API customers can voluntarily enable it on supported models.

telegram · zaihuapd · Dec 10, 06:30

**「Background」** AI‑generated text watermarking embeds an invisible statistical signal in a model’s token choices so detectors can later identify the source. OpenAI began watermarking ChatGPT outputs in October 2026 to meet EU AI‑Act requirements, extending earlier approaches such as SynthID‑Text and Claude’s watermark that add hidden patterns without changing visible text. The newly described textGrain method refines this by calibrating the entropy budget of sampling, enabling higher detection rates for unedited model output.

**「Impact」** Developers using OpenAI’s API can turn on textGrain to embed traceable watermarks, helping organizations meet EU transparency requirements and making it easier to identify AI‑generated content in downstream applications.

<details><summary>References</summary>
<ul>
<li><a href="https://cdn.openai.com/pdf/e9508624-d767-41b6-a26d-e34ca798ada6/textgrain-entropy-calibrated-watermarking-for-language-model-text.pdf">textGrain technical report</a></li>
<li><a href="https://proofreaderpro.ai/blog/ai-watermarking-explained-openai-google-claude">OpenAI Watermark , SynthID and Claude: Text ... | ProofreaderPro</a></li>
<li><a href="https://www.anthropic.com/news/claude-text-watermark">How Claude&#x27;s text watermarking works \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#text watermarking`, `#OpenAI`, `#language models`

---

<a id="item-tech-news-6"></a>
### [Theta weight‑space foundation model released](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Theta is a new model that treats a collection of neural‑network weights as data, training a variational autoencoder to learn a distribution over those weights. The approach is marketed as a &quot;foundation model&quot; because it aims to generate functional networks from latent samples, rather than learning a task‑specific predictor. The released version is limited to relatively small models \(under a few billion parameters\) and has not been independently benchmarked at scale. Consequently, its practical impact on model training workflows remains unproven.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Background」** Weight‑space learning trains a model to directly encode and decode the parameters of other neural networks instead of learning from external data such as text or images. Variational autoencoders have been applied to model the distribution of these weight vectors, allowing new functional networks to be sampled from a latent space. Theta extends this approach, branding itself as a “foundation model” that operates in weight space—a notable shift from the typical LLM‑style foundation models pretrained on large corpora.

**「Impact」** Researchers can now experiment with weight‑space generation, using Theta’s latent space to sample candidate networks, but the lack of large‑scale validation means the technique cannot yet replace conventional training for production models.

**「Community Discussion」** Commenters questioned the &quot;foundation model&quot; label, noting that Theta is fundamentally a variational autoencoder rather than a pretrained LLM \(orbis‑tertius\). Others pointed out that the method has only been tested on models smaller than 3 B parameters, limiting confidence in its scalability \(vaibhavarduino\).

<details><summary>References</summary>
<ul>
<li><a href="https://weightspacelabs.ai/theta/">Theta : the first foundation model of neural networks, by Weight ...</a></li>
<li><a href="https://huggingface.co/weightspacelabs/theta-200M">weightspacelabs / theta -200M · Hugging Face</a></li>
<li><a href="https://news.ycombinator.com/item?id=50823377">Theta – A foundation model trained on neural network weights directly</a></li>

</ul>
</details>

**Tags**: `#foundation models`, `#weight-space learning`, `#variational autoencoders`, `#machine learning research`

---

<a id="item-tech-news-7"></a>
### [OpenAI reports ChatGPT query uses 0.97 mL water per request](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) ⭐️ 7.0/10

OpenAI’s December 9 report estimates that a single ChatGPT request consumes an average of 0.97 mL of water in its data centers, with an additional 11 mL used in electricity generation for U.S. sites. The figures are based on real‑world ChatGPT and Codex requests from July 2026 and show a 27% drop in electricity use and a 49% drop in water use per query between March and July. The data cover just over a quarter of the service’s inference compute and exclude training, API traffic, and chip manufacturing.

telegram · zaihuapd · Dec 10, 01:50

**「Data center water consumption basics」** Data‑center servers are cooled with water‑based systems, so each compute operation indirectly uses water for heat removal. OpenAI’s new report builds on its earlier disclosures of AI energy use by quantifying the water needed per ChatGPT or Codex inference request. The metric applies only to the portion of inference capacity measured \(about 25 % of total compute\) and excludes training, API traffic, and chip fabrication.

**「Impact」** Enterprises and developers can now include a concrete water‑use metric \(≈1 mL per query\) in sustainability reporting, which may drive efforts to reduce query volume or improve data‑center efficiency.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/how-much-water-and-electricity-does-ai-use/">How much water and electricity does AI use ? | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Sustainability`, `#OpenAI`, `#Data Centers`

---

<a id="item-tech-news-8"></a>
### [OpenAI adds violence‑intervention system to ChatGPT, enabling warnings and temporary bans](https://openai.com/index/violence-interventions-in-chatgpt) ⭐️ 7.0/10

OpenAI has deployed a violence‑intervention system in ChatGPT that automatically shows a warning when a user repeatedly focuses on violent topics, can end a conversation if it raises safety concerns for others, and may temporarily suspend the user’s account for sustained violent behavior. The feature does not trigger on single discussions of news‑related violence; it targets persistent, concerning interest in violence. In a pilot, accounts with the protection enabled sent 43% fewer messages that posed a potential risk of harming others.

telegram · zaihuapd · Dec 10, 05:13

**「Prior safety interventions in ChatGPT」** OpenAI previously rolled out in‑chat safety measures that display warnings and can temporarily pause personal ChatGPT accounts when users repeatedly generate violent content. Those interventions, introduced with partner Moonshot, were limited to the Chat mode of personal accounts and did not apply to Business, Enterprise, Edu, Healthcare workspaces or other modes such as Work, Codex, or voice.

**「Impact」** ChatGPT users and developers must now account for possible conversation termination or temporary account suspension when designing interactions that could be flagged as persistently violent, and the reduction in harmful messages reported in the pilot suggests the system can materially lower abuse risk on the platform.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/violence-interventions-in-chatgpt/">OpenAI and Moonshot partner to introduce earlier interventions to...</a></li>
<li><a href="https://help.openai.com/en/articles/20001424-why-chatgpt-ended-your-conversation-or-temporarily-suspended-your-account-over-concerns-about-violence">Why ChatGPT ended your conversation or temporarily suspended your...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#ChatGPT`, `#OpenAI`, `#product update`

---

<a id="item-tech-news-9"></a>
### [China ICT Academy Dec 2026 LLM Benchmark: Claude, GPT‑6.2 Lead; MiniMax M4 Only Chinese Top‑10](https://finance.sina.com.cn/tob/2026-12-10/doc-inkcrnar8892524.shtml) ⭐️ 7.0/10

The China Information and Communications Technology Academy released its December 2026 &quot;Fangsheng&quot; large‑model benchmark, ranking Anthropic&\#x27;s Claude Fable 5.2 at the top with a composite score of 70.95, followed by OpenAI&\#x27;s GPT‑6.2 Astra and Google’s Gemini 4 Carbon. MiniMax M4 scored 61.5 points, placing it at \#10 and making it the only domestic Chinese model in the top ten. The evaluation covered more than 30 domestic and foreign models across 132 test cases, with the academy reporting a 54.8% success rate on research‑grade complex reasoning and only 3% on frontier‑exploration reasoning, indicating remaining capability gaps.

telegram · zaihuapd · Dec 10, 07:45

**「Background」** The ICT Academy’s “方升” benchmark assesses large language models across 132 evaluations that test complex reasoning, multimodal capabilities, and other advanced tasks, and is used to rank models such as Claude and GPT series. MiniMax M4, MiniMax’s flagship multimodal Mixture‑of‑Experts model, has 2.74 trillion total parameters with 66 billion active parameters per token and a 1 million‑token context window, making it the only domestically developed model to reach the top‑ten in the December 2026 results.

**「Impact」** The results highlight that Chinese‑origin LLMs still trail leading foreign models in overall capability, signaling to Chinese AI firms that further investment in model scaling and reasoning techniques is needed to close the gap, while enterprises may prioritize the higher‑scoring foreign models for critical applications in the near term.

<details><summary>References</summary>
<ul>
<li><a href="https://nano-gpt.com/models/text/minimax/minimax-m4">MiniMax M 4 model | NanoGPT</a></li>
<li><a href="https://huggingface.co/papers/2612.11484">Paper page - MiniMax - M 4 : Scaling Model Intelligence Under Compute...</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#benchmark`, `#china`, `#AI`

---

<a id="item-tech-news-10"></a>
### [Kimi Announces First Lightweight Flash Model with Domestic Chip Inference Support](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

Kimi \(Moon&\#x27;s Dark Side\) announced it will release its first lightweight Flash model, with a demo already available. The model’s activation parameters are only a fraction of the flagship K3.1 Pro \(which has 2.8 trillion total and 1040 billion activation parameters\). It is optimized to match DeepSeek‑class inference speed and low cost while preserving core K3 capabilities. The Flash model has been adapted for inference on Alibaba’s Pingtouge domestic chips and runs efficiently on Nvidia H‑series GPUs, freeing Nvidia B‑series resources for training.

telegram · zaihuapd · Dec 10, 10:49

**「Flash models and Kimi’s K3.1 Pro」** Flash models are compact variants of large language models that cut the number of activation parameters to reduce compute cost while retaining core capabilities. Kimi’s flagship K3.1 Pro is a 2.8‑trillion‑parameter LLM with 1,040 billion activation parameters, as described on the Kimi API Platform. The upcoming Flash model is therefore a lightweight off‑shoot of K3.1 Pro intended for faster, lower‑cost inference, following the same principle used by other trimmed‑down models such as DeepSeek’s flash series.

**「Impact」** Developers targeting Chinese hardware can now deploy Kimi’s Flash model for fast, low‑cost inference on domestic chips, reducing reliance on high‑end GPUs and allowing those GPUs to be allocated to training next‑generation models.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.kimi.ai/">Kimi API Platform</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#inference optimization`, `#hardware acceleration`, `#Chinese AI ecosystem`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Evergrande&\#x27;s cash covers only 0.036% of its &gt;1 trillion‑yuan debt](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 9.0/10

Evergrande Real Estate’s total creditor claims are about 1.06 trillion yuan, while its cash of 3.84 billion yuan can cover only roughly 0.036% of that debt, leading the liquidator to deem it insolvent.

telegram · zaihuapd · Dec 10, 07:00

**「Context」** Evergrande, China’s former largest property developer, has been in default since 2021 as the broader real‑estate sector has stalled and credit conditions tightened, leading to a growing gap between its massive debt and limited cash reserves.

**「Impact」** The roughly 7,481 known creditors, including bondholders, are likely to receive only a tiny fraction of what they are owed.

**Tags**: `#Evergrande`, `#Chinese real estate`, `#Bankruptcy`, `#Debt markets`

---

<a id="item-finance-news-2"></a>
### [Gundlach flags credit deterioration as Fed hikes rates](https://www.cnbc.com/2026/12/09/gundlach-credit-deterioration-fed-rate-hike.html) ⭐️ 7.0/10

DoubleLine CEO Jeffrey Gundlach warned of classic signs of credit deterioration after the Federal Reserve raised its benchmark rate by 0.25 percentage point and signaled two more hikes in 2027, noting that bank‑loan spreads have widened to over 1,000 basis points.

rss · CNBC Finance · Dec 9, 22:31

**「Context」** The Federal Reserve’s final 2026 meeting raised its benchmark rate by 0.25 percentage point—the second hike of the year—and signaled two additional increases in 2027, prompting concerns about widening loan spreads.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026 : Live updates</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#Credit Markets`, `#Investment Strategy`

---

<a id="item-finance-news-3"></a>
### [Nvidia files delayed 10‑Q and cuts CEO salary to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 7.0/10

Nvidia submitted a delayed Form 10‑Q that disclosed material internal‑control deficiencies and announced that CEO Jensen Huang’s base salary will be reduced from $1.5 million to $1 per year through fiscal 2028, with no additional cash or equity compensation.

telegram · zaihuapd · Dec 10, 01:05

**「Background」** Nvidia’s quarterly report \(Form 10‑Q\), normally filed within 45 days after quarter‑end, was delayed and disclosed material weaknesses in its internal financial‑reporting controls, and CEO Jensen Huang’s base salary, previously $1.5 million per year, was reduced to $1 until the end of fiscal 2028.

<details><summary>References</summary>
<ul>
<li><a href="https://nypost.com/2026/12/09/business/nvidia-files-delayed-10-q-report-in-nick-of-time-jensen-huang-takes-1-annual-salary/">Nvidia files delayed 10 - Q report in nick of time; Jensen Huang takes...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#Corporate Governance`, `#SEC Filing`, `#Executive Compensation`

---
{% endraw %}
