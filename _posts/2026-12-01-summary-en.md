---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 45 items, 10 important content pieces were selected

---

**Technology News**
1. [Cloudflare Releases Open‑Weight Clairic Extraction Models](#item-tech-news-1) ⭐️ 8.0/10
2. [Usb2shell exploit grants root on Linux via USB](#item-tech-news-2) ⭐️ 8.0/10
3. [Visual Guide to Agent Harnesses for AI Developers](#item-tech-news-3) ⭐️ 8.0/10
4. [DoorDash Cuts LLM Search Costs 98% with Caching, Keeps Accuracy](#item-tech-news-4) ⭐️ 8.0/10
5. [Nscale signs $3 billion compute lease deals with Tencent and ByteDance](#item-tech-news-5) ⭐️ 8.0/10
6. [Anthropic Reports Faster Quantum Attacks on Structured Lattice Cryptography](#item-tech-news-6) ⭐️ 7.0/10
7. [Hidden TCP Throttling in Linux Kernel Affects Nginx](#item-tech-news-7) ⭐️ 7.0/10
8. [Cursor renamed to Grok Build with full rewrite](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Calls for Adjustable Capability Caps on Superintelligence](#item-tech-news-9) ⭐️ 7.0/10
10. [MediaTek, Marvell, and Broadcom Pursue Custom HBM Base Dies](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare Releases Open‑Weight Clairic Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare has open‑sourced the weights for its Clairic document‑extraction models, making the models downloadable and runnable locally. The announcement specifies that a 1080 × 1920‑pixel image consumes about 2,042 input tokens, costing $0.00049 at Cloudflare’s $0.24 per‑million‑token rate—roughly eight times cheaper than comparable services such as Mistral OCR 4.1. The models are now available for developers to integrate into their own OCR and data‑extraction pipelines without using Cloudflare’s hosted API.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Clairic is Cloudflare’s first System One extraction model, originally launched as a preview on Workers AI on October 19, 2026, and designed to extract structured data from documents rather than merely copying raw text. The preview introduced two variants—Clairic and Clairic‑flash—both of which now have their model weights released openly, enabling developers to run the models locally or on custom hardware. This open‑weight release follows Cloudflare’s earlier plan to make the models publicly available after the preview phase.

**「Impact」** Developers can now run high‑quality document‑AI extraction on‑premise at a fraction of the usual cloud cost, eliminating API latency and allowing tighter integration with custom preprocessing or post‑processing steps.

**「Community Discussion」** Commenters note the unusually low price \(e.g., $0.00049 per receipt\) and benchmark results that are comparable to other models, while some express concerns about handling variable‑length object lists and request smaller backbone variants for lighter local deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic -flash are now open - weight , from the...</a></li>
<li><a href="https://opper.ai/cloudflare/clairic">Cloudflare : Clairic - API Pricing &amp; Capabilities</a></li>

</ul>
</details>

**Tags**: `#document-OCR`, `#open-source-models`, `#AI-extraction`, `#cloudflare`, `#machine-learning`

---

<a id="item-tech-news-2"></a>
### [Usb2shell exploit grants root on Linux via USB](https://usb2shell.com/) ⭐️ 8.0/10

A newly disclosed USB‑based kernel exploit called Usb2shell can silently obtain root privileges on Linux systems by plugging in a malicious USB device for a few seconds. The exploit targets the SCSI driver and works even when the machine is locked or no user is logged in, providing an undetected path to full system compromise. It is a disclosed vulnerability, not yet universally patched across distributions.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Prerequisite concept」** The exploit builds on the Linux kernel’s USB stack—especially the SCSI driver that processes mass‑storage devices—being able to execute commands from attached devices with kernel privileges. While earlier USB‑based attacks \(e.g., “rubber‑duck” keyboards\) relied on crafted HID reports, USB2Shell leverages a kernel‑level bug that lets a malicious USB device run arbitrary commands as root without any user interaction, even on a locked or unattended system.

**「Impact」** Linux kernels prior to version 7.2.8 are vulnerable; administrators should update to kernel 7.2.8 or later to mitigate the exploit.

**「Community Discussion」** Commenters note that the attack requires only brief physical access and can bypass login screens, while others highlight that QubesOS’s VM‑based USB isolation limits the exploit’s reach.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>

</ul>
</details>

**Tags**: `#Linux security`, `#USB exploit`, `#kernel vulnerability`

---

<a id="item-tech-news-3"></a>
### [Visual Guide to Agent Harnesses for AI Developers](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) ⭐️ 8.0/10

A new visual guide walks AI system developers through the concept of agent harnesses, showing how different harness designs influence large language model \(LLM\) performance and tool integration. The guide includes diagrams of harness architectures, explains the role of harnesses in context management, and highlights practical considerations for selecting or building a harness. It is intended as a hands‑on reference for engineers building or extending LLM‑driven agents.

hackernews · mariuz · Nov 30, 16:45 · [Discussion](https://news.ycombinator.com/item?id=50702171)

**「What an Agent Harness Is」** Agent harnesses \(also called agent scaffolding\) are the runtime infrastructure that wraps a large language model, providing tool‑calling, state management, and orchestration so the model can act as an autonomous agent. They are needed because raw LLM outputs lack persistent context and integration with external APIs, so harnesses such as the open‑source Pi toolkit supply these capabilities.

**「Impact」** Developers can use the guide to evaluate harness choices that reduce token consumption and improve response quality, helping them optimise the cost and speed of their LLM‑based applications.

**「Community Discussion」** Commenters noted that harness selection can dramatically affect LLM performance; one user observed that the harness &quot;choice can actually have a massive impact on the performance of the LLM,&quot; underscoring the guide&\#x27;s relevance for performance‑focused engineering decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://github.com/earendil-works/pi">GitHub - earendil-works/ pi : AI agent toolkit: unified LLM API, agent ...</a></li>

</ul>
</details>

**Tags**: `#agent-harnesses`, `#LLM-tools`, `#AI-engineering`, `#software-architecture`

---

<a id="item-tech-news-4"></a>
### [DoorDash Cuts LLM Search Costs 98% with Caching, Keeps Accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐️ 8.0/10

DoorDash announced that by adding a cache layer and improving its retrieval pipeline, it reduced the expense of LLM‑driven search queries by roughly 98% while maintaining the same measured accuracy. The cost reduction comes from avoiding repeated calls to the external LLM API for identical or similar queries, not from a change in the underlying model. The approach is now in production for DoorDash’s consumer search feature.

hackernews · ersinesen · Nov 30, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50703563)

**「LLM‑driven search and cost considerations」** LLM‑based search typically grounds user queries by sending the full text to a large language model, incurring per‑token API fees that can dominate operational costs. To mitigate this, many systems add a caching or retrieval layer that stores prior LLM responses and reuses them for similar queries, dramatically lowering the number of model calls required. DoorDash’s new provider‑agnostic grounding layer builds on this pattern, enabling a 98 % reduction in LLM search spend while keeping benchmark accuracy comparable to native search.

**「Impact」** Teams building AI‑powered search can achieve similar cost savings by implementing result caching and more selective retrieval, allowing them to run LLM queries at a fraction of previous budgets without sacrificing relevance metrics.

**「Community Discussion」** One commenter noted that the headline is misleading because the 98% cut applies to the API‑call cost saved by caching, not to the compute cost of the LLM itself, and another pointed out that DoorDash’s search quality remains poor despite the engineering changes.

<details><summary>References</summary>
<ul>
<li><a href="https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/">How DoorDash Reduced LLM Search Costs by 98 % Without ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#cost optimization`, `#search`

---

<a id="item-tech-news-5"></a>
### [Nscale signs $3 billion compute lease deals with Tencent and ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

Nscale has signed compute‑leasing contracts worth roughly $3 billion with Chinese tech giants Tencent and ByteDance, covering at least 30 MW of capacity. Tencent will receive 6,000 Nvidia GB300 GPUs for its Indonesian site, representing half of the site’s initial 24 MW capacity, with delivery slated for early 2027; ByteDance will use capacity at sites in Iceland and Norway. The contracts fall under a U.S. regulation that took effect on 19 November, which requires a licence for any chip‑compute rentals to Chinese customers, and the deals are now under regulatory review.

telegram · zaihuapd · Dec 1, 09:18

**「Regulatory context」** The United States tightened export controls on advanced AI compute hardware in late 2026, requiring any transaction that rents or sells high‑performance chips to Chinese entities to obtain a license from the Commerce Department. The rule, which took effect on 19 November 2026, is part of a broader effort to limit China’s access to cutting‑edge AI infrastructure, as noted in recent U.S. warnings about business risks in China.

**「Impact」** Because the leases are subject to the new U.S. licensing rule, Nscale and its Chinese customers must obtain export licences before the hardware can be deployed, potentially delaying the start‑up of the rented compute resources.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cm8x012rged9o">US issues rare warning over risks of doing business in China</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#cloud computing`, `#regulation`, `#hardware leasing`

---

<a id="item-tech-news-6"></a>
### [Anthropic Reports Faster Quantum Attacks on Structured Lattice Cryptography](https://cirg.org/statements/1/) ⭐️ 7.0/10

Anthropic’s analysis indicates that quantum attacks on structured lattice‑based post‑quantum schemes, such as module‑lattice constructions used in ML‑KEM and ML‑DSA, may scale more efficiently than previously believed, moving from exponential to quasi‑polynomial complexity as the lattice dimension grows. The report does not claim a practical break or a new algorithm, and it does not affect unstructured lattice schemes or existing NIST security targets, but it revises the theoretical security margin for the structured variants.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** Structured lattice‑based schemes such as ML‑KEM and ML‑DSA, which are part of NIST’s post‑quantum standardization, rely on the hardness of module‑lattice problems. Before Anthropic’s November 30 2026 papers, the best known quantum attacks on these structured lattices were believed to require exponential time in the lattice dimension, while unstructured lattices only faced sub‑exponential attacks. Anthropic’s AI‑generated research introduced a quasi‑polynomial‑time quantum algorithm for the structured problems, challenging that assumption.

**「Impact」** Researchers and implementers of structured lattice‑based PQC should reassess parameter choices and security margins, and may consider prioritising unstructured lattice constructions that remain unaffected by the new scaling analysis.

**「Community Discussion」** Commenters note that the attack remains theoretical—no quantum computer can execute it today—and that other PQC algorithms remain safe; they also point out that NIST‑approved targets have not been broken, but the revised scaling assumption for structured lattices warrants closer scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/anthropics-quantum-lattice-attack-lands-but-at-galactic-scale">Anthropic&#x27;s quantum lattice attack lands, but at &#x27;galactic ...</a></li>
<li><a href="https://casrai.org/news/amp/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Publishes AI-Derived Lattice Cryptography Papers as ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#security research`

---

<a id="item-tech-news-7"></a>
### [Hidden TCP Throttling in Linux Kernel Affects Nginx](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 7.0/10

The blog post reveals that the Linux kernel can silently throttle TCP sockets belonging to a cgroup when memory pressure is detected during memory‑reclaim scans, imposing a one‑second limit on each socket. This hidden behavior can surface in Nginx deployments that run as systemd services in their own cgroup, causing unexpected latency spikes. The author outlines concrete debugging steps \(e.g., inspecting /proc and netstat\) and proposes a temporary workaround by adding the boot parameter cgroup.memory=nosocket to disable socket memory accounting.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Background」** Linux cgroup memory controllers track memory usage per control group, including page cache and socket buffers. When memory reclaim scans a small window \(≈2 MiB\) and frees less than ~40 % of the pages, the kernel flags the cgroup as under memory pressure, which triggers a per‑cgroup throttle that pauses all TCP sockets for one second, regardless of overall system free memory. This behavior, uncovered in recent debugging of Nginx on CDN77 edge servers, was added as a diagnostic counter in Linux kernel 6.19.

**「Impact」** Nginx operators on Linux should monitor cgroup memory pressure and either adjust cgroup limits or apply the cgroup.memory=nosocket boot flag to prevent the per‑socket one‑second throttling that can degrade request response times.

**「Community discussion」** A commenter \(rid\) points out that the cgroup.memory=nosocket boot parameter is a practical workaround, while another \(basilikum\) asks for clarification on why the kernel’s memory‑pressure calculation ignores the system’s overall free memory.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/uncovering-hidden-tcp-throttling-in-the-linux-kernel-ppabkwjje">Uncovering Hidden TCP Throttling in the Linux Kernel</a></li>
<li><a href="https://zeli.app/story/50699391">Linux Kernel&#x27;s Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#linux`, `#networking`, `#cgroups`, `#nginx`

---

<a id="item-tech-news-8"></a>
### [Cursor renamed to Grok Build with full rewrite](https://x.com/build/status/2127470300136964424) ⭐️ 7.0/10

Cursor was rebranded as Grok Build on November 30 and rebuilt from the ground up. The rewrite claims 3‑to‑10× speed gains, lower memory usage, and a unified branding with the Grok Build TUI. The new version’s terminal agents now run on Cursor’s agent framework and support third‑party models such as Anthropic and Google, while the IDE and cloud agents remain unchanged.

telegram · zaihuapd · Dec 1, 00:24

**「Prerequisite: Cursor AI coding assistant」** Cursor is an AI‑powered coding assistant that integrates into IDEs, terminals and cloud agents to provide code suggestions and generation using large language models. It originally used a proprietary model framework and was marketed under the Cursor name before the recent rebranding and rewrite.

**「Impact」** Developers can expect noticeably faster code‑completion and reduced resource consumption, and they can choose from a broader set of LLM providers when using the terminal version, potentially simplifying workflow integration.

**Tags**: `#AI coding assistant`, `#developer tools`, `#product update`

---

<a id="item-tech-news-9"></a>
### [OpenAI Calls for Adjustable Capability Caps on Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI announced that AI developers should jointly establish safety standards that set adjustable capability limits for superintelligent systems, requiring proof of sufficient safety measures before each threshold is crossed. The proposal recommends using model perplexity together with other evaluations to define these thresholds, noting that monitoring becomes increasingly difficult as model capability grows. This is a policy call, not a released technical feature, and applies to future AI systems that may surpass human intelligence.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** Superintelligence describes AI systems that would exceed human cognitive performance across a wide range of tasks. Prior AI safety discourse, including OpenAI’s own charter and earlier calls for alignment research, has highlighted the need for monitoring, verification, and governance mechanisms before deploying increasingly capable models. This context explains why OpenAI is now urging developers to create adjustable capability caps that can be raised only after demonstrable safety measures are in place.

**「Developers must meet safety gates before scaling models」** OpenAI’s call for adjustable capability caps means AI developers will have to demonstrate sufficient safety measures and monitorability before advancing a model past each defined capability threshold, potentially requiring pauses or additional reviews of training for the most capable systems.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/openai-superintelligence-capability-limits-human-control-november-2026">OpenAI: Human Control Over Superintelligence (Nov 30 ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#OpenAI`, `#Superintelligence policy`, `#Machine learning`

---

<a id="item-tech-news-10"></a>
### [MediaTek, Marvell, and Broadcom Pursue Custom HBM Base Dies](https://www.digitimes.com/news/a20261201PD203/mediatek-marvell-broadcom-asic-design.html) ⭐️ 7.0/10

MediaTek, Marvell and Broadcom are quietly developing custom ASIC storage architectures that incorporate their own HBM base dies, aiming to shift the lowest‑level HBM controller chip away from Samsung and SK Hynix. The effort is driven by customer demand for integrated ASIC storage solutions in AI and high‑performance computing workloads. The companies have begun to accumulate the necessary IP and design expertise, but no products have been announced yet.

telegram · zaihuapd · Dec 1, 03:37

**「Custom HBM base dies and ASIC storage architectures」** High‑Bandwidth Memory \(HBM\) is a 3‑D‑stacked DRAM whose lowest layer – the base die – contains the logic that routes data between the memory stacks and the processor. Historically, Samsung and SK Hynix have supplied these base dies, but recent industry statements describe a shift toward custom‑designed base dies that integrate additional compute or storage logic, allowing ASIC designers to free silicon area and reduce interface power. Marvell’s own public description of its custom HBM compute architecture highlights these benefits, noting more compute area, higher memory capacity, and lower power consumption, which illustrates why MediaTek, Marvell and Broadcom are now pursuing their own custom HBM solutions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marvell.com/products/custom-asic/custom-hbm-compute-architecture.html">Marvell Custom HBM Compute Architecture | Transforming AI ...</a></li>
<li><a href="https://www.marvell.com/blogs/custom-hbm-system-base-die-power-thermals-ai-accelerators.html">Custom HBM as a System: Co-designing the Base Die, Die-to-Die ...</a></li>

</ul>
</details>

**Tags**: `#hardware`, `#semiconductor`, `#ASIC`, `#HBM`, `#storage`

---