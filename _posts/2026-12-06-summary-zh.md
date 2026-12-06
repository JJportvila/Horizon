---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 11 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [OpenSSH 将默认生成的密钥类型改为 ECDSA NISTP384](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 与 OpenAI 联合称发现部分加密弱点](#item-tech-news-2) ⭐️ 8.0/10
3. [P-256 或已失守：HN 讨论其安全性与迁移](#item-tech-news-3) ⭐️ 8.0/10

**财经新闻**
1. [特朗普签署 BAAJA 法案，加快能源项目联邦审批](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 将默认生成的密钥类型改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

OpenSSH 上游 portable 仓库的一次提交（5b63da24d393）把默认生成的密钥类型切换为 ECDSA NISTP384，影响所有依赖默认参数生成新密钥的用户与自动化脚本。这是 master 分支上的源码改动，提供的材料没有说明它对应哪个发行版本、何时发布，也没有给出被替换掉的旧默认类型。改动只针对新生成的密钥，不改变已有的密钥和主机密钥。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 在此之前，当用户没有指定密钥类型时，ssh-keygen 默认生成 Ed25519 密钥。据对该提交的解读，这次改动只涉及 ssh-keygen.c 中的两个默认值：默认密钥类型改为 ECDSA，ECDSA 的默认长度从 256 位提高到 384 位，默认安全强度相应达到约 192 位。显式指定 -t ed25519 仍可照常生成 Ed25519 密钥。

**「兼容性与迁移」** 使用新版 ssh-keygen 生成密钥的用户和运维团队会默认得到 ECDSA P-384 密钥，而不再是 Ed25519，因此在连接旧服务器或与旧客户端互操作前应先验证兼容性。涉及主机密钥的迁移还需同步处理 known\_hosts 和 CI 等自动化流程，避免更换默认类型后出现连接失败。

**「社区讨论」** 评论者 throw0101d 指出，紧随其后的一次提交增加了对复合 ML-DSA-87 / ECDSA P384 的支持（并引用相关的 IETF 草案），显示这次默认值调整与后续的算法工作相连。cyphar 则质疑为何不转向 Curve448，认为其安全裕度（约 224 位）高于 P-384（约 192 位）、参数生成过程更透明，但承认它在现有标准与实现中的支持不足；Bender 从运维角度建议升级前备份并手动测试密钥，先把新公钥追加到 authorized\_keys，确认各发行版的老服务器都能接受后再删除旧条目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://runtimewire.com/article/openssh-switches-the-ssh-keygen-default-from-ed25519-to-ecdsa-p-384">OpenSSH commit switches ssh-keygen default from Ed25519 to P ...</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>
<li><a href="https://tamiz.pro/insights/openssh-ecdsa-nistp384-default-migration">OpenSSH&#x27;s New Default: Migrating to ECDSA NISTP384 Without ...</a></li>
<li><a href="https://runtimewire.com/article/openssh-switches-the-ssh-keygen-default-from-ed25519-to-ecdsa-p-384">OpenSSH commit switches ssh-keygen default from Ed25519 to P ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#SSH`, `#ECDSA`, `#security`

---

<a id="item-tech-news-2"></a>
### [Anthropic 与 OpenAI 联合称发现部分加密弱点](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic 与 OpenAI 在联合声明中称，两家机构的研究人员在测试尚未发布的模型时，各自发现了保护互联网的部分密码学弱点。声明强调，这些弱点位于底层数学中且一直存在，不影响 NIST 的后量子标准，也不是对公众的即时威胁。两家公司表示强烈支持政府加快向后量子密码迁移的呼吁，并特别说明这些弱点与 Anthropic 近期的格密码论文无关。声明没有点名受影响的具体算法。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 现有公钥密码体系的安全性依赖特定数学难题的假设；NIST 的后量子密码标准改用不同的数学原理，因此两家公司表示此次发现的底层数学弱点不影响这些标准。声明还呼应政府加快向后量子密码迁移的呼吁，并明确将此次发现与 Anthropic 近期关于格密码的论文区分开来。

**「影响」** 对于运行依赖经典公钥密码的系统的机构，这份声明的实际指向是加快清点相关资产并规划迁移到 NIST 后量子标准；但既然声明称没有即时公共威胁，它并未提供应立即更换某一具体算法的依据。

**「社区讨论」** 评论中最具体的猜测是，新算法可能把 N 位椭圆曲线密钥的安全强度从 N/2 位降到 N/3 位，而 RSA 不受影响；评论者明确称这是传闻，声明本身未确认。围绕披露的争论更激烈：有评论认为保密缺乏依据、防御方需要细节来做风险管理，也有评论引用 Goldwasser 称放慢合法研究无法阻止对手，并引用 djb 指出椭圆曲线被攻破可在不公开攻击方法的情况下被证明。

**标签**: `#cryptography`, `#AI labs`, `#security`, `#responsible disclosure`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [P-256 或已失守：HN 讨论其安全性与迁移](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

Hacker News 上围绕一篇主张 P-256 可能已被攻破的文章出现集中讨论，潜在受影响的是使用该曲线保护 TLS、签名和长期密钥的部署者。但现有材料只有标题、讨论摘要和评论，没有文章正文或可验证的攻击细节，因此 P-256 是否真的被攻破仍未得到确认。评论主要争论该说法的可信度、影响范围以及迁移成本。

hackernews · int08h · 12月5日 17:37 · [社区讨论](https://news.ycombinator.com/item?id=50775795)

**「背景」** P-256 是 NIST 标准化的椭圆曲线，用于 ECDSA 签名和 ECDH 密钥交换，通常被视为提供约 128 位安全强度，广泛部署在 TLS、代码签名和长期密钥中。该文将当前争论置于 2026 年 11 月底至 12 月初的一轮风波中：11 月 30 日传出 OpenAI 提醒研究者避开破解密码学的数学研究，12 月 2 日 Matthew Prince 公开发声，12 月 3 日 Bruce Schneier 试图降温；作者称其依据仍是二手信息，尚无公开论文证实 P-256 被削弱。

**「影响」** 若该说法后续得到证实，依赖 P-256 的 TLS、代码签名和硬件令牌将需要评估迁移，尤其是寿命较长的密钥和可能已被截获的流量；但当前材料没有给出攻击细节、适用范围或时间表，无法据此确定具体升级期限。

**「社区讨论」** 有评论者认为，若 P-384 仍安全而 RSA 2048 只用于遗留场景，这更像椭圆曲线特有的“小 b”削弱，而非所有公钥密码同时失效；也有人推测背后可能存在尚需补齐中间步骤的理论攻击。另一类担忧集中在“先收集、后解密”：今天经 HTTPS 传输的 API 密钥或口令等长期机密，未来可能变得可读，因此迁移不只是换算法，还涉及评估已泄露数据的暴露窗口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.int08h.com/post/how-cooked-are-your-keys/">Yes, P-256 is probably cooked - int08h</a></li>
<li><a href="https://daily.dev/posts/yes-p-256-is-probably-cooked-kmttdneba">Yes, P-256 is probably cooked - daily.dev</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#P-256`, `#security`, `#TLS`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 法案，加快能源项目联邦审批](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 8.0/10

美国总统特朗普周四签署《两党美国可负担性与就业法案》（BAAJA），这是数十年来规模最大的联邦许可改革，旨在通过改造环境审查和诉讼规则加快能源与基础设施项目审批。白宫预计该法将使普通家庭每年电费减少 178 至 251 美元，而荣鼎集团估计到 2040 年每年仅减少 50 至 78 美元。

rss · CNBC Finance · 12月5日 16:58

**「背景」** 此前美国能源项目常因联邦许可拖延多年，例如 SunZia 输电线路建设仅用三年、许可却耗时近二十年；BAAJA 缩短了相关方起诉阻止项目的窗口，并限制联邦机构撤销已发放许可的能力，以降低项目不确定性。

**「影响」** 输电开发商和数据中心是直接受影响方：法律在州政府未能作出决定时赋予联邦能源监管委员会部分权限，并要求数据中心承担为其服务而新建基础设施的全部成本。

**标签**: `#permitting reform`, `#energy policy`, `#U.S. infrastructure`, `#environmental regulation`, `#electricity costs`

---