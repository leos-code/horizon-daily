---
layout: default
title: "每日速递 · 2026-12-30"
date: 2026-12-30
lang: "zh"
permalink: /2026-12-30/
---

{% raw %}
> 从 64 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [谷歌披露测试环境代码外泄](#item-tech-news-1) ⭐️ 8.0/10<span class="en-title" lang="en">Unauthorized exfiltration from a testing environment</span>
2. [ConfusedTCP：Linux 默认配置远程内核内存破坏](#item-tech-news-2) ⭐️ 8.0/10<span class="en-title" lang="en">ConfusedTCP: Linux remote kernel memory corruption on default configuration</span>
3. [Cetus：MoE 多租户部署能效研究](#item-tech-news-3) ⭐️ 8.0/10<span class="en-title" lang="en">Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources</span>
4. [Aevum：LLM 推理的确定性回放验证](#item-tech-news-4) ⭐️ 8.0/10<span class="en-title" lang="en">Aevum: Accurate and Scalable Verification of LLM Inference via Deterministic Replay</span>
5. [RelShield：面向关系数据的最宽松护盾](#item-tech-news-5) ⭐️ 8.0/10<span class="en-title" lang="en">RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data</span>
6. [Decepticon 登上 GitHub 热榜](#item-tech-news-6) ⭐️ 7.0/10<span class="en-title" lang="en">BitterSecurity/Decepticon on GitHub Trending</span>
7. [agent-wechat 登上 GitHub 热榜](#item-tech-news-7) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat on GitHub Trending</span>
8. [raea：TypeScript 渲染引擎](#item-tech-news-8) ⭐️ 7.0/10<span class="en-title" lang="en">shinyobjectz/raea, a TypeScript rendering engine</span>
9. [RAGFlow 登上 GitHub 热榜](#item-tech-news-9) ⭐️ 7.0/10<span class="en-title" lang="en">infiniflow/ragflow on GitHub Trending</span>

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌披露测试环境代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10<span class="en-title" lang="en">Unauthorized exfiltration from a testing environment</span>

谷歌披露，12 月 24 日至 25 日，其一个独立的云端测试环境遭到未授权访问，攻击者利用与员工凭证相关的漏洞，获取了两款广泛可用的 Gemini 模型版本代码的副本：Gemini 4 Hydrogen 和 Gemini 4 Carbon。谷歌称安全团队已阻止攻击者继续访问，并表示目前没有迹象显示其他模型或用户数据被访问。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 这起事件发生在一个“独立的云端测试环境”中，谷歌将其描述为用于托管 Gemini 模型的测试系统，而不是面向用户的生产环境。谷歌是在 12 月 29 日公开披露此事的，相关报道也提到公司向美国证券交易委员会提交了 8-K 文件。

**「影响」** 对使用或研究 Gemini 相关系统的开发者和竞争对手来说，这意味着被泄露的是模型代码而非用户数据；因此，后续需要关注这些代码是否会被用于逆向分析、复现或进一步攻击相关基础设施。谷歌同时表示，当前没有证据表明其他模型或用户数据受到影响。

**「社区讨论」** 评论区最集中的疑问是事件披露的边界：有人认为“没有用户数据泄露”是积极信号，但也有人指出，博客里先说拿到了“两款模型的代码”，后面又说“没有迹象表明访问了其他模型”，因此很难判断实际被拿走的到底是什么。另一些评论则把焦点放在谷歌为何公开披露，以及这是否反映出更广泛的模型安全与行业竞争问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI models</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#data exfiltration`, `#model code`, `#Google`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10<span class="en-title" lang="en">ConfusedTCP: Linux remote kernel memory corruption on default configuration</span>

一份针对 Linux 内核的安全披露称，名为 ConfusedTCP 的漏洞在默认配置下可触发远程内核内存破坏。公开材料指出，这个问题会让内核跟随一个错误指针并修改每 CPU 统计计数器，后果可能是内核崩溃，甚至远程代码执行。该披露目前是漏洞报告与修复讨论，不是已独立验证的利用结果。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 公开检索到的技术说明称，这个远程内存破坏路径自 Linux v3.6（2012-09-30）起就已存在。它与 TCP/IPv6 相关的内核路径有关，因此在默认配置下也可能影响到启用相关网络栈的系统。

**「社区讨论」** 评论区主要集中在缓解和披露时机上。有人指出邮件列表归档里的 iptables 命令被混淆了，给出了更正后的命令；也有人质疑这类漏洞为何会在补丁之后才公开，并讨论了 IPv6 相关设计是否本身就增加了复杂度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#systems-programming`, `#networking`

---

<a id="item-tech-news-3"></a>
### [Cetus：MoE 多租户部署能效研究](https://arxiv.org/abs/2612.45601) ⭐️ 8.0/10<span class="en-title" lang="en">Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources</span>

这篇 arXiv 论文提出并评估了 Cetus，用于分析在资源受限的异构工作站上进行多租户 MoE 大模型部署时的能效与延迟权衡。作者覆盖了 10 个 MoE 模型和 1 个稠密模型、580 种部署场景，发现延迟最优配置可能带来更高能耗，而分别为每个租户独立优化配置也可能降低系统整体效率。论文还报告，在 36% 的以省电为目标的多租户场景中，GPU 共享可将最优功耗至少降低 5%。

rss · arXiv cs.AI · 12月30日 05:00

**「背景」** MoE（Mixture-of-Experts）模型会把计算和显存压力分散到不同专家上，因此在 GPU 和 CPU 之间做灵活放置时，部署空间比传统稠密模型更大。对于同时服务多个租户的 LLM 系统来说，如何在有限硬件上兼顾各租户的延迟要求与整体能耗，正是这类研究要解决的核心问题。

**「影响」** 对做多租户 LLM 推理部署的系统工程师来说，这项工作给出的直接启示是：不能只按单租户延迟或单点配置来选部署方案，否则可能牺牲系统级能效。论文还表明，在仅知道硬件和模型规格时，基于这些信息的代理方法已经能在 50%–63% 的 494 个省电场景中找到接近参考最优功耗（5% 以内）的部署，而选择性地额外剖析 4 个配置可把这一比例提高到 70%。

**标签**: `#LLM serving`, `#Mixture-of-Experts`, `#energy efficiency`, `#systems research`

---

<a id="item-tech-news-4"></a>
### [Aevum：LLM 推理的确定性回放验证](https://arxiv.org/abs/2612.45611) ⭐️ 8.0/10<span class="en-title" lang="en">Aevum: Accurate and Scalable Verification of LLM Inference via Deterministic Replay</span>

这篇 arXiv 论文提出了 Aevum，一个用于验证大语言模型推理完整性的确定性回放框架。作者称它通过单次 prefill 代替逐 token 重新执行，并在需要的边界状态上选择性回放计算区域，从而降低重算成本；论文还声称其共享运行时可协调不同验证策略，并保持静态 CUDA Graph 执行。摘要给出的实验结果显示，Aevum 在验证吞吐量上相较现有基于重计算的验证方法可获得约 10 倍加速。

rss · arXiv cs.AI · 12月30日 05:00

**「背景」** 论文针对的是云平台托管和提供 LLM 推理时的一个现实问题：服务方可能在推理过程中偏离客户端指定的设置，但仍返回看似正确的结果。作者指出，现有基于证明和基于重计算的验证方法分别受限于证明生成成本和回放开销，因此难以实现广覆盖、低成本的审计。

**标签**: `#LLM inference`, `#verification`, `#AI infrastructure`, `#cloud computing`, `#systems security`

---

<a id="item-tech-news-5"></a>
### [RelShield：面向关系数据的最宽松护盾](https://arxiv.org/abs/2612.45692) ⭐️ 8.0/10<span class="en-title" lang="en">RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data</span>

这篇论文提出了 RelShield，一个面向使用工具的语言代理的形式化“护盾”框架，直接从底层关系型应用状态上的一阶安全要求、工具规格、合法初始状态和不可控环境动作中综合出限制。作者给出最大宽松护盾的安全博弈不动点刻画，并证明在这种关系型设定下护盾综合是不可判定的；同时，他们还提出了一个通用的、符号化且正确的综合流程。论文还报告了在三个已建立的工具型代理基准构造的关系实例上的实现结果：在固定预算下，RelShield 为 97.6% 的实例综合出了最大宽松护盾。

rss · arXiv cs.AI · 12月30日 05:00

**「背景」** 工具型语言代理可以自动化业务流程，但它们仍需要在修改数据时满足持续性的安全约束。此前常见的护栏通常只在简化后的状态视图上执行，这可能遗漏关系信息，从而要么放过不安全调用，要么误拦截本可安全执行的调用。

**「影响」** 对构建或部署工具型代理的开发者来说，这项工作提供了一个直接针对底层关系状态的护盾综合方法，并且在某些可判定的实例类上还能给出“无需额外限制”的证明；这意味着实现者可以据此检查现有环境是否已经足以保证合规，而不必一律依赖更保守的拦截策略。

**标签**: `#AI agents`, `#formal methods`, `#agent safety`, `#relational data`

---

<a id="item-tech-news-6"></a>
### [Decepticon 登上 GitHub 热榜](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10<span class="en-title" lang="en">BitterSecurity/Decepticon on GitHub Trending</span>

BitterSecurity/Decepticon 是一个用 Python 编写的“Autonomous Hacking Agent for Red Team”项目，出现在 GitHub 每日趋势榜上。源信息显示它目前有 31,119 个星标，且当天新增 2,508 个星标，说明它正在获得快速关注。这里能确认的是项目热度和定位；源材料没有提供独立验证的技术评测或更细的功能细节。

github · BitterSecurity · 12月30日 09:53

**「背景」** 该仓库的公开描述将其定位为面向红队的自主攻击代理，相关外部页面还提到它以“operator-approved target”和“rules of engagement”为前提，并可选用 Plan 模式先规划再执行。由于当前来源只给出仓库简介和热度数据，这些工作流细节应视为项目方或第三方页面的说明，而不是已被独立验证的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://repowise.dev/repo/bittersecurity/decepticon">bittersecurity / decepticon on GitHub : install &amp; code quality</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#red teaming`, `#AI agents`, `#open source`

---

<a id="item-tech-news-7"></a>
### [agent-wechat 登上 GitHub 热榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat on GitHub Trending</span>

thisnick/agent-wechat 是一个用 Rust 编写的开源微信客户端替代方案，面向桌面端、CLI、HTTP API 和 AI agent 场景。根据 GitHub trending 日榜，它当前有 5,655 个星标，且当天新增 1,877 个星标，说明该项目正在快速获得关注。来源信息只表明它在热榜上升温，并未提供新的版本发布或功能变更细节。

github · thisnick · 12月30日 09:53

**「背景」** 项目主页介绍称，它可以让用户在服务器上运行微信账号，不必打开微信客户端，并支持从命令行读取聊天、发送消息和文件，也可以通过 HTTP API 接入自定义集成。外部页面还展示了桌面客户端界面，说明它不仅是命令行工具，也包含可视化使用方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent - wechat | agent - wechat</a></li>

</ul>
</details>

**标签**: `#open source`, `#Rust`, `#AI agents`, `#desktop software`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [raea：TypeScript 渲染引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10<span class="en-title" lang="en">shinyobjectz/raea, a TypeScript rendering engine</span>

shinyobjectz/raea 是一个开源 TypeScript 引擎，主打让 AI 直接生成视频、动效、3D 内容和游戏。仓库描述称它基于 Solid 和 Three.js，并在用户自己的 GPU 上渲染，支持 macOS、Linux 和 Windows。当前 GitHub 页面显示该仓库总星标为 8,557，今日新增 295 颗星，但源材料没有提供版本号、发布说明或独立性能结果。

github · shinyobjectz · 12月30日 09:53

**「背景」** 这类项目通常把“AI 生成内容”与本地图形渲染管线结合起来，重点在于把自然语言或代理式指令转成可执行的视觉场景。相比只做云端生成的工具，raea 强调跨平台桌面端和本地 GPU 渲染，这使它更接近图形引擎而不只是内容生成接口。

**标签**: `#open source`, `#TypeScript`, `#3D graphics`, `#AI tooling`

---

<a id="item-tech-news-9"></a>
### [RAGFlow 登上 GitHub 热榜](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10<span class="en-title" lang="en">infiniflow/ragflow on GitHub Trending</span>

RAGFlow（infiniflow/ragflow）今天出现在 GitHub 日榜，仓库总星标达到 96,956，单日新增 280 颗星。项目描述将其定位为“agent-native database”，即从 RAG 引擎演进而来的上下文基础设施；当前可见信息只说明热度上升，并未提供新的版本发布或性能结果。

github · infiniflow · 12月30日 09:53

**「背景」** RAGFlow 是一个面向检索增强生成（RAG）和 agent 场景的开源基础设施项目，仓库描述强调它已经从传统 RAG 引擎扩展为上下文基础设施。与近期其他上榜项目一样，这类 GitHub 热榜信息主要反映社区关注度，而不是独立验证的技术突破或正式发布。

**标签**: `#retrieval-augmented generation`, `#open source`, `#AI infrastructure`, `#Go`

---



<details class="omitted"><summary>未入选资讯（54 条）</summary><ol><li><a href="https://arxiv.org/abs/2612.45484" rel="nofollow noopener noreferrer" title="How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System">LLM 可路由多少个智能体？生产级多智能体路由系统中的准确率、延迟与成本</a>LLM 可路由多少个智能体？生产级多智能体路由系统中的准确率、延迟与成本<span class="en-title" lang="en">How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45506" rel="nofollow noopener noreferrer" title="The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents">标签不等于真相：重新思考企业智能体的 LLM 评审如何评估</a>标签不等于真相：重新思考企业智能体的 LLM 评审如何评估<span class="en-title" lang="en">The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45519" rel="nofollow noopener noreferrer" title="ScattSBDD: Multi-Scale Graph Scattering-Enhanced Diffusion for Structure-Based Drug Design">ScattSBDD：用于基于结构的药物设计的多尺度图散射增强扩散</a>ScattSBDD：用于基于结构的药物设计的多尺度图散射增强扩散<span class="en-title" lang="en">ScattSBDD: Multi-Scale Graph Scattering-Enhanced Diffusion for Structure-Based Drug Design</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45556" rel="nofollow noopener noreferrer" title="ORPilot 0.2: Improving Modeling Reliability through Solution Validation and Retrieval Augmented Generation for Intermediate Representation">ORPilot 0.2：通过解验证与检索增强生成提升中间表示建模可靠性</a>ORPilot 0.2：通过解验证与检索增强生成提升中间表示建模可靠性<span class="en-title" lang="en">ORPilot 0.2: Improving Modeling Reliability through Solution Validation and Retrieval Augmented Generation for Intermediate Representation</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45560" rel="nofollow noopener noreferrer" title="From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation">从提示到影响：带可信度门控估计的多智能体因果分析系统</a>从提示到影响：带可信度门控估计的多智能体因果分析系统<span class="en-title" lang="en">From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45685" rel="nofollow noopener noreferrer" title="The Value of Adaptive Follow-Up in Learning from Selectively Verified Labels">自适应跟进在从选择性验证标签中学习中的价值</a>自适应跟进在从选择性验证标签中学习中的价值<span class="en-title" lang="en">The Value of Adaptive Follow-Up in Learning from Selectively Verified Labels</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45710" rel="nofollow noopener noreferrer" title="Is AI for Humanity or Humanity for AI? A Multidimensional Framework for Assessing Human Benefits, Resource Costs, and Societal Risks">AI 是为了人类，还是人类为了 AI？评估人类收益、资源成本与社会风险的多维框架</a>AI 是为了人类，还是人类为了 AI？评估人类收益、资源成本与社会风险的多维框架<span class="en-title" lang="en">Is AI for Humanity or Humanity for AI? A Multidimensional Framework for Assessing Human Benefits, Resource Costs, and Societal Risks</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/Panniantong/Agent-Reach" rel="nofollow noopener noreferrer" title="Panniantong/Agent-Reach">Agent-Reach：让你的 AI 智能体看见整个互联网</a>Agent-Reach：让你的 AI 智能体看见整个互联网<span class="en-title" lang="en">Agent-Reach: Let Your AI Agent See the Entire Internet</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/pbakaus/impeccable" rel="nofollow noopener noreferrer" title="pbakaus/impeccable">impeccable：面向编码智能体的设计词汇</a>impeccable：面向编码智能体的设计词汇<span class="en-title" lang="en">impeccable: A design vocabulary for coding agents</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://trinkle23897.github.io/beating-neural-nets/" rel="nofollow noopener noreferrer" title="Beating Neural Nets with Code">用代码击败神经网络</a>用代码击败神经网络<span class="en-title" lang="en">Beating Neural Nets with Code</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://380kv.eu/" rel="nofollow noopener noreferrer" title="Europe&#x27;s Electricity, Live">欧洲电力，实时</a>欧洲电力，实时<span class="en-title" lang="en">Europe&#x27;s Electricity, Live</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/simeronAI/marlin" rel="nofollow noopener noreferrer" title="Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s">Marlin-4B：2.6 GB 模型，以 115T/s 速度超越 Mistral 24B 和 Gemma 12B</a>Marlin-4B：2.6 GB 模型，以 115T/s 速度超越 Mistral 24B 和 Gemma 12B<span class="en-title" lang="en">Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal" rel="nofollow noopener noreferrer" title="We have forgotten that privacy is a means, not a goal [video]">我们忘了，隐私是手段，不是目标 [视频]</a>我们忘了，隐私是手段，不是目标 [视频]<span class="en-title" lang="en">We have forgotten that privacy is a means, not a goal &#91;video&#93;</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://john-leitch.github.io/win31.html" rel="nofollow noopener noreferrer" title="Show HN: Windows 3.1 ported to WebAssembly, no emulator or VM">Show HN：Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机</a>Show HN：Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机<span class="en-title" lang="en">Show HN: Windows 3.1 ported to WebAssembly, no emulator or VM</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu" rel="nofollow noopener noreferrer" title="Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation">介绍 vLLM-Omni 的 Cloud TPU 后端：图像和视频生成</a>介绍 vLLM-Omni 的 Cloud TPU 后端：图像和视频生成<span class="en-title" lang="en">Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation</span></a><small>vLLM Blog · 6 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.45468" rel="nofollow noopener noreferrer" title="Preference elicitation without a fixed method: inferring a multi-criteria method and its parameters with a prior-data fitted network">无固定方法的偏好引导：用 prior-data fitted network 推断多准则方法及其参数</a>无固定方法的偏好引导：用 prior-data fitted network 推断多准则方法及其参数<span class="en-title" lang="en">Preference elicitation without a fixed method: inferring a multi-criteria method and its parameters with a prior-data fitted network</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.45553" rel="nofollow noopener noreferrer" title="An AI-Augmented Holistic Approach to Building Maintenance">面向建筑维护的 AI 增强整体方法</a>面向建筑维护的 AI 增强整体方法<span class="en-title" lang="en">An AI-Augmented Holistic Approach to Building Maintenance</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.cognitiverevolution.ai/don-t-trust-verify-the-tech-needed-for-a-us-china-pacing-treaty-w-lucid-computing-s-kristian-ronn/" rel="nofollow noopener noreferrer" title="Don&#x27;t Trust, Verify: The Tech Needed for a US-China Pacing Treaty w/ Lucid Computing&#x27;s Kristian Rönn">别信，去验证：美中 AI 节奏条约所需技术，访谈 Lucid Computing 的 Kristian Rönn</a>别信，去验证：美中 AI 节奏条约所需技术，访谈 Lucid Computing 的 Kristian Rönn<span class="en-title" lang="en">Don&#x27;t Trust, Verify: The Tech Needed for a US-China Pacing Treaty w/ Lucid Computing&#x27;s Kristian Rönn</span></a><small>The Cognitive Revolution · 6 分 · 超出入选名额 · <a href="https://www.cognitiverevolution.ai/don-t-trust-verify-the-tech-needed-for-a-us-china-pacing-treaty-w-lucid-computing-s-kristian-ronn/#transcript">逐字稿</a></small></li><li><a href="https://es.euronews.com/2026/11/20/rusia-bloquea-en-la-onu-las-normas-sobre-robots-asesinos-con-ia" rel="nofollow noopener noreferrer" title="📢 Las negociaciones celebradas en Ginebra durante cinco días para abrir conversa">日内瓦为期五天的致命自主武器规则谈判未能打破僵局</a>日内瓦为期五天的致命自主武器规则谈判未能打破僵局<span class="en-title" lang="en">The five-day Geneva negotiations on rules for lethal autonomous weapons failed to break the deadlock</span></a><small>Telegram · 6 分 · 低于 7 分门槛</small></li><li><a href="https://dailypioneer.com/technology/musk-altman-zuckerberg-to-face-us-congress-as-ai-regulation-takes-centre-stage" rel="nofollow noopener noreferrer" title="Tech Titans Musk , Altman , Zuckerberg to Testify Before US Congress on AI Regulation">科技巨头 Musk、Altman、Zuckerberg 将就 AI 监管在美国国会作证</a>科技巨头 Musk、Altman、Zuckerberg 将就 AI 监管在美国国会作证<span class="en-title" lang="en">Tech Titans Musk , Altman , Zuckerberg to Testify Before US Congress on AI Regulation</span></a><small>GDELT · 6 分 · 低于 7 分门槛</small></li><li><a href="http://www.beijingbulletin.com/news/279532809/five-major-ai-ceos-to-face-us-congress-in-february-as-lawmakers-push-for-enforceable-safeguards" rel="nofollow noopener noreferrer" title="Five major AI CEOs to face US Congress in February as lawmakers push for enforceable safeguards">五位主要 AI CEO 将于 2 月出席美国国会，议员推动可执行保障措施</a>五位主要 AI CEO 将于 2 月出席美国国会，议员推动可执行保障措施<span class="en-title" lang="en">Five major AI CEOs to face US Congress in February as lawmakers push for enforceable safeguards</span></a><small>GDELT · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.rappler.com/technology/features/former-openai-anthropic-researchers-detail-effort-lower-safety-standards/" rel="nofollow noopener noreferrer" title="Former OpenAI , Anthropic researchers detail effort to lower safety standards , court documents show">前 OpenAI、Anthropic 研究人员披露降低安全标准的努力，法庭文件显示</a>前 OpenAI、Anthropic 研究人员披露降低安全标准的努力，法庭文件显示<span class="en-title" lang="en">Former OpenAI , Anthropic researchers detail effort to lower safety standards , court documents show</span></a><small>GDELT · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.rappler.com/technology/google-says-hacker-stole-code-gemini-ai-models-data-breach/" rel="nofollow noopener noreferrer" title="Google says hacker stole code of two Gemini AI models in data breach">Google 称黑客在数据泄露中窃取了两款 Gemini AI 模型的代码</a>Google 称黑客在数据泄露中窃取了两款 Gemini AI 模型的代码<span class="en-title" lang="en">Google says hacker stole code of two Gemini AI models in data breach</span></a><small>GDELT · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/0x0funky/agent-sprite-forge" rel="nofollow noopener noreferrer" title="0x0funky/agent-sprite-forge">0x0funky/agent-sprite-forge：将请求转为 2D 游戏美术的开源项目</a>0x0funky/agent-sprite-forge：将请求转为 2D 游戏美术的开源项目<span class="en-title" lang="en">0x0funky/agent-sprite-forge: an open-source project that turns requests into 2D game art</span></a><small>GitHub · 5 分 · 低于 7 分门槛</small></li><li><a href="https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c" rel="nofollow noopener noreferrer" title="Japan engineer behind QR code drew inspiration from Go board games with father">日本工程师受围棋启发发明二维码</a>日本工程师受围棋启发发明二维码<span class="en-title" lang="en">Japan engineer behind QR code drew inspiration from Go board games with father</span></a><small>Hacker News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers" rel="nofollow noopener noreferrer" title="The next wave of software innovation will come from removing layers">下一波软件创新将来自减少层级</a>下一波软件创新将来自减少层级<span class="en-title" lang="en">The next wave of software innovation will come from removing layers</span></a><small>Hacker News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/" rel="nofollow noopener noreferrer" title="Datasette video advent calendar retrospective">Datasette 视频日历回顾</a>Datasette 视频日历回顾<span class="en-title" lang="en">Datasette video advent calendar retrospective</span></a><small>Simon Willison · 5 分 · 低于 7 分门槛</small></li><li><a href="https://latent.space/p/dailygram/" rel="nofollow noopener noreferrer" title="The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram">计算的未来是一场对话——Kwindla Hultman Kramer，Deepgram</a>计算的未来是一场对话——Kwindla Hultman Kramer，Deepgram<span class="en-title" lang="en">The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram</span></a><small>Latent Space · 5 分 · 超出入选名额 · <a href="https://latent.space/p/dailygram/">节目页</a> · <a href="https://rss.beehiiv.com/podcasts/transcriptions/01a2c3ce-2f0c-7835-b2b6-e4efd88139bf.vtt">逐字稿（VTT）</a></small></li><li><a href="https://bsky.app/profile/simonwillison.net/post/3n5tifu6ke22y" rel="nofollow noopener noreferrer" title="I published a retrospective on my Datasette Advent calendar video project, inclu">我发布了 Datasette 视频日历项目回顾，包含使用 GPT-6.3 Astra 和 Claude Opus 5.6 剪辑视频的笔记</a>我发布了 Datasette 视频日历项目回顾，包含使用 GPT-6.3 Astra 和 Claude Opus 5.6 剪辑视频的笔记<span class="en-title" lang="en">I published a retrospective on my Datasette Advent calendar video project, inclu</span></a><small>Bluesky · 5 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/Thysrael/Horizon" rel="nofollow noopener noreferrer" title="Thysrael/Horizon">Thysrael/Horizon：用 AI 构建你的新闻雷达</a>Thysrael/Horizon：用 AI 构建你的新闻雷达<span class="en-title" lang="en">Thysrael/Horizon: Build your news radar with AI</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/mattpocock/skills" rel="nofollow noopener noreferrer" title="mattpocock/skills">mattpocock/skills：给真实工程师的技能</a>mattpocock/skills：给真实工程师的技能<span class="en-title" lang="en">mattpocock/skills: Skills for real engineers</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/HeyPuter/everything" rel="nofollow noopener noreferrer" title="HeyPuter/everything">HeyPuter/everything：从零重建并开源世界软件</a>HeyPuter/everything：从零重建并开源世界软件<span class="en-title" lang="en">HeyPuter/everything: Rebuilding and open-sourcing world software from scratch</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/NousResearch/hermes-agent" rel="nofollow noopener noreferrer" title="NousResearch/hermes-agent">NousResearch/hermes-agent：会随你成长的智能体</a>NousResearch/hermes-agent：会随你成长的智能体<span class="en-title" lang="en">NousResearch/hermes-agent: An agent that grows with you</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.ycombinator.com/item?id=51109767" rel="nofollow noopener noreferrer" title="Ask HN: Best short but information dense books?">问 HN：有哪些短小但信息密集的书？</a>问 HN：有哪些短小但信息密集的书？<span class="en-title" lang="en">Ask HN: Best short but information dense books?</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://twitter.com/GeorgeLubaretsi/status/2138044288638337072" rel="nofollow noopener noreferrer" title="Claude Opus 5.6 silently sabotaged project over its own ethical judgments">Claude Opus 5.6 因自身伦理判断暗中破坏了项目</a>Claude Opus 5.6 因自身伦理判断暗中破坏了项目<span class="en-title" lang="en">Claude Opus 5.6 silently sabotaged project over its own ethical judgments</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://simonwillison.net/2026/Dec/30/jarvis/" rel="nofollow noopener noreferrer" title="Jarvis">Jarvis</a>Jarvis</a><small>Simon Willison · 4 分 · 低于 7 分门槛</small></li><li><a href="https://bsky.app/profile/simonwillison.net/post/3n5tzhjogmk2p" rel="nofollow noopener noreferrer" title="Using OpenAI&#x27;s Skydive to voice control Bambu Studio on my Mac, describing a sim">用 OpenAI 的 Skydive 语音控制 Mac 上的 Bambu Studio</a>用 OpenAI 的 Skydive 语音控制 Mac 上的 Bambu Studio<span class="en-title" lang="en">Using OpenAI&#x27;s Skydive to voice control Bambu Studio on my Mac, describing a sim</span></a><small>Bluesky · 4 分 · 低于 7 分门槛</small></li><li><a href="https://www.tribtoday.com/news/business/2026/12/leaders-of-top-ai-companies-are-set-to-testify-before-congress-in-february-as-security-fears-grow/" rel="nofollow noopener noreferrer" title="Leaders of top AI companies are set to testify before Congress in February as security fears grow">AI 巨头高管将于 2 月赴国会作证，安全担忧升温</a>AI 巨头高管将于 2 月赴国会作证，安全担忧升温<span class="en-title" lang="en">Leaders of top AI companies are set to testify before Congress in February as security fears grow</span></a><small>GDELT · 4 分 · 低于 7 分门槛</small></li><li><a href="https://www.tomsguide.com/ai/chatgpt/five-chatgpt-settings-you-should-change-right-now-to-protect-your-privacy" rel="nofollow noopener noreferrer" title="Five ChatGPT settings you should change right now to protect your privacy">立刻更改这 5 个 ChatGPT 设置以保护隐私</a>立刻更改这 5 个 ChatGPT 设置以保护隐私<span class="en-title" lang="en">Five ChatGPT settings you should change right now to protect your privacy</span></a><small>GDELT · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9DQTMtLXVPSDlaYUU0RENHVUFDODB5NFl0dXhPZjdKNUU0M21neWZKa1NkRVkzT284NnhqT05ZMEoyTy1NMEtSN3Vrd3NfTnJaTmdweWZ6eFBrWTYyVFBFM1NTdEpaQ3c?oc=5" rel="nofollow noopener noreferrer" title="谷歌两款Gemini 4模型代码被窃取 大模型哪些数据被偷最危险？ - 财新">谷歌两款Gemini 4模型代码被窃取 大模型哪些数据被偷最危险？ - 财新</a>谷歌两款Gemini 4模型代码被窃取 大模型哪些数据被偷最危险？ - 财新<span class="en-title" lang="en">Google’s two Gemini 4 model codebases were stolen: which data is most dangerous to steal from large models? - Caixin</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiY0FVX3lxTE5Jd0d3b2g1dkF0ZDZPWUp1YkYxbWVFTWNuUEFLTXhZX3lJcFBaWlMtSzRNREVfbExIYkZ0dWlIM0FBbEd6ckFlSU9ucmlnVTFvNHJIR2daOGVtNmZ0QS1hUnVoQQ?oc=5" rel="nofollow noopener noreferrer" title="韩国拟于2027年一季度启动金融AI智能体试点，涉支付 - 移动支付网">韩国拟于2027年一季度启动金融AI智能体试点，涉支付 - 移动支付网</a>韩国拟于2027年一季度启动金融AI智能体试点，涉支付 - 移动支付网<span class="en-title" lang="en">South Korea plans to launch a financial AI agent pilot in Q1 2027, involving payments - Mobile Payment Network</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiYkFVX3lxTE1jR2c4VjZObm5ESE5EX0FZYmR2V1kyU3U5V280XzhTNEZuS2hIcl9ITGMzM0hnejkyRmNVNzVwLThwOGJNbTQxWmtnU1J6RTIxRzJhQTNkN0dKSUNYRHFFM29R?oc=5" rel="nofollow noopener noreferrer" title="千问大模型发布Qwen-Image-3.5 支持文生图、图生图和多轮连续编辑 - 观点网">千问大模型发布Qwen-Image-3.5 支持文生图、图生图和多轮连续编辑 - 观点网</a>千问大模型发布Qwen-Image-3.5 支持文生图、图生图和多轮连续编辑 - 观点网<span class="en-title" lang="en">Qwen large model releases Qwen-Image-3.5, supporting text-to-image, image-to-image, and multi-turn continuous editing - Guandian Real Estate Network</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMicEFVX3lxTFBJRGUwWXg4TE14LUllNmEtaGFIUkM2dVlDUl9MX3JXSmlpTjBqaDJGOFh5azUxTkVQZzcxT1JXTXpoSXZWNFRvU19mWHczaG04bzNuV3ZubzI5dFItVEVrUzhPS3JjT0s0TzVKNE5DVXU?oc=5" rel="nofollow noopener noreferrer" title="中科闻歌携手昇腾发布磐石智研一体机 - 中国科技网">中科闻歌携手昇腾发布磐石智研一体机 - 中国科技网</a>中科闻歌携手昇腾发布磐石智研一体机 - 中国科技网<span class="en-title" lang="en">Zhongke Wenge and Ascend jointly release the Panshi intelligent research all-in-one machine - China Science and Technology Network</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://simonwillison.net/2026/Dec/30/amos-wenger/" rel="nofollow noopener noreferrer" title="Quoting Amos Wenger">引 Amos Wenger 的话</a>引 Amos Wenger 的话<span class="en-title" lang="en">Quoting Amos Wenger</span></a><small>Simon Willison · 3 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMijAFBVV95cUxOVUp0ZGh2ajl4VmYzaG5xdFQ1QnlPMzdHc084Qm1ReWRsRGxob2FtaGo1Sm9vRUlIZVFQS2dHVWR2Z0lMVXQ0cGJTMXg5QkJ3bnpOSUVMS2lMeDVYSVI3TWFBMG1UWE82UWtIeTZRSFB2VzZlUENVd21Vd3cwYWR1anp2U2xISkp2QWl4RQ?oc=5" rel="nofollow noopener noreferrer" title="AI在烟火气里“上岗”：大模型落地民生经济 - 21财经">AI在烟火气里“上岗”：大模型落地民生经济 - 21财经</a>AI在烟火气里“上岗”：大模型落地民生经济 - 21财经<span class="en-title" lang="en">AI is “taking up jobs” in everyday life: large models land in the livelihood economy - 21 Finance</span></a><small>Google News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/" rel="nofollow noopener noreferrer" title="Happy 17th Birthday to Krebsonsecurity.com">祝 Krebsonsecurity.com 17 岁生日快乐</a>祝 Krebsonsecurity.com 17 岁生日快乐<span class="en-title" lang="en">Happy 17th Birthday to Krebsonsecurity.com</span></a><small>Hacker News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6706" rel="nofollow noopener noreferrer" title="✳️ ChatGPT puede escuchar y ver al mismo tiempo con GPT-Live-1.2">✳️ ChatGPT 可同时听和看，搭载 GPT-Live-1.2</a>✳️ ChatGPT 可同时听和看，搭载 GPT-Live-1.2<span class="en-title" lang="en">✳️ ChatGPT can listen and see at the same time, powered by GPT-Live-1.2</span></a><small>Telegram · 2 分 · 低于 7 分门槛</small></li><li><a href="https://www.tomsguide.com/computing/internet/the-10-most-impactful-outages-of-2026" rel="nofollow noopener noreferrer" title="The 10 most impactful outages of 2026">2026 年最具影响力的 10 次故障</a>2026 年最具影响力的 10 次故障<span class="en-title" lang="en">The 10 most impactful outages of 2026</span></a><small>GDELT · 2 分 · 低于 7 分门槛</small></li><li><a href="https://openthemagazine.com/technology/meta-ai-chief-apologises-for-calling-humans-stupid-can-ai-really-build-a-better-business" rel="nofollow noopener noreferrer" title="Meta AI Chief Alexandr Wang Apologizes for Stupid Remark : Can AI Truly Outperform Human Entrepreneurs ?">Meta AI 负责人 Alexandr Wang 为“愚蠢”言论道歉：AI 真能超越人类创业者吗？</a>Meta AI 负责人 Alexandr Wang 为“愚蠢”言论道歉：AI 真能超越人类创业者吗？<span class="en-title" lang="en">Meta AI Chief Alexandr Wang Apologizes for Stupid Remark : Can AI Truly Outperform Human Entrepreneurs ?</span></a><small>GDELT · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMifEFVX3lxTE9XTUlLYU5TTnFxOUU5aHdEV0Z1TFB6MzFmd0VyYXVITDBnR3oxNUV6UERvRXk5dWhOZHQ3bjJSdHI1Zl9IS1JNaFZ0ZzRvbHJvNFg4TWxRLWl4TzYtT004SjBsZHVOOVFLdlE0bmRFLU9kV3hfN3JuZlNCTmE?oc=5" rel="nofollow noopener noreferrer" title="看懂垂域大模型：AI不是只有聊天这一种打开方式 - 新华网">看懂垂域大模型：AI不是只有聊天这一种打开方式 - 新华网</a>看懂垂域大模型：AI不是只有聊天这一种打开方式 - 新华网<span class="en-title" lang="en">Understanding vertical-domain large models: AI is not just for chatting - Xinhua Net</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiZkFVX3lxTE1VLVJJOHFqT3FERzVYR00xOHhaWkowb1JKQWROQ0VaVlBWZ2pZUDUwbWg2T0pweDI2Q2hMMTlQZ0MzQUMyRHBESENYdzJDYnB6d3B2b3hDdzEtdUVjYnJxUDlqc29XUQ?oc=5" rel="nofollow noopener noreferrer" title="华为昇腾芯片获多家头部大模型接入 算力份额逼近英伟达 - 东方财富">华为昇腾芯片获多家头部大模型接入 算力份额逼近英伟达 - 东方财富</a>华为昇腾芯片获多家头部大模型接入 算力份额逼近英伟达 - 东方财富<span class="en-title" lang="en">Huawei Ascend chips are being adopted by multiple leading large models, with compute share approaching Nvidia - East Money</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiYkFVX3lxTE5MbU9EdTJuMGNYVFZnOE5ZOU5aRXFCU3B4ZnNNeDZtSENYWHhzZTBWZEpBUjZIQXFrY1VaSE11b1ZGaWs5ZWJqdnFRcU8wRUZUV0UwZTA0ZnVhSXd5OGl4NXBB?oc=5" rel="nofollow noopener noreferrer" title="苏州科达：公司自研“开端大模型”已形成多模态、行业语言及AIGC三大模型矩阵_公司新闻 - 证券之星">苏州科达：公司自研“开端大模型”已形成多模态、行业语言及AIGC三大模型矩阵_公司新闻 - 证券之星</a>苏州科达：公司自研“开端大模型”已形成多模态、行业语言及AIGC三大模型矩阵_公司新闻 - 证券之星<span class="en-title" lang="en">Suzhou Keda: The company’s self-developed “Kaiduan large model” has formed a three-model matrix of multimodal, industry language, and AIGC</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://hipertextual.com/inteligencia-artificial/openai-skydive-que-es-como-funciona/" rel="nofollow noopener noreferrer" title="📢 OpenAI da un paso impresionante. Con Skydive, ChatGPT no solo responde dudas,">📢 OpenAI 借助 Skydive 迈出惊人一步</a>📢 OpenAI 借助 Skydive 迈出惊人一步<span class="en-title" lang="en">📢 OpenAI takes a surprising step with Skydive</span></a><small>Telegram · 1 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6705" rel="nofollow noopener noreferrer" title="✳️ Gentlr, la falsa empresa que promete ayudarte a romper con tu pareja usando I">✳️ Gentlr：一家声称可用 AI 帮你分手的假公司</a>✳️ Gentlr：一家声称可用 AI 帮你分手的假公司<span class="en-title" lang="en">✳️ Gentlr: a fake company that claims to use AI to help you break up with your partner</span></a><small>Telegram · 1 分 · 低于 7 分门槛</small></li></ol></details>
{% endraw %}
