---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

{% raw %}
> From 33 items, 5 important content pieces were selected

---

**Technology News**
1. [Linux now runs on M4 Macs with Vulkan 1.4 and Gravity Linux release; M5 chip launch announced](#item-tech-news-1) ⭐️ 8.0/10
2. [Azure multi-region storage outage persists over 8 hours](#item-tech-news-2) ⭐️ 8.0/10
3. [Doubao mobile assistant shuts down system‑level AI agent on Nubia M153 and NaviX Ultra](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI crowdsources failure cases to improve Astra model&\#x27;s common‑sense and intent understanding](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China to shift consumption tax on cars, motorcycles and luxury goods to retail from 2027](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux now runs on M4 Macs with Vulkan 1.4 and Gravity Linux release; M5 chip launch announced](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Linux support for Apple‑silicon M4 Macs has been added, bringing Vulkan 1.4 GPU API compatibility through the new Gravity Linux release. The release includes kernel and driver updates that enable modern graphics workloads on M4‑based MacBook models. In parallel, the project announced that the next‑generation M5 chip will be launched soon, promising further performance gains for open‑source development on Apple hardware.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Earlier Linux ports to Apple Silicon, such as Asahi Linux, enabled basic kernel support but did not provide a full Vulkan 1.4 GPU stack. Gravity Linux builds on that foundation by delivering an alpha release for all M4‑class Macs \(including the MacBook Neo\) with a Vulkan 1.4‑compatible driver and a Fedora‑based userland, enabling AAA‑level graphics on these devices.

**「Impact」** Developers can now run Linux with full Vulkan 1.4 acceleration on M4 Macs, allowing GPU‑intensive applications, AI training, and gaming to operate on Apple hardware without macOS constraints. The forthcoming M5 chip is expected to extend this capability to newer devices, prompting early testing and driver preparation by the open‑source community.

**「Community discussion」** Commenter amluto notes that Gravity Linux’s audio pipeline appears far superior to Asahi’s, citing a more capable inline DSP that processes output samples without the restrictive speaker‑safety monitor found in Asahi’s implementation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.neowin.net/news/gravity-linux-hits-alpha-on-all-m4-macs-with-vulkan-14-and-aaa-gaming/">Gravity Linux hits Alpha on all M4 Macs with Vulkan ... - Neowin</a></li>
<li><a href="https://itsfoss.com/news/gravity-linux-launch/">Distro With an Expiry Date? Gravity Linux is a New Distro for ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#AppleSilicon`, `#Vulkan`, `#OpenSource`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [Azure multi-region storage outage persists over 8 hours](https://m.sohu.com/a/1114383788_313745) ⭐️ 8.0/10

Microsoft reported that Azure storage infrastructure suffered a failure across multiple regions, making some storage resources unavailable and disrupting other cloud services that depend on them. The outage has lasted more than eight hours, and Microsoft said there is no evidence of a security attack; the cause is likely a recent software or configuration change that is still under investigation. Azure has halted regular deployment activities and initiated server recovery procedures, but a full restoration timeline has not been provided.

telegram · zaihuapd · Dec 14, 00:59

**「Background」** Azure Storage is a core Azure service that replicates data across multiple geographic regions to provide high availability and durability. Many other Azure services—such as Azure Functions, Azure SQL Database, and virtual machine disks—store their state or logs in Azure Storage, so a disruption of the storage infrastructure can cascade to those dependent services. The multi‑region design is intended to isolate failures, but a widespread issue affecting several regions can still render storage resources inaccessible.

**「Impact」** Developers and organizations that rely on Azure Storage may experience downtime for data access and related services, requiring them to monitor Azure status updates, postpone new deployments, and consider alternative storage or redundancy strategies until the issue is resolved.

<details><summary>References</summary>
<ul>
<li><a href="https://shiftdelete.net/en/azure-storage-outage-indigo-flights-cancelled">Azure Storage Outage Eases After 11 Hours; IndiGo... - ShiftDelete.Net</a></li>

</ul>
</details>

**Tags**: `#Azure`, `#CloudOutage`, `#Storage`, `#DevOps`

---

<a id="item-tech-news-3"></a>
### [Doubao mobile assistant shuts down system‑level AI agent on Nubia M153 and NaviX Ultra](https://o.doubao.com/NaviX-Ultra) ⭐️ 8.0/10

Doubao will disable its system‑level intelligent agent service at 22:00 tonight on the Nubia M153 and NaviX Ultra smartphones. The shutdown removes the core screen‑reading and simulated‑click functions, forcing users to rely on the regular Doubao app and its voice assistant instead. The announcement also notes a shift to Android‑system APIs that require each app to expose functionality, keeping accounts, data, and transactions within the original apps. No reason or refund policy was provided, only a referral to Nubia customer support.

telegram · zaihuapd · Dec 14, 06:22

**「System‑level AI agents on Android」** Doubao’s phone assistant previously ran a system‑level AI agent that could read the screen \(accessibility‑service style\) and simulate touch events, letting the assistant act across any app without the app’s involvement. This approach relied on Android’s accessibility APIs, which many major apps \(e.g., WeChat, Taobao, Alipay\) have blocked because it bypasses their own UI flows and ad placements, prompting Doubao to shift toward an app‑managed model where each app exposes its own integration points. The shutdown of the service on Nubia M153 and NaviX Ultra therefore reflects the broader tension between OS‑level automation and app‑level control.

**「Impact」** Android developers can no longer depend on Doubao’s system‑level automation for those devices, so they must implement their own integration using the new Android‑system interfaces, and users lose the convenience of automated screen interaction on the affected phones.

<details><summary>References</summary>
<ul>
<li><a href="https://phemex.com/news/article/doubao-phone-assistant-to-shut-down-systemlevel-agent-services-today-106514">Doubao Phone Assistant to Shut Down System-Level Agent ...</a></li>

</ul>
</details>

**Tags**: `#AI assistants`, `#mobile automation`, `#Android integration`

---

<a id="item-tech-news-4"></a>
### [OpenAI crowdsources failure cases to improve Astra model&\#x27;s common‑sense and intent understanding](https://x.com/ericmitchellai/status/2132165892125638881) ⭐️ 7.0/10

OpenAI announced that its research team, led by Eric Mitchell, is publicly collecting examples where the Astra model fails at common‑sense reasoning or user‑intent comprehension. Users are asked to submit screenshots, feedback IDs, or conversation links—preferably with reproducible prompts—so the team can refine future GPT models toward surpassing human performance in these areas.

telegram · zaihuapd · Dec 14, 08:24

**「Prerequisite concept」** GPT‑style language models, including OpenAI’s Astra series, rely on large‑scale pre‑training followed by fine‑tuning with human feedback to improve their ability to reason about everyday facts and to infer user intent. OpenAI has previously gathered user‑generated feedback—such as the ChatGPT “Help us improve” prompts—to identify and correct systematic errors, a practice that underpins ongoing efforts to enhance model safety and performance.

**「Impact」** Developers and users can now contribute real‑world failure data, which OpenAI plans to use to train and fine‑tune upcoming GPT releases, potentially resulting in models with stronger common‑sense and intent understanding for downstream applications.

**Tags**: `#OpenAI`, `#GPT`, `#AI alignment`, `#Model evaluation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to shift consumption tax on cars, motorcycles and luxury goods to retail from 2027](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 7.0/10

China&\#x27;s finance, customs and tax authorities said that from Jan 1 2027 consumption tax on passenger cars, motorcycles, yachts and luxury jewelry will be collected at the retail stage rather than at production or import, and consumers will no longer need to file tax returns.

telegram · zaihuapd · Dec 14, 09:34

**「Background」** Previously, China&\#x27;s consumption tax on cars, motorcycles, yachts and luxury jewelry was collected at the production or import stage.

**「Consumer impact」** Consumers buying cars, motorcycles, yachts or luxury jewelry will now pay the consumption tax at the point of sale, which may raise retail prices and affect demand.

**Tags**: `#Chinese tax policy`, `#automotive industry`, `#consumption tax`, `#fiscal policy`, `#consumer goods`

---
{% endraw %}
