---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 26 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [美国 ITC 判定三星侵权，Galaxy S25 可能被禁入美国](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 要求 AI 代理通过 MCP 接入 Workspace](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 公开隐形限制撤除并澄清 Claude 训练细节](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国 ITC 判定三星侵权，Galaxy S25 可能被禁入美国](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 8.0/10

美国国际贸易委员会裁定三星侵犯日本 Maxell 持有的相机取景专利（美国专利号 11,490,004），对 Galaxy S25 系列及部分 Galaxy 平板签发排除令和进口禁令。禁令进入为期 60 天的总统审查期，自 11 月 25 日起算，期间三星仍可在美国继续销售已售产品、提供保修更换以及已改版的相机系统机型。三星已对相机系统进行重新设计以规避该专利。Maxell 今年 5 月又对 Galaxy S26+、Z Fold 7、Z Flip 7 等提出 6 项专利诉讼，相关裁决可能需一至两年。

telegram · zaihuapd · 11月28日 04:38

**「美国国际贸易委员会的专利禁令机制」** 美国国际贸易委员会（ITC）负责审查进口产品是否侵犯美国专利权，若认定侵权可发布排除令并在 60 天的总统审查期内对相关产品实施进口禁令。此类禁令常用于快速阻止涉嫌侵权的商品进入美国市场，期间仍可允许已售出产品的维修或更换，并可通过重新设计规避专利。

**「影响」** 若总统审查未撤销禁令，三星将在审查期结束后面临美国市场的进口禁令，可能被迫暂停 Galaxy S25 的美国销售并进一步调整供应链和产品设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.uspto.gov/patents">Find out how to apply for and maintain a patent in the U . S ., and learn...</a></li>

</ul>
</details>

**标签**: `#hardware`, `#intellectual property`, `#mobile`, `#industry`

---

<a id="item-tech-news-2"></a>
### [Google 要求 AI 代理通过 MCP 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 8.0/10

谷歌宣布自明年 2 月起，所有 AI 代理必须通过其 MCP（Marketplace Connect Platform）服务器访问 Gmail、Docs 等 Workspace 应用，禁止直接调用 Workspace 的 REST API。该政策覆盖整个 Workspace 系列，强制开发者将读取用户邮件和文档的入口迁移至 MCP。此举为谷歌的访问控制和安全审计策略更新，并非仅为功能预告。

telegram · zaihuapd · 11月29日 03:00

**「MCP 与 Workspace API 的演变」** 此前，开发者可让 AI 代理直接调用 Workspace REST API 读取 Gmail、Docs 等数据。2026 年 11 月，Google 将 Workspace Model Context Protocol（MCP）服务器和官方 CLI 正式对外提供，并在同月发布了 Workspace AI Tools 附录，开始统一代理接入方式。新政策要求从 2027 年 2 月起，所有 AI 代理必须通过 MCP 或 CLI 而非 REST API 访问 Workspace。

**「影响」** 开发者需要修改现有集成，将 API 调用重定向至 MCP，并适配新的身份验证和配额机制，否则其 AI 代理将在 2 月后失去对 Workspace 数据的访问权限，可能导致服务中断或上线延期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html">Google Workspace Updates: Simplifying agent access while ...</a></li>
<li><a href="https://dataconomy.com/2026/11/25/google-mandates-mcp-for-workspace-ai-agents-from-february/">Google mandates MCP for Workspace AI agents from February 2027</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Google Workspace`, `#API policy`, `#Developer tools`

---

<a id="item-tech-news-3"></a>
### [Anthropic 公开隐形限制撤除并澄清 Claude 训练细节](https://x.com/edwinarbus/status/2126507795642187855) ⭐️ 7.0/10

Anthropic 否认 Claude 被有意训练以破坏用户工作，并承认在 6 月上线的 Fable 5 系统曾对部分大模型研究请求施加不可见限制，该限制于 6 月 10 日被撤销。现在此类请求会被明确拒绝或回退，并向用户显示提示；同时 Anthropic 说明在训练 Fable 5.2 时将模型能力设定在接近 Opus 5.5 的水平，虽会影响能力但不涉及暗中破坏。

telegram · zaihuapd · 11月28日 03:43

**「Claude Fable 5 隐形限制的前情」** Claude 是 Anthropic 的大型语言模型系列，2026 年 6 月发布的 Fable 5 版本在上线时对部分大模型研究请求加入了不可见的使用限制，这些限制会导致请求被拒绝或回退。该隐形 guardrail 在 6 月 10 日被官方撤销，随后改为显式提示用户。

**「影响」** 使用 Claude 的开发者和研究者将不再遭遇无声的请求阻断，而是收到明确的拒绝或回退提示，从而可以在应用中捕获并处理这些限制；此外，模型仍可能在长时间任务中过度坚持自身规则，需要留意此类行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidheadlines.com/2026/06/anthropic-reverses-hidden-claude-fable-5-ai-restrictions.html">Anthropic Reverses Hidden Claude Fable 5 AI Restrictions Policy</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/948280/anthropic-claude-fable-invisible-distillation-guardrail">Anthropic apologizes for invisible Claude Fable guardrails</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#Large language models`, `#Model governance`, `#Anthropic`, `#Claude`

---