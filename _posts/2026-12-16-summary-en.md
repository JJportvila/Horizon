---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 17 items, 7 important content pieces were selected

---

**Technology News**
1. [Researcher releases iOS zero-day after no response from Apple](#item-tech-news-1) ⭐️ 8.0/10
2. [Rtings Finds LG TV Firmware Referencing Its Tests](#item-tech-news-2) ⭐️ 7.0/10
3. [Krebs on Security: AI attack tools exploit unpatched tech debt](#item-tech-news-3) ⭐️ 7.0/10
4. [Google announces Gemini Decision 2 decision model](#item-tech-news-4) ⭐️ 7.0/10
5. [comma.ai Releases OpenPilot 1.0, Its Open-Source Driver-Assistance System](#item-tech-news-5) ⭐️ 7.0/10
6. [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Scaling Kimi K3.1 Pro on AMD MI355X with vLLM Disaggregated Inference](#item-tech-blog-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A security researcher has publicly released an iOS zero-day after, by their account, Apple did not respond to the report. The researcher, posting as lostfnm, said they did not send follow-up messages and argued that Apple has had enough time to allocate more resources to its bug bounty program. Commenters described the issue as potentially allowing apps to access data from other apps, including default apps such as Photos and Files, without permissions or entitlements, and said Lockdown Mode or disabling Siri and Shortcuts may not help; these impact details come from community discussion rather than an independently verified advisory.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** iOS normally isolates each app in a sandbox, so one app cannot read another&\#x27;s files without user-granted permissions or entitlements. The released code, dubbed hotd0g, is described as a sandbox escape affecting iOS 15.0 through the iOS 27.3 release candidate, and the researcher posted a write-up and working code on GitHub after a report to Apple stalled.

**「Impact」** Because the reported flaw lets a malicious iPhone or iPad app read and modify other apps&\#x27; private data without any permission or entitlement, the affected developers are those whose apps depend on the sandbox alone to protect stored files. Participants in the accompanying Hacker News thread suggested mitigations such as encrypting user data and validating resources before reading them, while noting that App Store review might not catch a malicious app that exploits the flaw.

**「Community discussion」** Commenters debated responsible disclosure and Apple&\#x27;s bug-bounty responsiveness, with the researcher arguing that follow-up is not their obligation and that Apple has the resources to keep its program moving, while others called for Apple to award the bounty and apologize. Discussion also focused on the reported cross-app data exposure and whether App Store review would catch a malicious update, though the technical claims were not independently confirmed in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple Hasn&#x27;t Fixed</a></li>
<li><a href="https://www.privacyaffairs.com/hotd0g-ios-zero-day/">Hotd0g iOS Zero-Day: An App Can Read Other Apps&#x27; Files</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://pmblive.net/TZ/technology/c8c88a88acc07a15">Hotd 0 g lets malicious iPhone apps break out of Apple&#x27;s sandbox</a></li>
<li><a href="https://news.ycombinator.com/item?id=50906571">Researcher releases iOS zero - day after no response... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-day`, `#vulnerability disclosure`, `#Apple`, `#app sandbox`

---

<a id="item-tech-news-2"></a>
### [Rtings Finds LG TV Firmware Referencing Its Tests](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

An update quoted in the Hacker News discussion says Rtings found TV firmware that references its name and appears to tailor behavior to its tests, and that LG has responded. According to that update, LG issued firmware version 43.22.38 on December 1; Rtings tested it and said it appears to fix judder with real-world content and that the judder function no longer references Rtings. The update adds that SDR brightness and white-balance functions still reference Rtings, and that Rtings will retest judder on the affected TVs and update its reviews.

hackernews · zdw · Dec 16, 00:26 · [Discussion](https://news.ycombinator.com/item?id=50912948)

**「Background」** RTINGS evaluates TVs on measured behavior including judder handling and white balance, and its published settings pages record the firmware version used for testing. According to the LG statement quoted in the discussion, firmware version 43.22.38, released December 1, fixed judder and removed the RTINGS reference from the judder function, while the SDR brightness and white-balance functions still referenced RTINGS.

**「Impact」** Rtings&\#x27; planned retest means buyers relying on its judder scores for these TVs may see those reviews revised, and the remaining Rtings references in SDR brightness and white-balance functions show that the reported references have not all been removed from the firmware.

**「Community Discussion」** Commenters debated whether the issue is benchmark cheating or flawed benchmarks: one argued that the judder test demands implausible detection and reprocessing of upscaled 480p content, while another said the tests reward behavior that makes a TV worse. Others asked whether such test-specific tailoring could constitute fraud and how common hidden metric gaming is.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rtings.com/tv/reviews/lg/b5-oled/settings">LG B5 OLED Calibration Settings - RTINGS .com</a></li>
<li><a href="https://dtf.ru/hard/5475679-lg-samsung-tcl-i-hisense-kak-proizvoditeli-televizorov-obmanivayut-testy">LG , Samsung, TCL и Hisense под подозрением: RTINGS выяснила...</a></li>

</ul>
</details>

**Tags**: `#benchmark-gaming`, `#tv-firmware`, `#consumer-hardware`, `#review-integrity`, `#lg`

---

<a id="item-tech-news-3"></a>
### [Krebs on Security: AI attack tools exploit unpatched tech debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

A Krebs on Security analysis argues that automated AI attack tools are exploiting long-standing unpatched technical debt faster than manual defensive responses can keep pace. The piece is analysis and commentary rather than a disclosed vulnerability, new tool, or measurable research finding. It focuses on the asymmetry between automated offense and largely manual incident response.

hackernews · notfried · Dec 16, 03:26 · [Discussion](https://news.ycombinator.com/item?id=50914441)

**「Background」** The article frames “tech debt” as the accumulated unpatched systems and legacy exposures that autonomous attack platforms are built to exploit. It follows earlier reporting on ARTEX: according to linked coverage, Infrawatch reported on December 11 that a Chinese-speaking threat actor used the platform to plant web shells on 81 U.S. government servers in under 13 hours by exploiting CVE-2026-142748, a vulnerability Microsoft had patched 24 hours earlier.

**「Community discussion」** Commenters debated whether reducing internet exposure—air-gapping sensitive systems, moving on-premises, or limiting cloud and IoT dependence—is the only viable long-term defense. One practitioner reported spending substantial time firefighting such incidents, while another argued that closed-source frontier security models limit automated defensive tooling and that attack volume is easier to measure than tech-debt reduction.

<details><summary>References</summary>
<ul>
<li><a href="https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>
<li><a href="https://www.explainx.ai/blog/krebs-ai-attack-tools-margin-calls-tech-debt-artex-hunt-12000-hosts-december-2026">ARTEX and Tech Debt: 12,000 Attack Hosts, 81 Gov Servers ...</a></li>
<li><a href="https://www.computer-center.com/ai-attack-tools-are-making-margin-calls-on-tech-debt/">AI Attack Tools are Making Margin Calls on Tech Debt</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#artificial intelligence`, `#technical debt`, `#vulnerability research`, `#automated attacks`

---

<a id="item-tech-news-4"></a>
### [Google announces Gemini Decision 2 decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

Google has announced Gemini Decision 2, a Gemini model positioned for decision-making workloads; the supplied source consists of a link to an Artificial Analysis evaluation page rather than detailed specifications, so pricing, availability, and vendor-reported benchmark figures are not established here. Early Hacker News user reports describe mixed results in practice: one commenter testing it live said it was only marginally more accurate than a competing model they call Jev, which they reported as 3.3× faster and 60% cheaper, while another reported roughly 93% accuracy on a coin type-and-year extraction task at about twice the cost of gemini-2.5-flash-lite. These are individual user measurements on personal tasks, not standardized benchmarks or vendor claims.

hackernews · ravenical · Dec 15, 22:07 · [Discussion](https://news.ycombinator.com/item?id=50911482)

**「Background」** Gemini Decision 2 is the successor to Gemini Decision 1, the model Google offers through its Decisions API, according to third-party model listings \(OpenRouter\). The Decision line is therefore a distinct, decision-focused model rather than a general-purpose Gemini release, which is why community comparisons center on accuracy, latency, and cost for constrained choice tasks.

**「Migration check」** Teams evaluating Gemini Decision 2 for the Decisions API can treat it as a faster replacement for Decision 1, but should benchmark it on their own tasks before migrating. Google says it improves multimodal and long-context accuracy; a third-party guide lists 120–170 ms responses, 256K context, and $0.10 per 1M input tokens with no output charge, while one community tester reported only marginally better accuracy than a rival that was 3.3× faster and 60% cheaper.

**「Community discussion」** Commenters focused on whether decision models justify their cost and latency, with one arguing that users must look for &quot;decision-model-shaped problems&quot; and expressing hope that Google&\#x27;s focus on model fundamentals avoids the heavy benchmaxxing they attribute to a rival model. Others reported positive experience on narrow tasks such as Latin grammatical-case disambiguation and coin identification, while framing Google&\#x27;s long-accumulated training data as its main differentiator.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/google/gemini-decision-2">Gemini Decision 2 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model - The Keyword</a></li>
<li><a href="https://agentpedia.codes/blog/gemini-decision-2-guide">Gemini Decision 2: Google&#x27;s Fast Multimodal Decision Model ...</a></li>

</ul>
</details>

**Tags**: `#Gemini Decision 2`, `#Google AI`, `#model benchmarking`, `#inference latency`, `#Hacker News discussion`

---

<a id="item-tech-news-5"></a>
### [comma.ai Releases OpenPilot 1.0, Its Open-Source Driver-Assistance System](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

comma.ai has published OpenPilot 1.0, a milestone release of its open-source driver-assistance system that drivers run on supported cars for features such as lane-keeping and adaptive cruise control. The release announcement itself was not included in the material reviewed, so the specific technical changes in 1.0 could not be verified here. The discussion that followed instead weighed the system&\#x27;s practical value against its data scale and safety record: users reported multi-year satisfaction, while others questioned whether the training corpus is large enough for rare edge cases and raised concerns about past incidents.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「Background」** OpenPilot is comma.ai&\#x27;s open-source driver-assistance system. According to comma.ai&\#x27;s release notes, openpilot 1.0 is the culmination of a 10-year project to bring full end-to-end driving to openpilot, while its vision-based driver monitoring now keeps sleep detection active even when openpilot is disengaged.

**「Safety and regulatory exposure」** OpenPilot 1.0 users face increased safety scrutiny: NHTSA&\#x27;s Office of Defects Investigation opened a preliminary investigation in September 2026 into crashes involving comma.ai devices, with three fatalities and 11 injuries reported. Drivers should treat the release as a supervised driver-assistance system and verify that their vehicle and comma hardware are supported before relying on it.

**「Community Discussion」** Commenters with hands-on experience were largely positive: one called a comma unit &quot;the single-best quality-of-life improvement&quot; they have had, after finding their car&\#x27;s built-in lane-keeping unpleasant and its adaptive cruise control requiring a button press to resume from a stop, and another reported about six years of use across three hardware versions while saying they would only buy a supported car. Skeptics focused elsewhere: one argued that 10 million minutes of human driving is too little to cover the edge cases on which end-to-end systems fail, another said they were &quot;much more worried about their safety record&quot; and cited an NHTSA document in claiming at least two crashes and three fatalities, and a third proposed shipping the system as a coaching aid for learner drivers rather than as a system to let drive autonomously.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li><a href="https://github.com/commaai/openpilot">GitHub - commaai/ openpilot : openpilot is an operating system for...</a></li>
<li>Comma.ai under investigation by the NHTSA after multiple deaths - Reddit</li>
<li>[PDF] Crashes involving comma.ai driving automation products - ODI RESUME</li>
<li>NHTSA NEWS—ODI INVESTIGATION—NHTSA... - VitalLaw.com</li>

</ul>
</details>

**Tags**: `#open-source software`, `#autonomous driving`, `#driver assistance`, `#software release`, `#AI training`

---

<a id="item-tech-news-6"></a>
### [Fly Sprites 2.0 powers sandboxed code execution for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Fly.io released Sprites 2.0, and Simon Willison published a demo of datasette-agent-sandbox-sprites, a new plugin that gives Datasette Agent a sandboxed code execution backend. The plugin is the first backend for his planned datasette-agent-sandbox abstraction and targets tasks that SQL alone cannot handle, such as importing arbitrary data and running data cleanup operations. The post presents a video demo rather than independently benchmarked results, and Willison notes that while Fly.io has sponsored his work in the past, this video was not compensated.

rss · Simon Willison · Dec 15, 23:54

**「Background」** Fly.io describes Sprites as hardware-isolated Linux microVMs for AI agents and untrusted code, and Sprites 2.0 reached general availability on December 15. The demo uses those VMs through datasette-agent-sandbox-sprites, the first backend for a planned datasette-agent-sandbox layer that lets the Datasette Agent plugin run data-import and cleanup tasks that cannot be expressed in SQL alone.

**「Impact」** Users who install datasette-agent-sandbox-sprites can give Datasette Agent sessions sandboxed code execution backed by Fly&\#x27;s Sprites 2 API; the package also installs datasette-agent-sandbox, which supplies 12 sandbox tools, approval dialogs and Datasette integration. Because the plugin is at version 0.1a0 and is the first backend for the planned sandbox abstraction, adopters should expect an early-stage integration with only the Sprites backend available.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.fly.io/sprites">Sprites Overview - Fly.io</a></li>
<li><a href="https://datasette.io/videos/day-15-fly-sprites">Using Fly Sprites as a sandboxed code execution environment ...</a></li>
<li><a href="https://github.com/datasette/datasette-agent-sandbox-sprites">datasette-agent-sandbox-sprites - GitHub</a></li>
<li><a href="https://simonwillison.net/2026/Dec/15/datasette-agent-sandbox-sprites/">Release: datasette-agent-sandbox-sprites 0.1a0</a></li>

</ul>
</details>

**Tags**: `#sandboxed execution`, `#AI agents`, `#Datasette`, `#Fly Sprites`, `#plugins`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Scaling Kimi K3.1 Pro on AMD MI355X with vLLM Disaggregated Inference](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Serving a 2.8T-parameter, 1M-context hybrid MoE like Kimi K3.1 Pro for multi-turn agentic workloads is a TCO problem: coding agents replay 100K+ token histories while expecting fast streaming, and cost hinges on usable tokens per GPU-hour. On a single 8-GPU MI355X node, prefill and decode share one parallelism layout and HBM pool, stranding compute at low concurrency and exhausting KV capacity under heavy multi-turn load.

**「Solution」** The AMD/vLLM team moves to multi-node disaggregated inference \(DI\), reporting +21.9% to +48.4% per-GPU throughput and tokens/$ over single-node across overlapping interactivity points at InferenceX reference pricing \($1.50/GPU-hr\), reaching 63.1M tok/$ at 2P3D c264 and 335.3 tok/s/user at 1P1D c8. Prefill nodes run TP8/DCP8 with EP8 MegaMoE, while decode splits into replicated low-ITL mode \(DCP1, draft K=7\), bridged by a same-rail MoRI-IO handoff that cut decode ITL from 3.20 to 2.93 ms in an isolated A/B, or sequence-sharded DCP8 \(K=4\) for throughput. Pooling ~1.8 TB of host DRAM per node \(~9 TB in 2P3D\) via MoRI-UMBP supplies 62.2% of queried prefill tokens, aided by Shortest-Prefill-First admission \(−66.6% post-restore wait\) and load-aware routing \(−11.7% P90 TTFT\). Removing TP collectives around EP8 shared/latent branches plus Large-M 4-bit MXFP4 flipped an 11% prefill regression into −14.7% median 128K wall time, and HBM reclamation preserved 44.73 GiB \(P\) and 72.60 GiB \(D\) KV/GPU. AgentX sweeps used calibrated synthetic acceptance curves, with real-weight GSM8K scoring 97.88%–98.33% strict match across all five recipes.

**「Takeaway」** The authors argue that deep multi-node tokens/$ gains come less from any single kernel than from co-designing phase-specific parallelism and P:D ratios, collective removal with HBM capacity recovery, and replacing GPU recomputation with host-memory reuse and scheduling—though the vendor-authored TCO figures rest on reference pricing and largely synthetic agent workloads.

**Tags**: `#disaggregated inference`, `#vLLM`, `#MoE optimization`, `#KV cache offload`, `#AMD MI355X`

---