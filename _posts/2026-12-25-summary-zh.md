---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [TLS 漏洞导致的零点击 AirDrop 完整攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [荷兰法院下令 Meta 停止在本国销售智能眼镜](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 为 ChatGPT 与 Codex 推出付费用户专属声音生成功能](#item-tech-news-3) ⭐️ 8.0/10
4. [Windows 11 将加入原生 NVMe 驱动，读取提升约 34%](#item-tech-news-4) ⭐️ 8.0/10
5. [Claude Code Projects 新增项目间消息功能](#item-tech-news-5) ⭐️ 7.0/10
6. [美国收紧对华芯片出口限制导致二手英伟达 AI GPU 积压](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [追觅融资失守，京东注资救助](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TLS 漏洞导致的零点击 AirDrop 完整攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究人员公开了一个利用 TLS 漏洞的零点击 AirDrop 攻击链，攻击者可冒充 iPhone 所有者，使 AirDrop 自动接受并打开恶意 PDF，最终实现内核代码执行。该链路已在 iOS 上完整演示，表明 iOS 在此类无交互攻击上仍存在严重风险。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是 iOS 设备之间的点对点文件共享功能，通常需要用户确认接收。零点击漏洞指攻击者无需任何用户交互即可触发代码执行。此前已出现针对 iOS PDF 查看器的漏洞，攻击者可通过特制 PDF 触发本地代码执行。此次披露的链路在前述 PDF 漏洞基础上，利用一个 TLS 实现缺陷让攻击者的笔记本电脑冒充受害者的身份，从而绕过 AirDrop 的身份验证步骤。

**「影响」** 在 Apple 发布修补之前，所有运行受影响 iOS 版本的设备均可能被远程攻击者在无需用户交互的情况下完全控制，建议用户尽快更新系统并启用锁定模式以阻止自动接收文件。

**「社区讨论」** 评论者指出 iOS 对此类 PDF 漏洞尤为敏感，AirDrop 与 PDF 漏洞的组合“致命”，并询问研究团队是否已向 Apple 披露其他未公开的关键漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://www.phonearena.com/news/Google-Project-Zero-iPhone-zero-click-airdrop-exploit-published_id128701">Google’s Project Zero publishes another vulnerability... - PhoneArena</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#zero‑click exploit`, `#TLS`

---

<a id="item-tech-news-2"></a>
### [荷兰法院下令 Meta 停止在本国销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰阿姆斯特丹法院于 2026 年 12 月 24 日裁定，Meta 必须立即停止在荷兰境内销售其配备摄像头的智能眼镜，理由是该设备对个人隐私构成不成比例的风险。此禁令直接影响 Meta 在荷兰的 AR 硬件产品线，包括与 Ray‑Ban 合作的 Meta 智能眼镜。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜内置摄像头，可在日常佩戴时进行视频和照片捕捉，这类可穿戴摄像设备一直因潜在的隐蔽拍摄而受到欧洲隐私立法的严格审查。近期多起欧洲法院案件强调，未经同意的实时录像可能违反《通用数据保护条例》（GDPR）以及各国的隐私法。

**「影响」** 在禁令生效后，荷兰的零售商必须下架所有 Meta 智能眼镜，消费者将无法在本国购买该产品，Meta 可能需要对产品进行隐私功能修改或提交合规方案以重新进入市场。

**「社区讨论」** 评论者指出，禁令意味着路人需要辨别普通眼镜与 Meta 眼镜，以判断是否可能被摄像；也有人质疑，既然店铺摄像头已普遍存在，是否应对所有随身摄像设备实行同等限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.politico.com/news/2026/12/24/dutch-court-bans-sales-of-meta-smartglasses">Dutch court bans sales of Meta smartglasses - POLITICO</a></li>

</ul>
</details>

**标签**: `#augmented-reality`, `#privacy`, `#regulation`, `#hardware`

---

<a id="item-tech-news-3"></a>
### [OpenAI 为 ChatGPT 与 Codex 推出付费用户专属声音生成功能](https://deploymentsafety.openai.com/sound) ⭐️ 8.0/10

OpenAI 于 2026‑12‑24 向 ChatGPT 与 Codex 添加了文本到音频功能，仅对 Go 及以上付费计划用户开放。新训练的模型可根据文字描述生成音效、环境声、乐器和语音，但不支持编辑已有录音；生成前后各设一道安全审查，并在音频中嵌入 Google DeepMind 的 SynthID 水印，针对自残和性内容的综合拦截率分别为 96.3% 与 96.6%。

telegram · zaihuapd · 12月24日 04:16

**「背景」** 此前 OpenAI 已提供文本到语音（如 Whisper）和代码生成（Codex）服务，但缺乏通用的音效或环境声生成能力。本次推出的声音生成模型是首次面向开发者的多类别音频合成服务，并在安全审查和数字水印方面加入了专门设计。

**「影响」** Go 及以上付费用户现在可以在聊天或代码生成工作流中直接调用音频合成功能，需在应用中处理 OpenAI 的安全审查步骤并考虑 SynthID 水印对后续音频使用的合规要求。

**标签**: `#OpenAI`, `#Audio Generation`, `#Developer Tools`, `#AI Safety`

---

<a id="item-tech-news-4"></a>
### [Windows 11 将加入原生 NVMe 驱动，读取提升约 34%](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 8.0/10

微软计划在 Windows 11 中加入原生 NVMe 驱动，服务器 4 KB 读取测试中，开启驱动后每秒读取次数从约 1000 万提升至 1340 万，约提升 34%。该驱动通过跳过 SCSI 命令转换实现加速，预计将在 2027 年 1 月的预览版中提供，最迟 2 月。

telegram · zaihuapd · 12月25日 01:28

**「背景」** 原生 NVMe 驱动已在 Windows Server 2025 中推出，随后在 2026 年 8 月的 Future of Memory and Storage \(FMS\) 大会上，微软存储工程师 Greg Garbern 确认公司正将该驱动移植到消费版 Windows 11。相关报道包括 Videocardz、Yahoo Tech 和 Deal N Tech。

**「影响」** 在支持的预览版中，使用原生 NVMe 驱动的 Windows 11 将在 SSD 读取密集型工作负载下提供约 30%‑35% 的性能提升，开发者需在测试中验证兼容性并准备在正式版发布后更新系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://videocardz.com/newz/microsoft-confirms-native-nvme-driver-for-windows-11">Microsoft confirms Native NVMe driver for Windows 11</a></li>
<li><a href="https://tech.yahoo.com/computing/articles/microsoft-bring-native-nvme-driver-164348666.html">Microsoft to bring native NVMe driver to Windows 11 ...</a></li>
<li><a href="https://www.dealntech.com/windows-11-native-nvme-driver/">Windows 11 to Get Native NVMe SSD Driver | Deal N Tech</a></li>

</ul>
</details>

**标签**: `#Windows`, `#NVMe`, `#StoragePerformance`, `#Drivers`, `#OperatingSystems`

---

<a id="item-tech-news-5"></a>
### [Claude Code Projects 新增项目间消息功能](https://x.com/ClaudeDevs/status/2135828462955081861) ⭐️ 7.0/10

Claude Code Projects 现已支持在不同项目之间发送消息。每个项目保持独立上下文，用户可以指示 Claude 将信息发送至另一项目并将返回结果带回当前对话。此功能仅面向 Pro、Max 和 Ultra 订阅用户开放。

telegram · zaihuapd · 12月24日 09:31

**「背景」** Claude Code Projects 之前提供每个项目的独立代码上下文，用户需手动在项目间复制信息。新增的跨项目消息功能基于该独立上下文模型，实现自动化信息传递。

**「影响」** Pro、Max、Ultra 用户现在可以在多项目开发中直接通过 Claude 进行信息交互，省去手动复制粘贴步骤，从而提升跨项目协作效率。

**标签**: `#Claude`, `#AI assistants`, `#software development tools`, `#product updates`

---

<a id="item-tech-news-6"></a>
### [美国收紧对华芯片出口限制导致二手英伟达 AI GPU 积压](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

美国在国会通过新芯片管制法案后，进一步收紧对华 AI 芯片出口限制，导致大量二手英伟达 AI GPU 无法合法出口，出现供给冲击并在二手市场形成积压。

telegram · zaihuapd · 12月25日 02:17

**「背景说明」** 美国对高性能 AI 芯片的出口限制已在此前实施，此次通过的新法案进一步限制了向中国的销售，使得原本用于服务器的 Nvidia 加速卡在被转售时面临合规障碍。

**「可能影响」** 二手市场年交易额约 10 亿美元，机构投资者和养老基金持有的以这些 GPU 为抵押的数十亿美元债务面临潜在违约风险，转售商可能需要降低价格或持有库存更长时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.moonofalabama.org/2026/12/congress-restricts-chips-to-china-which-will-hit-back.html">Congress Restricts Chips To China – Which Will Hit Back – Moon of...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#export restrictions`, `#Nvidia GPUs`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [追觅融资失守，京东注资救助](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

追觅因地方政府承诺的 142 亿元资金受阻，导致原计划 2027 年在港 IPO 估值约 700 亿元的计划被搁置，京东随后注资救助。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅的扩张高度依赖其子公司 Sky Factory 关联的 29 只基金，其中 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业；2026 年 6 月地方基金审批收紧后，资金流入受阻，导致卫星、造车和航空业务相继关停。

**「影响」** 京东的注资直接帮助追觅及其所投资的 80 余家初创企业维持经营连续性。

**标签**: `#China`, `#State-owned capital`, `#Tech sector`, `#JD.com`, `#IPO`

---
{% endraw %}
