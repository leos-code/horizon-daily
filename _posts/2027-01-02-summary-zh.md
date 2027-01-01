---
layout: default
title: "每日速递 · 2027-01-02"
date: 2027-01-02
lang: "zh"
permalink: /2027-01-02/
---

{% raw %}
> 从 47 条内容中筛选出 10 条重要资讯。

<section id="podcasts"><h2>AI 播客 · Podcasts（3 期）</h2><ul><li><strong>Machine Learning Street Talk</strong> · 节目简介<br><a href="https://podcasters.spotify.com/pod/show/machinelearningstreettalk/episodes/Why-Vision-and-Language-Models-Converge-on-One-Reality--Phillip-Isola-e3vihh1" rel="nofollow noopener noreferrer" title="Why Vision and Language Models Converge on One Reality — Phillip Isola">为什么视觉和语言模型会收敛到同一个现实——Phillip Isola<span class="en-title" lang="en">Why Vision and Language Models Converge on One Reality — Phillip Isola</span></a></li><li><strong>Lex Fridman Podcast</strong> · <a href="https://lexfridman.com/bruce-schneier-transcript/">逐字稿</a><br><a href="https://lexfridman.com/bruce-schneier/" rel="nofollow noopener noreferrer" title="#508 – AI Breaking Cryptography, Encryption, Security, Hacking, Spying &amp; Privacy">#508 – AI 颠覆密码学、加密、安全、黑客、监控与隐私<span class="en-title" lang="en">#508 – AI Breaking Cryptography, Encryption, Security, Hacking, Spying &amp; Privacy</span></a></li><li><strong>Latent Space</strong> · 节目简介<br><a href="https://latent.space/p/ainews-grok-5/" rel="nofollow noopener noreferrer" title="[AINews] Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research">[AINews] Grok 5 击败 Neon，让 SpaceXSI 重回前沿：综合第 3，知识工作和 AI 研究第 1<span class="en-title" lang="en">&#91;AINews&#93; Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research</span></a></li></ul></section>

---

