---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 14 items, 8 important content pieces were selected

---

**Technology News**
1. [MiniMax releases M4, an open-weight natively multimodal MoE model](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare targets fully post-quantum infrastructure by 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [Prelude 9B releases Apache-2.0 European LLM with full training artifacts](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS 26.11 announced as community debates package churn](#item-tech-news-4) ⭐️ 7.0/10
5. [Analysis Weighs How Far Open-Weight Models Trail Closed Models](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare CEO Calls Post-Quantum Migration Urgent After Joint Statement](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [CFTC Proposes Rules on Prediction-Market Incentives and Marketing](#item-finance-news-1) ⭐️ 7.0/10
2. [Coinbase and Blockchain.com Lend Trump Media $450 Million](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [MiniMax releases M4, an open-weight natively multimodal MoE model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model, together with a detailed technical report. The release is accompanied by vendor-reported serving claims: MiniMax&\#x27;s blog states that at 100 tokens per second output, M4 running on Huawei&\#x27;s 950DT reaches 3× the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300, despite the 950DT having 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. Those efficiency and benchmark figures come from MiniMax itself and have not been independently verified, and the material available here does not state parameter count, license terms, context length, or a hosted API date.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax-M4 is a Mixture-of-Experts model: although it has 2.74 trillion total parameters, only 66 billion are active per token, so each token is routed through a small fraction of the network rather than the entire model. That sparsity underpins the claimed serving-efficiency advantage, and the model also has a 1-million-token context window. MiniMax calls M4 open-weight, but the weights were not yet available at publication; API access is priced at $0.80 per million input tokens and $3.10 per million output tokens.

**「Practical consequences」** Because the weights are open, teams can evaluate and self-host M4 rather than depending on a vendor endpoint, while the reported 100 TPS comparison is the number to test first if serving cost on Huawei accelerators is the reason for adopting it. Users reaching M4 through OpenRouter should note one concrete behavior reported in the comments: the router defaults to the Max reasoning level when no level is specified, which consumes more tokens than a lower setting.

**「Community reaction」** Commenters split between enthusiasm for the reported cost efficiency on domestic Chinese chips and skepticism about whether the gains survive real use. Simon Willison tested the model through OpenRouter across low, medium, high, xhigh, and max reasoning levels and found all of them reasonably capable, though high consumed more reasoning tokens than xhigh; ianlevesque argued from personal experience that M2 and M3 were heavily overfit to benchmarks and preferred Kimi K2.7 and K3/3.1 for coding, urging caution on M4. jaen singled out the technical report for its breadth and its depth on reinforcement learning.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://felloai.com/minimax-m4/">MiniMax M4: Benchmarks, Price and Open Weights Status</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#model serving efficiency`, `#benchmarking`

---

<a id="item-tech-news-2"></a>
### [Cloudflare targets fully post-quantum infrastructure by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare says it plans to make its service fully post-quantum by 2027, a cryptographic migration affecting customers who rely on its internet infrastructure. The announcement is a roadmap rather than a completed deployment, and the supplied material does not specify which post-quantum algorithms, products, or compatibility arrangements are covered.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, particularly Shor&\#x27;s algorithm, which threatens widely used public-key methods such as RSA and elliptic-curve cryptography. Cloudflare had previously set 2029 as its target for becoming fully post-quantum; its new Project Quantum Leap plan moves that deadline to 2027.

**「Impact」** Cloudflare&\#x27;s 2027 target also extends to its supply chain: the company says it will require critical vendors to use post-quantum cryptography to protect Cloudflare data. Suppliers and integration partners should therefore expect post-quantum requirements in Cloudflare-facing systems and contracts, not only in browser-facing TLS.

**「Community discussion」** Commenters responded with skepticism, questioning why post-quantum migration is the remedy if AI-driven cryptanalysis is the concern and warning that users outside Cloudflare should not become complacent about their own security. One commenter linked to a critique of cryptography standardization, while another asked whether stacking multiple encryption algorithms could provide a safety margin.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [Prelude 9B releases Apache-2.0 European LLM with full training artifacts](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B is an open European LLM released under Apache 2.0, and the release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, the training data, training configuration and code, public W&amp;B training logs, and evaluation results; an instruct variant is still pending. According to discussion of the announcement, a 32B model is planned next, with its training progress publicly viewable through a Hugging Face Space. The release is notable less for its 9B scale than for the completeness of the artifacts and public observability into the training run, which go beyond the weights-only releases common among open models.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude is OpenEuroLLM&\#x27;s first model, a 9B dense base model that its Hugging Face repository says was trained on CINECA&\#x27;s Leonardo supercomputer. An overview of the initiative says the run uses 1,024 GPUs and is planned to process about 10 trillion tokens, with a public tracker for OpenEuroLLM training runs referenced by the model repository.

**「What adopters must add」** Because Prelude 9B is a text-only base model that is not instruction-tuned or safety-filtered, teams adopting it must add their own post-training and safety evaluation before using it in user-facing applications. The published checkpoints and training resources also let developers start from an intermediate stage rather than only the final weights.

**「Community Discussion」** Commenters welcomed the release as a genuine open-source model rather than a weights-only drop, with armcat singling out the fully open training and data-prep code and full public observability into training runs, and maxloh praising another fully open LLM. Some skepticism surfaced: smayokart called the effort commendable but questioned its likely limited impact and suggested European funding access may be an underlying motive, while TobiasJacob argued the signal that Europe is catching up may matter more than the result and hoped vision models would follow. armcat also noted that the Leonardo and LUMI systems are backed by the EuroHPC JU, a European Commission-driven funding initiative.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://mrkt30.com/what-is-openeurollm/">OpenEuroLLM : What It Is, Who Builds It and Prelude (2026)</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#European AI`, `#model release`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-4"></a>
### [NixOS 26.11 announced as community debates package churn](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 has been announced. The supplied material does not include the official release notes, but one commenter summarized the release as adding 8,000 packages, updating 25,000 and removing 3,000, and questioned the quality and stability of that volume.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**「Background」** NixOS is a Linux distribution built on the Nix package manager, in which the system is defined by a declarative configuration rather than by manually installed packages. Each configuration change produces a new system generation that can be selected at boot, which is the basis for the built-in rollback behavior discussed by commenters.

**「Community discussion」** Commenters described NixOS as unusually well suited to AI-assisted experimentation because its rollback mechanism lets a bad system change be undone, with one calling it &quot;the most AI-ready operating system.&quot; Another commenter asked for notable Nix ecosystem developments from the past year, while a server operator said their machines now run NixOS.

**Tags**: `#NixOS`, `#Linux distributions`, `#package management`, `#reproducible builds`, `#open-source releases`

---

<a id="item-tech-news-5"></a>
### [Analysis Weighs How Far Open-Weight Models Trail Closed Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka&\#x27;s blog post examines how far open-weight AI models lag closed models, framing the question through benchmark comparisons and release timelines rather than announcing a new model. It is an analytical post, not a shipped capability or independently measured result, and the supplied material does not include its underlying measurements. The piece drew substantial Hacker News discussion \(393 points, 321 comments\) centered on whether benchmark scores and &quot;race&quot; framing capture practical model utility.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight models are systems whose trained parameters can be downloaded and run or modified locally, unlike closed models available only through a vendor&\#x27;s API. The post frames the comparison as a lag measurement: for frontier scores first reached by proprietary models between 2024 and 2026, it counts how many days passed before an open-weight model matched them. A separate analysis citing Epoch AI put the recent average gap at roughly four months since January 2026.

**「Community Discussion」** Commenters disputed the benchmark-centric framing: shermantanktop argued that two-year-old models are &quot;perfectly adequate for certain tasks given the right guardrails,&quot; while gpt5 estimated the gap at roughly 6–7 months by comparing specific model releases instead of accepting the post&\#x27;s timeline. agnosticmantis argued that open models have kept pace despite hardware and information asymmetries, citing DeepSeek&\#x27;s GRPO as an open innovation adopted more broadly, and syntaxing reported using DeepSeek Flash 1017 through a US provider with cache hits at 100 million tokens per dollar and not paying for frontier models in over six months.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://www.overmindlab.ai/research/open-weights-vs-frontier-apis">Open - weight vs frontier models : we tested both | Overmind</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model performance gap`, `#open source AI`, `#Hacker News discussion`

---

<a id="item-tech-news-6"></a>
### [Cloudflare CEO Calls Post-Quantum Migration Urgent After Joint Statement](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 7.0/10

Cloudflare CEO Matthew Prince said a joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle makes urgent migration to post-quantum cryptography a “big deal,” but he withheld specifics. Prince said the companies had been briefed on “something,” that it was urgent to move encrypted systems to post-quantum standards—which he said might better be called “post-AI”—and that he could not give all the details yet. The post linked to the joint statement but supplied no technical requirements, threat details, timeline, or transition plan, so the scope and any commitments by the signatories remain unclear.

rss · Simon Willison · Dec 3, 05:06

**「Background: NIST standards and the U.S. push」** The joint statement backs the U.S. government&\#x27;s call for faster adoption of NIST&\#x27;s post-quantum cryptography standards—algorithms intended to resist attacks from future quantum computers—according to OpenAI&\#x27;s published version \[tool-1-1\]. The statement is dated December 2, 2026, and urges organizations to adopt post-quantum cryptography as soon as possible \[tool-1-2\]\[tool-1-3\].

**「Impact」** Organizations planning encryption upgrades now have a signal that major vendors are pushing post-quantum migration, but without published requirements or a timeline they cannot yet map the warning to specific deadlines or compatibility choices.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post - quantum cryptography | OpenAI</a></li>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic , OpenAI , Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://www.gate.com/news/detail/eight-tech-giants-back-us-post-quantum-cryptography-push-26042820">Eight Tech Giants Back US Post - Quantum Cryptography Push</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#Cloudflare`, `#industry consortium`, `#AI security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CFTC Proposes Rules on Prediction-Market Incentives and Marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The CFTC proposed rules that would require its review of prediction-market incentive programs before launch and bar misleading marketing, including claims that derivatives trading is appropriate for all persons. The proposal is open for public comment.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Currently, exchanges can self-certify incentive programs; a June Wall Street Journal investigation found Polymarket used content creators to make it appear they were winning without putting money down.

**「Impact」** If finalized, the rules would make Kalshi and Polymarket—both of which run large incentive programs—subject to CFTC review before launching promotions and responsible for third-party advertising on their behalf.

**Tags**: `#CFTC`, `#prediction markets`, `#financial regulation`, `#retail traders`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [Coinbase and Blockchain.com Lend Trump Media $450 Million](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

Two crypto companies that were major 2026 midterm donors lent Trump Media $450 million to help it meet an $883.5 million debt repayment deadline, according to a securities filing. A Coinbase subsidiary provided $250 million and a Blockchain.com affiliate $200 million, with bitcoin pledged as collateral.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media took on the debt in May 2025, when it raised about $2.4 billion—including $883.5 million of borrowing that could convert into stock and carried no regular interest—to fund bitcoin purchases. Investors could demand repayment on Nov. 30, 2026, and all did after bitcoin traded around $60,000, nearly 30% below the value the company had assigned its holdings.

**「Impact」** Trump Media now faces regular interest payments it did not previously owe, including an 8.15% annual rate on Blockchain.com’s loan, and some of its bitcoin is pledged as collateral.

**Tags**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---