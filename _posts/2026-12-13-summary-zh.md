---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

{% raw %}
> 从 25 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [印度拟自 2027 年起要求 WhatsApp 等绑定 SIM 后才能注册新账号](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft Edge 简化 PWA 安装流程](#item-tech-news-2) ⭐️ 7.0/10
3. [HarmonyOS PC 限制性侧载需 DeveloperID 签名](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [印度拟自 2027 年起要求 WhatsApp 等绑定 SIM 后才能注册新账号](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 8.0/10

印度政府在 12 月 12 日宣布，计划自 2027 年 1 月 1 日起，要求 WhatsApp 等即时通讯应用的用户在注册新账号时必须先将账号绑定到手机 SIM 卡。该提案是对 12 月 10 日通知的补充，后者已取消在 SIM 卡被取出后强制停止应用运行的要求。此规则目前仍为拟议阶段，尚未正式立法。

telegram · zaihuapd · 12月13日 03:36

**「背景」** 在印度，移动即时通讯应用过去并未强制用户在注册时绑定手机 SIM 卡，且此前的监管要求应用在 SIM 卡被拔出后必须停止运行，这一规定在 12 月 10 日被放宽。了解这一先前的宽松政策以及对现有用户的要求收紧，有助于理解政府为何在 2027 年 1 月 1 日起提出新的 SIM 卡绑定注册新账号的提案。

**「影响」** 若规则生效，应用开发者需在注册流程中加入 SIM 卡验证，且没有 SIM 卡的用户将无法创建新账号，这将改变用户的注册体验并增加对移动运营商信息的依赖。

**标签**: `#Regulation`, `#Messaging Apps`, `#Privacy`, `#India`, `#Mobile Security`

---

<a id="item-tech-news-2"></a>
### [Microsoft Edge 简化 PWA 安装流程](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft Edge 在最新版本中推出了更简化的渐进式网页应用（PWA）安装机制，降低了用户和开发者的操作步骤。该功能通过浏览器内置的 UI 改进，使得在 Edge 中直接触发 PWA 安装变得更直观。此更新随同 2026 年 12 月的 Edge 发行版一起向所有平台推送。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**「背景」** 渐进式网络应用（PWA）是一种使用标准 Web 技术构建、可在浏览器中直接访问并可通过系统安装为独立图标的应用。此前在 Microsoft Edge 中，用户只能通过地址栏出现的 “App available” 图标或页面底部的安装提示手动触发安装。Edge 最近引入的 Web Install API 允许站点在页面内部直接放置安装按钮，从而简化了安装流程。

**「影响」** 开发者现在可以更容易地在 Edge 中引导用户安装 PWA，可能提升 PWA 的使用率；建议检查站点的 Web App Manifest 和 Service Worker 是否符合 Edge 的新安装条件，以确保顺利触发。

**「社区讨论」** 一位评论者指出，博客中链接的示例项目并未实际实现所述的简化安装功能，暗示该示例可能已过时或被移除。

<details><summary>参考链接</summary>
<ul>
<li>Use Progressive Web Apps (PWAs) in Microsoft Edge - Microsoft Edge Developer documentation | Microsoft Learn</li>
<li>Making the web a better place to discover and install apps - Microsoft Edge Blog</li>

</ul>
</details>

**标签**: `#PWA`, `#Web Development`, `#Browser APIs`, `#Microsoft Edge`

---

<a id="item-tech-news-3"></a>
### [HarmonyOS PC 限制性侧载需 DeveloperID 签名](http://7.0.0.130/) ⭐️ 7.0/10

华为在 HarmonyOS 7.0.0.130 SP9 及以上版本的 PC 系统中，开放了本地 .app 包的侧载功能。用户需在系统设置「隐私和安全 &gt; 高级」打开「允许来自非应用市场的应用」后才能安装。该功能仅对持有华为开发者联盟认证的 DeveloperID 证书的应用开放，证书仍处于受限开放阶段，开发者需通过 HarmonyOS 开发者中心邮箱申请。

telegram · zaihuapd · 12月13日 09:10

**「背景」** 此前 HarmonyOS PC 只能通过华为应用市场（AppGallery）获取和安装软件，系统不支持直接安装本地应用包。

**「影响」** 开发者现在可以在符合条件的 PC 设备上以侧载方式分发应用，但必须先获取受限的 DeveloperID 证书并让用户手动开启安全设置，否则仍只能通过官方应用市场进行分发。

**标签**: `#HarmonyOS`, `#PC development`, `#DeveloperID`, `#sideloading`, `#Huawei`

---
{% endraw %}
