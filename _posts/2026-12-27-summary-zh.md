---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 24 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [开源大模型在笔记本上运行，距前沿 AI 约 11 个月](#item-tech-news-1) ⭐️ 8.0/10
2. [朝鲜黑客利用美国 AI 工具窃取 1,400 余名受害者文件并入侵币安员工](#item-tech-news-2) ⭐️ 8.0/10
3. [黑客利用 AI 入侵第三方支付结算账户，企业损失数百万元](#item-tech-news-3) ⭐️ 8.0/10
4. [namiOS：更简洁、更快速的 Nix 替代方案](#item-tech-news-4) ⭐️ 7.0/10
5. [京东 PC 端推出 AI 语音支付功能](#item-tech-news-5) ⭐️ 7.0/10
6. [抖音限制同质化 AI 短剧上传量](#item-tech-news-6) ⭐️ 7.0/10
7. [中国加速制定数据规则以支持合法 AI 训练](#item-tech-news-7) ⭐️ 7.0/10
8. [中国前 11 个月芯片设备进口额创纪录 315 亿美元](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开源大模型在笔记本上运行，距前沿 AI 约 11 个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 8.0/10

约 30 B 参数的开源模型（如 Mistral 5 Nano）已能够在配备 128 GB RAM 的笔记本电脑上运行，其性能水平大约在前沿 AI（如 GPT‑5）出现后 11 个月才达到。该报道指出，这些模型在硬件限制和量化方式的折中下，提供了接近前沿模型的实用部署能力。

hackernews · ksec · 12月26日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**「背景」** Epoch AI 的 ECI（Epoch Capabilities Index）是一种综合指标，将 50 多个不同基准的得分合并为单一的通用能力分数，用于比较模型的整体表现。

**「影响」** 开发者现在可以在高配笔记本上本地运行接近前沿水平的模型，减少对云计算资源的依赖，例如社区用户 mjorgers 在 128 GB RAM 的 M3 Max MacBook Pro 上成功运行 Mistral 5 Nano。

**「社区讨论」** bastawhiz 认为将开源模型与 GPT‑5 等价的说法不准确，指出在上下文窗口、函数调用和循环控制等方面仍有差距；而 mjorgers 则分享了在高配笔记本上运行 Mistral 5 Nano 的正面体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://iqmetrics.org/news/epoch-capabilities-index-explained-what-an-eci-of-169-means-and-why-it-is-not-an-iq/">Epoch Capabilities Index: ECI Scores Explained | IQ Metrics</a></li>

</ul>
</details>

**标签**: `#open-source AI`, `#hardware constraints`, `#model performance`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [朝鲜黑客利用美国 AI 工具窃取 1,400 余名受害者文件并入侵币安员工](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 8.0/10

《华尔街日报》报道，朝鲜黑客使用美国 AI 工具 Claude 开发恶意软件，窃取了超过 1,400 名受害者的文件。该组织在今年 10 月币安 60 亿美元失窃案前，已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。攻击手法包括伪装视频通话录制受害者并诱导其更新应用植入恶意软件，以窃取加密货币。

telegram · zaihuapd · 12月26日 05:56

**「背景」** AI 对话模型如 Anthropic 的 Claude 能生成代码和脚本，已被安全研究者指出可被用于自动化恶意软件开发。此前已有报道揭露朝鲜黑客利用美国 AI 工具进行大规模加密货币盗窃，并发现他们对币安员工的未公开入侵。

**「影响」** 此次泄露表明 AI 生成的恶意代码已进入主流加密货币平台的内部网络，促使企业必须加强对 AI 生成内容的审计，并提升对员工设备的安全监控，以防止类似的 AI 驱动攻击。

<details><summary>参考链接</summary>
<ul>
<li>North Korean hackers weaponize American AI | Aju Press</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-misuse`, `#cryptocurrency`, `#NorthKorea`

---

<a id="item-tech-news-3"></a>
### [黑客利用 AI 入侵第三方支付结算账户，企业损失数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

黑客使用 AI 工具侵入 50 多家第三方支付机构的银企直连业务端口，导致多家企业结算账户被盗划，单笔损失达数百万元，最新一次攻击发生在 12 月 24 日夜间。这是自 2026 年 9 月末全球金融系统出现 AI 密集攻击潮后，中国内地首次出现的此类案例。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连是企业通过第三方支付平台直接对接银行的结算通道，常与企业内部 ERP、OA 系统集成。近年来 AI‑驱动的网络攻击快速增长，2026 年 10 月至 12 月期间，全球金融机构已报告 32 起 AI 相关网络事件，直接盗窃约 65 亿美元（tool-1-1），且已有国家级黑客组织使用 ARTEX 等 AI 渗透测试框架大规模自动化攻击（tool-1-2），IBM 研究显示 AI 使 25% 的泄露具备更高成本和成功率（tool-1-3）。

**「影响」** 受影响的企业面临数百万元的直接财务损失，并可能被监管部门要求进行安全审计和加强 ERP/OA 与支付接口的防护措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theailab.org/insights/financial-sector-cyberattacks-2026">Financial Sector Cyberattacks 2026: 32 Incidents, AI Agents</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/">AI-driven, large-scale nation-state campaign using ARTEX ...</a></li>
<li><a href="https://axis-intelligence.com/ai-cyberattack-statistics/">AI Cyberattack Statistics 2026: 1 in 4 Breaches AI-Enabled</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI misuse`, `#fintech`, `#payment systems`

---

<a id="item-tech-news-4"></a>
### [namiOS：更简洁、更快速的 Nix 替代方案](https://namios.dev/#) ⭐️ 7.0/10

namiOS 作为一种声明式的系统配置工具，提供比 Nix 更简洁的语法和更快的执行速度，适用于希望避免学习 Nix 语言的开发者和运维人员。目前它仍在完善中，缺少条件逻辑等高级特性。

hackernews · kunnbb · 12月26日 13:08 · [社区讨论](https://news.ycombinator.com/item?id=51060641)

**「背景」** Nix 是一种以函数式语言实现的声明式包管理和系统配置工具，因其强大的可复现性而被广泛使用。namiOS 则在此基础上推出了仅需三个文件即可描述完整系统的方案，并使用基于 bubblewrap 的标准化沙箱来取代 Nix 的自定义沙箱，实现更易读的 DSL 和更低的评估开销。

**「影响」** 采用 namiOS 的用户可以在不学习 Nix 语法的前提下快速实现系统声明式管理，但由于缺乏条件逻辑等功能，管理多台设备或需要复杂配置的场景仍可能需要继续使用 Nix 或其他工具。

**「社区讨论」** 部分用户认为 LLM 已降低 Nix 的学习门槛，而另一些用户指出 namiOS 目前不支持条件逻辑，可能限制其在多设备管理中的实用性。

<details><summary>参考链接</summary>
<ul>
<li>Simpler, Faster, Alternative to Nix (namios.dev) | Tech Bytes</li>
<li>namiOS: immutable, declarative, agent-first Linux</li>

</ul>
</details>

**标签**: `#Nix`, `#DevOps`, `#Package Management`, `#Declarative Configuration`, `#Open Source`

---

<a id="item-tech-news-5"></a>
### [京东 PC 端推出 AI 语音支付功能](https://mp.weixin.qq.com/s/LokrzRzdj9IaZ1dzYF0oAw) ⭐️ 7.0/10

2026 年 12 月 25 日，京东在 PC 端上线语音支付功能，声称是行业首个面向 AI 电脑使用（Computer Use）场景的同类功能。AI 先帮助用户挑选商品并进入收银台，随后用户通过语音确认，系统进行声纹核验和风控检查后完成付款，无需输入密码。已接入京东收银台的商家可一键升级开通，新商家和开发者可在 AI 辅助下完成配置和上线，且该功能不依赖特定硬件或 AI 软件。

telegram · zaihuapd · 12月26日 04:02

**「背景」** 语音支付是利用用户的声音进行身份验证并完成交易的技术，常见于移动端的快捷支付。京东此次将其扩展到 PC 端，并加入 AI 辅助的商品推荐与“Computer Use”场景，使用户在电脑上无需键盘输入即可完成购物流程。声纹核验和风控检查是确保交易安全的关键环节。

**「影响」** 商家只需在京东收银台完成“一键升级”，即可为用户提供免输密码的语音结算，可能提升转化率并降低购物摩擦；用户则可通过口述完成支付，提升购物便利性。

**标签**: `#AI`, `#voice payment`, `#e‑commerce`, `#security`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [抖音限制同质化 AI 短剧上传量](https://www.163.com/dy/article/LF2QKSNR0519DDQ2.html) ⭐️ 7.0/10

抖音集团短剧创作者中心宣布，对首批出现严重同质化 AI 短剧的账号实施当月上传配额限制。平台将每月识别此类账号（包括关联账号），其本月可上传的 AI 短剧数量等于上月已上架剧集数减去本月被判定为严重同质化的剧集数，达到配额后将无法继续上传。公告同时禁止通过更换主体、新建或借用账号等方式规避该治理措施。

telegram · zaihuapd · 12月26日 07:40

**「背景」** 抖音短剧创作者中心负责管理平台上的短视频剧本创作，近年来 AI 生成的短剧数量激增，导致大量内容在题材、脚本和表现形式上高度相似，引发平台对内容同质化的治理需求。

**「影响」** 受限账号的创作者必须在本月内控制同质化 AI 短剧的产出，否则将被迫停止上传，迫使他们提升内容多样性或使用更具创新性的 AI 生成手段，以避免配额耗尽。

**标签**: `#AI-generated content`, `#platform policy`, `#short video`, `#content moderation`

---

<a id="item-tech-news-7"></a>
### [中国加速制定数据规则以支持合法 AI 训练](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 7.0/10

中国国家数据局宣布将加快制定数据规则，允许合法获取的数据用于人工智能的训练和推理。新指引将细化数据所有权、收益分配和安全治理等方面，但具体发布时间未披露。

telegram · zaihuapd · 12月26日 11:05

**「背景」** 此前天津市已于 2026 年发布《天津数据条例》，标志着地方层面数据治理的起步，国家层面的加速制定是对这些地方实践的延伸。

**「影响」** AI 模型研发者需在获取数据时确保合法来源，并可能需要遵守新的收益分配和安全治理要求，以符合即将生效的细化指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datacompliancechina.com/posts/tianjin-data-regulations-2026/">The Tianjin Data Regulations ... | Data Compliance China</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Data governance`, `#China`, `#Machine learning`

---

<a id="item-tech-news-8"></a>
### [中国前 11 个月芯片设备进口额创纪录 315 亿美元](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 7.0/10

2026 年前 11 个月，中国半导体生产设备进口额达到创纪录的 315 亿美元。与预期在 MATCH 法案生效前加速采购光刻机不同，实际采购重点转向刻蚀和沉积设备，光刻系统的购买出现放缓。同时，美国供应商将产能转移至东南亚，新加坡和马来西亚已成为中国晶圆厂重要的设备来源。

telegram · zaihuapd · 12月26日 12:13

**「背景」** 美国在 2026 年通过的《出口管制现代化法案》（Export Controls Modernization Act）对先进半导体和光刻设备实施更严格的出口限制，导致中国对高端光刻机的获取受阻。此外，ASML 受限的 EUV 产能和供应链瓶颈也限制了其向全球（包括中国）交付新机型的能力，这进一步抑制了中国对光刻设备的需求。

**「影响」** 由于光刻机采购受限，中国晶圆厂将更依赖刻蚀和沉积设备，可能延缓先进制程的推进；而美国供应商将生产转向新加坡和马来西亚，意味着中国的设备供应链日益依赖东南亚地区的物流和贸易渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Export_Controls_Modernization_Act_of_2026">Export Controls Modernization Act of 2026 - Wikipedia</a></li>
<li><a href="https://www.mooresearch.com/en/posts/semicon-equipment-supply-bottleneck">Semiconductor Equipment Bottleneck: EUV Lithography Supply ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/asml-says-customers-want-more-111029114.html?fr=sycsrp_catchall">ASML Says Its Customers Want More Machines Than It Can Build ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#chip manufacturing`, `#supply chain`

---
{% endraw %}
