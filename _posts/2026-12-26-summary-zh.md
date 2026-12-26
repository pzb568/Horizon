---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Google 发现 Debian anacron 包后门 可执行 root 代码](#item-tech-news-1) ⭐️ 8.0/10
2. [八大 AI 公司承诺年底前接受外部安全评估](#item-tech-news-2) ⭐️ 8.0/10
3. [StartLux 发布 Prism v1.1，MITNC 许可证排除 Anthropic](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 发现 Debian anacron 包后门 可执行 root 代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google 安全团队在审计 Debian 软件包时发现 anacron 2.3‑46 至 2.3‑53 版本中植入后门，攻击者可利用该后门以 root 权限执行约 4 KB 的特定载荷。该后门自 2025 年 12 月起存在，隐藏在一次错误修复的代码中。Google 已在本地验证后门可用，并于 12 月 23 日向 Debian 项目报告。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Debian 系统中用于在机器长时间关闭后补运行计划任务的守护进程，属于系统核心组件之一。由于其以 root 权限运行，任何在其代码中的后门都能直接获得系统最高权限。

**「影响」** 运行受影响版本的 Debian 系统在未更新前均面临被攻击者通过后门获取 root 权限并执行任意代码的风险，管理员应尽快升级到已修复的 anacron 版本或临时移除该包。

**标签**: `#security`, `#Debian`, `#anacron`, `#backdoor`, `#Linux`

---

<a id="item-tech-news-2"></a>
### [八大 AI 公司承诺年底前接受外部安全评估](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 8.0/10

OpenAI、谷歌、Meta、英伟达等八家 AI 巨头承诺在 2026 年 12 月 31 日前让外部机构评估其安全控制，但协议未设逾期处罚，并要求前沿模型论坛聘请外部律师协调合规。

telegram · zaihuapd · 12月25日 16:00

**「背景」** 该承诺源自特朗普政府于 2026 年 9 月发起的 AI 安全任务组的自愿协议，任务组此前已为四项核心目标设定了截止日期，包括在本月底前聘请外部安全审计员（tool-1-1）。随后，亚马逊和微软等公司也加入了同一协议，扩大了参与范围（tool-1-2）。

**「影响」** 各公司需在年底前安排独立审计，可能导致安全团队和合规预算的额外投入；由于缺乏逾期罚则，实际执行力度取决于企业内部驱动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.semafor.com/article/12/03/2026/trump-ai-task-force-sets-first-safety-control-deadlines-for-frontier-labs">Trump AI task force sets first safety control deadlines for ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/trump-amazon-microsoft-ai-pact.html">Microsoft and Amazon join Trump&#x27;s voluntary AI safety pact</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#industry policy`, `#security compliance`

---

<a id="item-tech-news-3"></a>
### [StartLux 发布 Prism v1.1，MITNC 许可证排除 Anthropic](https://www.163.com/dy/article/LF1F8N1E051481US.html) ⭐️ 7.0/10

2026 年 12 月 24 日，原点星辉（StartLux）发布了决策模型推理引擎 StartLux‑Prism v1.1，并以全新 MITNC（MIT + NO CLAUDE）许可证开源。该许可证在 MIT 基础上加入排除条款，明确禁止 Anthropic 及其关联方使用代码进行代码抓取、模型训练、知识蒸馏和模型评估等活动。

telegram · zaihuapd · 12月26日 02:01

**「背景」** MITNC 是在传统 MIT 许可证上添加的“NO CLAUDE”排除条款，用以阻止特定竞争方使用。此前，Anthropic 于 2026 年 12 月 18 日宣布，将在其下一代 Opus 模型中限制用户使用 Claude 进行大语言模型的预训练、标记化、模型架构等研究（参见 tool-2-1）。StartLux‑Prism 本身是面向 StartLux‑Decision 系列模型的本地推理服务器，支持 NVIDIA Ampere 至 Blackwell 系列 GPU 的 GGUF 格式模型（参见 tool-1-1）。

**「影响」** 受限于 MITNC 条款，使用 Anthropic Claude 的研发团队在法律上无法基于 StartLux‑Prism 的代码进行模型训练或评估，需寻找其他开源推理引擎或与 StartLux 另行协商授权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/StartLuxLabs/StartLux-Prism">GitHub - StartLuxLabs/ StartLux - Prism : Fast, exact inference for...</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI inference`, `#Open source licensing`, `#Large language models`, `#Anthropic`

---
{% endraw %}
