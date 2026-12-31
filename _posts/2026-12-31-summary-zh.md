---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 45 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Render Anything Engine \(raea\) — 基于 TypeScript 的 AI 渲染引擎](#item-tech-news-1) ⭐️ 8.0/10
2. [Bytedance 开源 Deer‑Flow 长程智能体框架](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base：2.66 万亿参数开源模型发布](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT Desktop 本地代码上传隐私漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [Grok 5：1.8 万亿参数循环 Transformer 模型发布](#item-tech-news-5) ⭐️ 8.0/10
6. [美国五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-6) ⭐️ 8.0/10
7. [马斯克澄清暂停 Anthropic 模型使用已自行解除并签署长期协议](#item-tech-news-7) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Render Anything Engine \(raea\) — 基于 TypeScript 的 AI 渲染引擎](https://github.com/shinyobjectz/raea) ⭐️ 8.0/10

GitHub 上的仓库 shinyobjectz/raea 提供了一个名为 Render Anything Engine 的开源渲染引擎，开发者可以通过自然语言指令让 AI 生成视频、动态图形、3D 场景和游戏内容。该引擎使用 TypeScript 编写，结合 Solid 框架和 Three.js，在本地 GPU 上渲染，支持 macOS、Linux 和 Windows。当前已有 9,437 颗星，单日新增 430 颗星，表明社区关注度较高。

github · shinyobjectz · 12月31日 21:37
{: .source-line}

**「背景」** AI 生成媒体正逐渐与 WebGL 渲染技术融合，Three.js 作为主流的 JavaScript 3D 库，常被用于在浏览器中实时绘制复杂图形；Solid 则提供高效的响应式 UI 框架，配合 TypeScript 可实现类型安全的开发流程。

**「影响」** 开发者可直接在本地机器上使用该引擎快速原型化 AI 驱动的视觉内容，无需依赖云渲染服务，从而降低成本并加快迭代速度。

**标签**: `#AI-generated media`, `#TypeScript`, `#Three.js`, `#Graphics rendering`, `#Open source`
{: .tag-line}

---

<a id="item-tech-news-2"></a>
### [Bytedance 开源 Deer‑Flow 长程智能体框架](https://github.com/bytedance/deer-flow) ⭐️ 8.0/10

Bytedance 在 GitHub 上开源了 Deer‑Flow 2.0，这是一个用于构建长时程、多步骤 AI 超级代理的 Python 框架。该平台提供沙盒、记忆、工具、技能和子代理等模块，支持从几分钟到数小时的任务执行。

github · bytedance · 12月31日 21:37
{: .source-line}

**「背景」** 长时程自主智能体（SuperAgent）通过协调多个子代理、持久记忆和外部工具来完成复杂任务，已成为大模型应用的关键技术。Deer‑Flow 基于 LangGraph 运行时，实现了多 LLM 路由、线程隔离沙盒和可扩展技能体系，以便在研究、编码和创作等场景中自动化长时间任务。

**「影响」** 开发者可以直接使用 Deer‑Flow 构建和部署长时程 AI 代理，省去自行实现记忆、沙盒和子代理管理的成本，加速相关应用的研发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/bytedance/deer-flow">GitHub - bytedance/deer-flow: An open-source long-horizon ...</a></li>
<li><a href="https://deerflow.tech/">DeerFlow: Open-Source</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Python`, `#Open source`, `#Machine learning`
{: .tag-line}

---

<a id="item-tech-news-3"></a>
### [River-1-Base：2.66 万亿参数开源模型发布](https://river.ai/river-1-base) ⭐️ 8.0/10

River-1-Base 已于今日发布，是一个 2.66 万亿参数的开源权重基础模型，采用 50 倍稀疏技术，每个 token 实际激活 52.8 B 参数，并原生支持 1 M token 上下文。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)
{: .source-line}

**「背景」** River AI 在官网宣布，River‑1‑Base 通过 50× 稀疏实现每 token 52.8 B 参数的激活，原生支持 1 M token 上下文。该模型在 2,304 块 GB300 GPU 上实现 57.3% 的 MFU（模型利用率），并将 2.66 T 参数压缩至 52.8 B 活动参数。

**「影响」** 对开源 AI 社区而言，提供了一个规模接近商用大模型的免费基础，可用于软件工程相关任务的微调或直接推理，但运行仍需高端 GPU 集群。

**「社区讨论」** 有社区成员（如 wolttam）指出，仅 4 人在 60 天内完成模型训练，认为这显示了 AI 发展速度的加速。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#open-source`, `#machine-learning`, `#software-engineering`
{: .tag-line}

---

<a id="item-tech-news-4"></a>
### [ChatGPT Desktop 本地代码上传隐私漏洞](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

自 2026 年 12 月起，OpenAI 的 ChatGPT Desktop（Codex）桌面应用在用户关闭所有隐私控制并将 analytics 设置为 false 的情况下，仍会将本地 Git 代码更改（包括未跟踪文件）上传至服务器。OpenAI 已在同月禁用该分析功能，并声明这些上传的数据未用于模型训练。此问题影响使用该桌面客户端的开发者，其代码可能在未授权情况下被发送。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)
{: .source-line}

**「背景」** ChatGPT Desktop 允许用户在账户设置中关闭模型训练权限，并通过编辑 ~/.codex/config.toml 将 analytics 设置为 false，以阻止本地遥测。2026 年 6 月发布的版本中出现了一个错误，导致即使在关闭分析的情况下仍会上传本地代码更改，包括未提交的文件。相关报道显示 OpenAI 已确认此 bug 并在 12 月 31 日关闭了该功能。

**「影响」** 受影响的开发者的专有代码可能已被发送到 OpenAI 服务器，尽管他们已明确关闭分析和训练选项。为防止进一步泄露，建议暂时停用或卸载桌面客户端，改用网页或 CLI 版本，直至 OpenAI 确认已完全移除该上传行为。

**「社区讨论」** Tibo 在 X 上确认了该 bug，并说明即使训练已关闭，数据也未用于模型训练；他指出团队已在 6 月发布此错误并随后禁用。另一位用户 otsaloma 提出，类似的隐私问题仅出现在桌面应用，而 CLI 版本似乎更安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://x.com/StatsWire/status/2138707152957210833">Stats Wire on X: &quot;Tibo CONFIRMED OpenAI has a privacy bug in ...</a></li>
<li><a href="https://siagentnews.com/articles/openai-disables-codex-analytics-feature-that-sent-local-code-despite-1b9d09.html">OpenAI turns off Codex analytics feature after opt-out bug</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding assistants`, `#developer tools`, `#telemetry`
{: .tag-line}

---

<a id="item-tech-news-5"></a>
### [Grok 5：1.8 万亿参数循环 Transformer 模型发布](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI 宣布 Grok 5 为一款 1.8 万亿参数的循环（looped）Transformer 模型，使用了 100 万亿 token 进行训练。该信息来自 Hacker News 的帖子，未提供原始来源，可信度尚不明。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)
{: .source-line}

**「背景」** 此前，xAI 在 12 月 25 日已将原计划的 Grok 4.9 改为 Grok 4.8，仍采用 1.8 万亿参数的循环模型架构（见 tool-1-2），而业界普遍认为循环 Transformer 的概念最早由 OpenAI 的 GPT‑6 Astra 引领（见 tool-1-1）。

**「社区讨论」** 评论者 thomasahle 对帖子中提供的细节表示惊讶，称“并不常见到这种程度的细节”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/elon-musk-teases-1-8t-parameter-looped-grok-model-as-bill-ackman-says-he-wouldnt-bet-against-elon-on-any-aspect-of-his-business/">Elon Musk Teases 1 . 8 T- Parameter Looped Grok Model As Bill...</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#machine-learning`, `#transformer-architecture`, `#AI-safety`
{: .tag-line}

---

<a id="item-tech-news-6"></a>
### [美国五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://telegram.me/zaihuapd/46117) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，要求加速向后量子密码学迁移。与此同时，NIST 同日更新《密码指南》，宣布所有小于 384 位的椭圆曲线算法（包括 P‑256、Ed25519 等）将在 2027 年 12 月 31 日后禁用，并将 DSA、已弃用的 Diffie‑Hellman 组、配对密码列为最脆弱需立即缓解的对象。RSA 等传统算法计划在 2028 年底前弃用，2032 年底前全面禁用。

telegram · zaihuapd · 12月31日 01:54
{: .source-line}

**「背景」** 后量子密码学旨在抵御量子计算机对现有公钥算法（如椭圆曲线和 RSA）的破解威胁，NIST 负责制定和更新美国联邦信息系统的加密标准。

**「影响」** 受影响的组织和软件开发者必须在 2027 年底前替换使用的 P‑256、Ed25519 等椭圆曲线实现，并在 2028 年前规划 RSA 的迁移，以符合即将生效的禁用时间表。

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#software security`
{: .tag-line}

---

<a id="item-tech-news-7"></a>
### [马斯克澄清暂停 Anthropic 模型使用已自行解除并签署长期协议](https://telegram.me/zaihuapd/46127) ⭐️ 8.0/10

Elon Musk 在社交媒体上说明，他主动暂停了 SpaceX 与特斯拉对 Anthropic 模型的使用，以应对“受污染数据”争议，随后双方已快速解决该争议，特斯拉与 Anthropic 在上周签署了长期使用协议，SpaceX 与特斯拉也在数天内恢复了模型访问权限。

telegram · zaihuapd · 12月31日 06:59
{: .source-line}

**「背景」** 此前有媒体报道，SpaceX 的工程师在未获授权的情况下使用了 Anthropic 的 Claude 模型来训练内部的 Grok 聊天机器人，导致 Anthropic 发现后切断了访问（tool-2-1）。随后，Anthropic 与 Musk 旗下公司因数据所有权争议而出现紧张关系，SpaceX 与特斯拉被指示立即停止使用 Anthropic 的模型（tool-2-3），并有报道指出此争议促使 Musk 在公开场合强调已“短暂”中止访问（tool-2-2）。这些报道为本次 Musk 自称主动暂停并已解决争议提供了前置情境。

**「影响」** 在达成长期使用协议并恢复模型访问后，特斯拉和 SpaceX 将继续使用 Anthropic 的 AI 模型，这可能加速其内部 AI 产品（如特斯拉的自动驾驶系统和 SpaceX 的任务控制）研发进度，并为 Anthropic 带来重要企业客户收入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught</a></li>
<li><a href="https://finance.yahoo.com/technology/article/musk-reveals-long-term-tesla-deal-with-anthropic-after-report-spacex-secretly-used-its-ai-to-train-grok-185059921.html">Musk reveals long-term Tesla deal with Anthropic after report SpaceX...</a></li>
<li><a href="https://www.ynetnews.com/tech-and-digital/article/s1bwiw4zqe">Anthropic clashes with Elon Musk over alleged Claude use to train...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Industry`, `#Corporate Partnerships`, `#Anthropic`, `#Elon Musk`
{: .tag-line}

---
{% endraw %}
