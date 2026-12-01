---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 12 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [格密码的银河级准多项式量子算法](#item-tech-news-1) ⭐️ 8.0/10
2. [usb2shell：插入 USB 设备获取 Linux root](#item-tech-news-2) ⭐️ 7.0/10
3. [Amodei 发布《We Must Pace the Frontier》续篇](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [用好 AI 靠的不是聪明，而是敢于不同意](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [中国将限制大型人形机器人及相关技术出口](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [格密码的银河级准多项式量子算法](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

一篇经 Hacker News 链接、存放在 Anthropic formal-math 仓库格密码目录下的论文，提出针对整数格与模格的“银河级”准多项式量子算法；该目录下另有四篇格相关论文，并配有 Lean 4 形式化。评论中引述的论文摘要明确说，这些算法的运行时间界是渐近的，对 ML-KEM 和 ML-DSA 的实际参数集并不可行，因此不是对现行部署方案的直接破解。讨论还称，Anthropic 的报告未发现对主流格密码的经典攻击改进，也未发现对非结构化方案的量子攻击改进。

hackernews · Skrillor · 11月30日 23:00 · [社区讨论](https://news.ycombinator.com/item?id=50707904)

**「背景」** “Galactic（银河级）”算法是指理论复杂度随输入规模改善、但运行时间或常数大到在现实参数上无法实际执行的算法；本文讨论的准多项式（quasi-polynomial）量子算法也属于渐近结果。其背景是 ML-KEM、ML-DSA 等后量子密码方案依赖 integral/module lattices 的困难性，因此针对这类格的量子算法进展会被用来重新审视其安全假设。该论文属于同一批四篇格相关论文，并附带 Lean 4 形式化。

**「影响」** 对使用 ML-KEM/ML-DSA 的组织而言，当前不需要因为这一结果紧急更换方案：被引述的论文摘要称算法对实际参数集不可行，评论也指出尚无密码学相关量子计算机。更值得跟踪的是该渐近结果是否会被推进到更小参数，以及未被这类攻击覆盖的 PQC 方案。

**「社区讨论」** 评论者 ks2048 把这项结果视为生成模型能力的跃迁，称 2015 年的 RNN 只能生成“几乎可编译”的 LaTeX，如今却能输出 283 页的量子算法证明；scythmic\_waves 和 BoppreH 则强调该算法是“银河级”的渐近结果，对 ML-KEM/ML-DSA 参数不可行，且目前没有密码学相关量子计算机。polskibus 还批评 Anthropic 应少发其他领域论文、多回馈 AI 领域。

**标签**: `#quantum algorithms`, `#lattice cryptography`, `#Lean 4`, `#formal verification`, `#cryptanalysis`

---

<a id="item-tech-news-2"></a>
### [usb2shell：插入 USB 设备获取 Linux root](https://usb2shell.com/) ⭐️ 7.0/10

usb2shell 展示了一种通过插入特制 USB 设备、利用 Linux SCSI 驱动获取 root 的本地提权方式。它不同于伪装成键盘或鼠标的“橡皮鸭”攻击；据社区评论，攻击者只需约一到两分钟物理接触，且设备锁屏或无人登录时也可能生效，因此不能远程利用。评论者称，维护中的内核已在 7.2.8 中修复该问题，该版本于 9 月 25 日发布；若系统已更新到 7.2.15 等较新版本，通常已包含补丁。

hackernews · matanyall · 11月30日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50706614)

**「背景」** USB 大容量存储设备通过 SCSI 命令集与主机通信，Linux 内核的 SCSI 层需要解析设备发来的这些命令；如果解析路径存在缺陷，恶意 USB 设备就可能在接入时触发内核提权，而不只是伪装成键盘或鼠标。社区评论称，修复已进入 7.2.8 内核，7.2.15 等较新的维护版本已包含该修复；但这是评论者的说法，现有材料没有提供补丁或版本细节。

**「受影响范围与修复动作」** 仍在运行 Linux 6.5 及之后版本且未更新内核的设备，一旦攻击者能短暂接触 USB 端口，就可能通过特制 USB 存储设备在自动扫描时触发 SCSI 核心越界并获得 root；运维应将内核升级到 6.6.158、6.12.112、6.18.54、7.2.8 或 7.3 等修复版本，无法升级时需限制物理 USB 访问。

**「社区讨论」** 评论者 jcul 强调，这不是普通橡皮鸭攻击，而是针对 SCSI 驱动的真正利用，短暂物理接触即可较隐蔽地提权；negura 则认为 QubesOS 将 USB 设备接入一次性非特权 VM 的隔离模型，可把此类内核漏洞的影响限制在该 VM 内。另有评论者提出，恶意构造的文件系统若被自动挂载，可能构成另一类攻击面，但这属于推测，并非本次演示的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>

</ul>
</details>

**标签**: `#Linux kernel security`, `#USB/SCSI exploit`, `#local privilege escalation`, `#physical access attack`, `#QubesOS mitigation`

---

<a id="item-tech-news-3"></a>
### [Amodei 发布《We Must Pace the Frontier》续篇](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei 发布了《We Must Pace the Frontier, Part 2》，延续围绕为 AI 前沿发展“设定节奏”的公开讨论。此次提交同时附有一个 CNN 报道链接，链接地址片段显示其主题为“Anthropic 暂停 AI 模型”，但随附材料没有给出报道正文，也没有披露具体模型、暂停期限、适用范围或政策机制。就可核实的信息而言，目前能确认的是文章与相关报道已公开并引发讨论，尚不能确认任何已生效的暂停措施或对开发者的具体影响。

hackernews · denysvitali · 11月30日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**「背景」** 这是 Dario Amodei《We Must Pace the Frontier》的续篇。据《卫报》2026 年 9 月的报道，这位 Anthropic CEO 当时首次公开呼吁行业“放慢”AI 模型能力提升的速度，并强调“放慢节奏”不等于“暂停”，同时提出一项三步计划，Anthropic 表示将单方面承诺执行其中的第一步。第二篇在此基础上继续展开其主张，但本次提供的材料未给出新增的具体条款或时间表。

**「社区讨论」** 评论区对“设定节奏”能否奏效分歧明显：有人质疑生存风险叙事像糟糕的科幻情节，也有人认为不处于前沿的实验室没有理由跟随暂停，希望非美国竞争者继续加速，并追问究竟是谁掌握数据、算力等约束资源在设定节奏。另有评论以过去宣布暂停后很快又出现新模型为例，认为竞争压力使自愿放缓不可信，并提出为何不能像其他国际科学合作那样共同推进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier — LessWrong</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an AI slowdown</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#AI safety`, `#Anthropic`, `#AI competition`, `#Hacker News debate`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用好 AI 靠的不是聪明，而是敢于不同意](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 大语言模型在许多领域比人知道得更多，语气笃定、看似权威，却会在细微而关键处误导人。作者借《魔戒》中真知晶球的比喻提出：驾驭它靠的不是智力，而是意志——抵抗信任它的能力。

**「方案」** 作者的核心主张是：必须持续与模型争执，并保有一套完全独立于它的判断。他以逻辑学家 Graham Priest 敢于在讲座上打断、追问基础问题为例，说明这种“不合理的自信”是必需的：面对模型交来的“每一行都关乎正确性”的千行 diff，要能说“我不信，回去给个更简单的”；面对十条建议，要能只挑出两条。他警告，一旦开始盲目信任，模型自带的技术价值就会取代你的目标，典型症状是反复追问“这还能怎么改进”，直到 diff 塞满回退、锁和重复校验而无法合并。但完全手写又浪费了模型的价值，关键在于既授权它去探索，又拒绝“好，就这么做”。写作同理：作者每篇博文都过一遍 LLM，约 80%的成稿至少有一处是模型力劝他改而他拒绝的，模型还常把脚注当成“真正的论点”要求重写。他的经验法则是：接受建议不超过一半，超过就是意志松动的信号。

**「启示」** 归根结底，用好 AI 是意志与责任的问题：模型可以比你懂得多，但品味、目标与最终责任必须留在自己手里。

**标签**: `#LLM usage`, `#AI-assisted coding`, `#AI-assisted writing`, `#human-AI collaboration`, `#trust calibration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国将限制大型人形机器人及相关技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署周一晚间联合发布公告称，自 12 月 29 日起，出口“体型大、功率高”的人形机器人及相关专用技术需向商务部申请许可证，理由是相关物项可能被他国用于民用和军事用途，涉及国家安全。受限范围包括带电池重量至少 80 公斤（不带电池至少 65 公斤）的轮式或足式机器人，以及可在 131 华氏度（约 55 摄氏度）以上或零下 22 华氏度（约零下 30 摄氏度）以下环境运行、或移动速度超过规定值的机器人，另涵盖特定关节、数据采集与模型训练系统、足式机器人操作系统和灵巧手能力相关软件技术。

rss · CNBC Finance · 12月1日 02:56

**「背景」** 这延续了中国近年以国家安全为由收紧高端技术外流的做法：今年 9 月生效的规定可限制违反技术出口管制者出境，而美国联邦通信委员会 7 月底也以网络安全为由限制进口外国的“先进机器人设备”。

**「受影响对象」** 美国机器人企业和高校研究实验室依赖中国的机器人供应链，新的出口许可要求可能使它们获取相关硬件和软件技术受阻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and ... - CNBC</a></li>
<li><a href="https://www.straitstimes.com/asia/east-asia/china-curbs-humanoid-robot-exports-over-security-concerns">China curbs humanoid robot exports over security concerns</a></li>
<li><a href="https://arstechnica.com/gadgets/2026/11/chinas-new-export-rules-may-block-us-access-to-robotics-hardware/">China ’s new export rules may block US access to robotics hardware</a></li>

</ul>
</details>

**标签**: `#export controls`, `#humanoid robotics`, `#China policy`, `#technology regulation`, `#robotics industry`

---