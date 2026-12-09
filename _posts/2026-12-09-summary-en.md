---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 17 items, 9 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 adds models, hardware support, and Python 3.14](#item-tech-news-1) ⭐️ 7.0/10
2. [Google&\#x27;s Anneal offers Lean 4 formal verification for Rust](#item-tech-news-2) ⭐️ 7.0/10
3. [A LessWrong Reflection on Knuth’s Claude Programming Lecture](#item-tech-news-3) ⭐️ 7.0/10
4. [Niantic Spatial publishes Vega city-scale 3D reconstruction blog post](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenRouter&\#x27;s State of AI 2026 Maps Token Growth, Model Switching](#item-tech-news-5) ⭐️ 7.0/10
6. [Google releases Nano Banana 3 image model](#item-tech-news-6) ⭐️ 7.0/10
7. [dbshare.town publishes SQLite databases via AT Protocol PDS and Spaces](#item-tech-news-7) ⭐️ 7.0/10
8. [Earshot runs Cohere speech-to-text locally in a browser](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [CSIS: China outspent U.S. on industrial policy more than fivefold, 2019-2024](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 adds models, hardware support, and Python 3.14](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 7.0/10

vLLM v0.35.0 is out, with 1,709 commits from 571 contributors and broad additions to model and hardware support. The release adds Kimi K3.1 Pro on NVIDIA Blackwell and AMD MI355X, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2 Small and Mini, NVIDIA Nemotron Shortcut and Nemotron Labs Diffusion 3B/8B, plus other models and speculative-decoding and multimodal paths. All release Docker images move to Python 3.14 by default; the default CUDA build moves to CUDA 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels move to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. The release notes report decode and prefill gains, including +27.0% end-to-end throughput for GLM-5.3-Flash on GB300 with latency\_specialized enabled by default and a 2.16x faster DeepSeek-V4.1-Flash TP8 decode step at concurrency 1 on 8x MI300X, but these are vendor-reported figures.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source engine for serving and optimizing large-language-model inference, and its releases bundle model integrations, hardware backends, and runtime kernels into a single compatibility surface. Because users deploy it through versioned Python wheels and Docker images tied to specific CUDA or ROCm stacks, changes to those defaults and to supported models can affect existing deployments.

**「Impact」** Teams serving Mamba1, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, or JinaEmbeddingsV5Model must pin an earlier vLLM release or migrate, because v0.35.0 removes those models and kernels; users of the lm-format-enforcer structured-output backend face the same choice after its removal. Embedding and lm\_head LoRA is now opt-in, and the legacy grpc\_server, api\_server, and run\_batch entry points plus the TorchAO quantization backend are deprecated for removal in v0.37.0, so deployment configurations and dependencies should be checked before upgrading.

**Tags**: `#vLLM`, `#LLM inference`, `#open source`, `#model support`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Google&\#x27;s Anneal offers Lean 4 formal verification for Rust](https://github.com/google/anneal) ⭐️ 7.0/10

Anneal is an alpha-stage Google project for formally verifying Rust programs in Lean 4. Its current alpha keeps specifications out-of-line in Lean modules, and the Rust-syntax lowering tool under tools/anneal-spec/ is untrusted; first-class inline Rust specification syntax remains roadmap work. That makes the project an experimental option for Rust developers and formal-methods researchers, not a finished inline-specification system.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Rust&\#x27;s compiler establishes memory safety for safe Rust, but it does not by itself prove that unsafe blocks are free of undefined behavior or that code satisfies explicit contracts. Anneal is an experimental formal verifier aimed at that gap, using Lean 4, a proof assistant, to machine-check the required proofs.

**「Impact」** For early adopters, proof obligations must be written and maintained in separate Lean modules rather than alongside the Rust code. Because the Rust-syntax lowering tool is untrusted, teams cannot treat that step as a verified bridge from source syntax to the Lean model; the alpha is suited to experimentation rather than a turnkey verification pipeline.

**「Community Discussion」** Animats flagged that the alpha has no visible definition of the inline specification language and asked what programmers must actually write—entry and exit conditions, loop invariants, and struct invariants. gr\_norm asked for a comparison with Aeneas, while brandonpelfrey questioned why Lean is the right target rather than a specialized formalism such as Bitwuzla; these are open design questions in the thread, not resolved conclusions.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google / anneal : Formal verification for Rust programs in...</a></li>
<li><a href="https://leanproofs.com/">Lean 4 Proof Assistant: Online Playground, Tutorial... | LeanProofs</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Rust`, `#Lean 4`, `#program verification`, `#open source`

---

<a id="item-tech-news-3"></a>
### [A LessWrong Reflection on Knuth’s Claude Programming Lecture](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 7.0/10

A LessWrong essay reflects on Donald Knuth’s lecture “Claude and The Art of Computer Programming,” framing it around questions about AI’s role in programming and human intellectual work. The supplied material does not include the lecture text or specific technical claims, so the post’s concrete arguments cannot be verified from this item alone.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**「Background」** Donald Knuth, author of The Art of Computer Programming, gives an annual Christmas lecture at Stanford; the lecture discussed in the post was titled “Claude and The Art of Computer Programming” \(\[tool-1-2\]\). A Russian-language account of that lecture says Knuth discussed a rise in the number of error reports for his books \(\[tool-1-3\]\).

**「Community Discussion」** Commenters largely engaged with the essay’s framing rather than a technical proposal: one praised its prose, while another drew on the idea that senior experts increasingly coordinate rather than directly produce and argued that leadership with integrity will matter after AI. Others speculated about an “end of human programming” and whether AI could be tuned to solve problems without catastrophic risk, and one compared Knuth and The Art of Computer Programming to older artistic masters encountering new movements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">Donald Knuth , Near The End — LessWrong</a></li>
<li><a href="https://dzen.ru/a/axgwG-5jagClXuvp">Дональд Кнут поставил приём поправок к книгам на паузу | Дзен</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLMs`, `#programming`, `#Donald Knuth`, `#philosophy of computing`

---

<a id="item-tech-news-4"></a>
### [Niantic Spatial publishes Vega city-scale 3D reconstruction blog post](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial has published a blog post introducing Vega, a city-scale 3D reconstruction effort. The supplied material describes a seamless reconstruction of San Francisco and discussion of robotics, real-time mapping, and data-use concerns, but does not include release date, pricing, availability, accuracy figures, or independent verification. Because the source is a company blog post, Vega&\#x27;s capabilities should be treated as vendor claims rather than confirmed shipped features.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**「Background」** Niantic Spatial is a San Francisco-based spatial-computing company. Its Vega page claims that the system reconstructs cities with street-level detail more than 500× faster and that a 15-billion-Gaussian splat of San Francisco was built in a weekend, providing the scale context for the demo.

**「Impact」** Robotics and mapping developers considering Vega would need to plan around remapping latency and shared-update workflows, which commenters identified as unresolved for spaces that change over time.

**「Community discussion」** Commenters treated the seamless San Francisco reconstruction as the standout demo and focused on whether it could extend to indoor robot training and real-time updates when a space changes, including how long remapping would take and whether robots could update a shared repository. Data-use concerns also surfaced, with one commenter asserting that players of Niantic&\#x27;s games unknowingly contributed to AI models for military purposes; that claim is not substantiated in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**Tags**: `#geospatial AI`, `#3D reconstruction`, `#robotics`, `#data privacy`

---

<a id="item-tech-news-5"></a>
### [OpenRouter&\#x27;s State of AI 2026 Maps Token Growth, Model Switching](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter published its State of AI 2026 report, a vendor-side view of token-volume and model-adoption trends across its routing platform. The report says 57% of enterprises used more tokens in November than June, while nearly a third saw spending fall, and that switching between models is accelerating. Commenters cautioned that OpenRouter is a narrow slice of the market: one cited roughly 250 trillion tokens per week at peak on OpenRouter versus about 490 trillion tokens per day market-wide, with most traffic still flowing through Anthropic and OpenAI. Those outside figures are community-supplied context, not independent verification of the report.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter is an API gateway that routes requests to models from many different providers and publishes aggregate usage statistics drawn from its own traffic. Its State of AI report is therefore built on platform telemetry — token volumes, model shares, and spending across requests routed through OpenRouter — rather than on a market-wide census, so the figures describe one intermediary&\#x27;s slice of usage rather than the whole AI market.

**「Impact」** Commenters citing the report note that 57% of enterprises used more tokens in November than in June while nearly a third saw spending fall, so teams planning AI budgets should track cost per completed task rather than raw token volume. The same discussion reports that model switching is accelerating, which lowers lock-in but means evaluation and pricing checks need to be rerun as workloads move between providers.

**「Community Discussion」** Commenters pushed back on extrapolating from the report, arguing that OpenRouter&\#x27;s roughly 250 trillion tokens per week at peak is dwarfed by an estimated 490 trillion tokens per day across the broader market and that Anthropic and OpenAI still carry most traffic. Others attributed part of the large open-model token counts to verbose Chinese models and repeated tool calls, while another commenter said rising token volume with flat or falling spend matches other closed-model trackers.

**Tags**: `#AI industry`, `#token usage`, `#model adoption`, `#enterprise AI`, `#OpenRouter`

---

<a id="item-tech-news-6"></a>
### [Google releases Nano Banana 3 image model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google has released Nano Banana 3, a new Gemini image-generation model, according to the post title; the supplied item does not include the article body, so technical details, rollout scope, and availability are unconfirmed. On Hacker News, commenters reported better diagram generation—one said a zipper-merge diagram finally made sense—and built head-to-head tests against Nano Banana 2.1. A Google employee also demonstrated transparent-image and parallax-scrolling web demos, while others said the model still fails a sailing-knot test and retains earlier quirks.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Prior Nano Banana models」** Nano Banana is Google&\#x27;s name for its Gemini image-generation line, and commenters benchmarked the new release against the earlier Nano Banana 2.1. Google&\#x27;s documentation separately lists Gemini 3 Pro Image \(Nano Banana Pro\) as a reasoning model for complex, multi-turn image generation and editing, the same capability area Nano Banana 3 addresses with transparent backgrounds, consistent characters, and durable multi-turn edits.

**「Impact」** Developers and designers can generate transparent-background images and editable SVG layers through the Nano Banana 3 API on fal, with output up to 8K, allowing assets to be edited layer by layer or placed directly into web layouts rather than treated only as flat renders. The model also supports multi-turn edits, but a commenter&\#x27;s sailing-knot test still produced incorrect results, so teams should verify complex spatial or instructional diagrams before shipping them.

**「Community discussion」** Commenters were split between enthusiasm and limits: one reported that Nano Banana 3 produced a coherent zipper-merge diagram where earlier models generated crashes, and another built a head-to-head app comparing it with Nano Banana 2.1 while noting similar quirks. A separate tester said it still failed to render common sailing knots, and one commenter preferred code, SVG, or Blender-based generation for reproducibility.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3 - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-pro-image">Gemini 3 Pro Image ( Nano Banana Pro) - docs.cloud. google .com</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3</a></li>
<li><a href="https://fal.ai/models/google/nano-banana-3">Nano Banana 3 (Text to Image ) API on fal</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#image generation`, `#Google Gemini`, `#AI model release`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [dbshare.town publishes SQLite databases via AT Protocol PDS and Spaces](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

dbshare.town, a new platform by Alex Garcia, lets users publish SQLite database files to their own AT Protocol personal data server \(PDS\): public databases are stored in the user&\#x27;s repository, while private ones use the Spaces mechanism that entered public beta on December 1. The public file URL is stable, built from the user&\#x27;s DID and a content hash \(?did=...&amp;cid=...\), and Bluesky&\#x27;s PDS returns open CORS headers, so browser tools such as Datasette Lite can load a database directly from the host. Signing in requests OAuth scopes for repo:town.dbshare.database, blob:application/x-sqlite3, and space:town.dbshare.vault with read, write, create, delete, and manage permissions. Simon Willison demonstrates the workflow with a NYC squirrel census database but does not benchmark or otherwise evaluate the service.

rss · Simon Willison · Dec 9, 04:01

**「Context」** AT Protocol&\#x27;s Personal Data Server is not limited to posts: a user&\#x27;s repository holds typed records and uploaded blobs, which is what allows a client-side tool such as Datasette Lite to fetch a remote SQLite file directly over CORS-enabled endpoints. The piece that makes private sharing possible is Spaces, a permissioned namespace inside a PDS that entered public beta on December 1, 2026, roughly a week before this write-up, and that apps request scoped read, write and manage access to — here, over a space named town.dbshare.vault.

**「Impact」** Because files live on each user&\#x27;s PDS rather than on dbshare.town&\#x27;s servers, content moderation and DMCA takedown responsibility falls to the user&\#x27;s PDS provider, which Willison argues makes small file-sharing and aggregation apps feasible without engaging a lawyer first. Users who want private databases depend on Spaces, still in public beta, and must grant the app read, write, create, delete, and manage access to the town.dbshare.vault space.

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#decentralized data sharing`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [Earshot runs Cohere speech-to-text locally in a browser](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams ported Cohere&\#x27;s Transcribe 2 Nano speech-to-text model to ONNX and 4-bit quantized it to about 290 MB, down from 933 MB, making it small enough to run in a browser. A Hugging Face Spaces demo, Earshot, loaded and produced real-time transcription in Mobile Safari on Simon Willison&\#x27;s iPhone. The demonstration shows on-device browser transcription without sending audio to a server, but no accuracy, latency, battery, or broader device-compatibility results were published.

rss · Simon Willison · Dec 8, 22:38

**「Background」** Cohere Transcribe 2 Nano is an open-weight 450M-parameter speech-recognition model covering 14 languages, with word-level timestamps and spoken-language detection. The version Willison tested ran locally on a Mac but was 933 MB, leaving it too large to comfortably fit a browser WebAssembly deployment until a quantized ONNX port was made.

**「Impact」** Developers can use the ONNX q4 model and demo as a starting point for browser-based transcription that keeps audio local; users should expect an approximately 290 MB model download, and the lack of published benchmarks means accuracy and latency on other phones remain unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano">CohereLabs/ cohere - transcribe - 2 .0- nano · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#on-device speech recognition`, `#WebAssembly`, `#model quantization`, `#ONNX`, `#browser ML`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CSIS: China outspent U.S. on industrial policy more than fivefold, 2019-2024](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

China spent more than $5 trillion on industrial policy from 2019 to 2024, more than five times the $989.6 billion spent by the U.S., according to a Center for Strategic and International Studies report.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** Industrial policy means government subsidies, below-market credit and other incentives for strategic industries; the report compares such spending as Washington restricts advanced chip exports to China and funds domestic semiconductor production.

**「Impact」** German companies are increasingly seeking technology partnerships with Chinese firms to access China&\#x27;s university research ecosystem, according to the German Chamber of Commerce in China.

**Tags**: `#US-China tech competition`, `#industrial policy`, `#semiconductors`, `#AI infrastructure`, `#patent licensing`

---