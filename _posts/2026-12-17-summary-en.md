---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

{% raw %}
> From 40 items, 2 important content pieces were selected

---

**Technology News**
1. [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](#item-tech-news-1) ⭐️ 8.0/10
2. [Google launches Gemini Live 1 and Gemini Live Duplex 1 with real‑time voice API](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 8.0/10

Redis disclosed that attackers accessed its development systems and exfiltrated approximately 8.4 MB of backup data covering 26 customer databases. The stolen data consisted of backup files, not live production data, and the breach was announced on December 16, 2026. Redis noted that the incident underscores the need for stronger security controls around backup storage and access credentials.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Prerequisite context」** Redis is an in‑memory key‑value store that also offers a managed cloud service where customers can purchase entry‑level databases and receive periodic backups that are accessible via API access keys. The breach involved a compromised access key that allowed an attacker to download 8.4 MB of backup data from 26 such databases hosted by Redis‑managed storage.

**「Impact」** Customers using Redis services should immediately audit and rotate any access credentials, enable encryption-at-rest for backups, and review permission scopes to limit bulk data extraction. These steps address the specific risk demonstrated by the backup‑data exfiltration.

**「Community Discussion」** koolba argued that the breach highlights a need for more granular, time‑limited access tokens to prevent large‑scale data downloads, while other commenters praised Redis’s transparency and suggested self‑hosting as an alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**Tags**: `#security`, `#databases`, `#redis`, `#cloud`

---

<a id="item-tech-news-2"></a>
### [Google launches Gemini Live 1 and Gemini Live Duplex 1 with real‑time voice API](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1, two new Gemini models that support real‑time, bidirectional voice interaction. The models are available now through Google AI Studio and the Gemini API, and developers can access them via the new Live Interactions API, which uses WebRTC/WebSocket and async tool calling with Google Search grounding. Gemini Live 1 targets production voice agents, while Gemini Live Duplex 1 adds duplex \(simultaneous listening and speaking\) capabilities for more natural conversations.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Prior Gemini audio models and full‑duplex concept」** Google’s Gemini series previously offered turn‑based audio interaction, most recently with Gemini 4 Live announced on December 2, 2026, which processed speech in discrete turns. The new Gemini Live 1 and Gemini Live Duplex 1 extend this line by adding real‑time, low‑latency processing that can handle continuous streams of audio \(and video\) while speaking, enabling overlap, barge‑in, and active‑listening cues—a capability known as full‑duplex interaction.

**「Impact」** Developers can now embed live, low‑latency voice assistants directly into apps or web services, but early user reports indicate occasional audio lag that may require UI or network tuning before production deployment.

**「Community discussion」** A user reported that during a short test of Gemini Live Duplex 1 the transcript stayed ahead of the audio, causing a noticeable lag between what was displayed and what was heard, suggesting a possible UI or streaming issue in AI Studio.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/16/gemini-live-duplex-1/">Google launches ‘Gemini Live 1’ just 14 days after last audio ...</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#Google AI`, `#real-time voice`, `#API`, `#Gemini`, `#AI Studio`

---
{% endraw %}
