---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 11 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [OpenAI 仓库发布 abc 猜想预印本及大规模 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [TableTop-Beamer：桌游桌面投影映射开源项目](#item-tech-news-2) ⭐️ 7.0/10
3. [GPU 图像比对查找阿尔茨海默病论文重复用图](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [软件 bug 是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 仓库发布 abc 猜想预印本及大规模 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 的 math GitHub 仓库发布了一篇声称证明 abc 猜想的预印本，并附带据称规模很大的 Lean 形式化，直接面向数论与形式化验证研究者。评论者根据仓库内容称，Lean 代码总计约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行，均不含 mathlib，并称同批材料还涉及扩展黎曼猜想和 Schanuel 猜想。上述证明、代码规模及关联结论目前均来自预印本或评论者说法，尚未见独立验证。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中的一个猜想，1985 年由 Joseph Oesterlé 与 David Masser 在讨论中提出，用满足 a+b=c 的三个正整数的素因子大小关系来表述。它形式简单，却与椭圆曲线等深层对象相连，长期被视为数论的核心难题之一。此次讨论的证明以 Lean 交互式定理证明器的形式化代码呈现，这类代码由证明助手逐条检查，但数学结论本身仍需同行审阅。

**「使用前提与核验负担」** 对打算引用该结果的数论研究者来说，关键影响在于核验成本而非结论本身：社区给出的形式化规模约为 10 万行 Lean 代码（ABC 部分约 2.7 万行、Transcendence 约 7 万行，均不含 mathlib）。在有人逐项核查其公理与依赖之前，abc 猜想及其通常推出的结论——例如形如 xⁿ+yⁿ=zⁿ、gcd\(x,y,z\)=1 且 n&gt;3 的方程只有有限多个解——仍只能视为待验证的声明，不能作为已确立事实用于后续工作。

**「社区讨论」** 评论区对 Levent Alpöge 的相关工作说法不一：有人称其此前已发布 GRH 证明，并认为本次 ERH 证明构成一条独立路线；也有人质疑他先预告成果却未公开结果。上述说法互相矛盾，且都未在给定材料中得到独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://fiveable.me/elliptic-curves/unit-4/elliptic-curves-abc-conjecture/study-guide/pGBFGZw7c2NBiobd">Elliptic curves and the ABC conjecture | Elliptic Curves... | Fiveable</a></li>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://web.archive.org/web/20000819203144/http://www.math.unicaen.fr/~nitaj/abc.html">The abc conjecture</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for math`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [TableTop-Beamer：桌游桌面投影映射开源项目](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer 是一个开源项目，用投影映射为实体桌游桌面添加氛围视觉效果，面向桌游玩家和开发者。该项目在 Hacker News 上被提交并引发讨论，但现有材料没有给出具体版本、硬件配置、支持的游戏或精度数据，无法确认它已经具备开箱即用的完整能力。评论者把它与 DynamicLand/Realtalk 的投影仪加摄像头方案相提并论，也有人讨论它是否适合普通桌游夜。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**「项目背景」** 桌面投影交互并非全新思路：Dynamicland 的 Realtalk 用投影仪和摄像头识别桌面上的纸张与实物，但其官方说明强调它首先是面向真实材料的编程系统，而非单纯的投影映射工具（tool-1-1、tool-1-3）。另一条相近路线是 Tilt Five，它通过 AR 头显和手持控制器实现桌面游戏体验（tool-2-1、tool-2-3）。TableTop-Beamer 延续的是投影仪—摄像头这一支，因此社区会自然拿它与这些先例作比较。

**「社区讨论」** 评论者把它与 DynamicLand/Realtalk 的投影仪加摄像头方案、Tilt Five 的 AR 眼镜路线相比较，认为它作为游戏环境比作为编程环境更有潜力；也有人质疑为何不直接用大屏电视。另有评论担心，准备场景和特效会增加游戏主持人的负担，并认为这类设备更可能在展会或比赛展位而非普通桌游夜使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dynamicland.org/2024/FAQ/">Dynamicland FAQ</a></li>
<li><a href="https://omar.website/posts/notes-from-dynamicland-programming-raspberry-pis/?ref=sheracaolity.ghost.io">Notes from Dynamicland : programming Raspberry Pis</a></li>
<li><a href="https://www.tiltfive.com/">Tilt Five | AR Made To Crowd Around</a></li>
<li><a href="https://virtualplayground.co/blogvr/f/tilt-5-ar-tabletop-gaming-system-in-depth-experience-review">Tilt 5 AR Tabletop Gaming System In-Depth Experience Review</a></li>

</ul>
</details>

**标签**: `#projection mapping`, `#tabletop gaming`, `#human-computer interaction`, `#open-source hardware`, `#computer vision`

---

<a id="item-tech-news-3"></a>
### [GPU 图像比对查找阿尔茨海默病论文重复用图](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

一篇发表于 science.caseyhandmer.com 的文章称，作者用 GPU 加速的图像区域匹配，在阿尔茨海默病研究论文中查找重复使用的图像。该方法把同一研究者的图像区域两两比对，匹配时允许裁剪、缩放、旋转、镜像、重新着色和对比度反转，以找出不同论文中的相同像素。讨论中提到的成本低于 100 美元、在单块 GPU 上耗时数天；现有材料未给出命中论文的具体数量或期刊的后续处理。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 阿尔茨海默病研究此前已因论文图像问题受到审视：据相关报道，Sylvain Lesné 2006 年发表在 Nature 的 Aβ\*56 论文在 Science 调查后于 2024 年被撤稿，他于 2025 年从明尼苏达大学辞职；校方调查未公开认定其存在不端行为。该案使“识别同一或不同论文中的重复图像”成为研究诚信检查的具体环节，也解释了后续工作为何尝试用自动化图像匹配扩大筛查范围。

**「对期刊与作者的实际影响」** 对期刊来说，Proofig、Imagetwin 等商业图像完整性工具已经可以接入投稿和编辑审稿流程，其中部分工具还支持作者在投稿前自行检查；因此，这类 GPU 比对带来的实际变化取决于期刊是否把筛查覆盖到全部投稿，而非工具是否可得。作者也可以在准备稿件时用同类工具先自查，以便尽早发现自己论文中可能被判定为重复或不当复用的图像。

**「社区讨论」** 有评论者追问，既然单块 GPU 数天、成本低于 100 美元就能做这类筛查，期刊为何不在每篇投稿上运行；这是对期刊筛查缺位的质疑，而非已证实的行业惯例。一位自称有较高引用记录的阿尔茨海默病研究者在评论中反驳“少数造假论文把领域带向淀粉样蛋白方向”的常见说法，称淀粉样蛋白的作用已有大量重复证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newwww.poz.com/blog/amyloid-now">Landmark Alzheimer Paper Retracted After Investigation</a></li>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>
<li><a href="https://www.proofig.com/image-integrity-in-life-science/integrating-image-integrity-checks-into-your-editorial-workflow-a-guide-for-jour/">Integrating Image Integrity Checks into Your Editorial ...</a></li>
<li><a href="https://imagetwin.ai/solutions/publishers/">Image Integrity Screening for Publishers | Imagetwin</a></li>
<li><a href="https://www.proofig.com/image-integrity-in-life-science/seamlessly-integrating-image-integrity-checks-into-automated-publishing-systems/">Seamlessly Integrating Image Integrity Checks into Automated ...</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-forensics`, `#GPU-accelerated-analysis`, `#Alzheimer&\#x27;s-research`, `#scientific-publishing`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件 bug 是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者提出，软件的运行速度或内存占用是独立于人的客观事实，但一个程序“有没有 bug”并不是程序自身的属性，而是程序与使用、维护它的人之间关系的判断。

**「方案」** 作者用几类情形说明这种关系如何成立：他曾花几天把引导流程做“聪明”，隐藏用户无权交互的设置，结果用户把这种更优雅的体验当成“间歇性显示 bug”，最终团队只好回退；用户也不关心某个功能是没实现还是实现失败，只要用不了就会报 bug。对 Linux 这类专业软件，很多问题是“你不会用”，只有足够熟练的用户才有资格判定它是不是 bug；而崩溃、500 错误、编译器拒绝合法代码这类“明显 bug”，其确定性来自人们一致同意，并不是程序天然带着 bug 标签。决定权属于谁取决于项目规模：个人项目由开发者判断，稍大的项目由用户预期判断，大公司则由所有者和管理者判断，并会在不同用户群体间做取舍；作者强调“用户”并非铁板一块，冲突需求本身很难调和。由此他认为没人能写出无 bug 代码，因为那要求开发者、老板和用户对程序应该是什么、该怎么用完全一致，而这正是让人达成共识的不可约困难。

**「启示」** 作者仍认为减少“明显 bug”值得努力，但 bug 不会消失；理解其社会建构性，可以避免开发者因写出 bug 而过度自责，也对超人级 AI 代理能多大程度改变软件质量保持合理预期。

**标签**: `#software quality`, `#bug triage`, `#user expectations`, `#product management`, `#engineering culture`

---