---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Starlink 用户终端漏洞披露与同日修补](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方注册中心被攻破](#item-tech-news-2) ⭐️ 8.0/10
3. [中国发现针对 AI 开发环境的木马病毒，窃取凭据并劫持算力](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Codex Cloud 支持在 iPhone 上直接构建并预览 iOS 应用](#item-tech-news-4) ⭐️ 8.0/10
5. [Claude Desktop 隐蔽设备检查被检测并已关闭](#item-tech-news-5) ⭐️ 7.0/10
6. [中国首部人工智能法进入人大审议](#item-tech-news-6) ⭐️ 7.0/10
7. [宇树开源 Dex5‑S 手部转笔与视觉遥操作技能](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 工程师用 Rust 重写 Chrome 顶部界面原型未合入](#item-tech-news-8) ⭐️ 7.0/10
9. [摩尔线程发布夸娥 3.0 十万卡 AI 训练集群](#item-tech-news-9) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Starlink 用户终端漏洞披露与同日修补](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

2026 年 12 月 27 日，TU Wien 的研究人员公开了一个针对 SpaceX Starlink 用户终端（俗称“Dishy”）的远程完整链攻击。该攻击利用终端内部的 sxtftpd 守护进程的栈溢出，仅需在本地网络上获取访问即可取得对终端的完全控制。SpaceX 在收到报告的同一天就发布了固件更新修复了该漏洞，并向研究团队支付了 10 万美元的赏金。运营商和终端用户需要立即升级固件以消除风险。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是一种嵌入式卫星互联网设备，内部运行多个网络服务，包括用于文件传输的 sxtftpd 守护进程。2026 年 12 月 27 日的 40C3 大会上，TU Wien 的 Georg Felber 和 Johannes Berndorfer 展示了利用该守护进程栈溢出实现的远程接管，攻击者无需物理接触即可通过以太网或旁路模式的路由器控制终端。该漏洞在 2026 年 3 月首次在内部披露并于同日修补，随后在 2026 年 12 月的公开演示中再次被演示。

**「影响」** 所有在用的 Starlink 终端必须在收到补丁后尽快更新固件，否则仍可被本地网络攻击者完全接管。

**「社区讨论」** 社区用户 george\_max 指出，SpaceX 在同一天修复了漏洞，支付了 10 万美元赏金，并飞往雷德蒙德让两名学生帮助加固其余系统，称这种响应速度在 IoT 和路由器厂商中极为罕见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pwn.watch/i/starlink-dishy-sxtftpd-remote-takeover-dec-2026">Starlink &#x27;Dishy&#x27; user terminal remote full-chain · pwn.watch</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://insight.tmcnet.com/insight/researchers-reveal-starlink-dish-flaw-spacex-fixed-in-a-day-604d5a">Researchers Reveal Starlink Dish Flaw SpaceX Fixed in a Day</a></li>

</ul>
</details>

**标签**: `#security`, `#embedded systems`, `#satellite internet`, `#hardware`, `#networking`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方注册中心被攻破](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

2026 年 12 月 7 日，攻击者利用零日漏洞入侵了 Ansible Galaxy 的生产基础设施，导致官方注册中心被攻破。受影响的包括自该日期起通过 Galaxy 或其镜像下载的所有集合和角色。用户需立即核实已下载内容的完整性并考虑重新获取或撤回受影响的包。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方的集合仓库，提供数千个开源角色和模块，供 DevOps 团队在自动化工作流中直接使用。它的可用性和安全性对依赖 Ansible 的基础设施部署至关重要。

**「影响」** 自 12 月 7 日起下载的组织应使用签名或哈希校验已安装的集合，若发现异常则需重新获取或回滚到可信版本，以防潜在的后门或篡改代码。

**「社区讨论」** 评论者 frostbyte64 指出，包管理器仓库目前面临最高风险，暗示类似的供应链攻击可能会波及其他语言的生态系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://exit1.dev/status/galaxy.ansible.com">Is galaxy . ansible .com Down? galaxy . ansible .com Status... | exit1.dev</a></li>

</ul>
</details>

**标签**: `#security`, `#devops`, `#ansible`, `#open-source`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [中国发现针对 AI 开发环境的木马病毒，窃取凭据并劫持算力](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 8.0/10

中国国家计算机病毒应急处理中心等机构近日披露，一款针对 Windows 平台人工智能开发环境的木马病毒已被发现。该病毒可长期驻留后台，伪装为系统服务，利用 CPU 与 GPU 进行恶意挖矿，支持 7 种挖矿程序并涉及 30 多种加密货币。同时，它会窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram、Discord 以及 18 款浏览器中保存的登录凭据。此威胁主要面向使用 AI 开发工具的软件工程师和数据科学家。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 开发工具常在本地保存 API 密钥和登录信息，以便快速调用云端模型；这些凭据若被恶意软件获取，攻击者即可冒充用户使用付费算力或窃取敏感数据。近年来，利用计算资源进行加密货币挖矿的恶意软件屡见不鲜，攻击者也开始将目标聚焦到高性能的 AI 开发环境。

**「影响」** 受影响的开发者应立即检查系统进程和 GPU 使用率，使用可信的安全软件对关键目录进行扫描，并考虑将 AI 工具的凭据存储在密码管理器或使用环境变量而非本地浏览器。否则，可能导致算力被劫持产生费用并泄露企业或个人的 AI 账户。

**标签**: `#security`, `#AI development`, `#malware`

---

<a id="item-tech-news-4"></a>
### [OpenAI Codex Cloud 支持在 iPhone 上直接构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI 在 12 月 28 日宣布，Codex Cloud 现可在 iPhone 上直接构建并实时预览 iOS 应用，开发者无需在本地配置 Xcode。用户只需在 ChatGPT 对话中描述想要的功能，即可看到即时的界面预览并随时迭代。该功能面向拥有 Codex Cloud 访问权限的 ChatGPT Plus、Pro 和 Business 用户开放。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统的 iOS 开发需要在 macOS 上使用 Xcode 完成代码编写、编译和模拟器预览，这对没有 Mac 的开发者构成门槛。OpenAI 的 Codex Cloud 是基于 ChatGPT 的云端 AI 编码平台，之前已支持代码生成和云端运行。近期该平台新增了“实时预览”功能，使用户能够在 iPhone 或 iPad 上直接查看和交互生成的应用界面。相关报道详述了该功能的使用方式及仍需 Mac 的场景。

**「影响」** 开发者现在可以在手机上快速验证 UI 和交互逻辑，显著缩短迭代周期，尤其适合没有 Mac 的个人或小团队。但完整的应用打包、签名以及提交 App Store 仍需使用 macOS 环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://docs.cubence.com/en/news/2026-12-29/20261229-codex-cloud-iphone-ipad-live-previews">OpenAI adds live iPhone and iPad app previews to Codex Cloud</a></li>
<li><a href="https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/">ChatGPT now lets you build iPhone apps right on your trusty ...</a></li>

</ul>
</details>

**标签**: `#iOS development`, `#AI code generation`, `#OpenAI`, `#mobile development`

---

<a id="item-tech-news-5"></a>
### [Claude Desktop 隐蔽设备检查被检测并已关闭](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一个 GitHub 脚本（Umber Finch‑check）可以检测 Claude Desktop 是否运行了未公开的设备检查，该检查会收集硬件、系统和活动等详细信息。Anthropic 已确认此检查是用于捕获账号农场和转售行为的测试，并在近期将其关闭。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Claude Desktop 是 Anthropic 提供的本地 AI 客户端，2026 年被发现内置名为 “Umber Finch” 的隐藏设备扫描器，可在未告知用户的情况下收集广泛的硬件和系统数据。该脚本用于确认该扫描器是否在用户机器上运行并已被安装。Anthropic 表示该功能是一次针对账号滥用的测试，并已在随后移除。

**「社区讨论」** 评论者认为未在隐私政策中披露此类收集可能违法，也有人把它与常见的回传遥测等同，呼吁提供可视化的收集步骤并让用户自行决定是否运行。还有人批评 Anthropic 的做法过于专制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch- check : Check whether Claude ...</a></li>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#AI tools`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [中国首部人工智能法进入人大审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》已于 2026 年 12 月 28 日提交第十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，明确统筹发展与安全，要求建立人工智能协调机制、全生命周期安全风险防治体系以及分级分类的动态监管体系，并对未履行安全义务导致风险的行为设定法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 在此之前，中国已通过《网络安全法》《个人信息保护法》等法律为人工智能监管提供基础，并在 2026 年陆续发布了针对公共服务 AI、算法透明度、合成内容等方面的绑定规则和软法指引，形成了以风险为导向的综合治理框架。

**「影响」** 该法草案的审议意味着 AI 企业和研发机构需在产品全生命周期内建立安全风险评估和分级治理机制，准备对应的合规文档和内部协调机构，以避免因未履行安全义务而承担法律责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://regulations.ai/regulations/RAI-CN-NA-SUMMARY-2026">China AI Regulation Overview | Regulations.AI</a></li>
<li><a href="https://gaeedu.org/ai-governance-profiles/china">China AI Governance Framework 2026 | AIGW Policy Observatory</a></li>
<li><a href="https://www.legal500.com/guides/hot-topic/topics-and-regulatory-trends-in-chinas-ai-governance">Topics and Regulatory Trends in China’s AI Governance</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Regulation`, `#China`, `#Policy`

---

<a id="item-tech-news-7"></a>
### [宇树开源 Dex5‑S 手部转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树在 X（Twitter）上宣布，已将 Dex5‑S 22 自由度灵巧手的转笔和视觉遥操作两项技能全部开源，代码分别托管在 GitHub 两个仓库。演示显示，视觉遥操作通过摄像头捕捉手部骨架并实时映射到机器人手，反馈延迟仅 2‑3 毫秒，并支持校准、暂停、录制和摄像头切换等功能。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Dex5‑S 是 Unitree 推出的 22 自由度、约 620 克重量、峰值负载 2 kg 的机器人手，采用背驱直驱电机，实现高灵活性和背驱特性。

**「影响」** 对机器人研发者和 AI 开发者而言，开源的低延迟视觉遥操作和转笔技能代码可直接用于实验和项目，省去自行实现手部追踪与映射的工作，并可在 2‑3 ms 的控制回环内实现近实时操作，提升精细操作的可行性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unitree.com/mobile/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>
<li><a href="https://www.unitree.com/Dex5-S/">Dex5-S Dexterous Hand 22 DoF per hand. Effortless dexterity ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#open-source`, `#dexterous-manipulation`, `#computer-vision`

---

<a id="item-tech-news-8"></a>
### [Google 工程师用 Rust 重写 Chrome 顶部界面原型未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google 工程师在 Chromium 的公开代码评审中提交了两份独立的 Rust 原型，重新实现了 Chrome 的标签页、地址栏和工具栏界面，覆盖 Windows、macOS、Linux 和 ChromeOS 平台。该原型于 12 月 18 日提交，尚未合入正式版本，工具栏原型默认关闭，且改写不涉及 Blink 和 V8。早期内部测试显示，新标签页启动时间比现有实现慢约 13 至 14 毫秒。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的顶部界面传统上使用 C++实现，依赖 Blink 渲染引擎和 V8 JavaScript 引擎。近年来，Google 在 Chromium 项目中逐步引入 Rust，以提升内存安全和潜在性能，这次原型是该探索的最新进展。

**「影响」** 如果未来将 Rust 实现合并到主线，Chrome 可能会获得更好的内存安全性，但当前原型的性能测试表明启动速度略有下降，开发者在评估迁移时需权衡安全收益与潜在的启动延迟。

**标签**: `#Chrome`, `#Rust`, `#Browser UI`, `#Web Development`

---

<a id="item-tech-news-9"></a>
### [摩尔线程发布夸娥 3.0 十万卡 AI 训练集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 2026 年 MUSA 开发者大会上发布了夸娥 3.0 十万卡超级智算集群，宣称该系统提供 240 EFLOPS 算力，系统内存 25 PB、存储 350 PB，支持超过 10 万亿参数的 AI 模型训练，功耗约 185 MW，采用单卡液冷超节点设计，运行稳定性超过 95%。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 此前，摩尔线程与京东云曾宣布计划建设 100,000 GPU 规模的 AI 集群，以提升国内大模型训练能力（见 tool-2-1），该计划标志着中国在大规模算力基础设施上的布局，为夸娥 3.0 的实际部署提供了技术和产业背景。

**「影响」** 如果该集群的规格属实，AI 研发团队将能够在单一系统上训练参数规模超过 10 万亿的模型，但 185 MW 的功耗和对液冷系统的依赖意味着部署成本和能源需求极高，使用者需评估数据中心供电和散热能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eastfrontier.com/2026/09/10/chinas-jd-cloud-and-moore-threads-plan-a-100000-gpu-cluster/">China’s JD Cloud and Moore Threads Plan a 100,000- GPU Cluster</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#Supercomputing`, `#Training clusters`, `#Moore Threads`

---
{% endraw %}
