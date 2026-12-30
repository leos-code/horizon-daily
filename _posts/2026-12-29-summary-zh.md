---
layout: default
title: "每日速递 · 2026-12-29"
date: 2026-12-29
lang: "zh"
permalink: /2026-12-29/
---

{% raw %}
> 从 39 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [NVIDIA/warp 登上 GitHub 趋势榜](#item-tech-news-1) ⭐️ 8.0/10<span class="en-title" lang="en">NVIDIA/warp trends on GitHub</span>
2. [Ansible Galaxy 官方仓库遭入侵](#item-tech-news-2) ⭐️ 8.0/10<span class="en-title" lang="en">Ansible Galaxy official repository compromised</span>
3. [Claude 移除欺诈防护测试](#item-tech-news-3) ⭐️ 8.0/10<span class="en-title" lang="en">Claude removed fraud protection tests</span>
4. [agent-wechat 登上 GitHub 热榜](#item-tech-news-4) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat trends on GitHub</span>
5. [lusor：云端真机移动代理](#item-tech-news-5) ⭐️ 7.0/10<span class="en-title" lang="en">lusor-ai/lusor — Mobile agents on real devices in the cloud</span>
6. [MinerU 登上 GitHub 热榜](#item-tech-news-6) ⭐️ 7.0/10<span class="en-title" lang="en">opendatalab/MinerU trends on GitHub</span>

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的首日支持](#item-tech-blog-1) ⭐️ 8.0/10<span class="en-title" lang="en">MAGI-2 first-day support in vLLM-Omni</span>
2. [vime v0.4.0：跨硬件的高性能 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10<span class="en-title" lang="en">vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms</span>

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NVIDIA/warp 登上 GitHub 趋势榜](https://github.com/NVIDIA/warp) ⭐️ 8.0/10<span class="en-title" lang="en">NVIDIA/warp trends on GitHub</span>

NVIDIA/warp 作为一个 Python 框架出现在 GitHub 每日趋势仓库中，定位于 GPU 加速的仿真、机器人和机器学习。当前页面显示该仓库总星标为 8,811，且当天新增 680 个星标。来源材料没有显示版本发布、功能变更或其他具体更新，只能确认它在当天获得了较高关注度。

github · NVIDIA · 12月29日 05:53

**「背景」** Warp 是 NVIDIA 维护的开源 Python 框架，面向需要 GPU 计算的仿真和机器人工作负载。GitHub 趋势榜通常反映短期关注度上升，而不等同于某个已验证的产品发布或性能突破。

**标签**: `#GPU computing`, `#robotics`, `#machine learning`, `#Python`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10<span class="en-title" lang="en">Ansible Galaxy official repository compromised</span>

这篇报道称，Ansible 的官方注册表 Ansible Galaxy 遭到入侵，影响了从该仓库下载集合的用户。根据来源摘要，受影响范围还包括通过镜像或缓存获取这些集合的环境，因此这属于软件供应链安全事件，而不是单一站点故障。当前提供的材料没有给出具体受影响集合、版本或修复状态。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态中用于分发 collections 和 roles 的官方仓库，许多自动化环境会直接从这里拉取依赖。对于这类仓库，攻击者一旦污染发布内容，后续通过镜像、缓存或自动化构建链路传播的风险会很高。

**「影响」** 如果你的环境在报道所述时间窗口内从 Ansible Galaxy、镜像或缓存安装过集合，就需要核查已安装内容的完整性，并确认是否存在被替换或篡改的依赖。对运维团队来说，这类事件通常意味着要暂停自动更新、重新验证供应源，并优先检查暴露在生产自动化中的集合。

**「社区讨论」** 评论区的讨论主要集中在供应链安全的现实风险上。有人把这类事件与更广泛的包仓库风险联系起来，也有人表示会因此收紧自建服务的暴露面、减少直接对外开放的自动化组件。

**标签**: `#supply-chain security`, `#Ansible`, `#DevOps`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Claude 移除欺诈防护测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10<span class="en-title" lang="en">Claude removed fraud protection tests</span>

Anthropic 已从 Claude 中移除一项有争议的“欺诈防护测试”，该公司在支持页面中说明，这项测试曾在 12 月 15 日至 27 日期间影响少于 10% 的 Claude Desktop 免费、Pro、Max 和 Ultra 账户。公司还表示，将删除这次测试期间收集的数据。社区讨论集中在这项测试是否属于未充分披露的设备检查，以及 Anthropic 对收集范围的说明是否足够透明。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** 这起事件之所以引发关注，是因为 Claude Desktop 被指在用户不充分知情的情况下进行了设备检查和数据收集。当前页面把这次行为描述为一项“fraud prevention test”，说明争议核心不只是功能本身，而是其隐蔽性和收集范围。

**「社区讨论」** 评论区的主要分歧点在于 Anthropic 是否真正说明了全部收集内容，以及这次下线是否只是“被发现后才撤回”。一些评论者认为，公司没有道歉，也没有清楚回答“我的账户是否被包含在内”这类关键问题；另一些人则直接把这次测试视为对信任的严重损害。

**标签**: `#AI safety`, `#privacy`, `#security`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [agent-wechat 登上 GitHub 热榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10<span class="en-title" lang="en">thisnick/agent-wechat trends on GitHub</span>

thisnick/agent-wechat 是一个用 Rust 编写的开源微信客户端替代方案，面向桌面端、CLI、API 和 AI agents。该仓库在 GitHub 日榜中获得 841 个新增星标，总星标数为 4,156。当前信息只表明它在 GitHub 上受到关注，并未提供独立的性能测试或正式发布说明。

github · thisnick · 12月29日 05:53

**「背景」** GitHub Trending 日榜通常反映的是仓库在短时间内获得关注的速度，而不是成熟度或生产可用性。这里的关键信息是它定位为“开源微信客户端”并同时面向桌面、命令行、API 和 AI agent 场景。

**标签**: `#open source`, `#Rust`, `#developer tools`, `#AI agents`, `#messaging`

---

<a id="item-tech-news-5"></a>
### [lusor：云端真机移动代理](https://github.com/lusor-ai/lusor) ⭐️ 7.0/10<span class="en-title" lang="en">lusor-ai/lusor — Mobile agents on real devices in the cloud</span>

lusor-ai/lusor 是一个 TypeScript 项目，主打把“agents”部署到云端的真实 iPhone 和 Android 设备上，并强调可按规模运行。当前可见信息只说明了仓库描述和热度数据：该仓库总星标为 2,790，今天新增 920 颗星。源材料没有提供更具体的功能细节、版本号或已发布的运行结果。

github · lusor-ai · 12月29日 05:53

**「背景」** 这类项目通常位于移动自动化、设备云和 AI agent 编排的交叉点，目标是让软件在真实手机而不是模拟器上执行操作。就这条来源而言，能确认的只是它面向 iPhone 和 Android 真机云部署，其他实现细节未披露。

**标签**: `#mobile automation`, `#AI agents`, `#cloud infrastructure`, `#open source`

---

<a id="item-tech-news-6"></a>
### [MinerU 登上 GitHub 热榜](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10<span class="en-title" lang="en">opendatalab/MinerU trends on GitHub</span>

opendatalab/MinerU 进入 GitHub 日榜趋势仓库，项目描述称它可将 PDF 和 Office 文档转换为适合 LLM 使用的 markdown/JSON，面向 agentic workflows。该仓库为 Python 项目，当前显示总星标 88,581，今日新增 1,071 颗星。来源只说明了仓库热度和用途，没有提供版本发布或功能变更细节。

github · opendatalab · 12月29日 05:53

**「背景」** 这类工具通常用于把复杂文档解析、结构化后再交给大模型或自动化代理处理，从而减少手工清洗和格式转换工作。MinerU 的当前描述强调的是“LLM-ready”输出格式，而不是某个具体模型或框架的集成。

**标签**: `#open-source`, `#LLM tooling`, `#document processing`, `#Python`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10<span class="en-title" lang="en">MAGI-2 first-day support in vLLM-Omni</span>

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 现在支持 Sand.ai 的 MAGI-2，这是一款 482B 参数的扩散 Transformer，能同时生成视频和立体声音频。作者用同一段十秒咖啡馆提示词，在 8 张 B300 上比较了四种路由专家配置，重点看显存占用、生成时延以及量化带来的取舍。

**「方案」** MAGI-2 把视频、音频、文本和参考输入打包进同一序列，在 16 步去噪中共同更新；中间 36 层使用多头 latent MoE，每个路由头从 256 个专家里选 8 个，vLLM-Omni 通过按路由头分片，让每个 worker 本地完成选专家和聚合。作者还解释了 FlashInfer 的实现：先把激活按专家分组，再做门控、上投影、SwiGLU 和下投影，最后用 FP32 累加。实测里，路由专家从 BF16 换成 NVFP4 后，峰值 GPU 显存从 173.42 GiB 降到 89.41 GiB，减少 84.01 GiB；MXFP8 则是 114.73 GiB，而 BF16 的 FlashInfer 路径为 173.42 GiB，原生 BF16 为 166.98 GiB。代价是画面误差上升：以原生 BF16 为参考，RGB 平均绝对误差从 1.44 增到 7.23，但作者没有评估音频质量或口型同步。文章还展示了 Sol-Attn 这种块稀疏注意力：在长序列上只对部分视频块做全量注意力，同时保持音频、文本和参考块密集；在 93,795 token 的合成输入上，它在 RTX PRO 6000 和 RTX 5090 上分别达到约 3.55× 和 3.31× 的单算子加速，但作者也指出这只是算子级测试，B300 的视频基准仍使用密集注意力。后半部分进一步比较了预取、常驻层数和离线布局：例如在 H100 上，Sol-Attn 让 4 秒请求的服务器时间从 62.16 秒降到 39.81 秒，而在 B200 上把常驻层从 8 提到 22 会减少每步传输量，却增加初始拷贝，单靠这组三步剖面还不能断言整请求一定更快。最后，作者给出 B300 上 8 卡与 4 卡离线生成的优化前后对比，8 卡平均中位数从 131.12 秒降到 120.57 秒，4 卡从 306.87 秒降到 246.03 秒，但这些收益混合了专家内核、注意力调度和解码布局变化，不能简单归因于某一个因素。

**「启示」** 这篇文章的核心意思是：像 MAGI-2 这样超大 MoE 扩散模型，真正可用的关键不只是“能跑”，而是把路由、注意力、预取和解码布局一起协同设计。vLLM-Omni 的首日支持说明，精度压缩和通信/调度优化可以显著降低显存与时延，但收益、画质和适用范围都必须在具体模型与具体部署形态下分别验证。

**标签**: `#mixture-of-experts`, `#model-serving`, `#quantization`, `#distributed-systems`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件的高性能 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10<span class="en-title" lang="en">vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms</span>

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime v0.4.0 的重点，是把强化学习训练和 vLLM 更紧密地结合起来，让 rollout、权重同步和恢复能力在多种硬件上都更稳定、更快。作者指出，随着模型和集群规模变大，单个 rollout worker、全量权重同步以及训练与推理不一致，都会成为端到端训练的瓶颈。

**「方案」** 这次发布的核心思路，是把训练循环拆成可并行、可增量、可校验的几层。首先，分布式 fully async rollout 让多个 Ray 节点并行调度请求、打分和筛选样本，global scheduler 再把各节点完成的 sample group 组装成训练 batch；在 2×16 NPU、Qwen3.5-35B-A3B、全局 batch 256、16K 响应上限的测试里，rollout 每步时间从 451.65 秒降到 383.24 秒，端到端吞吐从 5,576 提升到 6,648 effective response tokens/s。其次，vime 接入 vLLM 的 native Weight Transfer，把协调和张量传输解耦，并用 sparse delta update 只传变化的参数和索引；作者报告在 Qwen3-30B-A3B 上，平均同步负载从 56.87 GiB 降到 0.38 GiB，三次后续更新的同步时间从 31.63 秒降到 12.58 秒。再者，在线 speculative decoding 让 DSpark 和 EAGLE3 draft model 在训练中持续更新，发布新权重后无需重启引擎；在 8×GPU、30 轮 GRPO 的测试里，DSpark 将 rollout 时间从 93.1 秒降到 46.0 秒，EAGLE3 降到 51.0 秒，分别把整步时间压到 147.0 秒和 157.8 秒。为了避免训练与 rollout 偏差扩大，vime 还加入了 Weight Checker、Trace Replay 和 Score Centering，并提供请求级中断续跑、引擎故障恢复、训练恢复与 checkpoint 回滚。最后，更新后的 Accelerator 接口把这些能力扩展到 NVIDIA CUDA、Ascend NPU 和 AMD ROCm，形成统一的训练、rollout 和权重更新流程。

**「启示」** 作者想证明的是，RL 训练的性能提升不只来自更快的推理内核，而是来自把 rollout、权重同步、校验和恢复做成一个协同系统。vime v0.4.0 的价值在于，它把这种系统化优化推广到了更多硬件平台，并把可靠性当作和吞吐同等重要的目标。

**标签**: `#reinforcement-learning`, `#distributed-systems`, `#model-serving`, `#performance-optimization`

---



<details class="omitted"><summary>未入选资讯（31 条）</summary><ol><li><a href="https://github.com/0x0funky/agent-sprite-forge" rel="nofollow noopener noreferrer" title="0x0funky/agent-sprite-forge">agent-sprite-forge：用 AI 生成二维游戏角色、动作和地图<span class="en-title" lang="en">0x0funky/agent-sprite-forge</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/BitterSecurity/Decepticon" rel="nofollow noopener noreferrer" title="BitterSecurity/Decepticon">Decepticon：面向红队的自动化安全测试智能体<span class="en-title" lang="en">BitterSecurity/Decepticon</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/google/or-tools" rel="nofollow noopener noreferrer" title="google/or-tools">OR-Tools：谷歌运筹优化工具集<span class="en-title" lang="en">google/or-tools</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/yushui2022/Moltskin-Browser" rel="nofollow noopener noreferrer" title="yushui2022/Moltskin-Browser">Moltskin Browser：为 AI 智能体提供独立浏览器环境<span class="en-title" lang="en">yushui2022/Moltskin-Browser</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/Panniantong/Agent-Reach" rel="nofollow noopener noreferrer" title="Panniantong/Agent-Reach">Agent-Reach：让 AI 智能体跨平台搜索和阅读内容<span class="en-title" lang="en">Panniantong/Agent-Reach</span></a><small>GitHub · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.yanirnulman.com/humane" rel="nofollow noopener noreferrer" title="Humane">Humane：人性化<span class="en-title" lang="en">Humane</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer" rel="nofollow noopener noreferrer" title="The Mind of a DeepSeek Engineer">一位 DeepSeek 工程师的思考<span class="en-title" lang="en">The Mind of a DeepSeek Engineer</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm" rel="nofollow noopener noreferrer" title="The recovery of the Morris Worm&#x27;s original source code, after 38 years">时隔 38 年，莫里斯蠕虫的原始源代码是如何找回的？<span class="en-title" lang="en">The recovery of the Morris Worm&#x27;s original source code, after 38 years</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/" rel="nofollow noopener noreferrer" title="Linux man-pages are no longer maintained due to lack of funding">因资金不足，Linux man-pages 项目停止维护<span class="en-title" lang="en">Linux man-pages are no longer maintained due to lack of funding</span></a><small>Hacker News · 6 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/fournarin/claymation" rel="nofollow noopener noreferrer" title="Claymation with Three.js">用 Three.js 制作黏土动画<span class="en-title" lang="en">Claymation with Three.js</span></a><small>Hacker News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://publicdomainreview.org/features/entering-the-public-domain/2027/" rel="nofollow noopener noreferrer" title="What will enter the public domain in 2027?">哪些作品将在 2027 年进入公有领域？<span class="en-title" lang="en">What will enter the public domain in 2027?</span></a><small>Hacker News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875" rel="nofollow noopener noreferrer" title="Mosquito biting preferences at a large music festival">大型音乐节上，蚊子更爱叮谁？<span class="en-title" lang="en">Mosquito biting preferences at a large music festival</span></a><small>Hacker News · 5 分 · 低于 7 分门槛</small></li><li><a href="https://www.infobae.com/tecno/2026/11/24/anthropic-lanzo-claude-ship-una-ia-que-revisa-corrige-y-aprueba-el-codigo-de-los-programadores/" rel="nofollow noopener noreferrer" title="📢 Anthropic ha lanzado Claude Ship, una suite de agentes de inteligencia artific">Anthropic 推出 AI 智能体套件 Claude Ship<span class="en-title" lang="en">Anthropic launches Claude Ship, a suite of AI agents</span></a><small>Telegram · 5 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/Thysrael/Horizon" rel="nofollow noopener noreferrer" title="Thysrael/Horizon">Horizon：用 AI 打造个人新闻雷达<span class="en-title" lang="en">Thysrael/Horizon</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/sergebulaev/linkedin-skills" rel="nofollow noopener noreferrer" title="sergebulaev/linkedin-skills">linkedin-skills：用 Claude Code 和 Codex 撰写领英帖子、分析动态<span class="en-title" lang="en">sergebulaev/linkedin-skills</span></a><small>GitHub · 4 分 · 低于 7 分门槛</small></li><li><a href="https://emeraldbook.org/news/dec-2526-2/" rel="nofollow noopener noreferrer" title="Not One Case: How Every Single &quot;Rogue AI&quot; Incident Was Prompted to Go Rogue">作者称，每起 AI「失控」事件背后都有人用提示词引导<span class="en-title" lang="en">Not One Case: How Every Single &quot;Rogue AI&quot; Incident Was Prompted to Go Rogue</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://de-claude.net/" rel="nofollow noopener noreferrer" title="Time to DeClaude">是时候告别 Claude 了<span class="en-title" lang="en">Time to DeClaude</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://github.com/LayoutXML/Umber-Finch-check" rel="nofollow noopener noreferrer" title="Check if Claude Desktop&#x27;s hidden device check ran on your computer">如何查看 Claude Desktop 是否在你的电脑上执行过隐藏的设备检查<span class="en-title" lang="en">Check if Claude Desktop&#x27;s hidden device check ran on your computer</span></a><small>Hacker News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://es.digitaltrends.com/computadoras/claude-ayudo-a-llevar-un-emulador-de-ps2-al-navegador-y-puede-ejecutar-gta-san-andreas/" rel="nofollow noopener noreferrer" title="📢 Es fascinante ver cómo Claude ha permitido llevar el emulador PCSX2 al navegad">借助 Claude，将 PCSX2 模拟器移植到浏览器<span class="en-title" lang="en">Bringing the PCSX2 emulator to the browser with Claude</span></a><small>Telegram · 4 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6701" rel="nofollow noopener noreferrer" title="✳️ Crear ChatGPT, como poner en marcha un universo">创造 ChatGPT，如同启动一个宇宙<span class="en-title" lang="en">Creating ChatGPT is like setting a universe in motion</span></a><small>Telegram · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiYkFVX3lxTE9OZjZweEc1SHlva1EybU9UVjEtcmxRZ1hJeFgwZktiNXJvMVhfQ3hEbGRLZVFHYlgzZjFBWmdOblBzZndJYnVGVmxOVnl3dWZNZkRaRVgtcFlqenRqR2xOakZR?oc=5" rel="nofollow noopener noreferrer">大模型进入芯片设计，国产EDA机会来了？ - 财新<span class="en-title" lang="en">Did large models enter chip design, and is an opportunity for domestic EDA emerging? - Caixin</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMib0FVX3lxTE1CaUZsRnZFQXVBaDczbTNOWEhJeHREVWUxbXlPYzZMN1Z3T3pPMnVFS3ozOXpMbXpBSlVXWmJzT0VXdjRBM2lFd3BZYkp6MTVvTG5vNEpkYWJQYmk2R2tuTFFXTmlvaE84ckNkNlNvOA?oc=5" rel="nofollow noopener noreferrer">深层油气全国重点实验室发布“问石”油气勘探开发大模型 - 中国经济网<span class="en-title" lang="en">The National Key Laboratory of Deep Oil and Gas Releases the &quot;Wenshi&quot; Large Model for Oil and Gas Exploration and Development - China Economic Net</span></a><small>Google News · 4 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMijAFBVV95cUxOTUJTSVBkZHNLNzgyYk40WlVJNXFzQm1BNVg1VnRXa3pONVRGMXMzekVoZF9acG9fWmNKVTFOby0yRkljall0TWpOdHRqRmZlS1M4aWpXSWZTUGlpT1haWVpabzVJSXloVG9KRENBZE81N1JMQXo0M0lQZm1NRzJNS253X3V3T0stQkVYcg?oc=5" rel="nofollow noopener noreferrer">金融大模型从工具到内生应用的蝶变 - 21财经<span class="en-title" lang="en">The transformation of financial large models from tools to endogenous applications - 21 Finance</span></a><small>Google News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTFBjUExJSHZZMXpNS2dXWE9vb1BZREhFdlVnN2QtVWhMb0ZSNFpqRUxhbjZ1RGRRcndYNTczVmVyTnRCcldiTHF2SkVkb2c3NzFuUkYtSzlXeXY4VTU0a0E?oc=5" rel="nofollow noopener noreferrer">陈国汪：中国银行业AI智能体应用取得阶段性进展 - 中国电子银行网<span class="en-title" lang="en">Chen Guowang: AI agent applications in China&#x27;s banking industry have achieved phased progress - China E-Banking Net</span></a><small>Google News · 3 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMid0FVX3lxTE90NE81VmNoRzJnMHJCZzRTZzFWQkhVQk02aWNIX3h5V0pWMlFvcjN6TDQyVi1yUjVhVVNGX3MyTVk4VGJ2Sng2UGx5S01EdVVwT1FMNkFKR09DeFFoNEdhTW9QNkU5cTBUVFpJM1NENGhWekZ4MG4w?oc=5" rel="nofollow noopener noreferrer">山东垂域大模型发展观察 - 新华网<span class="en-title" lang="en">An observation of the development of vertical-domain large models in Shandong - Xinhua Net</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiXkFVX3lxTE1fYVlaYm5tWmtFZzhwMklDajRvT2FsYWJJTi04dDNPSVVGQzNiLUhOR3dRc21EbzVEcTkwVU5WTVVablhXUjAtc1M1emo2c280S2pqMUloX2p4LVZuU0E?oc=5" rel="nofollow noopener noreferrer">爱思科技开放大模型后训练全链路服务，降低企业模型定制门槛 - 中华网<span class="en-title" lang="en">Aisi Technology opens end-to-end post-training services for large models, lowering the threshold for enterprise model customization - China.com</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiiAFBVV95cUxNWUYweFp4dUFWRm5fNU9uNEx1bVZzcjhmZ1lkUUtHVm8zYTdIc2NGclV2NHRmcXZuWE5rTjk4R2NQdHFFenRwVlNkSzhhd3Rac0ZYYjh6aW1sMWNGRVdoS0xjbk9yc05ZREFFTHh6dkwzc1VOTXp3b3RFMy1yb3hqNlZxWUxzckZE?oc=5" rel="nofollow noopener noreferrer">看懂垂域大模型：AI不是只有聊天这一种打开方式 - 搜狐网<span class="en-title" lang="en">Understanding vertical-domain large models: AI is not only about chatting - Sohu</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://news.google.com/rss/articles/CBMiW0FVX3lxTE0yQU5MWW52clZwcTVQZWlvZ3paNFRqaWphRW5SdTMtMGc0WUpFaEsyTzZLaUJPemx1VDlKYUVYb0wxZFcxZ3QtczVDWmhGek5QaWNBSFNucGdiYkU?oc=5" rel="nofollow noopener noreferrer">英国监管机构警告消费者：切勿与AI智能体分享银行账户信息 - 36Kr<span class="en-title" lang="en">UK regulators warn consumers: do not share bank account information with AI agents - 36Kr</span></a><small>Google News · 2 分 · 低于 7 分门槛</small></li><li><a href="https://www.sec.gov/Archives/edgar/data/1045810/000121988826000004/xslF345X06/wk-form4_1798494426.xml" rel="nofollow noopener noreferrer" title="NVDA 4 (2026-12-28)">英伟达内部人持股变动申报（2026 年 12 月 28 日）<span class="en-title" lang="en">NVDA Form 4: Insider ownership change (2026-12-28)</span></a><small>OpenBB · 1 分 · 低于 7 分门槛</small></li><li><a href="https://www.sec.gov/Archives/edgar/data/1045810/000119764926000017/xslF345X06/wk-form4_1798494380.xml" rel="nofollow noopener noreferrer" title="NVDA 4 (2026-12-28)">英伟达内部人持股变动申报（2026 年 12 月 28 日）<span class="en-title" lang="en">NVDA Form 4: Insider ownership change (2026-12-28)</span></a><small>OpenBB · 1 分 · 低于 7 分门槛</small></li><li><a href="https://telegram.me/openainews/6699" rel="nofollow noopener noreferrer" title="🚀 Anthropic alcanza una valoración bursátil de 2,15 billones de dólares">Anthropic 市值达到 2.15 万亿美元<span class="en-title" lang="en">Anthropic reaches a market valuation of $2.15 trillion</span></a><small>Telegram · 0 分 · 低于 7 分门槛</small></li></ol></details>
{% endraw %}
