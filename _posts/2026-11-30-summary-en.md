---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 9 items, 2 important content pieces were selected

---

**Technology News**
1. [Nearly 2B credentials reported in publicly accessible database](#item-tech-news-1) ⭐️ 7.0/10
2. [Why a small provider can&\#x27;t sell a €1 email inbox under EU rules](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nearly 2B credentials reported in publicly accessible database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

An ExpressVPN research post reports a publicly accessible database containing nearly 2 billion credentials. The supplied material does not establish whether this is a new breach or a compilation of older leaks, and it provides no details on the database&\#x27;s contents, hosting, or discovery. The report drew Hacker News discussion, but the dataset&\#x27;s exact composition remains unconfirmed here.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Background」** Reports on the find describe an unsecured database with no password protection or encryption, organized into 8,471 folders of plaintext credential and account data. Jeremiah Fowler, the researcher who discovered it and shared the findings with ExpressVPN, assessed that the dataset aggregated leaks from multiple breaches, and roughly 400,000 documents appeared to come from malware that created separate folders.

**「Credential-stuffing risk for password reusers」** Because the exposed records pair login identifiers with passwords, the practical risk is credential stuffing: attackers can replay them against other services where users reused the same password. That risk holds whether the data is a new collection or a compilation of older leaks — a distinction the reporting leaves unresolved — so affected users should check Have I Been Pwned and rotate any reused passwords rather than assume prior breach notifications already covered them.

**「Community discussion」** Commenters questioned whether the dataset is a new breach or a compilation of previous ones and whether it will receive mainstream coverage. One asked whether the dataset has been or can be indexed by Have I Been Pwned, while another linked a Wired report on 3 billion usernames and passwords and a separate UpGuard leak write-up.

<details><summary>References</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://www.cnet.com/tech/services-and-software/unsecured-database-exposes-2-billion-login-records/">An Unsecured Database Exposed About 2 Billion Login Records</a></li>

</ul>
</details>

**Tags**: `#credential leak`, `#cybersecurity`, `#data breach`, `#password security`

---

<a id="item-tech-news-2"></a>
### [Why a small provider can&\#x27;t sell a €1 email inbox under EU rules](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

A small email-hosting provider argues that it cannot sell a €1 inbox because EU electronic-communications and cybersecurity rules impose fixed compliance costs that a low-price, low-volume service cannot absorb. The article points to NIS2 and the treatment of providers of publicly available electronic communications services as the main barriers, and frames the problem for indie developers and small operators rather than large platforms. It is an argument about compliance economics, not an announced product launch, withdrawal, or regulatory change.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**「Background」** Two EU frameworks drive the compliance cost described in the article. NIS2, the EU&\#x27;s cybersecurity directive, establishes a unified legal framework across 18 critical sectors and brings cloud providers, data centres and hosting companies within its scope \[tool-2-2\]. Separately, EU electronic-communications rules attach obligations to &quot;providers of publicly available electronic communications services,&quot; the classification the author argues captures a small email-hosting business — a reading that commenters dispute \[tool-2-1\].

**「Compliance cost floor for small email hosts」** For an indie operator, the decisive cost is not the €1 price but the compliance ladder that starts once the service counts as a publicly available electronic communications service under the EU Electronic Communications Code \(Directive 2018/1972\). One commenter states that in Germany providers must also satisfy TKÜV interception obligations — buying a SINA box at 10,000 accounts and handling requests manually below that threshold — so pricing an inbox at €1 only makes sense after confirming with counsel whether email is your primary or merely ancillary service.

**「Community discussion」** Commenters question the author&\#x27;s legal reading: one argues that email may be an ancillary feature of a blog and that a lawyer should assess whether the service counts as “publicly available electronic communications.” Another adds that German TKÜV surveillance obligations apply at 10,000 accounts, while others compare the burden to electronic-waste registration for small hardware sellers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can&#x27;t sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS 2 Directive : securing network and information systems</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electronic_Communications_Code_Directive_2018">Electronic Communications Code Directive 2018 - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#EU regulation`, `#email hosting`, `#compliance`, `#indie startups`, `#NIS2`

---