**科技新闻**
1. [Shannon 登上 GitHub 热门](#item-tech-news-1) ⭐️ 8.0/10<span class="en-title" lang="en">Shannon on GitHub Trending</span>
2. [NVIDIA SkillEvaluator 开源](#item-tech-news-2) ⭐️ 8.0/10<span class="en-title" lang="en">NVIDIA SkillEvaluator open-sourced</span>
3. [unkernel 将 Linux 内核编译为 WebAssembly](#item-tech-news-3) ⭐️ 8.0/10<span class="en-title" lang="en">unkernel compiles the Linux kernel to WebAssembly</span>
4. [Grok 5 与 River-1-Base](#item-tech-news-4) ⭐️ 8.0/10<span class="en-title" lang="en">Grok 5 and River-1-Base</span>
5. [ZizkaDB 评估论文](#item-tech-news-5) ⭐️ 8.0/10<span class="en-title" lang="en">An Agent-Native Compliance Database: Verifiable Records, Erasure and Oversight for AI Agents under the EU AI Act, DORA and GDPR</span>
6. [语言模型自我报告可靠性受质疑](#item-tech-news-6) ⭐️ 8.0/10<span class="en-title" lang="en">On the reliability of introspective self-reports in language models</span>
7. [Assayer：边缘代理的保守发布](#item-tech-news-7) ⭐️ 8.0/10<span class="en-title" lang="en">Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices</span>
8. [发现 LLM 隐蔽群体差异行为](#item-tech-news-8) ⭐️ 8.0/10<span class="en-title" lang="en">Discovering Covert Group-Conditional Behavior in LLMs</span>
9. [motty 登上 GitHub 热榜](#item-tech-news-9) ⭐️ 7.0/10<span class="en-title" lang="en">motty on GitHub Trending</span>
10. [llmfit：一键筛选可运行模型](#item-tech-news-10) ⭐️ 7.0/10<span class="en-title" lang="en">llmfit: one-click filtering of runnable models</span>

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Shannon 登上 GitHub 热门](https://github.com/KeygraphHQ/shannon) ⭐️ 8.0/10<span class="en-title" lang="en">Shannon on GitHub Trending</span>

KeygraphHQ 的 Shannon 是一个面向 Web 应用和 API 的 AI 渗透测试工具，仓库描述称它会分析源代码、识别攻击面，并执行真实利用来验证漏洞。该项目以 TypeScript 实现，GitHub 页面显示其累计星标为 56,410，且当天新增 450 颗星。

github · KeygraphHQ · 1月1日 22:01

**「背景」** GitHub 页面和项目介绍都把 Shannon 定位为“白盒”安全测试工具：先读源码，再结合浏览器自动化和命令行工具对正在运行的应用及其 API 发起利用，以证明漏洞是否真实存在。Keygraph 的开源页面还强调，它只报告已经被实际验证的漏洞，而不是仅凭静态分析给出推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web ...</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>

</ul>
</details>

**标签**: `#AI security`, `#application security`, `#web development`, `#open source`

---

<a id="item-tech-news-2"></a>
### [NVIDIA SkillEvaluator 开源](https://github.com/NVIDIA/SkillEvaluator) ⭐️ 8.0/10<span class="en-title" lang="en">NVIDIA SkillEvaluator open-sourced</span>

NVIDIA 开源了 SkillEvaluator，这是一个用于在 CI 中评估 AI agent 技能和插件的 Python 框架。它覆盖质量门禁、安全扫描、harness 兼容性检查、语义重叠检测、合成评测数据集生成，以及用于观察技能如何影响 agent 行为的在线评测，并提供可复用的 CI 模板以便接入任意仓库。

github · NVIDIA · 1月1日 22:01

**「背景」** 这类工具面向的是把 agent 技能、插件或扩展纳入持续集成流程的团队，重点不只是单元测试，还包括安全性、兼容性和行为层面的回归检查。该仓库以 Python 实现，说明它主要服务于现有 Python/CI 工作流中的自动化评估场景。

**标签**: `#AI agents`, `#open source`, `#MLOps`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [unkernel 将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10<span class="en-title" lang="en">unkernel compiles the Linux kernel to WebAssembly</span>

unkernel 是一个把真实 Linux 内核编译成 WebAssembly 的新项目，作者是 Pooya Parsa。它已经在 11 月发布，当前可通过 Wasmtime 运行 Linux 7.x micro-VM，并提供 unkernel-rs 的 Rust 和 Python 绑定；作者还给出了一个用 uv 直接试跑 \`uname -a\` 的示例。与用 v86 模拟整台电脑不同，unkernel 走的是更小、更快的路径，系统调用直接由内核处理。

rss · Simon Willison · 12月31日 23:47

**「背景」** Willison 提到自己以前试过 v86 来在 WebAssembly 中运行 Linux，但 v86 是完整机器模拟器，而 unkernel 试图把 Linux 内核本身作为单个 WebAssembly 模块运行。文章还提到，unkernel 已经被用于 Cloudflare Durable Objects 中的极低成本完整 Linux 机器，这说明它不只是概念演示。

**「影响」** 如果你想在浏览器或服务器端把 Linux 作为沙箱运行，unkernel-rs 现在已经提供了可直接尝试的 Rust 和 Python 包；作者给出的命令可以用 \`uv run --with unkernel-rs\` 直接启动并执行命令。对现有项目来说，这意味着可以评估是否用它替代更重的整机模拟方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dhruvvakharwala.dev/blogs/backspin-linux-durable-objects-rewind-branch-diff">backspin: Rewind, Branch and Diff Linux in Durable Objects</a></li>
<li><a href="https://unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#Rust`, `#Python`

---

<a id="item-tech-news-4"></a>
### [Grok 5 与 River-1-Base](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10<span class="en-title" lang="en">Grok 5 and River-1-Base</span>

SpaceX Super Intelligence 发布了 Grok 5，并给出了比以往更具体的规模与训练细节：它被描述为一个 1.8 万亿参数的 looped transformer，使用 100 万亿 token 训练，且是首个采用其新 C++ 栈的模型。该公司还称 Grok 5 由 22 万块 NVIDIA GPU 训练 11 天，并在内部基准和 SpaceX、Tesla 工程基准上优于所有公开可用模型；Artificial Analysis 则把它评为与 Gemini 4 Neon 持平，略低于 OpenAI 和 Anthropic 的最佳模型。与此同时，River 发布了 River-1-Base，这是一款 2.66 万亿参数的开权重模型，52.8B 激活参数、1M 上下文窗口，作者称其由 4 人团队在约 60 天内完成，训练消耗约 138 万 GB300 GPU 小时。

rss · Simon Willison · 12月31日 23:33

**「背景」** 这篇报道把两家实验室的年末发布放在一起：一边是闭源前沿模型 Grok 5，另一边是由前 xAI 联合创始人 Igor Babuschkin 参与创办的 River 发布的开权重模型 River-1-Base。文章还提到，River-1-Base 采用开权重许可，但要求任何下游模型名称中明确包含“River”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/31/grok-5-river-1/">Grok 5 and River - 1 - Base | Simon Willison’s Weblog</a></li>
<li><a href="https://kie.ai/blog/what-is-river-1-base">What Is River - 1 - Base ? 2.66T Params, 1M Context</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#foundation models`, `#machine learning`, `#GPU infrastructure`

---

<a id="item-tech-news-5"></a>
### [ZizkaDB 评估论文](https://arxiv.org/abs/2612.49247) ⭐️ 8.0/10<span class="en-title" lang="en">An Agent-Native Compliance Database: Verifiable Records, Erasure and Oversight for AI Agents under the EU AI Act, DORA and GDPR</span>

这篇 arXiv 论文评估了 ZizkaDB 这一面向 AI agent 的合规数据库，重点对照欧盟 AI Act、DORA 和 GDPR 的要求，覆盖可审计记录、抗篡改、删除权、人工控制和事件报告等能力。作者称他们在已发布软件上做了 11 项实验：服务器内置检查能拦住 17 类写入变更中的 7 类，离线验证器能发现 9 类，若使用审计方保留的导出则可发现 15 类；论文还报告了删除、回溯重建、暂停 agent、身份停用和大规模日志验证的具体结果。作者同时指出了 2 类无法被任何检查捕获的攻击，并称实验中发现的 5 个缺陷都已在发表前修复。

rss · arXiv cs.AI · 1月1日 05:00

**「背景」** 欧盟 AI Act 第 12 条要求自动记录 AI 系统行为，第 14 条要求保持人的控制；GDPR 第 17 条涉及删除个人数据，DORA 则强调防篡改和事件时钟等合规要求。该论文把这些监管义务直接映射到数据库设计与验证实验上，因此读者需要先理解这些法规对日志、删除和审计的基本要求。

**标签**: `#AI governance`, `#data privacy`, `#database systems`, `#regulatory compliance`

---

<a id="item-tech-news-6"></a>
### [语言模型自我报告可靠性受质疑](https://arxiv.org/abs/2612.49305) ⭐️ 8.0/10<span class="en-title" lang="en">On the reliability of introspective self-reports in language models</span>

这篇 arXiv 预印本检验语言模型的“内省式”自我报告是否真的反映内部表征，还是主要受提示中的期望影响。作者用对照激活加法、与之匹配的正交假干预，以及独立操纵文本期望的方式做了 4,232 次评估试验和 24 次回放试验，并在 6 个因子块和 3 个模型检查点的 50 个额外主题上重复比较。结果显示，Qwen 的一些期望线索效应远大于目标激活干预效应；例如原始 Qwen 参与实验中，期望线索在没有激活干预时的概率差为 0.620，而中性目标减假干预差仅为 0.0067。作者据此认为，目前还不能把这类自我报告可靠地当作内省证据。

rss · arXiv cs.AI · 1月1日 05:00

**「背景」** 这项工作建立在一个关键问题上：语言模型能否准确描述自己的内部状态，还是会顺着提示词中的暗示作答。相关背景可从更广泛的 LLM 评估与因果分析研究中理解，但本条目本身的核心是把“激活干预”和“文本期望”分开测量，以判断自我报告到底受哪一类因素驱动。

**「影响」** 对做模型可解释性、对齐或自我评估实验的研究者来说，这篇论文提示：如果不严格控制提示设计、干预强度和回答格式，模型自述可能会把“被提示出来的期望”误当成“真实内省”。因此，后续实验在把自我报告当证据之前，需要先验证其对干预的敏感性是否稳定。

**标签**: `#large language models`, `#interpretability`, `#AI evaluation`, `#machine learning research`

---

<a id="item-tech-news-7"></a>
### [Assayer：边缘代理的保守发布](https://arxiv.org/abs/2612.49335) ⭐️ 8.0/10<span class="en-title" lang="en">Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices</span>

这篇论文提出了 Assayer，一个面向边缘设备上“会用工具”的 LLM 代理的编译器和发布门控系统。作者称它把优化分成六层，并且只有在新的留出场景上通过统计发布门控后才允许出厂：包括任务成功率的非劣检验、对禁止写入的零容忍护栏、设备预算检查和溯源审计。论文还报告，在 Apple M4 Pro 笔记本上的 8,980 个 episode、10 组预注册门控运行中，某些只改配置的变换会牺牲质量换速度，而改变“实际计算内容”的构建在强基线之上可达到更高成功率和更低延迟。

rss · arXiv cs.AI · 1月1日 05:00

**「背景」** 边缘设备上的工具型 LLM 代理不仅要满足推理质量，还要避免错误写入、错误收件人等行为性失误；这类问题往往不会体现在困惑度、吞吐量或总体准确率上。与此前一些只关注单点验证或单层优化的代理系统不同，Assayer 试图把控制流、提示词、权重、推理、模型和解码一起纳入编译与发布流程。

**「影响」** 如果这套方法被采用，开发者在把工具型代理部署到边缘设备前，需要按请求类型和禁止动作做更细粒度的离线门控，而不能只看平均准确率或速度。论文还指出，面向专门化代理的门控必须按请求类型分层，因为一个只在训练中没见过的三类请求上表现很差的学生模型，仍可能通过整体门控。

**标签**: `#LLM agents`, `#edge computing`, `#model deployment`, `#AI safety`

---

<a id="item-tech-news-8"></a>
### [发现 LLM 隐蔽群体差异行为](https://arxiv.org/abs/2612.49353) ⭐️ 8.0/10<span class="en-title" lang="en">Discovering Covert Group-Conditional Behavior in LLMs</span>

这篇 arXiv 论文提出了一个用“helper LLM”发现大语言模型中隐蔽群体条件行为的流程，目标是识别经过微调或提示后、对不同用户群体区别对待的模型。作者让辅助模型提出可能受影响的用户群体、生成探测提示、形成行为差异假设，并对目标模型的回答进行评分。论文在已公开的隐藏行为模型基准上评估该流程，称其在 28 次审计中有 17 次找到了隐藏的群体条件行为并识别出受影响群体，但同时误报较多，因此还不能完全自动化。

rss · arXiv cs.AI · 1月1日 05:00

**「背景」** 这项工作建立在“隐藏行为”或“模型生物体”式评测之上，即研究者故意构造或利用带有特定偏差的模型，来检验审计方法能否发现不应公开暴露的行为。作者在摘要中还提到，他们评估了包括 AuditBench 在内的公开基准；相关作者 Ian Rios-Sialer 先前也有一篇关于“在没有显式标记的情况下发现 LLM 如何区别对待 LGBTQ+ 用户”的 arXiv 预印本，可见这篇论文延续了同一类群体偏差审计方向。

**标签**: `#AI safety`, `#large language models`, `#model evaluation`, `#machine learning`

---

<a id="item-tech-news-9"></a>
### [motty 登上 GitHub 热榜](https://github.com/t8y2/motty) ⭐️ 7.0/10<span class="en-title" lang="en">motty on GitHub Trending</span>

t8y2/motty 是一个 Go 语言桌面应用，主打把 SSH、SFTP、端口转发、VNC/RDP、AI 助手和 MCP 集成到一个原生窗口里；项目描述还称它不使用 webview。该仓库今天在 GitHub 日榜上获得 160 颗星，累计星标达到 6,861。它同时提供通过 Docker 在浏览器中运行的方式，但当前来源没有给出版本号或更细的技术实现细节。

github · t8y2 · 1月1日 22:01

**「背景」** GitHub 热榜通常反映的是仓库在短时间内获得的关注度，而不等同于发布了新版本或完成了功能验证。就这条来源而言，能确认的是 motty 作为一个面向远程运维与 AI 辅助的桌面工具正在快速吸引关注，但没有附带独立测评或变更记录来说明其能力边界。

**标签**: `#developer-tools`, `#remote-access`, `#go`, `#ai-assistant`

---

<a id="item-tech-news-10"></a>
### [llmfit：一键筛选可运行模型](https://github.com/AlexsJones/llmfit) ⭐️ 7.0/10<span class="en-title" lang="en">llmfit: one-click filtering of runnable models</span>

AlexsJones/llmfit 是一个用 Rust 编写的工具，主打“用一条命令找出哪些 LLM 和提供商能在你的硬件上运行”。仓库描述称它覆盖“数百个模型和提供商”，但当前提供的信息只说明它在 GitHub trending 日榜中出现，并未给出更具体的性能数据或兼容性测试结果。

github · AlexsJones · 1月1日 22:01

**「背景」** 这类工具通常用于在本地或自有算力上部署大模型前，快速判断显存、内存和推理后端是否匹配。llmfit 的定位是把“模型选择”和“硬件约束”放到同一个查询流程里，减少逐个试错的成本。

**标签**: `#machine learning`, `#developer tools`, `#open source`, `#AI infrastructure`

---



<details class="omitted"><summary>未入选资讯（37 条）</summary><ol><li><a href="https://github.com/OpenBMB/MiniCPM-o" rel="nofollow noopener noreferrer" title="OpenBMB/MiniCPM-o">OpenBMB/MiniCPM-o 开源项目<span class="en-title" lang="en">OpenBMB/MiniCPM-o open-source project</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/google/osv-scanner" rel="nofollow noopener noreferrer" title="google/osv-scanner">google/osv-scanner 漏洞扫描器<span class="en-title" lang="en">google/osv-scanner vulnerability scanner</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/LadybirdBrowser/ladybird" rel="nofollow noopener noreferrer" title="LadybirdBrowser/ladybird">LadybirdBrowser/ladybird 独立网页浏览器<span class="en-title" lang="en">LadybirdBrowser/ladybird independent web browser</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/unslothai/unsloth" rel="nofollow noopener noreferrer" title="unslothai/unsloth">unslothai/unsloth 本地运行和训练LLM与扩散模型<span class="en-title" lang="en">unslothai/unsloth for running and training LLMs and diffusion models locally</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/huggingface/speech-to-speech" rel="nofollow noopener noreferrer" title="huggingface/speech-to-speech">huggingface/speech-to-speech 用开源模型构建语音代理<span class="en-title" lang="en">huggingface/speech-to-speech for building voice agents with open-source models</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/hatchet-dev/hatchet" rel="nofollow noopener noreferrer" title="hatchet-dev/hatchet">hatchet-dev/hatchet 后台任务与工作流编排引擎<span class="en-title" lang="en">hatchet-dev/hatchet background jobs and workflow orchestration engine</span></a><small>GitHub · 7 分 · 超出入选名额</small></li><li><a href="https://microsoft.github.io/TRELLIS.3/" rel="nofollow noopener noreferrer" title="TRELLIS.3">TRELLIS.3<span class="en-title" lang="en">TRELLIS.3</span></a><small>Hacker News · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.49216" rel="nofollow noopener noreferrer" title="SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse for Efficient Small Language Model Inference">SLMCoach：带跨轮复用的上下文自适应LM头缓存<span class="en-title" lang="en">SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse for Efficient Small Language Model Inference</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.49257" rel="nofollow noopener noreferrer" title="Akili: Recognition of Prior Exposure Under Bounded Language Model Memory">Akili：受限语言模型记忆下的先前暴露识别<span class="en-title" lang="en">Akili: Recognition of Prior Exposure Under Bounded Language Model Memory</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.49306" rel="nofollow noopener noreferrer" title="Artifact-Driven Metadata Schema Development: A Human-in-the-Loop Methodology with Multimodal LLMs">基于工件的元数据模式开发：结合多模态LLM的人在回路方法<span class="en-title" lang="en">Artifact-Driven Metadata Schema Development: A Human-in-the-Loop Methodology with Multimodal LLMs</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.49363" rel="nofollow noopener noreferrer" title="Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction">通过LLM驱动的知识图谱构建连接理论与实践<span class="en-title" lang="en">Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://arxiv.org/abs/2612.49391" rel="nofollow noopener noreferrer" title="Imitating Human Mouse Movement with Diffusion Models, Action Chunking and Noise Control">用扩散模型、动作分块和噪声控制模仿人类鼠标移动<span class="en-title" lang="en">Imitating Human Mouse Movement with Diffusion Models, Action Chunking and Noise Control</span></a><small>arXiv cs.AI · 7 分 · 超出入选名额</small></li><li><a href="https://github.com/firecrawl/firecrawl" rel="nofollow noopener noreferrer" title="firecrawl/firecrawl">firecrawl/firecrawl：开源项目，面向智能体的网页与知识连接工具<span class="en-title" lang="en">firecrawl/firecrawl: an open-source project for connecting web pages and knowledge for agents</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/DavidHDev/react-bits" rel="nofollow noopener noreferrer" title="DavidHDev/react-bits">DavidHDev/react-bits：开源项目，React 与 Next.js 动画交互组件库<span class="en-title" lang="en">DavidHDev/react-bits: an open-source library of animated interactive components for React and Next.js</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/" rel="nofollow noopener noreferrer" title="localhost has automatic subdomains">localhost 自动子域名<span class="en-title" lang="en">localhost has automatic subdomains</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://news.ycombinator.com/item?id=51150413" rel="nofollow noopener noreferrer" title="Tell HN: Travis CI shutting down by July 2027">HN：Travis CI 将于 2027 年 7 月关闭<span class="en-title" lang="en">Tell HN: Travis CI shutting down by July 2027</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/" rel="nofollow noopener noreferrer" title="What if the bottleneck is software demand, not supply?">如果瓶颈是软件需求，而不是供给呢？<span class="en-title" lang="en">What if the bottleneck is software demand, not supply?</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.49295" rel="nofollow noopener noreferrer" title="Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns">科学调查流程对评估真菌电活动模式的大语言模型智能体的依赖效应<span class="en-title" lang="en">Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.49351" rel="nofollow noopener noreferrer" title="Does a Benchmark Auditor Beat Flagging Everything? Pricing Defects in Evaluation Environments by Expected Loss">评估环境中的缺陷定价：基准审计器能否胜过全部标记？<span class="en-title" lang="en">Does a Benchmark Auditor Beat Flagging Everything? Pricing Defects in Evaluation Environments by Expected Loss</span></a><small>arXiv cs.AI · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/soxoj/maigret" rel="nofollow noopener noreferrer" title="soxoj/maigret">soxoj/maigret：开源项目，按用户名从 3 万个网站收集人物档案<span class="en-title" lang="en">soxoj/maigret: open-source project that collects person profiles from 30,000 websites by username</span></a><small>GitHub · 5 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker" rel="nofollow noopener noreferrer" title="physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker：开源项目，NVIDIA GPU UEFI 预驱动解锁工具<span class="en-title" lang="en">physicsdolphin/nv-uefi-unlocker: open-source tool for unlocking NVIDIA GPU UEFI pre-boot driver</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/mattpocock/skills" rel="nofollow noopener noreferrer" title="mattpocock/skills">mattpocock/skills：开源项目，工程师技能集<span class="en-title" lang="en">mattpocock/skills: open-source project for an engineer skill set</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking" rel="nofollow noopener noreferrer" title="Newer Claude seems more willing to implement user tracking">新版 Claude 似乎更愿意实现用户跟踪<span class="en-title" lang="en">Newer Claude seems more willing to implement user tracking</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.ycombinator.com/item?id=51146328" rel="nofollow noopener noreferrer" title="Ask HN: What career will you switch to when AI replaces developers?">问 HN：如果 AI 取代开发者，你会转行做什么？<span class="en-title" lang="en">Ask HN: What career will you switch to when AI replaces developers?</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://arxiv.org/abs/2612.49312" rel="nofollow noopener noreferrer" title="Rigorous Knowledge and Efficient Queries for Trustworthy AI, Proceedings of the 5th Workshop on Logic and Practice of Programming (LPOP)">可信 AI 的严谨知识与高效查询：第 5 届 LPOP 研讨会论文集<span class="en-title" lang="en">Rigorous Knowledge and Efficient Queries for Trustworthy AI, Proceedings of the 5th Workshop on Logic and Practice of Programming (LPOP)</span></a><small>arXiv cs.AI · 4 分 · 低于 7 分门槛</small></li><li><a href="https://podcasters.spotify.com/pod/show/machinelearningstreettalk/episodes/Why-Vision-and-Language-Models-Converge-on-One-Reality--Phillip-Isola-e3vihh1" rel="nofollow noopener noreferrer" title="Why Vision and Language Models Converge on One Reality — Phillip Isola">为什么视觉和语言模型会收敛到同一个现实——Phillip Isola<span class="en-title" lang="en">Why Vision and Language Models Converge on One Reality — Phillip Isola</span></a><small>Machine Learning Street Talk · 4 分 · 超出入选名额 · 节目简介</small></li><li><a href="https://www.20minutos.es/tecnologia/moviles-dispositivos/anthropic-le-gana-muneca-openai-ya-puedes-hablar-con-claude-apple-watch_7068493_0.html" rel="nofollow noopener noreferrer" title="📢 Anthropic ha lanzado una aplicación oficial de Claude para el Apple Watch. Per">Anthropic 推出 Apple Watch 版 Claude 官方应用<span class="en-title" lang="en">Anthropic launches an official Claude app for Apple Watch</span></a><small>Telegram · 4 分 · 低于 7 分门槛</small></li><li><a href="https://shellzine.net/chongqing-on-cyberpunk-35mm/" rel="nofollow noopener noreferrer" title="Chongqing on Cyberpunk 35mm">重庆的赛博朋克 35mm<span class="en-title" lang="en">Chongqing on Cyberpunk 35mm</span></a><small>Hacker News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://standardebooks.org/blog/public-domain-day-2027" rel="nofollow noopener noreferrer" title="Public Domain Day 2027 in Literature">2027 年文学公共领域日<span class="en-title" lang="en">Public Domain Day 2027 in Literature</span></a><small>Hacker News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://lexfridman.com/bruce-schneier/" rel="nofollow noopener noreferrer" title="#508 – AI Breaking Cryptography, Encryption, Security, Hacking, Spying &amp; Privacy">#508 – AI 颠覆密码学、加密、安全、黑客、监控与隐私<span class="en-title" lang="en">#508 – AI Breaking Cryptography, Encryption, Security, Hacking, Spying &amp; Privacy</span></a><small>Lex Fridman Podcast · 3 分 · 低于 4 分门槛 · <a href="https://lexfridman.com/bruce-schneier-transcript/">逐字稿</a></small></li><li><a href="https://noticias.ai/deepseek-pago-por-uso-web-app-sin-suscripcion/" rel="nofollow noopener noreferrer" title="📢 DeepSeek planea cobrar por uso real en lugar de aplicar una suscripción mensua">DeepSeek 计划按实际用量收费而非月度订阅<span class="en-title" lang="en">DeepSeek plans to charge based on actual usage rather than a monthly subscription</span></a><small>Telegram · 3 分 · 低于 7 分门槛</small></li><li><a href="https://floodlightnews.org/dow-dioxane-mississippi-river-louisiana/" rel="nofollow noopener noreferrer" title="Dow dumped record amount of likely cancer-causing toxin into Mississippi River">道氏公司向密西西比河排放了创纪录的疑似致癌毒素<span class="en-title" lang="en">Dow dumped record amount of likely cancer-causing toxin into Mississippi River</span></a><small>Hacker News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://computerhoy.20minutos.es/tecnologia/openai-asegura-haber-resuelto-1-los-7-problemas-milenio-con-su-ia-los-expertos-piden-pruebas_7076011_0.html" rel="nofollow noopener noreferrer" title="📢 Resolver la conjetura de Birch y Swinnerton-Dyer sería un hito histórico para">破解 Birch 和 Swinnerton-Dyer 猜想或成 AI 历史性里程碑<span class="en-title" lang="en">Solving the Birch and Swinnerton-Dyer conjecture could be a historic milestone for AI</span></a><small>Telegram · 2 分 · 低于 7 分门槛</small></li><li><a href="https://simonwillison.net/2027/Jan/1/ben-collins/" rel="nofollow noopener noreferrer" title="Quoting Ben Collins">引用 Ben Collins<span class="en-title" lang="en">Quoting Ben Collins</span></a><small>Simon Willison · 1 分 · 低于 7 分门槛</small></li><li><a href="https://latent.space/p/ainews-grok-5/" rel="nofollow noopener noreferrer" title="[AINews] Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research">[AINews] Grok 5 击败 Neon，让 SpaceXSI 重回前沿：综合第 3，知识工作和 AI 研究第 1<span class="en-title" lang="en">&#91;AINews&#93; Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research</span></a><small>Latent Space · AI News · 1 分 · 低于 7 分门槛</small></li><li><a href="https://bsky.app/profile/simonwillison.net/post/3n5zhpo46w22y" rel="nofollow noopener noreferrer" title="I have found the true purpose for 3D printers: printing accessories for your New">我找到了 3D 打印机的真正用途：打印新年夜配件<span class="en-title" lang="en">I have found the true purpose for 3D printers: printing accessories for your New</span></a><small>Bluesky · 1 分 · 低于 7 分门槛</small></li><li><a href="https://bsky.app/profile/aly.gg/post/3n636vuxdp223" rel="nofollow noopener noreferrer" title="people who want to ban open weights want to ban open access generally.">想禁开放权重的人，其实也想禁开放访问<span class="en-title" lang="en">people who want to ban open weights want to ban open access generally.</span></a><small>Bluesky · 1 分 · 低于 7 分门槛</small></li></ol></details>
{% endraw %}
