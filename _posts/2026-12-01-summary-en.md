---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 12 items, 5 important content pieces were selected

---

**Technology News**
1. [Galactic quasi-polynomial quantum lattice algorithms posted with Lean 4 formalization](#item-tech-news-1) ⭐️ 8.0/10
2. [usb2shell Exploits USB SCSI Device for Linux Root Access](#item-tech-news-2) ⭐️ 7.0/10
3. [Amodei’s ‘We Must Pace the Frontier, Part 2’ Draws AI-Pause Debate](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [Effective AI Use Requires Ego and Disciplined Disagreement](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [China to require export licenses for large humanoid robots from Dec. 29](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Galactic quasi-polynomial quantum lattice algorithms posted with Lean 4 formalization](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

A PDF hosted in Anthropic&\#x27;s formal-math repository presents quasi-polynomial quantum algorithms for integral and module lattices; a commenter linked the broader release as four lattice papers with a Lean 4 formalization. The work is explicitly theoretical: discussion quotes the paper calling the algorithms &quot;galactic,&quot; with asymptotic running-time bounds that are not practical for ML-KEM or ML-DSA parameter sets. Commenters also noted that no cryptographically relevant quantum computer exists, so this is not a demonstrated executable break of deployed post-quantum schemes.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** Lattice-based post-quantum schemes such as ML-KEM and ML-DSA rely on the assumed hardness of lattice problems, including module-lattice variants. A “galactic” algorithm is one whose asymptotic advantage applies only at input sizes far beyond practical deployment; commenters describe this paper’s running-time bounds that way, making it a theoretical cryptanalytic result rather than an attack on deployed parameter sets.

**「Impact」** For ML-KEM and ML-DSA users, the quoted caveat means the result does not by itself require a parameter change or migration; it is a theoretical cryptanalytic data point rather than an operational break.

**「Community Discussion」** Commenters focused on the &quot;galactic&quot; caveat—asymptotic bounds that do not apply to ML-KEM/ML-DSA parameter sets—and one argued the practical risk is limited because no cryptographically relevant quantum computer exists and other PQC algorithms remain unaffected. Others highlighted the release itself, linking four lattice papers with Lean 4 formalizations and debating whether Anthropic should publish more AI technical work.

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#Lean 4`, `#formal verification`, `#cryptanalysis`

---

<a id="item-tech-news-2"></a>
### [usb2shell Exploits USB SCSI Device for Linux Root Access](https://usb2shell.com/) ⭐️ 7.0/10

usb2shell is a local privilege-escalation technique that lets an attacker plug in a crafted USB device and gain root on Linux by exploiting the SCSI driver. It requires brief physical access—one commenter notes it works even when the machine is locked or no one is logged in—and is reportedly fixed in maintained kernels. Commenters cite Linux 7.2.8 as the release that included the patch, suggesting users on maintained distributions that update regularly likely already have the fix.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Kernel attack surface」** USB and SCSI handling lives in the Linux kernel, which parses device-supplied descriptors and commands before any user session is established. That makes a crafted peripheral a way to exercise privileged driver code with only physical access, rather than a remote network exploit. A commenter reports the fix was included in Linux 7.2.8, cut on 25 September, with 7.2.15 current on 1 November.

**「Patch affected Linux kernels」** Linux 6.5 and later systems that automatically scan a newly connected USB storage device face local root compromise from a crafted device, with the flaw reached in the SCSI core during that scan \(CVE-2026-98232\). Administrators should update to 6.6.158, 6.12.112, 6.18.54, 7.2.8, or 7.3; the attack still requires physical access, but any reachable USB port is enough.

**「Community discussion」** Commenters pushed back on treating usb2shell as a routine rubber-duck attack: jcul described it as a genuine SCSI-driver exploit that can yield root from one or two minutes of physical access, even on a locked or logged-out machine. rpdillon said maintained kernels already carry the fix, citing 7.2.8, while negura highlighted QubesOS&\#x27;s isolation of USB devices in a disposable, unprivileged VM as a way to limit the blast radius.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>

</ul>
</details>

**Tags**: `#Linux kernel security`, `#USB/SCSI exploit`, `#local privilege escalation`, `#physical access attack`, `#QubesOS mitigation`

---

<a id="item-tech-news-3"></a>
### [Amodei’s ‘We Must Pace the Frontier, Part 2’ Draws AI-Pause Debate](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei has published “We Must Pace the Frontier, Part 2,” a follow-up essay whose title argues for pacing the AI frontier; the Hacker News submission pairs it with a CNN report whose URL references an Anthropic AI-model pause. The supplied item provides only the title, that truncated CNN link, and Hacker News comments, so it does not establish a specific model version, pause duration, enforcement mechanism, or whether any lab has committed to slowing development. It is therefore best read as a policy and industry argument, not as evidence of a shipped capability or an implemented pause.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** The post follows Anthropic CEO Dario Amodei&\#x27;s earlier call for the AI industry to slow the pace of capability improvements through a three-part plan, with Anthropic saying it would unilaterally commit to the first step, as reported by The Guardian in September 2026. In that framing, &quot;pacing&quot; refers to slowing the rate of capability progress rather than a full pause.

**「Impact」** No operational change follows from the supplied material: it contains no Anthropic commitment, effective date, model version, or scope. Teams planning around model access or release cadence should therefore treat the post as advocacy until a concrete announcement appears.

**「Community discussion」** Commenters were sharply divided on whether a pause is credible or desirable: one dismissed existential-risk framing as implausible science fiction and asked for concrete scenarios, while another opposed any slowdown and wanted non-US labs to accelerate. Others questioned who is actually setting the frontier pace and predicted that competitive pressure will prevent a voluntary pause, with one asking why AI cannot be pursued through international scientific cooperation.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.lesswrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier — LessWrong</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an AI slowdown</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#Anthropic`, `#AI competition`, `#Hacker News debate`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Effective AI Use Requires Ego and Disciplined Disagreement](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** Large language models can sound authoritative and know more facts than any person, so it is tempting to defer to them. Sean Goedecke argues that using them well depends less on intelligence than on ego and the will to keep disagreeing.

**「Solution」** His analogy is the palantir from The Lord of the Rings: a powerful tool that can master a user who cannot resist it. He illustrates the needed ego with logician Graham Priest, who would interrupt talks to ask basic questions because he trusted his own confusion over the speaker&\#x27;s authority. Applied to AI, this means rejecting a thousand-line diff as unnecessarily complex or dismissing most of ten suggestions without fully interpreting them, since models can generate more smart-looking advice than anyone can evaluate. Yet Goedecke does not advocate writing everything by hand: LLM value comes from agency, or delegating broadly, while refusing to blindly accept the result, because models have their own technical values and iterative &quot;improve this&quot; loops can produce unmergeable code. In writing, he runs every post through models, which catch typos, math errors, and weak arguments, but he estimates that 80% of published posts contain a point the models wanted changed and says he often ignores 90% of their advice. His rule of thumb is never to accept more than half an agent&\#x27;s suggestions; exceeding that signals slipping control.

**「Takeaway」** Because the human has skin in the game and must answer to peers, bosses, and users, Goedecke concludes that the AI&\#x27;s satisfaction is irrelevant; only the user&\#x27;s own judgment and accountability matter. AI is a force multiplier only when the user remains the one choosing what to accept.

**Tags**: `#LLM usage`, `#AI-assisted coding`, `#AI-assisted writing`, `#human-AI collaboration`, `#trust calibration`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to require export licenses for large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry and Customs Agency said late Monday that from Dec. 29 exporters will need a license to ship humanoid robots weighing at least 80 kilograms with a battery — or 65 kilograms without one — along with related software and technology, citing national security and concerns the items could serve military as well as civilian uses abroad. Unitree&\#x27;s R1, which the company&\#x27;s website lists at under 30 kilograms including the battery, falls below the threshold, and its stock fell more than 8% in early Tuesday trading amid a broad decline in Chinese markets.

rss · CNBC Finance · Dec 1, 02:56

**「Background」** The licensing rule follows September measures that restrict travel for people who violate China&\#x27;s tech export controls, part of Beijing&\#x27;s effort to keep advanced robotics from going overseas while it also regulates a domestic industry that officials said a year ago had more than 150 companies.

**「Who is affected」** Makers of humanoid robots at or above the weight thresholds must now obtain licenses before exporting, which could delay deliveries to foreign buyers such as U.S. robotics companies and university research labs that depend on China&\#x27;s robotics supply chain, according to Ars Technica.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and ... - CNBC</a></li>
<li><a href="https://www.straitstimes.com/asia/east-asia/china-curbs-humanoid-robot-exports-over-security-concerns">China curbs humanoid robot exports over security concerns</a></li>
<li><a href="https://arstechnica.com/gadgets/2026/11/chinas-new-export-rules-may-block-us-access-to-robotics-hardware/">China ’s new export rules may block US access to robotics hardware</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#humanoid robotics`, `#China policy`, `#technology regulation`, `#robotics industry`

---