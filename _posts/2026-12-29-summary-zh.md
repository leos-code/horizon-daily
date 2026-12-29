---
layout: default
title: "每日速递 · 2026-12-29"
date: 2026-12-29
lang: "zh"
permalink: /2026-12-29/
---

{% raw %}
> 从 39 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [NVIDIA/warp 登上 GitHub 趋势榜](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布](#item-tech-news-3) ⭐️ 8.0/10
4. [agent-wechat 登上 GitHub 日榜](#item-tech-news-4) ⭐️ 7.0/10
5. [lusor 将 AI 代理接入云端真机](#item-tech-news-5) ⭐️ 7.0/10
6. [OR-Tools 登上 GitHub 日榜](#item-tech-news-6) ⭐️ 7.0/10
7. [MinerU 文档转 LLM 格式](#item-tech-news-7) ⭐️ 7.0/10
8. [Linux man-pages 停止维护](#item-tech-news-8) ⭐️ 7.0/10
9. [Morris 蠕虫源代码被找回](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni 首日支持](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NVIDIA/warp 登上 GitHub 趋势榜](https://github.com/NVIDIA/warp) ⭐️ 8.0/10

NVIDIA/warp 目前在 GitHub 日榜上走红，这是一个面向仿真、机器人和机器学习的 Python GPU 加速框架。源信息显示该仓库总星标为 8,773，且当天新增 680 个星标，但没有提供版本发布、功能变更或性能更新的证据。

github · NVIDIA · 12月29日 04:02

**「背景」** Warp 的定位是用 Python 提供 GPU 加速能力，覆盖仿真、机器人和机器学习等工作负载。此次条目反映的是仓库在 GitHub 趋势榜上的热度变化，而不是一次已确认的产品发布。

**标签**: `#GPU computing`, `#machine learning`, `#robotics`, `#Python`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

这篇报告称，Ansible 的官方注册表 Ansible Galaxy 发生了入侵，影响了通过该仓库分发的 Ansible collections。由于源内容未提供，无法从当前材料中确认受影响范围、入侵方式或具体版本，只能确认这是一起面向供应链的安全事件。对依赖 Ansible Galaxy 或其镜像、缓存获取集合的用户来说，核心变化是需要重新核验已下载内容的完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态中用于发布和获取 collections 的官方仓库，因此一旦仓库或其分发链路被破坏，用户可能在不知情的情况下安装到被篡改的内容。此类事件通常会影响自动化运维、CI/CD 和镜像缓存中的依赖分发流程。

**「社区讨论」** 评论区的主要反应集中在供应链防护和暴露面收缩上。有人认为这类事件说明包管理仓库正处于高风险状态，也有人表示会把原本直接暴露的自托管服务改为仅通过 VPN 访问。

**标签**: `#security`, `#supply-chain`, `#devops`, `#ansible`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，官方把它描述为一次包含“前所未有数量”修复的版本，其中一些修复带有安全影响。发布说明还称，这是 OpenSSH 项目对“经典密码学”不确定性的初步回应，重点涉及有限域密码学和 256 位素数域上的椭圆曲线密码学。该版本是 10.6 之后约 2.5 个月内的更新。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是广泛使用的 SSH 实现，发布说明通常会同时包含功能变更、兼容性调整和安全修复。LWN 对这次发布的报道也强调，10.7 带来了大量 bug 修复；OpenSSH 官方发布页则明确把它定位为对后量子密码学压力上升的早期回应。

**「社区讨论」** 评论区最有信息量的讨论集中在后量子密码学迁移和运维实践上。有人提到 Ubuntu 的后量子密码学预览 PPA 和一个名为 \`openssh-pq\` 的包，另有人追问在改用 ECDSA 后是否还需要关注随机数种子、虚拟机熵源等操作建议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#systems`, `#release`

---

<a id="item-tech-news-4"></a>
### [agent-wechat 登上 GitHub 日榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

thisnick/agent-wechat 是一个用 Rust 编写的开源微信客户端替代项目，面向桌面端、CLI、API 和 AI agent 工作流。GitHub 日榜页面显示该仓库当前总星标为 3,987，今天新增 841 颗星。来源只提供了仓库列表信息，没有给出版本号、发布说明或已验证的功能细节。

github · thisnick · 12月29日 04:02

**「背景」** 这类项目通常试图把即时通讯客户端能力封装成可脚本化、可集成的接口，方便自动化工具或代理程序调用。就这条来源而言，能确认的只是它自称是“开源微信客户端”，并明确把桌面、命令行、API 和 AI agent 作为目标场景。

**标签**: `#open source`, `#Rust`, `#messaging clients`, `#AI agents`

---

<a id="item-tech-news-5"></a>
### [lusor 将 AI 代理接入云端真机](https://github.com/lusor-ai/lusor) ⭐️ 7.0/10

lusor-ai/lusor 是一个 TypeScript 项目，主打把 AI 代理部署到云端的真实 iPhone 和 Android 设备上。根据 GitHub trending 页面，它目前有 2,730 个星标，且当天新增 920 个星标。现有材料只说明了这一云端真机移动自动化能力的定位，没有提供更细的实现细节或独立验证。

github · lusor-ai · 12月29日 04:02

**「背景」** 这类项目通常面向需要在真实移动设备上运行、测试或操作代理工作流的开发者，而不是只在模拟器或网页环境中执行。这里的关键信息是，lusor 明确强调的是“real iPhones and Android devices in the cloud at scale”，也就是云端真机而非单纯的移动端自动化脚本。

**标签**: `#AI agents`, `#mobile automation`, `#cloud infrastructure`, `#TypeScript`

---

<a id="item-tech-news-6"></a>
### [OR-Tools 登上 GitHub 日榜](https://github.com/google/or-tools) ⭐️ 7.0/10

Google 的 OR-Tools 仓库今天出现在 GitHub 日榜趋势中。该项目是 Google 的运筹优化工具集，使用 C++ 开发，当前总星标为 16,628，今天新增 605 个星标。来源没有提供新的版本发布、功能变更或其他技术更新。

github · google · 12月29日 04:02

**「背景」** OR-Tools 是一个用于求解调度、路径规划、约束满足和其他优化问题的开源工具集，长期被用于运筹研究和工程优化场景。此次条目反映的是仓库在 GitHub 上的热度上升，而不是某个具体发布或修复。

**标签**: `#open-source`, `#optimization`, `#C++`, `#Google`

---

<a id="item-tech-news-7"></a>
### [MinerU 文档转 LLM 格式](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

opendatalab/MinerU 是一个 Python 开源项目，主打把 PDF 和 Office 文档转换成适合 LLM 使用的 Markdown 或 JSON，面向 agentic 工作流。该仓库在 GitHub trending 日榜中显示为 88,500 颗星，并在当天新增 1,071 颗星。当前来源只提供了项目描述和热度数据，没有说明具体版本、发布变更或功能更新。

github · opendatalab · 12月29日 04:02

**「背景」** 这类工具通常用于把版式复杂、结构不规则的文档先解析成更稳定的中间表示，再交给检索、抽取或代理流程处理。MinerU 的定位正是把复杂文档转成 LLM 友好的 Markdown/JSON，以便后续自动化工作流直接消费。

**标签**: `#open-source`, `#LLM tooling`, `#document processing`, `#Python`, `#agentic workflows`

---

<a id="item-tech-news-8"></a>
### [Linux man-pages 停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据该条目转述，Linux man-pages 项目因缺乏资金而不再有人维护。这个变化影响的是依赖 Linux 手册页的开发者、系统管理员和文档维护者，因为它意味着这一基础参考资料可能进入长期无人更新的状态。当前材料没有给出具体停止维护的版本、时间点或后续接手安排。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是 Linux 用户空间和系统调用文档的重要来源，长期由维护者持续更新。社区评论提到，Michael Kerrisk 曾在 2004 年至 2021 年维护该项目，这也说明它此前依赖少数核心维护者长期投入。

**「社区讨论」** 评论区的主要分歧集中在“AI 能否补上文档缺口”。一些人认为 AI 生成文档常常夹杂错误、过度解释或不符合读者需求，仍需要人工把关；也有人强调技术写作岗位本身正受到裁撤冲击，问题不只是工具能力，而是维护文档的人越来越少。

**标签**: `#open source`, `#Linux`, `#documentation`, `#AI`, `#developer tools`

---

<a id="item-tech-news-9"></a>
### [Morris 蠕虫源代码被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇 Stratosphere IPS 的文章称，Morris 蠕虫的原始源代码在 38 年后被找回，并将其描述为一次历史性的安全档案发现。当前提供的材料没有给出代码来源、验证细节或完整技术说明，因此只能确认这是一次“声称找回”的报道，而不是已独立核实的公开发布。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫是 1988 年著名的早期互联网蠕虫，长期以来一直是计算机安全史中的标志性案例。围绕它的原始代码、分析报告和保存下来的档案材料，一直是研究者追溯早期恶意软件演化的重要线索。

**「社区讨论」** 评论区里有人直接给出了一个名为“morris\_worm\_source\_code\_release”的归档链接，暗示代码可能已经可访问。也有人质疑文章是否联系过 Robert Morris、是否做过 FOIA，以及“未获授权”这一说法背后的档案来源。

**标签**: `#cybersecurity`, `#malware history`, `#source code recovery`, `#open source archives`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 宣布对 Sand.ai 的 MAGI-2 提供 day-0 支持，这个模型是一个 482B 参数的扩散式 Transformer，能同时生成视频和立体声音频。作者用同一段十秒咖啡馆提示词，在 8 张 B300 上比较了多种路由专家、注意力和离线服务配置，重点看显存、时延和输出差异。

**「方案」** 文章的核心思路是把 MAGI-2 这种超大 MoE 扩散模型拆成几条可独立权衡的系统路径：专家精度、注意力近似、层驻留与 offload、以及多 GPU 通信。作者先解释了模型如何把视频、音频、文本和参考输入拼成一个长序列，并通过 36 层 MoE 在 16 个路由头上做 top-8 选择；在 8 卡 Ulysses 下，每个 worker 只持有两个路由头及其 512 个专家，从而把 all-to-all 的载荷控制在每个 token 每个方向一个 512 维向量。基于这个布局，FlashInfer 的 BF16、MXFP8 和 NVFP4 路径被拿来比较：NVFP4 把峰值显存从 173.42 GiB 降到 89.41 GiB，减少约 48.4%，而生成时间只在 111.58 到 114.15 秒之间波动，但作者也明确指出这些一次性计时不应被当成稳定加速。注意力侧，Sol-Attn 通过 64-token 分块，只对当前块、邻近块和高于阈值的块做全量注意力，其余块用摘要近似；在随机 BF16 输入上，它在 RTX PRO 6000 和 RTX 5090 上分别达到约 3.55× 和 3.31× 的 operator 级加速，但作者同时报告了相对 L2 差异，并说明 B300 的视频基准仍使用 dense attention。为了把这些局部优化变成端到端收益，文章还展示了分布式层级 offload 与驻留层数的取舍：在 B300 上，28 层驻留、12 层流式加载时，每步复制 71.61 GiB，且 92 次可匹配的复制都在对应层开始前完成；在 H100 上，Sol-Attn 虽然缩短了总时长，却也压缩了预取窗口，导致 4 秒请求里有 6.25% 的复制仍在飞行中。最后，作者给出 8×B300 和 4×B300 的离线对比，前者平均从 131.12 秒降到 120.57 秒，后者从 306.87 秒降到 246.03 秒，但也坦承这些结果混合了内核、调度、解码和权重放置变化，不能简单归因于 GPU 数量翻倍。

**「启示」** 这篇文章想说明的是：面对超大规模多模态 MoE 扩散模型，真正决定能否落地的不是单一“更快内核”，而是路由、精度、注意力和权重搬运之间的系统级配合。vLLM-Omni 的价值在于把这些权衡做成了可运行、可测量的首日支持，并且清楚标出收益与代价各自来自哪里。

**标签**: `#mixture-of-experts`, `#model-serving`, `#performance-benchmarking`, `#diffusion-models`

---
{% endraw %}
