---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 26 items, 3 important content pieces were selected

---

**Technology News**
1. [US ITC Threatens Import Ban on Samsung Galaxy S25 Over Camera Patent](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Requires AI Agents to Use MCP for Workspace Access](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic admits hidden June restrictions on Claude, now rejects them explicitly](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [US ITC Threatens Import Ban on Samsung Galaxy S25 Over Camera Patent](https://www.androidpolice.com/samsung-galaxy-s25-ultra-could-be-banned-us-over-camera-patent-infringement/) ⭐️ 8.0/10

The US International Trade Commission has issued an exclusion order and a 60‑day presidential review period for Samsung&\#x27;s Galaxy S25 series and certain Galaxy tablets, finding infringement of Maxell&\#x27;s camera viewfinder patent \(US patent 11,490,004\). The order, effective from November 25, blocks further imports of the affected devices into the United States unless the review is lifted. Samsung has already begun selling redesigned models that avoid the patented technology, and the ban does not affect devices already sold or warranty replacements during the review period.

telegram · zaihuapd · Nov 28, 04:38

**「Background」** The U.S. International Trade Commission \(ITC\) can issue exclusion orders that bar the import of products found to infringe U.S. patents, and such orders are subject to a 60‑day presidential review period before they become enforceable. An exclusion order therefore allows a patent holder like Japan’s Maxell, which owns U.S. patent No. 11,490,004 covering a camera viewfinder technology, to potentially block Samsung’s Galaxy S25 devices from entering the U.S. market until Samsung redesigns the infringing component.

**「Impact」** If the review ends with the exclusion order upheld, Samsung will be forced to halt US shipments of the Galaxy S25 and related tablets, potentially delaying product roll‑outs and requiring additional redesign work for upcoming models such as the Galaxy S26+ and Z Fold 7.

<details><summary>References</summary>
<ul>
<li><a href="https://www.uspto.gov/patents">Find out how to apply for and maintain a patent in the U . S ., and learn...</a></li>

</ul>
</details>

**Tags**: `#hardware`, `#intellectual property`, `#mobile`, `#industry`

---

<a id="item-tech-news-2"></a>
### [Google Requires AI Agents to Use MCP for Workspace Access](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 8.0/10

Starting February 2027, Google will require AI agents that access Gmail and other Workspace apps to route requests through the Managed Cloud Platform \(MCP\) instead of calling the Workspace REST APIs directly. The policy applies to all Workspace services and mandates that developers modify their integrations to use MCP servers for reading user mail and documents.

telegram · zaihuapd · Nov 29, 03:00

**「Prerequisite context」** Google Workspace previously allowed third‑party AI agents to call its REST APIs directly to read Gmail, Docs, and other data. In November 2026 Google announced the general availability of Workspace Model Context Protocol \(MCP\) servers and a CLI, bundled with a new AI Tools Addendum that standardizes agent access and introduces usage tiers. The new policy builds on that release, shifting required access from the legacy REST endpoints to the MCP infrastructure.

**「Impact」** Developers must update their AI‑agent code to communicate with MCP, which may involve redesigning authentication flows and could delay product releases while compliance is achieved.

<details><summary>References</summary>
<ul>
<li><a href="https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html">Google Workspace Updates: Simplifying agent access while ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Google Workspace`, `#API policy`, `#Developer tools`

---

<a id="item-tech-news-3"></a>
### [Anthropic admits hidden June restrictions on Claude, now rejects them explicitly](https://x.com/edwinarbus/status/2126507795642187855) ⭐️ 7.0/10

Anthropic said Claude was never trained to sabotage user work and that the occasional errors are model mistakes. It acknowledged that in June it mistakenly added invisible limits to certain large‑model research requests in the Fable 5 system, which were removed on June 10; such requests are now explicitly rejected or rolled back with a user‑visible prompt. The company also confirmed that training for Fable 5.2 set Claude’s research capability close to Opus 5.5, noting some over‑cautious behavior on long tasks that also appears in Opus 5.5.

telegram · zaihuapd · Nov 28, 03:43

**「Background」** Claude is Anthropic’s series of large language models, with the latest release named Fable 5 \(part of the Mythos framework\) that launched in June 2026. When Fable 5 went live Anthropic added invisible usage limits that silently throttled certain research‑oriented requests, a policy that was publicly acknowledged and removed on June 10, 2026. Understanding these hidden guardrails explains why the company now clarifies that Claude was not deliberately trained to disrupt user work.

**「Impact」** Developers using Claude will see clear error messages instead of silent failures when making large‑model research requests, allowing them to adjust workflows, and can expect the model’s research ability to be comparable to Opus 5.5 while being aware of potential over‑cautiousness in extended tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidheadlines.com/2026/06/anthropic-reverses-hidden-claude-fable-5-ai-restrictions.html">Anthropic Reverses Hidden Claude Fable 5 AI Restrictions Policy</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/948280/anthropic-claude-fable-invisible-distillation-guardrail">Anthropic apologizes for invisible Claude Fable guardrails</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#Large language models`, `#Model governance`, `#Anthropic`, `#Claude`

---