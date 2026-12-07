---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 7 items, 2 important content pieces were selected

---

**Technology News**
1. [Tencent claims Hy4 and HyProver solved 65 of 140 math benchmark problems](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA Reportedly Weighs Restrictions on AI-Powered Cryptography Work](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tencent claims Hy4 and HyProver solved 65 of 140 math benchmark problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent researchers have published a research page presenting Hy4 and HyProver as systems built on open-source models for mathematical research. The page claims the systems solved 65 of 140 open benchmark problems; a comment quoting the page says 52 were solved by Hy4 alone and 13 more when Hy4 was paired with HyProver. These are vendor-reported results from a research page, not independently verified measurements, and the page does not establish how well they generalize beyond that benchmark.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Why Lean matters here」** Work of this kind rests on Lean, a proof assistant that mechanically checks every step of a formal proof, so a system can attempt a problem repeatedly and only count a result once the checker accepts it. That verification loop is what makes claims like &quot;65 of 140 open problems solved&quot; scorable at all, and commenters on the item argue the loop itself — not the model — is doing much of the work. The reported split is 52 problems solved by the standalone Hy4 model and 13 more once it was paired with HyProver, the multi-agent theorem-proving system; one commenter describes Hy4 as an 800B-parameter model with 50B active parameters, a figure that comes from discussion rather than from source text I could retrieve.

**「Lean workflow impact」** For teams considering Hy4 as a Lean research assistant, the practical requirement is a proof-search harness and formal infrastructure, not just model access. A commenter&\#x27;s AutoFormBench subset run put Hy4-Flash at 32% on 74 questions versus 74% for Astra 6.2, and a 341-task AutoFormBench study identifies missing formal scaffolding as the primary bottleneck; reproducing Tencent&\#x27;s claimed 65/140 result should therefore be budgeted as a compute- and tooling-heavy effort.

**「Community discussion」** Commenters debated whether the results reflect model capability or Lean-based trial-and-error backed by substantial compute; one called the 800B-parameter, 50B-active Hy4 notable given its lower Artificial Analysis score, while another argued Lean is the real star and that cheaper models such as Claude Haiku should be tried first. A separate commenter reported that Hy4-Flash scored 32% on a 74-question subset of their AutoFormBench Lean-formalization benchmark, behind Astra 6.2 at 74% but ahead of several other models.

<details><summary>References</summary>
<ul>
<li><a href="https://extrapolator.ai/2026/10/14/meta-autoformbench-finds-lean-scaffolding-is-the-llm-bottleneck/">Meta AutoformBench : 341 Lean 4 Tasks Expose New Bottleneck</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#open-source LLMs`, `#multi-agent systems`

---

<a id="item-tech-news-2"></a>
### [NSA Reportedly Weighs Restrictions on AI-Powered Cryptography Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

The U.S. National Security Agency is reportedly weighing restrictions on AI-powered cryptography work, according to a Reuters report, a prospect that touches encryption research and frontier AI labs. The supplied material does not specify the scope, legal basis, timing, or whether the measure has advanced beyond internal consideration. No restriction has been announced as in effect in the available information.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** AI-assisted cryptography covers both building stronger encryption and analyzing weaknesses in existing schemes. The NSA is the U.S. signals-intelligence agency responsible for collecting and processing foreign communications and for protecting national-security systems and information. That dual mission gives the agency a direct stake in how cryptographic research is conducted and constrained.

**「Impact」** For frontier AI labs and independent cryptographers, the reported push to limit who can do AI-assisted cryptography work and who can see the findings could narrow external review and reproducibility—precisely the checks that would let outsiders confirm or challenge any claimed break. The same organizations also face conflicting migration pressure: NSA is urging a rapid shift to post-quantum cryptography, while Schneier notes those algorithms are relatively new and less studied, and therefore potentially more exposed to AI cryptanalysis.

**「Community Discussion」** Commenters reacted largely speculatively: one compared the prospect to 1990s encryption restrictions and said they increasingly feel encryption may be “dead,” while another inferred that the NSA may believe major classical cryptanalytic weaknesses exist. Others questioned what legal authority the NSA would have and warned that collaboration with frontier labs could lead to government favoritism or nationalization.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/National_Security_Agency">National Security Agency - Wikipedia</a></li>
<li><a href="https://www.usa.gov/agencies/national-security-agency">National Security Agency ( NSA ) | USAGov</a></li>
<li><a href="https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/">NSA advises immediate transition to quantum-safe crypto. - Ars Technica</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs ...</a></li>
<li><a href="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html">NSA Urging Rapid Transition to Post-Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#NSA`, `#cryptography`, `#AI policy`, `#encryption`, `#national security`

---