---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 17 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过漏洞 CVE-2026-86990 获修复](#item-tech-news-1) ⭐️ 8.0/10
2. [Anna&\#x27;s Archive 据报终止运营，社区关注馆藏保存](#item-tech-news-2) ⭐️ 8.0/10
3. [加拿大通过 Bill C-22，Windscribe 宣布撤出](#item-tech-news-3) ⭐️ 7.0/10
4. [fast.ai：AI 擅长解题后，人类更需发现问题](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 确认安全事件：26 个客户数据库共 8.4 MB 备份被取走](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [美国司法部报告指控五家大银行出于政治原因关闭账户，但认定未违法](#item-finance-news-1) ⭐️ 7.0/10
2. [银行股创纪录连跌 12 日并进入熊市](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过漏洞 CVE-2026-86990 获修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇安全研究文章报告称，在 iOS 上即使用户点击“不允许”，应用仍可访问摄像头，相关漏洞编号为 CVE-2026-86990。评论者 jrmg 引用文章内容称，Apple 已于 2026 年 10 月 26 日在 iOS 与 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2，以及 visionOS 27.2 中修复该问题。上述平台的用户应安装对应修复版本；给定材料未说明绕过机制或受影响的具体调用路径。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** iOS 通常通过系统权限弹窗管控相机访问：应用在调用相机 API 前必须先获得用户授权，用户点击“不允许”后，系统应阻止其继续访问。CVE-2026-86990 的条目将这一问题描述为未经授权访问相机，并称其通过改进访问限制得到修复。

**「影响与应对」** 在受影响版本上，用户即使点击“不允许”，恶意 App 仍可能访问摄像头，因此仅靠系统权限弹窗不足以保证隐私安全。Apple 已针对 CVE-2026-86990 发布修复版本，涵盖 iOS、iPadOS 18.7.11、26.7.2、27.2，macOS 26.7.2、27.2，以及 visionOS 27.2；尚未升级的设备应尽快更新，开发者也需要据此重新核对自己所支持的最低系统版本。

**「社区讨论」** 评论者 neuralkoi 依据其曾在 Apple FaceTime 团队工作的经历称，摄像头绿点所依赖的权限由使用摄像头的应用控制，并非完全独立；hnburnsy 则对相机指示灯并非硬件驱动表示惊讶，并称只有 iPhone 18 和 Duo 强制执行该机制。另有用户报告，没有位置权限的应用仍能获知所在国家，以及点击“不允许”后 Instagram 广告仍会打开 Amazon 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://watchstack.io/intel/cve/CVE-2026-86990">CVE - 2026 - 86990 - Malicious app accesses camera ... | WatchStack.io</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-86990">NVD-CVE-2026-86990</a></li>
<li><a href="https://cve.now/CVE-2026-86990">CVE-2026-86990: Apple iOS and iPadOS access control bypass</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permission bypass`, `#CVE`, `#Apple`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [Anna&\#x27;s Archive 据报终止运营，社区关注馆藏保存](https://annas-archive.gl/) ⭐️ 8.0/10

Hacker News 上出现关于影子图书馆 Anna&\#x27;s Archive 据报已终止运营的讨论。该条目未提供原页面内容，因此无法从所给材料核实关闭的具体原因、时间或法律背景。讨论主要集中在该服务对研究人员和公众的价值，以及其馆藏能否被持续保存。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** 安娜档案馆（Anna&\#x27;s Archive）被描述为全球最大的“影子图书馆”之一：这类站点在未经版权授权的情况下汇集图书和学术论文，并常依靠镜像和 BitTorrent 种子维持分发。评论者提到，其馆藏涵盖 Sci-Hub、Z-Library 和 Libgen 等来源，部分资源在其他影子图书馆仍有副本，但完整性和持续可用性并不确定。

**「影响：检索入口消失，副本仍分散存在」** 对依赖该馆藏的研究者和读者而言，直接后果主要是索引与检索入口的消失，而不是文件本身被清除：Anna&\#x27;s Archive 是链接至 Z-Library、Sci-Hub 和 Library Genesis 等第三方来源的搜索引擎（tool-3-1），因此评论区有人表示 Z-Library 与 Libgen 仍覆盖其大部分需求，另有 WeLib 被描述为使用 Anna&\#x27;s Archive 代码库分支、镜像了其大部分馆藏的站点（tool-3-2）。但长期可获取性仍取决于个人做种：有评论者称已购入二手硬件下载了 Sci-Hub、Z-Library 等整套数据并继续做种，也有人指出其种子分类不足曾妨碍自己参与共享，依赖这些资料的用户因此面临副本分散、检索不便的局面。

**「社区讨论」** 有评论者援引 David Graeber 的观点，认为当正式系统无法服务普通人群时，非正规系统会自然出现；也有人惋惜自己曾因 torrent 分类不足而未参与做种，另有用户称自购二手服务器下载了 Sci-Hub、Z-Library 和 Libgen 的部分馆藏并仍在做种。另有评论指出 Z-Library、Libgen 和 WeLib 仍可提供部分内容，其中 WeLib 据称镜像了大部分馆藏并使用了 Anna&\#x27;s Archive 代码库的分支。

<details><summary>参考链接</summary>
<ul>
<li>Anna’s Archive shuts down following suspected enforcement action | CyberInsider</li>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://alternativeto.net/software/z-lib/?p=3">Great Z - Library Alternatives : Top Ebook Libraries in... | AlternativeTo</a></li>

</ul>
</details>

**标签**: `#digital preservation`, `#shadow libraries`, `#open access`, `#file sharing`, `#internet policy`

---

<a id="item-tech-news-3"></a>
### [加拿大通过 Bill C-22，Windscribe 宣布撤出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大已通过 Bill C-22，加拿大公民自由协会（CCLA）称，该法允许政府在没有司法授权的情况下，命令消息应用、智能家居设备、笔记本电脑和手机等数字服务在其产品中内置监控工具，并可能要求追踪个人的位置、交互对象和应用使用情况，最长保存六个月，相关义务还可秘密施加。加拿大 VPN 提供商 Windscribe 随即宣布不会遵守并撤出加拿大。该法案遭到加拿大立法机构内所有反对党的反对；同日，政府建议民众准备现金和物资，以防 AI 驱动的网络攻击瘫痪关键企业和基础设施。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 据 Windscribe 的博文，Bill C-22 现已正式成为法律，该公司称若继续留在加拿大，就意味着要削弱其用户所依赖的隐私保护（tool-2-1）；该公司周三发布的声明也表示无意遵守该法（tool-2-3）。Windscribe 联合创始人 Yegor 在 Hacker News 讨论中回顾，该法案于 2026 年 3 月提交，此后在媒体和公众几乎无人关注的情况下完成了众议院与参议院的审议程序。

**「影响」** 对在加拿大运营或受该法案管辖的数字服务商而言，合规意味着按政府秘密命令改造产品并保留最长六个月的用户数据，否则可能被迫退出市场；Windscribe 已宣布不配合并撤离加拿大，NordVPN 也表示若被施加强制义务，不会牺牲其无日志架构。因此，使用这些服务的用户可能面临服务迁移、功能或隐私政策变化，Mozilla 已警告该法案对加密、用户隐私和数字经济安全构成风险。

**「社区讨论」** HN 评论者将强制访问义务视为攻击面，援引 Salt Typhoon 经由 CALEA 窃听系统入侵 AT&amp;T 和 Verizon 的报道，并预计法案中最严厉的部分会面临《权利与自由宪章》第八条的挑战。Windscribe 的 Yegor 则称，C-22 自 3 月提出以来在媒体和公众近乎沉默中推进，呼吁公众尽早关注政府立法。

<details><summary>参考链接</summary>
<ul>
<li>Windscribe is Leaving Canada</li>
<li>Canadian tech company leaving country over Liberal ‘lawful access’ bill | EverythingGP</li>
<li><a href="https://blog.mozilla.org/netpolicy/2026/10/08/canadas-bill-c-22-threatens-encryption-users-privacy-and-the-security-of-digital-economies/">Canada’s bill C-22 threatens encryption, users’ privacy and ...</a></li>
<li><a href="https://stateofsurveillance.org/news/canada-bill-c22-lawful-access-act-encryption-backdoor-signal-vpn-exit-2026/">Canada&#x27;s Bill C-22 Would Force Encryption Backdoors</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#canada-policy`, `#vpn`, `#security`

---

<a id="item-tech-news-4"></a>
### [fast.ai：AI 擅长解题后，人类更需发现问题](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 发表的一篇文章提出，当前 AI 模型擅长处理边界清晰、约束明确的问题并给出解法，因此“发现正确的问题”正成为更关键的人类技能，并对传统问题解决研究的假设构成挑战。文章引用一项设计研究作为例子，但这是一篇观点性文章，并未发布新模型、工具或可量化的技术突破。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** 这篇文章是 fast.ai 两篇系列文章的第一部分：作者在文首说明，将先讨论当前 AI 发展路径如何削弱数十年来关于有效问题解决的研究，第二部分则讨论有关人类幸福感的研究。fast.ai 网站的简介进一步指出，该文所依据的问题解决研究来自生物学、艺术与工业设计等领域，作者并以这些研究的结论来对照当下的 AI 发展路径。

**「社区讨论」** 评论者并不完全认同这一定位：iainmerrick 认为，在人类提供指导并愿意投入工作的前提下，AI 仍是发现和检验问题的有用工具；gavmor 则指出标题与正文相反，文章实际是在批评当前 AI 的构建和使用方式忽视了相关研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://www.fast.ai/">fast.ai—Making neural nets uncool again</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem solving`, `#software engineering`, `#AI education`, `#human-AI collaboration`

---

<a id="item-tech-news-5"></a>
### [Redis 确认安全事件：26 个客户数据库共 8.4 MB 备份被取走](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认其系统遭到入侵，来自 26 个客户数据库的备份被取走，合计 8.4 MB。Redis 是在官方博客上公布这一事件的，该博文的链接地址将该事件标注为与 Redis 开发系统相关。目前已提供的信息只给出了被取走数据的总量，未说明入侵途径、时间线或涉及哪些客户，因此该通报的具体技术细节仍然有限。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** Redis 开发系统于 12 月 14 日遭到入侵，官方说明攻击者使用了窃取的 GitHub 令牌，并已启动 APT 签名密钥轮换。

**「影响与应对」** Redis 表示，此次泄露仅影响经第三方服务购买的 26 个入门级客户数据库及其备份，不波及其他层级；受影响客户应将备份内容视为已外泄，并把相关凭证、令牌的暴露纳入处置范围。

**「社区讨论」** 有评论者提出，访问密钥除了区分读写、限制有效期之外，还应增加“数据量”这一权限维度，使临时令牌无法下载远超其用途的历史数据；不过他也承认，这种做法的实现会更复杂。另有评论者认为，Redis 此次通报的清晰度和透明度值得其他厂商效仿，并点名了 HashiCorp（或 IBM）；也有人怀疑 8.4 MB 这个数字是否把单位写错，还有人直接提议自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>
<li>Security Incident: Redis development systems | Redis</li>
<li>Redis confirms GitHub token breach hit 26 customer databases | MLQ.ai</li>
<li>Redis Confirms GitHub Actions Attack Exposed Credentials and Customer Backup Data</li>

</ul>
</details>

**标签**: `#Redis`, `#security incident`, `#data breach`, `#access control`, `#cloud security`

---

<a id="item-tech-news-6"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 推出面向实时语音代理的 Gemini Live 1 和 Gemini Live Duplex 1，开发者可在 Google AI Studio 中试用，并分别通过 Gemini API（gemini-live-1）和 Live Interactions API（gemini-live-duplex-1）接入。Gemini Live Duplex 1 支持 WebRTC/WebSocket、异步工具调用和 Google Search grounding，AI Studio 中提供模拟路演、口头辩论及共享屏幕实时反馈等场景；Gemini Live 1 则用于升级生产环境的语音代理。上述内容属于官方发布和试用入口信息，早期试用者报告了音频滞后与扬声器/麦克风反馈问题。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** 实时语音代理与普通文本请求的关键区别在于持续的双向音频会话：客户端需要通过 WebRTC 或 WebSocket 这类长连接，持续向模型发送音频并接收合成语音。此次发布的 Gemini Live Duplex 1 用于在 AI Studio 中测试对话或屏幕共享反馈，Gemini Live 1 则面向生产环境中的语音代理升级。

**「计费方式影响」** 开发者需要按新模型的计费口径重新核算成本：据 The New Stack 报道，Gemini Live Duplex 1 按会话保持打开的每一分钟计费，而 Gemini Live 1 按发送的音频每分钟 0.005 美元计费，BigGo Finance 则称 Live 1 的音频输入为每百万 token 3 美元、输出为每百万 token 12 美元，因此让 Duplex 会话长时间保持连接会直接推高费用。两款模型即日起可在 Google AI Studio 中试用，并可通过 Live Interactions API 构建接入。

**「社区讨论」** 有开发者报告，在 AI Studio 试用 gemini-live-duplex-1 几分钟后，屏幕转录仍保持最新，但音频落后数句，导致用户会按文字内容回应，而实际听到的仍是先前内容；他怀疑这是 AI Studio 的界面问题，而非模型本身。另有试用者称，在不戴耳机、使用 USB 麦克风和电脑外放扬声器测试 gemini-live-1 时，Gemini 会与自己的声音对话，并称它虽能识别问题却无法隔离自己的声音；也有人表示初步体验良好。

<details><summary>参考链接</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google&#x27;s Gemini Live Duplex 1 can listen, watch, and talk at the same time - The New Stack</li>
<li>Google Unveils Full-Duplex AI &#x27;Gemini Live Duplex 1&#x27; That Understands Video While Conversing; Tops Voice Dialogue Index — BigGo Finance</li>

</ul>
</details>

**标签**: `#Gemini`, `#voice AI`, `#Google`, `#real-time API`, `#voice agents`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国司法部报告指控五家大银行出于政治原因关闭账户，但认定未违法](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

美国哥伦比亚特区联邦检察官皮罗周三发布 38 页司法部报告，指控摩根大通、第一资本、美国银行、富国银行和道明银行因客户的政治或宗教信仰而拒绝提供银行服务，其中包括特朗普及其企业在 2021 年被摩根大通和第一资本关闭账户。皮罗同时表示这些行为没有违反任何联邦法律，是否新增客户保护将由国会决定。

rss · CNBC Finance · 12月16日 23:48

**「背景」** 所谓“去银行化”（debanking），指银行切断或拒绝为某客户提供账户等服务。特朗普于 2025 年 8 月签署行政令，要求监管机构调查并处理可能非法的去银行化做法，此次司法部调查即由此展开（据 ZeroHedge 报道，该行政令名为《保障所有美国人公平获得银行服务》）。

**「影响」** 由于报告认定没有联邦法律被违反，是否针对因政治或宗教信仰被银行切断服务的客户设立新保护将由国会决定；报告已送交众议院金融服务委员会（明年起由民主党议员马克辛·沃特斯担任主席），相关团体和个人短期难以获得新的法定救济。

<details><summary>参考链接</summary>
<ul>
<li>Pirro slams JPMorgan Chase, Capital One for debanking Trump but says no laws were broken</li>
<li>Watch: Pirro Says Five Big Banks Debanked Americans Over Their Beliefs... And It Was Perfectly Legal | ZeroHedge</li>
<li><a href="https://www.politico.com/news/2026/12/16/pirro-debanking-conservatives-allegations-01215112">Pirro decries alleged conservative ‘debanking’ — but says ...</a></li>

</ul>
</details>

**标签**: `#debanking`, `#JPMorgan Chase`, `#Capital One`, `#DOJ investigation`, `#banking regulation`

---

<a id="item-finance-news-2"></a>
### [银行股创纪录连跌 12 日并进入熊市](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 7.0/10

银行股板块进入熊市：SPDR 标普银行 ETF（KBE）周二录得创纪录的连续 12 个交易日下跌，期间累计下跌 13%，为 2025 年 4 月以来最差 12 日表现，并较近期高点下跌至少 20%。高盛分析师将压力归因于收益率曲线趋平与网络安全风险：前者压缩银行净利息收入，后者推高防护成本。

rss · CNBC Finance · 12月16日 22:44

**「背景」** 收益率曲线趋平指 2 年期与 10 年期美国国债收益率差距收窄；周三该利差为 0.20 个百分点，而银行需为存款支付更高利息、长期贷款又更难定价，净利息收入因此承压。美联储预计 2027 年至少再加息两次、每次 25 个基点，而通胀已连续五年多高于 2%目标，这加剧了交易员对经济增速受抑的担忧。

**标签**: `#bank stocks`, `#bear market`, `#yield curve`, `#cybersecurity`, `#Federal Reserve`

---