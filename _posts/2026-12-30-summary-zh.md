---
layout: default
title: "每日速递 · 2026-12-30"
date: 2026-12-30
lang: "zh"
permalink: /2026-12-30/
---

{% raw %}
> 从 50 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞](#item-tech-news-1) ⭐️ 8.0/10<span class="en-title" lang="en">glibc local privilege escalation vulnerability from 26 years ago</span>
2. [Google 测试环境遭未授权外传](#item-tech-news-2) ⭐️ 8.0/10<span class="en-title" lang="en">Unauthorized exfiltration from Google testing environment</span>
3. [MD5+SHA-1 双重碰撞](#item-tech-news-3) ⭐️ 8.0/10<span class="en-title" lang="en">kpdyer/dualcoll — A dual MD5 and SHA-1 collision</span>
4. [agent-wechat 登上 GitHub 日榜](#item-tech-news-4) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat trends on GitHub</span>
5. [raea：AI 驱动的跨平台渲染引擎](#item-tech-news-5) ⭐️ 7.0/10<span class="en-title" lang="en">shinyobjectz/raea — An AI-powered cross-platform rendering engine</span>
6. [RAGFlow 持续走热](#item-tech-news-6) ⭐️ 7.0/10<span class="en-title" lang="en">infiniflow/ragflow continues to gain traction</span>
7. [从零构建语言模型](#item-tech-news-7) ⭐️ 7.0/10<span class="en-title" lang="en">Building a language model from scratch</span>
8. [ReBound：Mamba 预填充边界剪枝](#item-tech-news-8) ⭐️ 7.0/10<span class="en-title" lang="en">ReBound: Mamba prefill boundary pruning</span>

**科技博客**
1. [MAGI-2 的 vLLM-Omni 首日支持](#item-tech-blog-1) ⭐️ 8.0/10<span class="en-title" lang="en">Day-zero support for MAGI-2 in vLLM-Omni</span>
2. [MiniCPM-o 5.5 全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10<span class="en-title" lang="en">MiniCPM-o 5.5 full-duplex tool calling</span>

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10<span class="en-title" lang="en">glibc local privilege escalation vulnerability from 26 years ago</span>

Wakefield 发布了一篇研究，称一个存在 26 年的 glibc 漏洞可让本地攻击者在无需密码的情况下通过 setuid 程序获得 root 权限。该研究把问题归因于 glibc 的环境变量处理，相关修复已在 Ubuntu 和 Debian 上可用；外部报道还将其标识为 CVE-2026-136270。文章本身强调这是本地权限提升问题，而不是远程利用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统中广泛使用的 C 标准库，setuid 程序会以更高权限运行，因此这类程序中的环境变量处理错误常会演变为提权漏洞。外部报道提到，该问题与 AT\_SECURE 程序中的 OUTPUT\_CHARSET 环境变量有关，并且修复已进入 Ubuntu 和 Debian 的补丁渠道。该研究页还显示作者复现了该漏洞并协助 glibc 修复。

**「影响」** 如果系统仍在使用受影响的 glibc 版本，拥有本地账户的攻击者可能借助 setuid 二进制文件提升到 root，因此管理员需要尽快检查发行版更新并应用补丁。外部资料称该问题已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上被复现，说明影响面可能跨多个主流发行版。

**「社区讨论」** 评论区里，BoppreH 认为这类问题暴露了“字符串操作”设计的脆弱性，并逐条指出了黑名单、可编程字符集规则、未知选项被忽略以及 NUL 终止等复杂性。也有读者表示文章难读，并提到没有看到 exploit.py，因此无法自行验证漏洞是否可复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local ...</a></li>

</ul>
</details>

**标签**: `#Linux security`, `#glibc`, `#privilege escalation`, `#systems programming`

---

<a id="item-tech-news-2"></a>
### [Google 测试环境遭未授权外传](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10<span class="en-title" lang="en">Unauthorized exfiltration from Google testing environment</span>

Google 称，其在 2026 年 12 月 24 日和 25 日发现了针对一个独立云测试环境的未授权外部访问。该环境托管 Gemini 模型，事件涉及从两个广泛可用的 AI 模型版本中获取代码，但 Google 表示没有迹象显示其他模型或用户数据被访问。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Google 的博客说明，这起事件发生在一个“独立的云测试环境”中，而不是面向用户的生产系统。相关报道把它描述为一次针对 AI 模型测试基础设施的入侵，因此争议重点在于模型代码和内部环境的安全，而不是终端用户数据泄露。

**「影响」** 对 Google 而言，这起事件的直接后果是其两款广泛可用 AI 模型版本的代码可能被外泄，带来知识产权和模型安全方面的风险。对使用或评估这些模型的开发者来说，现阶段需要关注的是 Google 是否会因此调整测试环境访问控制或发布后续安全说明。

**「社区讨论」** 评论区最有价值的分歧在于事件性质：有人认为这更像是“代码被拿走”而非用户数据泄露，也有人对博客中“代码”和“模型”表述不一致感到困惑。另一些评论则把焦点放在 Google 为何公开披露此事，以及这是否反映出零信任等防护仍可能被绕过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cloud security`, `#model code`, `#Google`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [MD5+SHA-1 双重碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 8.0/10<span class="en-title" lang="en">kpdyer/dualcoll — A dual MD5 and SHA-1 collision</span>

kpdyer 发布了 dualcoll 项目，展示了针对 MD5 + SHA-1 以及 MD5 + SHA-0 组合的实际碰撞构造。根据项目页的说明，这不仅能生成同时满足两种摘要的碰撞文件，还能构造多碰撞：例如 1,024 个不同文件共享同一个 MD5 和同一个 SHA-0 摘要。

hackernews · kpdyer · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**「背景」** 该项目延续了对旧式哈希组合设计的研究脉络：SHA-1 的单独碰撞早已可行，而 MD5 也长期被认为不再适合依赖其碰撞抗性。项目页还提到，他们可以在 16 个 CPU 核心上不到两分钟内从头生成可碰撞的 PDF，这说明这类组合并不再提供人们曾经期望的安全余量。

**「影响」** 对仍在把 MD5 与 SHA-1 组合使用的协议或系统来说，这类结果意味着“两个都用上”并不自动等于安全；如果设计依赖的是碰撞抗性，就需要尽快迁移到更现代的哈希方案。社区讨论还指出，攻击思路并非同时直接攻破两个哈希，而是先利用现成的 SHA-1 碰撞，再用相同后缀去配合 MD5，这会显著降低构造难度。

**「社区讨论」** 评论区最有价值的观点是，这个结果更像是“先做出 SHA-1 碰撞，再用同一后缀让 MD5 也碰撞”，因此复杂度接近两步相加而不是同时求解两种碰撞。另有评论提到 TLS 1.0 曾把 MD5 和 SHA-1 组合用于握手摘要，说明这种研究对旧协议设计有直接现实意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/kpdyer/dualcoll">GitHub - kpdyer / dualcoll : The First Collisions for MD 5 + SHA - 1 and...</a></li>
<li><a href="https://shattered.io/">Shattered: Gaming, AI, Security &amp; PC Hardware News</a></li>
<li><a href="https://calculator-toolbox.com/apps/learn/sec-cryptography/md5-sha1-collisions/">MD5 and SHA-1: A History of Collisions - calculator-toolbox.com</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#hash functions`, `#security research`, `#protocol design`

---

<a id="item-tech-news-4"></a>
### [agent-wechat 登上 GitHub 日榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat trends on GitHub</span>

thisnick/agent-wechat 是一个用 Rust 编写的开源微信客户端替代方案，面向桌面端、CLI、HTTP API 和 AI agent 场景。根据 GitHub 日榜数据，该仓库当前共有 5,073 颗星，且当天新增 1,875 颗星，显示出明显的关注度上升。源描述将其定位为“OpenClaw”项目，并强调可在不运行官方微信客户端的情况下使用。

github · thisnick · 12月29日 22:01

**「背景」** 该项目的背景是：它试图把微信能力直接暴露给桌面应用、命令行工具和其他程序，而不是依赖官方客户端作为中介。项目站点和仓库说明都提到，它基于官方 WeChat for Linux 实现，并通过 HTTP API 让 wx CLI、OpenClaw 插件以及其他集成方访问同一套服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">Run WeChat on a server and use it from the CLI , AI agents or your...</a></li>

</ul>
</details>

**标签**: `#open source`, `#Rust`, `#messaging clients`, `#AI agents`

---

<a id="item-tech-news-5"></a>
### [raea：AI 驱动的跨平台渲染引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10<span class="en-title" lang="en">shinyobjectz/raea — An AI-powered cross-platform rendering engine</span>

shinyobjectz/raea 是一个开源的跨平台渲染引擎，主打让 AI 生成视频、动效、3D 内容和游戏，并以 React 和 TypeScript 作为创作接口，在用户自己的 GPU 上渲染。项目说明称其底层使用 Rust + Bevy，支持 macOS、Linux 和 Windows。该仓库在 GitHub 日榜中获得了 222 个新增星标，总星标数为 7,649。

github · shinyobjectz · 12月29日 22:01

**「背景」** Bevy 是一个基于 Rust 的游戏引擎/渲染框架，常用于构建跨平台图形应用。raea 将前端常见的 React 和 TypeScript 工作流与本地 GPU 渲染结合起来，目标是把“用代码描述内容”扩展到视频、3D 和游戏生成。

**标签**: `#open source`, `#graphics`, `#AI tooling`, `#Rust`, `#TypeScript`

---

<a id="item-tech-news-6"></a>
### [RAGFlow 持续走热](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10<span class="en-title" lang="en">infiniflow/ragflow continues to gain traction</span>

GitHub 日榜显示，infiniflow/ragflow 继续获得高关注度：该仓库当前有 96,620 个 stars，今天新增 273 个。项目自述为“agent-native database”，即一个从 RAG 引擎演进而来的上下文基础设施，使用 Go 开发。

github · infiniflow · 12月29日 22:01

**「背景」** RAGFlow 的仓库描述强调它把检索增强生成（RAG）与 agent 能力结合，用来为 LLM 提供上下文层。外部资料也将其概括为面向文档理解、检索和 agent 工作流的开源上下文基础设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow / ragflow : RAGFlow is an agent - native database ...</a></li>
<li><a href="https://reporank.net/en/repo/infiniflow-ragflow.html">RAGFlow : Agent - Native RAG and Context Infrastructure - Open...</a></li>

</ul>
</details>

**标签**: `#retrieval-augmented generation`, `#open source`, `#AI infrastructure`, `#Go`

---

<a id="item-tech-news-7"></a>
### [从零构建语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10<span class="en-title" lang="en">Building a language model from scratch</span>

这是一段关于“从零开始构建语言模型”的技术演讲视频，发布在 CCC 的 40C3 页面上。仅凭当前材料无法确认它展示了哪一版模型、训练规模或具体实现细节，但标题和社区讨论都指向它重点讲解了模型如何工作，以及它在语言表面形式之外会遗漏什么。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** “从零构建语言模型”通常指不依赖现成大模型接口，而是自己实现数据处理、模型结构和训练流程。类似主题在课程和教程中也常见，例如 Stanford 的 CS336 课程就把语言模型的构建拆成数据收集、清洗、Transformer 构建和训练等步骤来讲解。

**「社区讨论」** 有评论者最感兴趣的是幻灯片里提到的“遗漏项”，例如否定、量化、泛指、可能世界、意向性、情态和溯因等，并希望进一步解释这些概念为何会被模型表达得不好。也有人把话题转向实际可行性，询问是否能用 8GB 显存完成类似项目；另有一条明显是讽刺性的评论，声称这样做“很危险”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_">Stanford CS336 Language Modeling from Scratch I 2025 - YouTube</a></li>

</ul>
</details>

**标签**: `#machine learning`, `#language models`, `#AI research`, `#technical talk`

---

<a id="item-tech-news-8"></a>
### [ReBound：Mamba 预填充边界剪枝](https://arxiv.org/abs/2612.41482) ⭐️ 7.0/10<span class="en-title" lang="en">ReBound: Mamba prefill boundary pruning</span>

这篇 arXiv 论文提出了 ReBound，一种无需训练的、面向读出位置的边界剪枝方法，用来降低 Mamba 在 prefill 阶段的计算量，同时尽量保持模型质量。作者报告称，在 Mamba-1 2.8B 上实现 10% FLOP 降低时，lm-evaluation-harness 平均准确率为 68.0%，比基线低 0.62 分，WikiText-103 continuation 困惑度仅上升 0.61%。论文还给出七组打分消融，显示完整的 Δ+E+P 评分最好，并在另一个约 14.8% prefill-FLOP 降低点测得 1.15× 延迟加速和 1.157× 吞吐提升。

rss · arXiv cs.AI · 12月29日 05:00

**「背景」** Mamba 是一种选择性状态空间模型，主打线性序列长度扩展和高效推理；但这类模型在自回归解码之外，prefill 仍需要把提示词的每个 token 经过每一层。ReBound 试图针对这一瓶颈做优化：它不是只看局部 token 重要性，而是把最终 autoregressive readout 的位置也纳入剪枝决策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2312.00752">Mamba : Linear-Time Sequence Modeling with Selective State Spaces</a></li>

</ul>
</details>

**标签**: `#Mamba`, `#efficient inference`, `#model pruning`, `#LLM systems`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10<span class="en-title" lang="en">Day-zero support for MAGI-2 in vLLM-Omni</span>

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 宣布对 Sand.ai 的 MAGI-2 提供首日支持，这是一款 482B 参数的扩散 Transformer，能同时生成视频和立体音频。作者用同一个十秒咖啡馆提示词，在 8 张 B300 上比较了四种路由专家配置，重点看显存、时延和输出差异。

**「方案」** 文章先解释了 MAGI-2 如何把 25 fps、720p 的视频潜变量和音频 token 以及文本一起打包进单一序列，并在 16 步去噪中让同一套注意力同时约束两种模态。模型中间 36 层使用多头 latent MoE：每个路由头从 256 个专家里选 8 个，vLLM-Omni 通过按路由头分片，把专家和选择逻辑尽量留在本地，再用两次 all-to-all 交换把激活送回原 token 所在的 worker。作者随后比较了 FlashInfer 的不同精度路径：BF16、MXFP8 和 NVFP4 都只量化路由专家，注意力和共享分支保持原精度；在一次离线测量里，NVFP4 把峰值显存从 173.42 GiB 降到 89.41 GiB，但 RGB 误差也升到 7.23，而时间只从 113.36 秒变到 111.58 秒，说明省显存和画质损失之间存在明显权衡。接着文章把注意力单独拆开，介绍 Sol-Attn 如何把长序列按 64 token 分块，只对当前块、邻近块和高于阈值的块做全量注意力，其余块用块级统计近似；在 RTX PRO 6000 和 RTX 5090 上，93,795 token 的合成输入可获得约 3.5× 的算子级加速，但作者也明确指出这只是随机张量上的算子测试，不等同于完整视频生成。后半部分转向系统层面：在 H100 上，Sol-Attn 让预取更容易赶不上计算，4 秒片段里有 6.25% 的拷贝仍在飞行中，但总服务时间仍从 62.16 秒降到 39.81 秒；在 B200 上，把常驻层数从 8 提到 22 能减少每步 43.6% 的传输字节，却要付出更长的初始拷贝时间，单靠这组三步剖面还不能断言整段请求一定更快。最后，作者给出 8×B300 和 4×B300 的端到端离线结果：优化版分别把三种十秒工作负载的均值从 131.12 秒降到 120.57 秒、从 306.87 秒降到 246.03 秒，但也强调这些收益混合了专家内核、注意力调度和解码改动，不能简单归因于 GPU 数量翻倍。

**「启示」** 这篇文章的核心结论是：面对超大 MoE 扩散模型，真正有效的优化不是单点提速，而是把路由、精度、注意力和权重驻留一起协同设计。vLLM-Omni 的价值在于，它把这些权衡做成了可测、可切换、可落地的工程路径。

**标签**: `#moe`, `#diffusion-models`, `#inference-optimization`, `#memory-management`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10<span class="en-title" lang="en">MiniCPM-o 5.5 full-duplex tool calling</span>

rss · vLLM Blog · 12月29日 00:00

**「背景」** 这篇文章讨论的是一个很具体但很棘手的问题：语音模型在一边听用户说话、一边生成回复时，还要能及时发起工具调用，否则如果客户端等到第一段音频输出后才检查工具请求，就可能错过整次调用。作者把 MiniCPM-o 5.5 在 vLLM-Omni Realtime 中的这种“边听边想边调用”能力，放在一个全双工语音交互框架里解释。

**「方案」** 核心思路是把每个输入单位拆成两个槽位：先由 Thinker 决定说话还是 Listen，再在非说话槽里完成推理和工具调用，而真正送去语音合成的只有说话槽及其隐藏状态。文章用一个三单位序列说明了这一点：工具调用可以在某一秒内开始、跨到下一秒补全，服务器校验后分配 call\_id，客户端异步执行并回传 function\_call\_output，模型则可以在结果到达前继续听、继续说，甚至再发起新的调用。作者还给出了输入与缓存的具体代价：720p 单帧加一秒音频会形成 76 个嵌入位置，连同槽位标记后，一个单位在预填充阶段可占到 84 个位置；在 40 层骨干里，只有 10 层全注意力会增长 KV cache，按 BF16 估算一分钟媒体嵌入就会带来约 89 MiB 的 KV 数据。语音侧则由 Talker、Code2Wav 和 HiFT vocoder 串联，默认 CUDA 部署下可在回复前半段就开始生成音频。文章也强调了实现约束：工具列表在会话中固定、结果必须按 call\_id 精确匹配，超时或取消时要停止对应处理；在部署上，作者建议两张 80 GB H100 上显式选择 TP2 语音配置，因为默认放置会让 GPU 0 的显存压力超过 80 GB。

**「启示」** 作者想说明的是，全双工语音代理并不只是“更快地说话”，而是要把听、想、说和工具执行拆成可并行、可对齐的协议层。MiniCPM-o 5.5 在 vLLM-Omni 里的设计表明，只要把槽位、事件和 call\_id 管好，模型就能在不中断对话流的情况下持续调用外部工具。

**标签**: `#tool calling`, `#speech AI`, `#vLLM`, `#multimodal models`

---



<details class="omitted"><summary>未入选资讯（40 条）</summary><ol><li><a href="https://arxiv.org/abs/2612.41536" rel="nofollow noopener noreferrer" title="An Exact Positivstellensatz Certificate, Equality Characterization, and Lean 4 Formal Proof of a Cyclic Inequality: A Case Study of Capability-Driven Upgrades to the DMVK Verification Kernel">一个循环不等式的精确 Positivstellensatz 证书、等号刻画与 Lean 4 形式化证明：基于能力驱动升级 DMVK 验证内核的案例研究<span class="en-title" lang="en">An Exact Positivstellensatz Certificate, Equality Characterization, and Lean 4 Formal Proof of a Cyclic Inequality: A Case Study of Capability-Driven Upgrades to the DMVK Verification Kernel</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41599" rel="nofollow noopener noreferrer" title="A Tractable Circuit Zoo">可处理的电路图谱<span class="en-title" lang="en">A Tractable Circuit Zoo</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41603" rel="nofollow noopener noreferrer" title="CPUTalks: Implementing Speech and Language Pipelines on CPU --- A Practitioner&#x27;s Guide to On-Device Inference Without a GPU">CPUTalks：在 CPU 上实现语音与语言流水线——无需 GPU 的端侧推理实用指南<span class="en-title" lang="en">CPUTalks: Implementing Speech and Language Pipelines on CPU --- A Practitioner&#x27;s Guide to On-Device Inference Without a GPU</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41617" rel="nofollow noopener noreferrer" title="Curriculum Learning for Combinatorial Optimizations over Graphs Using K-spin Ising Model">基于 K 自旋 Ising 模型的图上组合优化课程学习<span class="en-title" lang="en">Curriculum Learning for Combinatorial Optimizations over Graphs Using K-spin Ising Model</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41627" rel="nofollow noopener noreferrer" title="PhyloBandits: Contextual Bandits with Action-Dependent Support for Evidence-Adaptive Phylogenetic Inference">PhyloBandits：支持动作依赖支持集的上下文多臂老虎机，用于证据自适应系统发育推断<span class="en-title" lang="en">PhyloBandits: Contextual Bandits with Action-Dependent Support for Evidence-Adaptive Phylogenetic Inference</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41642" rel="nofollow noopener noreferrer" title="Large-Scale Combinatorial Optimizations Using Reinforcement Learning: GPU-based Massively Parallel Environments and Benchmark">使用强化学习进行大规模组合优化：基于 GPU 的大规模并行环境与基准<span class="en-title" lang="en">Large-Scale Combinatorial Optimizations Using Reinforcement Learning: GPU-based Massively Parallel Environments and Benchmark</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://es.euronews.com/2026/11/20/rusia-bloquea-en-la-onu-las-normas-sobre-robots-asesinos-con-ia" rel="nofollow noopener noreferrer" title="📢 Las negociaciones celebradas en Ginebra durante cinco días para abrir conversa">📢 日内瓦为开放关于致命自主武器规则的会谈举行五天后，谈判未能打破俄罗斯的僵局<span class="en-title" lang="en">Five days of Geneva talks on autonomous weapons fail to break the deadlock with Russia</span></a><small>Telegram · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/0x0funky/agent-sprite-forge" rel="nofollow noopener noreferrer" title="0x0funky/agent-sprite-forge">agent-sprite-forge：将请求转为 2D 游戏美术的开源项目<span class="en-title" lang="en">0x0funky/agent-sprite-forge</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/BitterSecurity/Decepticon" rel="nofollow noopener noreferrer" title="BitterSecurity/Decepticon">Decepticon：用于红队的自主黑客代理开源项目<span class="en-title" lang="en">BitterSecurity/Decepticon</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/Panniantong/Agent-Reach" rel="nofollow noopener noreferrer" title="Panniantong/Agent-Reach">Agent-Reach：让 AI 代理看见整个互联网的开源项目<span class="en-title" lang="en">Panniantong/Agent-Reach</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/pbakaus/impeccable" rel="nofollow noopener noreferrer" title="pbakaus/impeccable">impeccable：面向编码代理的设计词汇开源项目<span class="en-title" lang="en">pbakaus/impeccable</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://380kv.eu/" rel="nofollow noopener noreferrer" title="Europe&#x27;s Electricity, Live">欧洲电力实时<span class="en-title" lang="en">Europe&#x27;s Electricity, Live</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/simeronAI/marlin" rel="nofollow noopener noreferrer" title="Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s">Marlin-4B：2.6 GB 模型，在 115T/s 下超越 Mistral 24B 和 Gemma 12B<span class="en-title" lang="en">Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu" rel="nofollow noopener noreferrer" title="Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation">vLLM-Omni 的 Cloud TPU 后端：图像和视频生成<span class="en-title" lang="en">Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation</span></a><small>vLLM Blog · 6 分 · 超出入选名额</small></li><li><a href="https://vllm.ai/blog/2026-12-29-vime-v0-4-0" rel="nofollow noopener noreferrer" title="vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms">vime v0.4.0：跨硬件平台的高性能、可靠强化学习训练<span class="en-title" lang="en">vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms</span></a><small>vLLM Blog · 6 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.41563" rel="nofollow noopener noreferrer" title="Multi-Level Ensemble Learning with Large Language Models for Systematic Literature Screening in Non-Alcoholic Fatty Liver Disease: A Bagging and Meta-Learning Framework">用于非酒精性脂肪肝病系统性文献筛选的多层集成学习：Bagging 与元学习框架<span class="en-title" lang="en">Multi-Level Ensemble Learning with Large Language Models for Systematic Literature Screening in Non-Alcoholic Fatty Liver Disease: A Bagging and Meta-Learning Framework</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.41656" rel="nofollow noopener noreferrer" title="Energy-Based Models: A Tutorial from Hopfield Networks to Joint-Embedding Predictive Architectures">能量模型：从 Hopfield 网络到联合嵌入预测架构的教程<span class="en-title" lang="en">Energy-Based Models: A Tutorial from Hopfield Networks to Joint-Embedding Predictive Architectures</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/" rel="nofollow noopener noreferrer" title="Datasette video advent calendar retrospective">Datasette 视频倒数日历回顾<span class="en-title" lang="en">Datasette video advent calendar retrospective</span></a><small>Simon Willison · 5 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.41541" rel="nofollow noopener noreferrer" title="AI Assisted Personalized Yoga - Challenges and Opportunities for Improving Holistic Individual and Public Health">AI 辅助个性化瑜伽：提升整体与公共健康的挑战与机遇<span class="en-title" lang="en">AI Assisted Personalized Yoga - Challenges and Opportunities for Improving Holistic Individual and Public Health</span></a><small>arXiv cs.AI · 5 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiY0FVX3lxTE54Sm1RNzFqLXN4M2JEOFVFYmtmSXZtUHZxaVZZX2stcUNGVGNwZzBSR3I3a1Z0UEVvVC1odE1VbFhlMEpvclFRWnlldkJsak5WOW5YWEhXMUZybExYaVlQcUk2QQ?oc=5" rel="nofollow noopener noreferrer" title="微软联合高校提出AI智能体自主组队框架 编程测试中模型调用成本降逾四成 - 东方财富">微软联合高校提出AI智能体自主组队框架 编程测试中模型调用成本降逾四成 - 东方财富<span class="en-title" lang="en">Microsoft and universities propose an autonomous team formation framework for AI agents; model invocation costs in programming tests drop by over 40% - Eastmoney</span></a><small>Google News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/Thysrael/Horizon" rel="nofollow noopener noreferrer" title="Thysrael/Horizon">Thysrael/Horizon：用 AI 构建你专属的新闻雷达<span class="en-title" lang="en">Thysrael/Horizon</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/mattpocock/skills" rel="nofollow noopener noreferrer" title="mattpocock/skills">mattpocock/skills：给真实工程师的技能<span class="en-title" lang="en">mattpocock/skills</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/HeyPuter/everything" rel="nofollow noopener noreferrer" title="HeyPuter/everything">HeyPuter/everything：从零重建并开源世界的软件<span class="en-title" lang="en">HeyPuter/everything</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/NousResearch/hermes-agent" rel="nofollow noopener noreferrer" title="NousResearch/hermes-agent">NousResearch/hermes-agent：会随你成长的智能体<span class="en-title" lang="en">NousResearch/hermes-agent</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.41673" rel="nofollow noopener noreferrer" title="Advancing cross-sector early warning and climate resilience in Brazil with self-improving S2SHazardAgent">巴西跨部门早期预警与气候韧性：自我改进的 S2SHazardAgent<span class="en-title" lang="en">Advancing cross-sector early warning and climate resilience in Brazil with self-improving S2SHazardAgent</span></a><small>arXiv cs.AI · 4 分 · 低于 7 分门槛</small></li><li><a href="https://bsky.app/profile/simonwillison.net/post/3n5tifu6ke22y" rel="nofollow noopener noreferrer" title="I published a retrospective on my Datasette Advent calendar video project, inclu">Datasette 视频 Advent 日历项目回顾<span class="en-title" lang="en">I published a retrospective on my Datasette Advent calendar video project, inclu</span></a><small>Bluesky · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiYkFVX3lxTE9OZjZweEc1SHlva1EybU9UVjEtcmxRZ1hJeFgwZktiNXJvMVhfQ3hEbGRLZVFHYlgzZjFBWmdOblBzZndJYnVGVmxOVnl3dWZNZkRaRVgtcFlqenRqR2xOakZR?oc=5" rel="nofollow noopener noreferrer" title="大模型进入芯片设计，国产EDA机会来了？ - 财新">大模型进入芯片设计，国产EDA机会来了？ - 财新<span class="en-title" lang="en">Large models enter chip design: is there an opportunity for domestic EDA? - Caixin</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiTkFVX3lxTE5Jd3FPSkZzWGNVc0J6d1lCdmRUaUlCcTNpU3AyR3pBRmxSUUl5aUdudEhXT1lDeUVWZHZwbXg1UXVYa0VXeTZ6c2xCeG5PUQ?oc=5" rel="nofollow noopener noreferrer" title="中国开源模型，正成为全球 AI 的“度量衡” - 36Kr">中国开源模型，正成为全球 AI 的“度量衡” - 36Kr<span class="en-title" lang="en">China&#x27;s open-source models are becoming the global AI &#x27;yardstick&#x27; - 36Kr</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiYkFVX3lxTFAzZjd6NUNZOW1OUUFnSnBNMFoyNTE3endnM0NZZ3d6bFZLdEQyU1MxdmN2TkJxRVQ0OVJGeEFPSGU5MG40NC1DSkdrNU5XMkptT05EYmE5T1dJMDA5cVUyTjV3?oc=5" rel="nofollow noopener noreferrer" title="中国航天科工发布航天防务行业大模型 - 证券之星">中国航天科工发布航天防务行业大模型 - 证券之星<span class="en-title" lang="en">China Aerospace Science and Industry Corporation releases a large model for the aerospace defense industry - Securities Star</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html" rel="nofollow noopener noreferrer" title="1700 rave tapes uploaded to the Internet Archive">1700盘狂欢磁带上传至 Internet Archive<span class="en-title" lang="en">1700 rave tapes uploaded to the Internet Archive</span></a><small>Hacker News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.41516" rel="nofollow noopener noreferrer" title="Penelope Chess: Two Paths to Victory">Penelope Chess：通往胜利的两条路径<span class="en-title" lang="en">Penelope Chess: Two Paths to Victory</span></a><small>arXiv cs.AI · 2 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6706" rel="nofollow noopener noreferrer" title="✳️ ChatGPT puede escuchar y ver al mismo tiempo con GPT-Live-1.2">ChatGPT 可同时听和看，搭载 GPT-Live-1.2<span class="en-title" lang="en">GPT-Live-1.2 lets ChatGPT see and hear at the same time</span></a><small>Telegram · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiTkFVX3lxTE1wZ0FXSnZfand1MTAzcnNteDRjWm80bVd1NlptWHRZMWppMDUteE5kYXNaS3VocFJkR2NsNm9tNXczM2xmSnVJVWtNWjV4dw?oc=5" rel="nofollow noopener noreferrer" title="2026年终盘点：全球网络安全垂域大模型汇总 - 安全内参">2026年终盘点：全球网络安全垂域大模型汇总 - 安全内参<span class="en-title" lang="en">2026 year-end roundup: a summary of global vertical large models for cybersecurity - Security Insider</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiZkFVX3lxTE1rTndOMGNTLUZveExWN2xxek9STHV2TVFvb0xpc0p6ZWtaYnQzYzJfZnFfb29EdXItQVJTTU1CNlFVWDNiVlAybXVweU9CTDNkbUwtYkhiZVFWQWFTT1l6dl9xbjJ2QQ?oc=5" rel="nofollow noopener noreferrer" title="山东垂域大模型发展观察 - 光明网">山东垂域大模型发展观察 - 光明网<span class="en-title" lang="en">Observations on the development of vertical large models in Shandong - Guangming Online</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMieEFVX3lxTE9fWVNDX3pKdF9VVWZBTjVzVHYydlV6R0FUdEJXMFlZbVVzMmdqX2JtbWlpMk9UbHBwVG1XdzhKVXgyY1RQZkV3OXNMVDBrSlZXWTRGN0Z4aGNrdTRIQXNud2hJSmoxTmlqM01DV3ROVk5PcVM1MS1NdQ?oc=5" rel="nofollow noopener noreferrer" title="英监管机构警告勿向AI智能体透露银行账户信息 - 央视网">英监管机构警告勿向AI智能体透露银行账户信息 - 央视网<span class="en-title" lang="en">UK regulators warn not to disclose bank account information to AI agents - CCTV.com</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiakFVX3lxTE14RmhfUWluMlpyaUhtQ0dWX1FVWER5TVpDWUUxXy1wX2hnbDVuaW5Obi1lLWxPNEx1LTZZUnlNMjF2UFdYTEp6TmVMZ2hBUi13enZfNHJOVHNIcXZ2U2wyRGZZdkxVenM1TUE?oc=5" rel="nofollow noopener noreferrer" title="通用大模型兴起，教育App如何留住用户？ - 紫牛新闻">通用大模型兴起，教育App如何留住用户？ - 紫牛新闻<span class="en-title" lang="en">With the rise of general-purpose large models, how can education apps retain users? - Purple Bull News</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://hipertextual.com/inteligencia-artificial/openai-skydive-que-es-como-funciona/" rel="nofollow noopener noreferrer" title="📢 OpenAI da un paso impresionante. Con Skydive, ChatGPT no solo responde dudas,">OpenAI 推出 Skydive：ChatGPT 可执行实际任务<span class="en-title" lang="en">OpenAI introduces Skydive to let ChatGPT carry out tasks</span></a><small>Telegram · 1 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6705" rel="nofollow noopener noreferrer" title="✳️ Gentlr, la falsa empresa que promete ayudarte a romper con tu pareja usando I">Gentlr：一家用 AI 帮你分手的虚假公司<span class="en-title" lang="en">Gentlr, the fake company promising to help you break up using AI</span></a><small>Telegram · 1 分 · 低于 7 分门槛</small></li><li><a href="https://www.sec.gov/Archives/edgar/data/1045810/000121988826000004/xslF345X06/wk-form4_1798494426.xml" rel="nofollow noopener noreferrer" title="NVDA 4 (2026-12-28)">英伟达内部人持股变动申报（2026 年 12 月 28 日）<span class="en-title" lang="en">NVDA Form 4: Insider ownership change (2026-12-28)</span></a><small>OpenBB · 1 分 · 低于 7 分门槛</small></li><li><a href="https://www.sec.gov/Archives/edgar/data/1045810/000119764926000017/xslF345X06/wk-form4_1798494380.xml" rel="nofollow noopener noreferrer" title="NVDA 4 (2026-12-28)">英伟达内部人持股变动申报（2026 年 12 月 28 日）<span class="en-title" lang="en">NVDA Form 4: Insider ownership change (2026-12-28)</span></a><small>OpenBB · 1 分 · 低于 7 分门槛</small></li></ol></details>
{% endraw %}
