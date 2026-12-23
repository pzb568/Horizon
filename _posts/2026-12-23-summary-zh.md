---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

{% raw %}
> 从 41 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Aurora Linux 支持 Apple Silicon M1‑M6](#item-tech-news-1) ⭐️ 8.0/10
2. [Git 2.98 发布，预示 3.0 版重大改动](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 13 年旧 uhttpd 未登录 root RCE 漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Bosch 推出热泵官方 API 支持本地与远程访问](#item-tech-news-4) ⭐️ 7.0/10
5. [Google Gemini 4 更新：后训练改进与新功能](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare 删除不使用用户数据训练 LLM 的声明](#item-tech-news-6) ⭐️ 7.0/10
7. [Meta 推出 Muse Network：AI 代理协作安排日程](#item-tech-news-7) ⭐️ 7.0/10
8. [IETF 草案提议弃用 TLS 1.2，强制使用支持后量子 TLS 1.3](#item-tech-news-8) ⭐️ 7.0/10
9. [堪萨斯州因 AI 网络攻击失业保险系统宣布紧急状态](#item-tech-news-9) ⭐️ 7.0/10
10. [SpaceX 星舰第 16 次试飞实现轨道发射系统全回收](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [2026 年保险业自然灾害赔付下降与战争风险保费激增](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Aurora Linux 支持 Apple Silicon M1‑M6](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Linux（亦称 Aurora Silicon）已发布可在 Apple Silicon M1、M2、M3、M4、M5 与 M6 处理器上运行的 beta 版，提供完整的 Linux 桌面体验，包括显示、音频、Wi‑Fi 与深度睡眠等功能，现可通过其官网下载安装。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Apple Silicon 采用 ARM 架构，过去 Linux 在该平台的支持主要依赖 Asahi Linux 等项目，覆盖范围有限。Aurora Silicon 项目通过定制内核和驱动，为多款 Apple Silicon 机器构建安装程序，使 Linux 能直接使用 Mac 的硬件资源。

**「影响」** 开发者和系统工程师现在可以在 MacBook、Mac Mini 等 Apple Silicon 设备上直接运行 Linux，支持双系统或纯 Linux 部署，从而利用这些高效硬件进行服务器、开发或学习用途。

**「社区讨论」** 用户 erikwb 报告在 M1 Air、M4 Air 与 M5 Max 上日常使用流畅，电池续航和深度睡眠均表现良好；而 frostbyte64 表示对基于 omarchy 的实现持保留态度，倾向等待其他分支的 M5 支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#open-source`, `#operating-systems`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [Git 2.98 发布，预示 3.0 版重大改动](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98 正式发布，带来对大型仓库推送速度的提升以及通过 alternates 共享对象时的性能改进，并新增了 squash 子命令。版本号直接从 2.56.1 跳至 2.98，旨在提醒开发者 Git 3.0 即将到来，后者将在 2.99 之后推出并默认使用 SHA‑256 哈希和 reftable 存储，源码构建将要求 Rust。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 3.0 计划在 2026 年后期发布，届时将把默认哈希算法改为 SHA‑256、采用更快的 reftable 作为引用存储格式，并强制使用 Rust 编译源码，这些改动在近期的技术博客中已有详细说明。

**「影响」** 开发者在升级到 Git 2.98 后应提前在测试环境中验证对 SHA‑256 和 reftable 的兼容性，并准备在 CI/CD 流程中加入 Rust 编译工具链，以免在迁移到 Git 3.0 时出现构建或仓库访问错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.imseankim.com/git-3-0-sha-256-reftable-rust-mandatory-build-breaking-changes/">Git 3 . 0 Is Coming Late 2026: SHA - 256 , Reftable , and Mandatory...</a></li>
<li><a href="https://devtoolhub.com/git-3-0-breaking-changes/">Git 3 . 0 : What Actually Breaks ( SHA - 256 , Rust , More)</a></li>

</ul>
</details>

**标签**: `#git`, `#version-control`, `#software-engineering`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 13 年旧 uhttpd 未登录 root RCE 漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 本周发布 25.12.7 版本，修复了自 2013 年起存在于所有包含 uhttpd-mod-ubus 的构建中的 CVSS 9.8 远程代码执行漏洞，攻击者无需登录即可通过路由器的网页界面以 root 身份执行命令。该漏洞仅在能够访问网页界面的网络中可利用，旧的 24.10 版本已停止支持且未提供修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 使用的轻量级 HTTP 服务器，LuCI Web UI 通过其 ubus JSON‑RPC 接口提供管理功能。该接口的实现缺陷导致未认证的请求能够在服务器上执行任意命令，漏洞代码可追溯至 2013 年，影响所有带 uhttpd-mod-ubus 的版本。

**「影响」** 受影响的路由器管理员应立即升级到 25.12.7；未升级的设备在可访问网页界面的网络中面临高危 RCE 风险，且旧版 24.10 将无法获得补丁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>

</ul>
</details>

**标签**: `#openwrt`, `#security`, `#networking`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Bosch 推出热泵官方 API 支持本地与远程访问](https://developer.bosch-homecomfortgroup.com/) ⭐️ 7.0/10

Bosch 正式发布面向热泵的开发者 API，提供本地只读接口和可通过云端写入的远程控制接口，开发者可在其门户网站上获取并集成到智能家居系统中。该功能已对外开放，面向希望自行编写自动化或监控程序的 IoT 开发者。

hackernews · n03dic0de3 · 12月22日 11:36 · [社区讨论](https://news.ycombinator.com/item?id=51005157)

**「背景」** 此前多数家电厂商仅提供封闭的手机应用，缺乏面向第三方的开发接口，导致开发者只能通过逆向或非官方方式接入。Bosch 此次在开发者门户中提供的 Open Local API 允许在局域网内读取实时运行数据，而 Open Cloud API 则支持远程写入控制指令，满足隐私和离线稳定性的需求。

**「影响」** IoT 开发者现在可以直接读取热泵的运行参数并通过云端指令实现远程调节，从而在自定义的智能家居场景中加入热泵控制，而无需依赖 Bosch 官方 App。

**「社区讨论」** 评论者 cheekygeeky 警示称，开放 API 会增加攻击面，可能导致厂商在社区使用增多后撤回或限制接口；poisonborz 则建议在使用时关闭设备的互联网访问，仅在 VPN 内部使用，以降低潜在安全风险。

<details><summary>参考链接</summary>
<ul>
<li>Bosch&#x27;s New Heat Pump APIs Show the Real Line Between &quot;Open Local&quot; and &quot;Cloud Write&quot; - DEV Community</li>
<li>Bosch Opens Heat Pump Ecosystem With New Developer Portal — TechNewsReel</li>

</ul>
</details>

**标签**: `#IoT`, `#Home Automation`, `#APIs`, `#Smart Home`, `#Security`

---

<a id="item-tech-news-5"></a>
### [Google Gemini 4 更新：后训练改进与新功能](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) ⭐️ 7.0/10

Google 于 2026 年 12 月发布了 Gemini 4 的后训练更新，加入了安全代理并在每日 10 万名内部工程师的测试环境中验证。该模型已通过 Google AI Pro 与 Ultra 订阅向外部用户提供，面向需要高级工作流支持的开发者和企业。

hackernews · xnx · 12月22日 19:47 · [社区讨论](https://news.ycombinator.com/item?id=51012173)

**「背景」** 后训练（post‑training）是指在模型基础训练完成后，通过专门的评估环境、基于评分表的打分以及隔离的实验平台进一步提升安全性和行为一致性。Melvin Johnson 在博客中说明，Gemini 4 通过这种方式重建，并由约 10 万名 Google 工程师每日进行安全代理的测试。该方法侧重于行为而非传统基准，以减少奖励漏洞并提升实际工程任务的可靠性。

**「影响」** Gemini 4 Argon 已在 Google AI Pro 与 Ultra 订阅中上线，订阅用户可直接调用该模型的高级功能，用于写作、规划、代码生成等真实工程工作，从而提升生产力并降低对内部专属模型的依赖。

**「社区讨论」** 部分评论者认为 Google 公开的模型仍未达到业界前沿，指出其采用分层订阅模式（如 Neon、Carbon）而非单一付费模型；也有用户提到 Neon 在业务工作流基准上已超越 Opus 5.6。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/">How Google got Gemini back to the frontier</a></li>
<li><a href="https://kblip.com/social/post-training-gemini-4-for-real-engineering-work-melvin-x1P3qbt">Post - Training Gemini 4 for Real Engineering Work — Melvin ...</a></li>
<li><a href="https://podwise.ai/blog/how-google-took-the-ai-lead">Google Was &#x27;Cooked.&#x27; Then Neon Happened: Inside... - Podwise</a></li>
<li><a href="https://deepmind.google/models/gemini/">Gemini — Google DeepMind | Our next era of frontier intelligence</a></li>

</ul>
</details>

**标签**: `#AI`, `#Large Language Models`, `#Google`, `#Gemini`, `#Industry News`

---

<a id="item-tech-news-6"></a>
### [Cloudflare 删除不使用用户数据训练 LLM 的声明](https://news.ycombinator.com/item?id=51016411) ⭐️ 7.0/10

2026 年 12 月 8 日至 12 月 15 日之间，Cloudflare 在其 Responsible AI 页面上删除了“我们不训练大型语言模型（LLM），因此客户数据不会被用于训练 LLM”的表述，暗示其可能已开始使用客户流量来训练自有模型，如 10 月发布的 Clef 与 Clef‑flash。此政策变动对使用 Cloudflare Workers AI 与 AI Gateway 的开发者和企业产生直接影响。

hackernews · brushfoot · 12月23日 00:28

**「背景」** Cloudflare 于 2026 年 10 月推出了首批自研的决策模型 Clef 与 Clef‑flash，并提供强化学习平台让开发者使用自己的数据对模型进行微调，这标志着其开始自行训练并部署模型。相关细节可见于 Cloudflare 官方博客及开发者更新。

**「影响」** 使用 Cloudflare AI 服务的客户现在必须假设其网络流量可能被用于训练 Cloudflare 的内部模型，这可能涉及数据隐私合规审查或要求供应商提供明确的使用条款。

**「社区讨论」** 评论者 dmk 指出，删除该声明是因为 Cloudflare 已经在 10 月发布了自研模型，原话已不再准确，并对 AI Gateway 流量的强化学习微调提出了关注；其他用户则呼吁 Cloudflare 明确说明是否会使用用户数据进行训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clef-decision-models/">Introducing Clef: our open-source decision models, and new RL ...</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/">Introducing Clef: Cloudflare&#x27;s first open-source decision ...</a></li>

</ul>
</details>

**标签**: `#cloudflare`, `#responsible AI`, `#data privacy`, `#LLM training`, `#infrastructure`

---

<a id="item-tech-news-7"></a>
### [Meta 推出 Muse Network：AI 代理协作安排日程](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

Meta 于 12 月 21 日在 Muse 应用中上线 Muse Network，允许用户的个人 AI 代理 Muse 与亲友或同事的 Muse 直接协作，处理日程安排、行程更改和事项跟进。消息通过加密通道传输，不经中心服务器，且阅读方的智能体只能被动接收，回复需独立审查。用户可随时查看对话并控制信息共享，任何一方均可随时断开连接。

telegram · zaihuapd · 12月22日 04:58

**「背景」** Muse Network 基于此前在 2026 年 9 月推出的个人 AI 代理 Muse，该代理能够主动执行任务并将长期目标转化为行动计划。Muse‑to‑Muse 的对话在加密通道上实时进行，用户可随时管理每个连接的可见信息并指示其共享程度。

**「影响」** 使用 Muse Network，用户可以让 AI 代理自动完成约饭、会议等日程协调，显著减少来回沟通的时间，但需留意隐私设置，确保仅在授权范围内共享信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=VGLH4p7oODk">Muse Network : Plans Without 50 Messages - YouTube</a></li>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for Everyone</a></li>

</ul>
</details>

**标签**: `#AI assistants`, `#collaboration tools`, `#privacy`, `#Meta`

---

<a id="item-tech-news-8"></a>
### [IETF 草案提议弃用 TLS 1.2，强制使用支持后量子 TLS 1.3](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

德累斯顿工业大学的 Muhammad Usama Sardar 于 12 月 12 日提交 IETF 个人草案，建议在新应用中完全弃用 TLS 1.2，要求改用支持后量子密码的 TLS 1.3。草案指出 TLS 工作组将不再对 TLS 1.2 进行紧急安全修复，且 RFC 9851 并未为 TLS 1.2 添加后量子支持。该提案目前仅为草案，尚未被 IETF 正式采纳。

telegram · zaihuapd · 12月22日 07:10

**「背景」** TLS 1.2 是自 2008 年起广泛部署的加密协议，但近年来密码分析进展以及 NSA 对过时协议的警告促使标准化工作者重新评估其安全性。RFC 9851 已决定不为 TLS 1.2 增加后量子密码支持，而 NSA 在 2026 年 12 月发布的声明中进一步建议加速向后量子密码迁移，这为本草案的提出提供了依据。

**「影响」** 如果该草案最终成为标准，新开发的应用和服务将必须实现 TLS 1.3 并集成后量子密码套件，这将迫使库维护者（如 OpenSSL、BoringSSL）更新实现，并可能导致仍依赖 TLS 1.2 的旧系统在新部署中被排除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datatracker.ietf.org/doc/html/draft-usama-tls-1-2-deprecated">draft-usama-tls-1-2-deprecated-00 - datatracker.ietf.org</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>

</ul>
</details>

**标签**: `#TLS`, `#security`, `#post‑quantum cryptography`, `#internet standards`

---

<a id="item-tech-news-9"></a>
### [堪萨斯州因 AI 网络攻击失业保险系统宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

堪萨斯州州长劳拉·凯利于 12 月 21 日宣布进入灾难紧急状态，并签署行政令，临时放宽失业金补报期限，以应对一场导致失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日的申请者社会安全号码和银行账户信息可能已泄露，攻击已被控制但系统恢复时间尚未确定。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 近期，多州失业保险系统遭到据称由人工智能驱动的网络攻击，已有至少 17 至 31 个州报告系统中断或数据泄露。媒体报道指出，这类攻击在过去一周内迅速蔓延，导致多个州的门户网站被迫下线。AI 生成的恶意代码或自动化攻击工具被认为是此次大规模事件的主要手段。

**「影响」** 受影响的失业金申请人可在行政令规定的宽限期内补报，州政府需评估并修补泄露的个人信息，同时加强对关键公共服务的 AI 安全防护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States, Sends Kansas Into State Of...</a></li>
<li><a href="https://www.breitbart.com/tech/2026/12/10/ai-powered-attacks-disrupt-unemployment-systems-in-at-least-17-states/">AI -Powered Cyberattacks Disrupt Unemployment Systems in At...</a></li>
<li><a href="https://www.nytimes.com/2026/12/10/business/economy/ai-attack-unemployment-states.html">State Unemployment Benefits Systems Are Hit in Cyberattack - The...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cyberattack`, `#public policy`

---

<a id="item-tech-news-10"></a>
### [SpaceX 星舰第 16 次试飞实现轨道发射系统全回收](https://www.spacex.com/launches/starship-flight-16) ⭐️ 7.0/10

2026 年 12 月 21 日，SpaceX 在得克萨斯州 Starbase 的 2 号发射台发射了第 16 次星舰（Super Heavy 助推器 B23 与上层段 Ship 43），在 33 台猛禽发动机推动下升空。次日，助推器在约六分半后被发射塔机械臂捕获，成为首枚完成发射与返回的 Block 3 助推器；上层段在轨部署 24 颗 Starlink V3 卫星约 22 小时后点火再入，同样被塔臂捕获，实现轨道发射系统首次完整回收。

telegram · zaihuapd · 12月23日 00:58

**「背景」** 此前的星舰飞行大多只能回收助推器或上层段中的一项，Block 3 版本的助推器此前从未实现回收。第 16 次飞行使用的 B23 与 Ship 43 均为 Block 3 车辆，此次双捕获标志着首次全系统回收。

**「影响」** 全系统回收验证了可完全重复使用的轨道发射系统的可行性，预计将显著降低单次发射成本并加快后续星舰任务的周转速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_16">Starship flight 16 - Wikipedia</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Reusable rockets`, `#Aerospace technology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年保险业自然灾害赔付下降与战争风险保费激增](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 8.0/10

2026 年全球自然灾害保险赔付降至 900 亿美元（低于 2025 年的 1120 亿美元），而部分高风险船舶的战争风险保费报价升至 7.5%‑12.5%，远高于常规的 0.15%‑0.25%。

rss · CNBC Finance · 12月22日 05:53

**「背景」** 2025 年全球自然灾害保险赔付为 1120 亿美元，且战争风险保费通常仅占船舶价值的 0.15%‑0.25%。

**「影响」** 低灾害赔付帮助非寿险公司维持健康的综合比率，支持其盈利能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.swissre.com/press-release/Global-insured-natural-catastrophe-losses-in-2026-fall-below-USD-100-billion-for-first-time-in-seven-years/d46ec198-1fd7-43d6-91e9-ece88dc58fde">Global insured natural catastrophe losses in 2026 fall below ...</a></li>

</ul>
</details>

**标签**: `#Insurance`, `#Catastrophe Risk`, `#War Risk`, `#Market Outlook`, `#Reinsurance`

---
{% endraw %}
