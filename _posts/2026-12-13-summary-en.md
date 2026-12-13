---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

{% raw %}
> From 25 items, 3 important content pieces were selected

---

**Technology News**
1. [India to Require SIM‑Card Binding for New WhatsApp Accounts from Jan 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft Edge simplifies PWA installation](#item-tech-news-2) ⭐️ 7.0/10
3. [Huawei Enables Limited Sideloading for HarmonyOS PC Apps with DeveloperID Signing](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [India to Require SIM‑Card Binding for New WhatsApp Accounts from Jan 2027](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 8.0/10

India&\#x27;s government announced that starting 1 January 2027, new accounts on WhatsApp and other instant‑messaging apps will only be allowed after the user binds the account to a mobile SIM card. The rule applies to all new registrations and tightens the earlier guidance that stopped requiring apps to cease operation when a SIM is removed. Existing users will also face stricter verification under the proposal. The policy is a regulatory measure aimed at improving mobile security and reducing anonymous messaging.

telegram · zaihuapd · Dec 13, 03:36

**「Regulatory context」** India previously mandated that messaging apps cease operation when the device’s SIM card was removed, a rule that the government softened on Dec 10, 2026, allowing apps to keep running after SIM removal. The new proposal builds on that framework by moving from a voluntary phone‑number verification model—used by apps like WhatsApp—to a compulsory SIM‑card binding for any new account registration starting Jan 1 2027.

**「Impact」** App developers will need to add SIM‑binding checks to their registration flows, and users without a SIM will be unable to create new accounts, potentially increasing onboarding friction and requiring compliance updates before the deadline.

**Tags**: `#Regulation`, `#Messaging Apps`, `#Privacy`, `#India`, `#Mobile Security`

---

<a id="item-tech-news-2"></a>
### [Microsoft Edge simplifies PWA installation](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft Edge announced a new, streamlined method for installing Progressive Web Apps \(PWAs\), reducing the steps required for users and developers to add web apps to their devices. The change is delivered via an updated installation UI in the browser, but the blog post does not specify a version number or rollout schedule.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**「Background」** Progressive Web Apps \(PWAs\) are web applications that can be installed to run offline and appear like native apps. In Microsoft Edge, installing a PWA previously required users to click the “App available” icon in the address bar or use the browser’s install prompt, as documented in Edge’s installation guide. The new Web Install API now lets sites embed an install button directly in their UI, streamlining the process for developers and users.

**「Impact」** Web developers can now rely on a more straightforward installation flow, potentially increasing PWA adoption because users encounter fewer friction points when adding apps from Edge.

**「Community Discussion」** Commenters noted that the linked open‑source demo does not actually implement the advertised install feature, and expressed skepticism that competing browsers like Safari will adopt a similar mechanism.

<details><summary>References</summary>
<ul>
<li>Use Progressive Web Apps (PWAs) in Microsoft Edge - Microsoft Edge Developer documentation | Microsoft Learn</li>
<li>Making the web a better place to discover and install apps - Microsoft Edge Blog</li>

</ul>
</details>

**Tags**: `#PWA`, `#Web Development`, `#Browser APIs`, `#Microsoft Edge`

---

<a id="item-tech-news-3"></a>
### [Huawei Enables Limited Sideloading for HarmonyOS PC Apps with DeveloperID Signing](http://7.0.0.130/) ⭐️ 7.0/10

Huawei has opened a limited sideloading capability for HarmonyOS PC, allowing users running HarmonyOS 7.0.0.130 SP9 or later \(with the latest AppGallery\) to install local .app packages. The feature is enabled in Settings → Privacy and Security → Advanced by turning on “Allow apps from non‑AppGallery sources”. Only applications signed with a DeveloperID certificate issued to developers certified by the Huawei Developer Alliance can be installed, and the DeveloperID program remains in a restricted rollout phase.

telegram · zaihuapd · Dec 13, 09:10

**「Background」** Previously, HarmonyOS PC only permitted app installation through Huawei’s AppGallery, and any form of manual .app installation was blocked for security reasons. The new sideloading option introduces a controlled alternative distribution path, similar to side‑loading mechanisms on other desktop operating systems, but gated by Huawei’s DeveloperID certification.

**「Impact」** Developers can now distribute HarmonyOS PC applications outside the AppGallery by obtaining a DeveloperID certificate, expanding testing and niche deployment scenarios. End users must upgrade to the specified OS version and enable the privacy setting before they can install such signed apps.

**Tags**: `#HarmonyOS`, `#PC development`, `#DeveloperID`, `#sideloading`, `#Huawei`

---
{% endraw %}
