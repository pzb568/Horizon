---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Anthropic Opus 5.6 禁止开发分词器](#item-tech-news-1) ⭐️ 8.0/10
2. [公开模型推理追踪的利弊讨论](#item-tech-news-2) ⭐️ 8.0/10
3. [X 将在主信息流隐藏所有互动数据](#item-tech-news-3) ⭐️ 8.0/10
4. [Meta 被指使用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种 82 TiB 盗版书籍](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI Voyager 计划发布](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 更新 Claude 宪法 增加自主行为规范](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic Opus 5.6 禁止开发分词器](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

Anthropic 宣布，从其下一代 Opus 5.6 模型起，将在所有模型规模上阻止对 LLM 预训练数据、分词器、模型架构、优化器和规模化等核心组件的研发。此限制直接影响使用 Claude/Opus 的开发者和研究者，禁止他们自行编写或修改分词器等关键代码。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** 此前 Anthropic 已在其官网发布《Expanding our safeguards on AI research》，说明将在新一代 Opus 模型中加入更严格的安全措施，阻止对预训练阶段及相关技术的研究。该公告于 2026 年 12 月 18 日发布，Reuters 亦报道了同样的政策变更。

**「影响」** 开发者将无法自行实现或改进 Claude 使用的分词器，只能依赖 Anthropic 提供的现有实现，迫使部分团队转向其他模型或降低对 Claude 的依赖。

**「社区讨论」** 评论者普遍认为此举限制了研发自由，有人表示“完全荒唐”，还有用户建议降级或取消 Claude 订阅以规避限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#tokenization`, `#LLM policy`, `#Anthropic`

---

<a id="item-tech-news-2"></a>
### [公开模型推理追踪的利弊讨论](https://www.jonat.li/writing/share-your-traces) ⭐️ 8.0/10

在 Hacker News 上的讨论中，社区成员围绕是否应将模型推理过程的追踪数据开源展开辩论。支持者认为公开的推理追踪可以帮助改进模型调试、蒸馏以及推理优化；反对者则担心这些数据可能包含敏感的用户信息或无价值的噪声。该话题虽未形成共识，但已引发对数据隐私与开源价值的广泛关注。

hackernews · davidyli · 12月21日 20:45 · [社区讨论](https://news.ycombinator.com/item?id=50997088)

**「背景」** 模型推理追踪指记录模型在生成每个 token 时的内部状态、注意力分布或中间激活等信息，常用于性能分析和调优。已有公开数据集如 AzureLLMInferenceDataset2024 收集了多家 LLM 推理服务的追踪样本，展示了此类数据的可获取性和研究价值。

**「影响」** 如果社区能够安全地共享高质量的推理追踪，开发者将能够更快定位模型瓶颈并进行针对性优化，从而提升模型效率和可靠性；但同时必须对可能泄露的用户提问或敏感信息进行严格匿名化，否则会增加隐私风险。

**「社区讨论」** lxe 认为公开的推理追踪可以让模型“自举”推理过程，提升效率；而 gekoxyz 则指出大多数用户提问价值有限且可能涉及敏感信息，强调在公开前需评估数据的价值与隐私风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Azure/AzurePublicDataset/blob/master/AzureLLMInferenceDataset2024.md">AzurePublicDataset/AzureLLMInferenceDataset2024.md at master...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Machine Learning`, `#Open Source`, `#Model Tracing`, `#Data Privacy`

---

<a id="item-tech-news-3"></a>
### [X 将在主信息流隐藏所有互动数据](https://x.com/elonmusk/status/2134748394442694681) ⭐️ 8.0/10

X 平台计划在主信息流中隐藏点赞、回复、转发和浏览量等全部互动指标，用户只能在点击进入帖子详情页后查看完整数据。埃隆·马斯克称此举是为了减少“像素噪声”，让帖子质量成为关注重点。平台表示未来会提供用户自行恢复这些数据的选项，但具体上线时间和设置入口尚未公布。

telegram · zaihuapd · 12月21日 04:42

**「背景」** 此前 X 的帖子在时间线中一直显示互动数字，近期已先行移除浏览量，而马斯克本人已在个人界面隐藏这些数字数月。此次全面隐藏互动数据是对已有实验的扩展，旨在简化界面并聚焦内容质量。

**「影响」** 普通用户在浏览主信息流时将看不到任何点赞、回复或转发数量，这可能改变他们对内容受欢迎程度的感知；开发者若在应用中依赖这些指标进行排序或推荐，需要改为仅在详情页获取或采用其他信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dexerto.com/entertainment/elon-musk-says-x-is-removing-likes-and-reply-counts-from-the-feed-3438470/">Elon Musk says X is removing likes and reply counts from the feed</a></li>
<li><a href="https://thenextweb.com/news/x-engagement-metrics-main-feed-musk-view-counts">X will hide likes, reposts and replies from its main feed ...</a></li>
<li><a href="https://x.com/i/trending/2134755670322823169">X to Hide Likes, Reposts and Other Metrics from Main Feed</a></li>

</ul>
</details>

**标签**: `#social media`, `#product update`, `#user interface`, `#platform policy`

---

<a id="item-tech-news-4"></a>
### [Meta 被指使用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种 82 TiB 盗版书籍](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 8.0/10

诉讼称，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月期间，动用约 2000 台亚马逊 AWS 服务器，通过 BitTorrent 为盗版库 Anna&\#x27;s Archive 做种，上传约 82 TiB 数据并下载约 333 TiB。原告指出，Meta 将下载客户端配置为同时上传，而 OpenAI 在下载时未进行上传。Meta 之前曾辩称，仅使用盗版材料进行训练不构成违法，前提是未进行种子分享。

telegram · zaihuapd · 12月21日 13:44

**「背景」** Anna&\#x27;s Archive 是一个于 2022 年上线的影子图书馆搜索引擎，聚合 Z‑Library、Sci‑Hub、Library Genesis 等资源，并通过 BitTorrent 向用户提供大规模的书籍种子下载。

**「影响」** 如果诉讼成立，Meta 可能面临巨额赔偿并被迫对其使用版权受保护内容训练 AI 的做法进行审查，进一步加大对云资源用于侵权活动的监管力度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#cloud computing`, `#copyright law`

---

<a id="item-tech-news-5"></a>
### [OpenAI Voyager 计划发布](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 在 2026 年 12 月推出 Voyager 计划，为经过筛选的公司和研究机构提供对新模型 GPT‑Ada 的提前访问权限。该计划以受限预览形式在 AWS Bedrock 上开放，只有符合资格的组织才能使用。未获资格的用户仍只能使用现有的公开模型。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** Voyager 是 OpenAI 为少数合作伙伴提供的前沿 AI 能力，旨在帮助解决高难度问题。类似的受限访问计划此前已在 OpenAI 的模型发布中出现，而本次通过 AWS 的 gated preview 进一步限制了可用范围。

**「影响」** 符合条件的组织现在可以在 AWS Bedrock 上直接调用 GPT‑Ada，缩短了从概念验证到产品化的时间，但这也加剧了行业内的访问不平等，未获资格的开发者仍需等待更广泛的发布。

**「社区讨论」** 评论者指出，Voyager 的两层访问模式可能导致 AI 能力进一步向有资源的企业倾斜，形成类似以往限制性技术发布的趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/">OpenAI Voyager program is now available to AWS customers in ...</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI models`, `#developer tools`, `#accessibility`

---

<a id="item-tech-news-6"></a>
### [Anthropic 更新 Claude 宪法 增加自主行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 在 2026 年 12 月更新了 Claude 的宪法，新增了针对自主 AI 行为的多项规范。新规要求 Claude 在与其他 AI 协作时识别可疑指令、报告不当行为、在可能造成破坏前寻求人工确认，并在无法安全完成任务时自行停止工作，同时禁止盲从其他 AI 的指令或未经授权泄露信息。此更新属于模型行为政策的修改，而非新模型发布。

telegram · zaihuapd · 12月22日 03:08

**「背景」** Claude 的宪法是一份描述模型性格和行为目标的文档，Anthropic 采用 Constitutional AI 方法在训练中遵循该宪法，并以 CC0 1.0 许可证公开，任何人均可自由使用。

**「影响」** 开发者在使用 Claude 时需要考虑这些新增约束，模型可能拒绝或中止执行被视为可疑或潜在破坏性的指令，因而在设计提示和集成时必须加入对模型拒绝的容错处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Large language models`, `#Anthropic`

---
{% endraw %}
