---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 20 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Chrome 拟停止信任 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax 发布开源多模态 MoE 模型 M4](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B 开放权重模型发布](#item-tech-news-3) ⭐️ 8.0/10
4. [Trainium3 登上 InferenceX，SemiAnalysis 称每美元性能胜 GB300](#item-tech-news-4) ⭐️ 8.0/10
5. [工程师自述：编码智能体将 89 步流水线缩至 15 步](#item-tech-news-5) ⭐️ 7.0/10
6. [Raschka 分析开放权重模型与闭源前沿的差距](#item-tech-news-6) ⭐️ 7.0/10
7. [单张 RTX 4090 运行未修改 748B DeepSeek-v4.1-Flash](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare 计划 2027 年实现全面后量子加密](#item-tech-news-8) ⭐️ 7.0/10
9. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B：稀疏注意力与零偏差 RL](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学突破并非依赖暴力搜索](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 拟停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 安全博客发文讨论 Chrome 的 HTTPS 连接安全。由于原文正文未提供，可核实的细节有限；评论引述的博文内容称，Chrome 计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥，讨论还涉及后量子混合密钥交换。若该计划属实，受影响的是仍使用 P-256 CA 密钥的证书颁发机构及依赖 Chrome 的 TLS 站点。上述日期和范围尚不能由原文独立核实。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「技术背景」** ECDSA P-256（secp256r1）是 Web PKI 中常见的椭圆曲线签名算法，用于 CA 证书对证书链进行签名；浏览器验证 HTTPS 时会检查证书链中 CA 密钥所用的算法，而不只是站点自己的叶子证书。Chrome 的计划针对的正是证书链中的 CA 密钥，受影响的是依赖该 CA 密钥的站点，它们需要在 2027 年 3 月 15 日前更换证书链。

**「影响」** 如果 Chrome 按评论所引述的计划于 2027 年 3 月 15 日停止信任使用 ECDSA P-256 的 CA 密钥，依赖这类证书的站点和内部 CA 需要提前轮换密钥与证书，并验证旧客户端兼容性。转向 X25519MLKEM768 等混合密钥交换的服务器还应按 RFC 10024 核对实际支持的组合，不能假定 SecP384r1MLKEM1024 等方案已被浏览器普遍支持。

**「社区讨论」** 评论区分歧集中在这是否意味着 ECC 已被实质性削弱：有人援引 Bruce Schneier 的更新称 P-256 已被“攻破”，但该说法缺乏原文或技术细节佐证；另一条讨论则追问浏览器为何倾向 X25519MLKEM768，而不是 NSA 推荐的 P-384 与 MLKEM-1024 组合。还有评论指出 Mozilla 已发布类似的后量子过渡说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://www.kucoin.com/news/flash/chrome-to-stop-trusting-ecdsa-p-256-ca-keys-from-march-15-2027">Chrome to Stop Trusting ECDSA P-256 CA Keys Starting March 15 ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://www.rfc-editor.org/info/rfc10024/">RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key ...</a></li>

</ul>
</details>

**标签**: `#HTTPS/TLS`, `#Chrome security`, `#post-quantum cryptography`, `#ECDSA P-256`, `#CA trust policy`

---

<a id="item-tech-news-2"></a>
### [MiniMax 发布开源多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了开放权重、原生多模态的混合专家（MoE）模型 M4。其博客称，M4 可充分利用华为 950DT 和 T-Head 的 Zhenwu M890 SuperNode 等国产芯片；在 100 TPS 输出速度下，950DT 上的 M4 吞吐量是 NVIDIA GB300 上 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。这些数字来自厂商博客，尚未得到独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MoE（混合专家）模型在推理时只激活部分参数，因此“总参数量”与“每 token 激活参数量”是两个不同指标：前者主要决定权重存储规模，后者更直接影响单次前向计算量。M4 的技术报告给出的配置是 2.74T 总参数、66B 激活参数和 1M token 上下文窗口。

**「影响」** 若该吞吐数据能在实际负载中复现，使用国产加速卡部署大模型的服务商可能以更低算力获得更高吞吐；但当前只能依据厂商声明，采购或迁移前应独立复测目标模型、精度和并发条件下的表现。

**「社区讨论」** 评论者对厂商的华为芯片效率声明反应分化：有人认为这体现出极高的服务成本效率，也有人提醒 MiniMax 的 M2、M3 曾严重过拟合基准、实际使用表现不及预期，建议对 M4 保持谨慎。另有用户通过 OpenRouter 实测不同推理档位，认为各档表现都不错，并指出 OpenRouter 在未指定推理级别时默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal`, `#model serving efficiency`, `#AI hardware`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B 开放权重模型发布](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 发布开放权重模型 Qwen4-35B-A3B，面向本地推理与二次量化部署。社区援引 Artificial Analysis 的数据称，该模型在 Intelligence Index v5.0.2 上得分 25，低于 Mistral Large 4 的 26 分和 Qwen3.8-Flash-Next 的 28 分。Unsloth 已提供 GGUF 量化权重及量化分析，便于用户按硬件条件选择版本。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** “A3B”是 Qwen 对稀疏混合专家（MoE）权重的命名方式，表示每个 token 只激活约 30 亿参数，这也是 35B 级模型能在单张或少量本地显卡（评论中提到 RTX 6000）上推理、并可被 NVFP4 或 GGUF 等格式量化的前提。评论者在评估这次发布时，直接以 Qwen3.8 系列（如 Qwen3.8-27B 与 Qwen3.8-Flash-Next）作为本地日常使用的参照，说明这一模型被放在已有的 Qwen 本地推理生态中比较。

**「对本地部署的影响」** 对本地部署者来说，GGUF 量化权重已经可用，可按显存和吞吐需求选择量化版本；但评论中的测试显示，工具调用和复杂提示遵循仍不稳定，选型时应针对这些工作负载单独验证。

**「社区实测反馈」** 有评论者用图像转 HTML 测试称，这是首个能大致还原页面“S”曲线的本地模型，但工具使用表现不佳；另一名用户认为其编码能力不错，却在复杂任务的提示遵循上明显不如 Qwen3.8-Flash-Next。也有用户报告 RTX 6000 上单客户端超过 100 tokens/s，并看好围绕该尺寸形成微调生态。

**标签**: `#Qwen`, `#open-weight LLM`, `#local inference`, `#benchmarks`

---

<a id="item-tech-news-4"></a>
### [Trainium3 登上 InferenceX，SemiAnalysis 称每美元性能胜 GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

在 Re:Invent 2026 后，亚马逊 Trainium3 已出现在 InferenceX 基准中；SemiAnalysis 称其每美元性能优于英伟达 GB300，并用微基准测试称这验证了 Annapurna 为机器学习工作负载从头设计的微架构。该文摘要未给出具体吞吐、延迟或价格数字，因此这一比较应视为 SemiAnalysis 的基准结论。商业模式上，CEO Andy Jassy 在 2026 年第三季度财报电话会上表示 Trainium3 将在接下来一年对外销售，而不只通过 AWS 出租；2025 年 12 月重组后，Annapurna 由 Peter DeSantis 领导，直接向 Jassy 汇报，并拥有独立于 AWS 的损益。SemiAnalysis 还称亚马逊推出了基于 SRAM 的低延迟解码芯片 Trainium3SR，并披露了 Trainium4、Graviton5 及系统网络架构的更多信息。

rss · Semianalysis · 12月4日 04:01

**「背景」** Trainium 是亚马逊 Annapurna 团队自研的 AI 加速器系列；SemiAnalysis 此前在 Trainium2 深潜中判断，亚马逊正沿芯片、系统和编译器层面走向有竞争力的自研训练与推理硅，一年后又把 Trainium3 称为“Amazon Basics TPU”。2025 年 12 月，亚马逊将 Annapurna 置于 Peter DeSantis 领导、直接向 CEO Andy Jassy 汇报的独立组织之下，使其拥有独立于 AWS 的损益，这为本次推动 Trainium3 对外销售提供了组织背景。

**「采购与评估影响」** 对希望自建 AI 集群的组织而言，Trainium3 目前仍主要只能通过 AWS 租用；Andy Jassy 已表示对外芯片销售要到明年，因此短期采购计划无法依赖现货。对开发者而言，InferenceX 上的每美元性能对比提供了评估其相对 GB300 性价比的依据，但具体微基准细节尚未在摘要中披露。

**标签**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#benchmarking`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [工程师自述：编码智能体将 89 步流水线缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验的机械与产品设计工程师自述，他于 4 月离开大厂，独自用编码智能体构建第一性原理工程物理引擎：LLM 负责把问题表述为符号残差方程 R\(x\)=0，独立的确定性求解器负责全部数学计算与寻优。作者称，在 1000 多次会话、约 30 万行代码以及规模约为产品 75% 的测试套件之后，更新的前沿模型使原有耗时 5 个月、89 步的无状态流水线大部分过时；他将其重构为 15 步，删除约 10 万行代码，同时让引擎在新增领域表现更强。上述内容来自作者第一人称自述，属于个人项目经验，并非独立验证的基准结果。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景：什么是无状态流水线式 agentic 开发」** 所谓 agentic coding，是指由大模型在多次会话中自主读代码、改代码、跑测试并反复迭代，人则更多承担架构判断与验收决策。作者最初的做法是把整个建模流程拆成 89 个彼此独立、不共享状态的步骤，每一步交给模型完成一小块任务，再用外部脚手架串起来；这种细粒度切分在模型单次能力较弱时是必要的。当更新的前沿模型能一次性完成多步骤任务后，原先的逐步脚手架反而成为负担，这也解释了文中讨论为何集中在长会话中的上下文保持与架构漂移问题上。

**「影响」** 对采用编码智能体的开发者而言，这一自述给出的可操作后果是：模型升级可能让自建脚手架迅速过时，作者因此删除约 10 万行代码并把流水线压缩到 15 步；同时他把跨 1000 多次会话防止架构漂移列为需要专门处理的问题，说明测试套件与确定性求解器等边界仍是重要约束。

**「社区讨论」** HN 评论中，多位开发者认同智能体编码把日常工作变成持续的高强度取舍，有人称实践一年后已建立延后部分决策的流程，但仍觉得心智负担有上限；也有人认为原有脚手架为后续智能体提供了上下文，不能算白费。另有评论判断，简单的业务工作流和胶水代码岗位更容易受到冲击，这属于个人观点而非已验证结论。

**标签**: `#agentic coding`, `#AI-assisted software engineering`, `#LLM pipelines`, `#engineering physics engine`, `#developer experience`

---

<a id="item-tech-news-6"></a>
### [Raschka 分析开放权重模型与闭源前沿的差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 发表分析文章，评估开放权重模型相对闭源前沿模型落后多少，并以基准对比呈现差距。现有材料未包含原文的具体模型版本、测量方法和时间差，因此相关结论应视为作者基于所选基准的分析，而非独立测量结果。文章在 Hacker News 引发争论，焦点包括基准分数能否代表实际能力、蒸馏的作用，以及用“竞赛/追赶 AGI”框架评价模型是否合适。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开源权重模型（open-weight）指权重可公开下载、可自行部署和微调的模型，与只能通过 API 调用的闭源前沿模型相对。要讨论“落后多少”，先得选定比较基准：通常做法是把两者的基准测试得分或竞技场排名换算成“落后几个月”，因此结论会随所选基准和换算方式而变。

**「影响」** 对打算用开放权重模型替代闭源 API 的团队，评论者对基准可被“刷分”的质疑带来一个直接选型问题：不能仅凭文章排名判断模型是否够用，而要在自身任务上复测并核算推理成本。

**「社区讨论」** 评论者对差距大小看法不一：有人依据文章图表估算，图表上最强的中国开放模型距前沿约 6–7 个月，并称西方实验室自 9 月以来性能提升加快，这些具体版本与时间说法未获原文或独立来源证实。另有评论者认为，开放模型在信息与算力都不对称的情况下仍能接近前沿，且闭源实验室也吸收了开放社区的技术（如 DeepSeek R1 论文中的 GRPO），同时批评基准容易被针对性优化、两年前的老模型在合适护栏下已能满足不少实际任务。

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM comparison`, `#model evaluation`, `#open source AI`

---

<a id="item-tech-news-7"></a>
### [单张 RTX 4090 运行未修改 748B DeepSeek-v4.1-Flash](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Hacker News 上出现一个项目，声称能在单张 RTX 4090 上运行未修改的 748B DeepSeek-v4.1-Flash；现有材料只有讨论帖，未给出可验证的吞吐、延迟或完整配置。评论者指出，这一演示依赖大规模内存卸载，提到约 500GB 内存和接近 2 万美元的内存成本，因此单卡 4090 并不意味着低门槛部署。讨论因此集中在总内存、整机成本与吞吐的权衡，而非单张消费级 GPU 的算力本身。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景：V4 系列与显存墙」** DeepSeek 于 2026 年 4 月 24 日发布第四代 V4 系列，以开放权重 MoE 形式提供 V4-Pro、V4-Flash 以及后续的 V4.1，并支持 100 万 token 上下文。748B 参数的 V4.1-Flash 官方发布权重为 510.3 GB，远超单张 24 GB RTX 4090 的显存容量，因此“单卡运行”实际依赖把绝大部分权重驻留在主机内存、按需调入 GPU。这也解释了该演示为何需要 468.1 GiB 主机内存和一颗 AMD EPYC 9534 处理器，而非仅靠一张消费级显卡。

**「实际影响」** 对希望在消费级 GPU 上部署大模型的团队，关键约束不是 GPU 数量，而是可用的 CPU 内存和整机成本；评论者估算的内存开销接近 2 万美元，意味着这类演示更适合作为可行性验证，而非直接的低成本生产方案。

**「社区讨论」** 多名评论者把讨论引向内存与卸载路径：有人希望看到更认真的 NVMe 卸载优化，并称自己用另一套更传统的部署已运行数周、达到约 300 tok/s；另一位用 512GB DDR4、两张 3090 和两张 4090 跑量化版 DeepSeek 4.1 Flash，解码约 40 tok/s，还对这套推理引擎表示兴趣。也有人认为，只有在 128GB 内存内达到同等模型质量才算真正有变革性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://deepseek.ai/deepseek-v4">DeepSeek V4 Explained: V4-Pro, V4-Flash &amp; V4.1 (Specs ...</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#RAM offloading`, `#consumer GPU`, `#DeepSeek`, `#AI infrastructure`

---

<a id="item-tech-news-8"></a>
### [Cloudflare 计划 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 宣布计划到 2027 年实现全面后量子加密，目标覆盖其服务。对使用 Cloudflare 的站点运营者和开发者而言，这将是未来几年需要跟进的加密迁移。但当前材料只有公告和社区讨论，没有迁移步骤、算法清单、兼容性条件或执行进展，因此这是路线图承诺，不是已交付能力。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「后量子迁移的背景」** 后量子密码学指用能够抵御量子计算机攻击的算法，替代当前受 Shor 算法威胁的 RSA、椭圆曲线等公钥体系。Cloudflare 的 Project Quantum Leap 计划在 2027 年完成全面迁移，并表示将加速 MTC 项目、提前内部截止时间。

**「影响」** 对 Cloudflare 客户和供应商而言，最直接的变化是：2027 年前 Cloudflare 全部产品及内部基础设施将启用后量子加密，且 Cloudflare 将要求关键供应商使用后量子密码学，这会把后量子支持带入供应商合规审查。仍使用不支持后量子密钥交换的旧 TLS 栈的源站或客户端，需要在该期限前确认兼容性或安排例外处理。

**「社区讨论」** 评论对这项计划的价值和叙事存在分歧：有人质疑，如果威胁来自 AI 的密码分析能力，后量子算法为何能提供帮助；也有人提醒，非 Cloudflare 用户不能因此松懈，去中心化与安全的兼容仍需自行推进。另有评论以怀疑视角讨论密码标准化是否可能被削弱，并转述 Cloudflare CEO 关于 RSA/ECC 受影响的说法；这些均为社区意见，未在材料中得到独立证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography migration`, `#quantum computing`

---

<a id="item-tech-news-9"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 在 v1.106 中为其 VPN 连接引入后量子密钥交换，目标是缓解“先收集、后解密”（HNDL）攻击。该功能提供抗量子的临时密钥交换，但并不意味着 WireGuard 的 Noise 握手的全部安全属性都具备抗量子能力：这项交换理论上仍可能遭到中间人攻击，而中间人攻击不在 HNDL 威胁模型内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** “先收集、后解密”（harvest now, decrypt later）指攻击者先把当前的加密流量录制下来，等未来量子计算能力成熟后再解密。Tailscale 的文档指出，设备与协调服务器之间的控制平面仍使用基于经典 X25519 的 Noise 协议，后量子密钥交换还在开发中；因此，v1.106 的改动应理解为在设备间隧道这一层提供缓解，而不是整条 Tailscale 连接路径都已实现后量子化。

**「实际影响」** 对通过 Tailscale 隧道传输传统、尚未支持后量子加密的应用与基础设施的组织来说，升级到 v1.106 后能在隧道内获得对“先存储、后解密”的缓解，但隧道两端的出口段与静态存储数据仍需另行处理，这部分保护不会随之覆盖。此外该改动只作用于临时密钥交换，并未使 Noise 握手的所有安全属性都具备量子抗性，因此不能把它当作对主动中间人攻击的防御。

**「社区讨论」** 评论者 tptacek 认为，这项改动的价值在于抗量子的临时密钥交换，而不是覆盖 Noise 握手的全部安全属性；中间人风险存在，但不属于 HNDL 攻击范围。gz5 补充说，这对在尚未支持后量子加密的应用和基础设施之间建立隧道尤其有用，但隧道外和数据静态存储仍需另行保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://instatunnel.my/blog/post-quantum-cryptography-for-secure-tunnels-fighting-harvest-now-decrypt-later">2026 Post - Quantum Tunnels: Fighting Harvest Now , Decrypt Ltr</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#security`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B：稀疏注意力与零偏差 RL](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen 发布 Qwen4 系列首个开放模型 Qwen4-35B-A3B：总参数 35B、激活 3B 的多模态 MoE，自带 1M token 上下文，vLLM 需在发布当天覆盖 Blackwell、Hopper、AMD MI350X/MI355X 与平头哥真武 PPU。由于每步只激活 3B 参数，解码步极短，CPU 调度、核启动间隙与采样在延迟中占比很高，这正是工程优化的主战场。

**「方案」** 模型沿用 Qwen3.8-Flash-Next 架构：40 层分为 10 个块，每块 3 层 Gated DeltaNet 加 1 层 Qwen 稀疏注意力（QSA），后接 256 路由专家（top-8）加 1 个共享专家的 MoE。Gated DeltaNet 把上下文压成固定状态，只有 10 层 QSA 需要 KV 缓存；借助模型原生训练的 NVFP4 缓存（比 BF16 小 3.6 倍），1M 上下文只需 8 GiB，而全 40 层 BF16 全注意力则要 80 GiB。FP8 检查点中 20.5 GB 的 20B N-gram 表被放进锁页主机内存，并在前一层计算时通过侧流预取所需行。针对小模型暴露的开销，vLLM 把 MTP 第 2、3 步的索引元数据改为 GPU 原地更新，使两步重放为单个 CUDA 图；采样核把每个 token 的词表切分到多个 SM，保证 top-k 20 / top-p 0.95 掩码精确；并用 PDL 让门控残差与 DeltaNet 依赖链上的核提前预取权重、部分重叠驻留。作者报告在单张 B300 的 FP8 检查点上，单请求 514 token/s、P50 TPOT 1.91 ms、TTFT 46 ms，4 并发时每请求 336 token/s。RL 方面，关闭批不变性时 97.8% 生成 token 与训练器分歧；设 VLLM\_BATCH\_INVARIANT=1 后，在 GB200 上 10 步 DAPO 达到 0/682,536 位不匹配，且保留 NVFP4 KV、FP8 indexer、MTP-3、前缀缓存与 CUDA 图，rollout 吞吐为标准模式的 92.7%（6,322 token/s），并发 64 时为 89.2%。

**「启示」** 作者想说明的是：对激活参数很小的 MoE 模型，胜负取决于模型之外的系统开销，而批不变的确定性推理不必以牺牲 NVFP4、MTP 与 CUDA 图等特性为代价——这为可复现的 RL 训练扫清了基础设施障碍。

**标签**: `#vLLM`, `#LLM serving`, `#MoE`, `#sparse attention`, `#batch-invariant RL`

---

<a id="item-tech-blog-2"></a>
### [AI 数学突破并非依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 流行观点认为，AI 在数学上的突破来自生成海量候选证明，再用 Lean（可自动检查证明的形式化语言）筛选，本质是碰运气。作者反对这种解释，认为有限但一致的证据表明，模型先用自然语言像数学家一样推理出证明，之后才做形式化验证。

**「方案」** 作者的主要依据是时间顺序和过程披露：OpenAI 称其八月成果先被发现、再在人类协助下写成文稿，最后才用 Lean 形式化；十月成果也明确说 ETH 反例于 10 月 16 日以自然语言发现，17 日才形式化。Buzzard 转述 OpenAI 称五月 Unit Distance 反例最初未在 Lean 中形式化；其同事 Mathew 用 Sol 得到反例后，还需借助 Fable 生成 Lean 证明。Anthropic 关于黎曼假设下界的工作也被描述为先用非正式语言完成并写成人类可读文本，再形式化；其公开的子代理记录满是自然语言推理，没有 Lean 代码。作者承认 DeepMind 的 AlphaProof 和 Harmonic 的 Aristotle 在尝试形式化或混合搜索，且大部分过程在实验室内部、证据多为二手，但这些反例并非头条成果的主流路径。他还让步说，LLM 快速尝试多种人类式思路有“暴力搜索的感觉”，但这不能解释其数学能力；他推测人们偏爱暴力搜索叙事，是为了维持“AI 不可能有创造性洞见”的既有信念。

**「启示」** 作者的核心结论是：头条 AI 数学成果主要来自类人的自然语言证明生成，Lean 更像是事后校验而非发现引擎；因此用“暴力穷举”来消解 AI 的数学创造力，缺乏证据支持。

**标签**: `#AI mathematics`, `#LLM proof generation`, `#Lean formalization`, `#AI capability debate`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 子公司和 Blockchain.com 关联公司合计向特朗普媒体科技集团（Truth Social 母公司）提供 4.5 亿美元贷款，并以比特币作抵押，帮助其应对近 9 亿美元的债务还款要求。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年 5 月为比特币战略融资约 24 亿美元，其中 10 亿美元可转换为股票的债务，其持有人可在 11 月 30 日要求还款，最终 8.835 亿美元未偿债务的持有人全部选择赎回。

**「影响」** 这笔贷款使两家 2026 年中期选举的主要加密行业政治捐助者成为特朗普媒体公司的债权人，而特朗普政府正在重写加密行业规则；若特朗普媒体未能还款，部分比特币抵押品可能面临风险。

**标签**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#political-regulatory conflict`

---