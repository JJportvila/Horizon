---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 20 items, 12 important content pieces were selected

---

**Technology News**
1. [Chrome Plans to Stop Trusting ECDSA P-256 CA Keys in 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax-M4: Open-Weight Multimodal MoE, Vendor-Claimed 3× Huawei Throughput](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B Open-Weight Model Tested for Local Inference](#item-tech-news-3) ⭐️ 8.0/10
4. [SemiAnalysis Reports Trainium3 Tops GB300 in Performance per Dollar](#item-tech-news-4) ⭐️ 8.0/10
5. [Engineer Says New Models Cut His 89-Step AI Pipeline to 15](#item-tech-news-5) ⭐️ 7.0/10
6. [Raschka examines open-weight vs closed frontier model gap](#item-tech-news-6) ⭐️ 7.0/10
7. [Unmodified 748B DeepSeek-v4.1-Flash Runs on One RTX 4090 via RAM Offload](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare targets full post-quantum migration by 2027](#item-tech-news-8) ⭐️ 7.0/10
9. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM&\#x27;s Day-0 Qwen4-35B-A3B Serving and Zero-Mismatch RL](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Relies on Human-Like Proofs, Not Brute Force](#item-tech-blog-2) ⭐️ 6.0/10

**Financial News**
1. [Trump Media Borrows $450 Million From Coinbase and Blockchain.com Affiliates](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome Plans to Stop Trusting ECDSA P-256 CA Keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

According to a passage quoted in the discussion, Chrome intends to stop trusting certification authority \(CA\) keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027. The quoted plan is an announced trust-policy change taking effect in 2027, not a shipped Chrome behavior, and the supplied material does not detail which certificate chains or sites would be affected. The Google security post is framed around HTTPS connection safety, and the thread also discusses post-quantum hybrid key exchange.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is a widely used elliptic-curve signature algorithm in TLS certificates. Because a certification authority&\#x27;s key signs the certificates beneath it, a browser&\#x27;s trust decision applies to any certificate chain that relies on that CA key, not only to the end site&\#x27;s leaf certificate; reporting on the plan notes that this chain position is the trigger. Chrome has said it has worked on post-quantum cryptography across the web for over a decade and is accelerating that shift, which is the context for re-examining CA key algorithms.

**「Migration burden for CA-dependent operators」** Certificate authorities and site operators whose chains depend on ECDSA P-256 CA keys face a planning task: reissue certificates or move to another CA key type ahead of the March 15, 2027 cutoff quoted from the post in the thread. That is an inventory-and-migration exercise, not evidence that the curve is cryptographically broken — the &quot;P-256 was broken&quot; claim in the discussion traces to an unattributed blog update, and the post body was not available to confirm scope \(CA keys versus leaf certificates\). On the key-exchange side, RFC 10024 already standardizes three TLS 1.3 hybrid mechanisms — X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024 — so operators can begin hybrid handshake testing independently of the trust-store change.

**「Community Discussion」** Commenters debated whether the planned CA trust change implies that ECDSA P-256 is cryptographically broken; one cited an unverified Bruce Schneier update claiming P-256 was broken, while others asked why browsers are converging on the X25519MLKEM768 hybrid rather than a P-384/ML-KEM-1024 option. A commenter also linked Firefox&\#x27;s post on the post-quantum transition for comparison.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://www.rfc-editor.org/info/rfc10024/">RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key ...</a></li>

</ul>
</details>

**Tags**: `#HTTPS/TLS`, `#Chrome security`, `#post-quantum cryptography`, `#ECDSA P-256`, `#CA trust policy`

---

<a id="item-tech-news-2"></a>
### [MiniMax-M4: Open-Weight Multimodal MoE, Vendor-Claimed 3× Huawei Throughput](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model, according to its GitHub repository. A linked MiniMax blog post claims that M4 on Huawei&\#x27;s 950DT, at an output speed of 100 tokens per second, delivers 3× the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300, even though the 950DT has 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. Those serving-efficiency numbers are vendor claims and have not been independently verified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax&\#x27;s M4 technical report describes an open-weight, natively multimodal mixture-of-experts model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window \(tool-2-2\). In an MoE design, only a routed subset of parameters is active for each token, so serving throughput depends on routing and hardware utilization rather than raw parameter count alone. MiniMax&\#x27;s blog separately states that its Huawei 950DT throughput comparison uses SemiAnalysis data for the Kimi K3.1 baseline \(tool-2-1\).

**「Impact」** For developers evaluating self-hosting, the practical case for M4 depends on reproducing the 3× figure: it is tied to Huawei 950DT hardware and a fixed 100 TPS output speed, so teams using Nvidia GPUs or different workloads cannot assume the same efficiency without independent serving tests.

**「Community discussion」** Commenters expressed surprise at the claimed Huawei cost efficiency, with one calling it &quot;insane,&quot; while another cautioned that MiniMax&\#x27;s M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world use. A separate commenter reported a quick pelican test through OpenRouter where outputs were &quot;pretty good,&quot; while noting reasoning-token use varied by level.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#mixture-of-experts`, `#multimodal`, `#model serving efficiency`, `#AI hardware`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B Open-Weight Model Tested for Local Inference](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen has published Qwen4-35B-A3B, a 35B open-weight model that community testers are running locally, and Unsloth has posted GGUF quantized weights with quantization-analysis charts. In community tests, an RTX 6000 96GB reached 438 tokens/s with NVFP4 and DFlash2 at 1M context, or 359 tokens/s with FP8 and DFlash2, with NVFP4 accuracy loss reported as within measurement error. On Artificial Analysis&\#x27; Intelligence Index v5.0.2, the model scores 25, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28. Testers describe coding as decent and image-to-HTML generation as impressive for a local model, but prompt adherence for complex tasks and tool use as weaker than Qwen-3.8-Flash-Next.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** The release is part of the Qwen4 line and is being compared with earlier Qwen3.8 models, including Qwen3.8-Flash-Next and Qwen3.8-27B. Commenters use Artificial Analysis Intelligence Index v5.0.2 as the reference scale; they report Qwen4-35B-A3B at 25, Qwen3.8-Flash-Next at 28, and Mistral Large 4 at 26.

**「Impact」** The Unsloth GGUF releases give local users a way to trade quantization level against memory and speed, and the reported throughput shows a single 96GB GPU can serve the model at long context. However, testers&\#x27; reports of weak tool use and lower prompt adherence than Qwen-3.8-Flash-Next suggest it is a less reliable default for agentic or complex instruction-following workloads.

**「Community discussion」** Commenters split on how competitive the model is: one tester called its coding performance &quot;really competitive with frontier coding models,&quot; while another said it is not close to Qwen-3.8-Flash-Next on prompt adherence for complex tasks. Testers also reported impressive image-to-HTML generation but weak tool use, and benchmark watchers noted its Artificial Analysis score sits below both Mistral Large 4 and Qwen3.8-Flash-Next.

**Tags**: `#Qwen`, `#open-weight LLM`, `#local inference`, `#benchmarks`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis Reports Trainium3 Tops GB300 in Performance per Dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 is now on InferenceX and shows better performance per dollar than GB300, with its microbenchmarks validating Annapurna&\#x27;s ML-first chip design. Amazon CEO Andy Jassy said on the Q3 2026 earnings call that Trainium3 will be sold externally in 2027, and Annapurna was moved in December 2025 into a separate organization under Peter DeSantis that reports directly to Jassy rather than the AWS CEO. SemiAnalysis also described Trainium3SR, an SRAM-based low-latency decode chip, while the external merchant-silicon push remains a stated plan rather than a shipped offering.

rss · Semianalysis · Dec 4, 04:01

**「Why Annapurna&\#x27;s status changed」** Annapurna is Amazon&\#x27;s internal silicon group, and in a December 2025 reorganization it was moved out from under AWS into a separate organization led by Peter DeSantis that reports to CEO Andy Jassy rather than AWS chief Matt Garman, giving it its own P&amp;L. That structure is the precondition for the merchant sales discussed here: Trainium capacity had previously been reachable only by renting it through AWS. SemiAnalysis&\#x27;s earlier Trainium2 deep dive judged Amazon to be on a path toward competitive custom silicon at the chip, system, and compiler/framework levels, and a year later it described Trainium3 as &quot;the Amazon Basics TPU.&quot;

**「Procurement implications of merchant Trainium3」** For organizations that buy accelerators rather than rent them, the concrete change is sourcing: Amazon has confirmed Trainium3 will be sold externally on a merchant basis next year, with Annapurna run as a separate P&amp;L outside AWS, so buyers would purchase chips instead of only renting capacity through AWS. Until those sales begin, Trainium3 remains an AWS rental, and the performance-per-dollar advantage over GB300 rests on SemiAnalysis&\#x27;s InferenceX listing and its own microbenchmarks rather than an independent evaluation, so buyers should validate it against their own workloads before planning procurement. Amazon separately claims its 1.1-trillion-parameter Ergo model exceeds 400 output tokens per second on Trainium3.

<details><summary>References</summary>
<ul>
<li><a href="https://tproger.ru/news/otkrytaya-ergo-ot-amazon-obowla-opus-5-5-v-deepswe-no-ne-v-slozhn">Amazon Ergo: открытые веса, бенчмарки, цена и лицензия</a></li>

</ul>
</details>

**Tags**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#benchmarking`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [Engineer Says New Models Cut His 89-Step AI Pipeline to 15](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A mechanical engineer who left a Big Tech job in April to build a first-principles engineering physics engine solo reports that newer frontier models — which he names Fable 5.2 and Carbon 4 — obsoleted most of his five-month, 89-step stateless pipeline within two weeks, letting him refactor it to 15 steps and delete roughly 100,000 lines of code. In his account, the rebuild left the engine stronger across new domains, with the work spanning 1,000+ agent sessions, about 300k lines of code, and a test suite roughly 75% the size of the product. Architecturally, LLMs formulate symbolic residual equations R\(x\) = 0 while a separate deterministic solver handles all the math and goal-seeking. These are self-reported figures from a single developer with 23 years in hardware and no prior full software build, and they have not been independently verified.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**「Context」** Before newer frontier models prompted the reported rebuild, the author had built a five-month, 89-step stateless pipeline to coordinate coding agents on a solo first-principles engineering physics engine. The design separates the LLM&\#x27;s role—formulating symbolic residual equations—from an independent deterministic solver that handles the mathematics and goal-seeking. The account is a first-hand practitioner report, not an independently validated benchmark.

**「Impact」** For developers who decompose agent workflows into many small deterministic steps, the report is a caution that such scaffolding can be invalidated by a model upgrade: sections the author had split across dozens of pipeline stages were handled by a single freeform agentic step in the newer models, forcing a rewrite rather than incremental tuning. He identifies preventing architectural drift across 1,000+ sessions, and keeping the boundary between LLM equation formulation and the deterministic solver clean, as the problems that remained hard after the code deletion.

**「Community Discussion」** Commenters largely corroborated the mental-load claim: fathermarz described agentic work as stripping out routine tasks and leaving &quot;an absolute onslaught of tough calls,&quot; and kstenerud said a year of agentic coding had taught him to defer some decisions without blocking work, calling the approach far more mentally demanding but also more rewarding. hologramofham disputed treating the deleted scaffolding as wasted effort, arguing the original pipeline likely supplied the context that made later agent steps work, while binarymax contended that many less complex glue-code and business-workflow developer jobs are at risk.

**Tags**: `#agentic coding`, `#AI-assisted software engineering`, `#LLM pipelines`, `#engineering physics engine`, `#developer experience`

---

<a id="item-tech-news-6"></a>
### [Raschka examines open-weight vs closed frontier model gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka published an analysis examining how far open-weight models lag behind closed frontier models, with the comparison centered on benchmark performance. The item is an analytical post rather than a new model release, and the supplied material does not include the specific models, scores, or lag estimate used in the article. It prompted extensive Hacker News debate about benchmark-driven comparisons, distillation, and practical versus race-oriented evaluation.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight models are released with downloadable trained parameters, allowing organizations to host or fine-tune them directly, whereas closed frontier models are typically available only through vendor APIs. Comparisons between the two often rely on public benchmark scores, which can be affected by benchmark contamination, test-specific tuning, and differences in evaluation setups.

**「Impact」** The practical action for evaluators is to separate benchmark-gap estimates from task-level testing, because the discussion treats cost, latency, and guardrail fit as independent selection criteria.

**「Community discussion」** Commenters challenged the benchmark-race framing: one argued that two-year-old models can be adequate for some tasks with the right guardrails, while another reported relying on cheaper open models and not paying for frontier models for six months. Others argued that information asymmetry cuts both ways because closed labs have adopted open-model innovations such as GRPO, and one disputed the lag estimate as closer to 6–7 months.

**Tags**: `#open-weight models`, `#AI benchmarks`, `#LLM comparison`, `#model evaluation`, `#open source AI`

---

<a id="item-tech-news-7"></a>
### [Unmodified 748B DeepSeek-v4.1-Flash Runs on One RTX 4090 via RAM Offload](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A project reports running the unmodified 748B DeepSeek-v4.1-Flash model on a single RTX 4090 by offloading heavily to system RAM rather than fitting the model in GPU memory. The supplied discussion treats the GPU as only one part of the setup: commenters cite roughly 500GB of RAM and about $20,000 for the memory alone. The material does not provide independent throughput measurements or a detailed configuration, so practical cost and speed remain open questions.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek released its V4 generation on 24 April 2026 as open-weight mixture-of-experts models with a 1M-token context window, and V4.1-Flash is the 748-billion-parameter member of that family. The official release of that model weighs 510.3 GB at FP8 + MXFP4 precision, far more than the 24 GB of VRAM on an RTX 4090, so any single-GPU serving setup depends on holding the bulk of the weights in host memory — Axel&\#x27;s recorded run kept 468.1 GiB resident in RAM alongside one AMD EPYC 9534 socket.

**「Impact」** The commenters&\#x27; figures suggest that for anyone considering a similar single-GPU deployment, host RAM capacity and cost are the gating constraints: a roughly 500GB offload tier and about $20,000 in memory can dominate the build, so throughput and workload fit should be validated before treating the RTX 4090 as the main expense.

**「Community discussion」** Commenters focused on the offload tier rather than the GPU, with one calling for serious NVMe-offload optimization and another saying full DeepSeek-v4.1-Flash quality at 128GB of RAM would be revolutionary. A user running a 32-core Epyc system with 512GB DDR4 and four RTX cards reported only 40 tok/s decode on a quantized build and said they were interested in trying the project&\#x27;s inference engine.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://deepseek.ai/deepseek-v4">DeepSeek V4 Explained: V4-Pro, V4-Flash &amp; V4.1 (Specs ...</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#RAM offloading`, `#consumer GPU`, `#DeepSeek`, `#AI infrastructure`

---

<a id="item-tech-news-8"></a>
### [Cloudflare targets full post-quantum migration by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare announced a plan to become fully post-quantum by 2027, a migration affecting the internet infrastructure and encryption services its customers rely on. The supplied material provides only the announcement and community debate, not the specific services, algorithms, milestones, or evidence of execution, so the 2027 target should be treated as a stated plan rather than a shipped capability.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography is designed to remain secure against attacks from quantum computers, which are expected to threaten widely used RSA and elliptic-curve schemes. Cloudflare’s Project Quantum Leap sets a 2027 target for making its infrastructure fully post-quantum; the company says it is accelerating its MTC project and shifting internal deadlines earlier to meet that goal. A Hacker News commenter added that Cloudflare Tunnel has already been post-quantum for some time and that Cloudflare supports post-quantum connections to origin servers, while noting that full details are not yet public.

**「Impact」** Cloudflare’s 2027 target covers all of its products and internal infrastructure and includes a post-quantum mandate for critical vendors, so suppliers and customers integrating with Cloudflare should verify their own cryptography and compatibility rather than assume their stacks are already covered. The announcement is a roadmap commitment, not evidence of a shipped customer-side capability.

**「Community discussion」** Commenters questioned the rationale and execution, with one linking a critique of cryptographic standardization, another asking why post-quantum algorithms would resist AI-driven cryptanalysis, and others warning that non-Cloudflare users should not become complacent or let the effort become a marketing point. A recurring confusion was why post-quantum migration is the operative response when practical quantum computers are not yet available and some post-quantum algorithms have shown weaknesses.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography migration`, `#quantum computing`

---

<a id="item-tech-news-9"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 introduces post-quantum key exchange, giving VPN users a quantum-resistant ephemeral key exchange aimed at mitigating harvest-now-decrypt-later attacks. Discussion of the release notes that this does not make every security property of WireGuard&\#x27;s Noise handshake quantum-resistant, and that the exchange remains theoretically vulnerable to man-in-the-middle attacks, a threat outside the HNDL model. The change is an incremental mitigation rather than full post-quantum protection for all traffic or data at rest.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** Tailscale&\#x27;s change targets the WireGuard data-plane handshake: the new hybrid post-quantum step is added to the handshake used by standard WireGuard and activates automatically when both devices run v1.106 or later. Tailscale&\#x27;s documentation distinguishes that from the control-plane connection between devices and its coordination server, which still uses a Noise-based protocol with classical X25519 key exchange; Tailscale says it is working on adding post-quantum key exchange there too.

**「Scope of protection」** For Tailscale users, v1.106 protects traffic inside the encrypted tunnel against harvest-now-decrypt-later collection, but it does not extend that protection to applications, endpoints, data at rest, or traffic outside the tunnel. Those segments still require separate safeguards.

**「Community discussion」** Commenters focused on the limits and practical scope: one noted that the release provides a quantum-resistant ephemeral key exchange, not quantum resistance for every WireGuard Noise handshake property, and that MITM is outside the HNDL threat model. Another argued the benefit extends beyond Tailscale itself—using it to tunnel non-PQC apps across non-PQC infrastructure—while cautioning that traffic outside the tunnel and data at rest still need separate protection.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://instatunnel.my/blog/post-quantum-cryptography-for-secure-tunnels-fighting-harvest-now-decrypt-later">2026 Post - Quantum Tunnels: Fighting Harvest Now , Decrypt Ltr</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#security`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM&\#x27;s Day-0 Qwen4-35B-A3B Serving and Zero-Mismatch RL](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen released Qwen4-35B-A3B, the first open model in the Qwen4 series: a multimodal MoE with 35B total but only 3B active parameters, a 1M-token native context, 20B of N-gram embeddings, and a 2B MTP module. Serving it is as much a memory and latency problem as a model problem, because the small active parameter count makes decode steps short enough that CPU work, kernel-launch gaps, and sampling become significant.

**「Solution」** The vLLM team reports day-0 support on NVIDIA Blackwell and Hopper, AMD MI350X/MI355X, and Alibaba T-Head Zhenwu. Qwen4&\#x27;s 40 layers form 10 blocks of three Gated DeltaNet layers and one Qwen Sparse Attention layer, each followed by a 256-expert MoE with top-8 routing plus a shared expert. Only the 10 QSA layers keep a KV cache, in the NVFP4 format the model was trained for, while Gated DeltaNet keeps a fixed-size state; together this reduces a 1M-token context to 8 GiB, versus 80 GiB with BF16 full attention. vLLM also keeps the 20.5 GB FP8 N-gram table in pinned host memory and gathers rows over a side stream. To cut per-step overhead, it updates MTP indexer metadata in place on the GPU so draft steps 2 and 3 replay as one CUDA graph, splits top-k/top-p masking across SMs, and overlaps dependent kernels with programmatic dependent launch. On one B300 with the FP8 checkpoint, the authors measure 514 output tokens/s for one request, 1.91 ms P50 TPOT, and 46 ms P50 TTFT; at four concurrent requests, throughput is 336 tokens/s per request. For RL, enabling VLLM\_BATCH\_INVARIANT=1 on GB200 produced bitwise-identical rollout and Megatron-LM/mLite logprobs—0 of 682,536 bits mismatched across 10 DAPO steps, versus 97.8% token divergence with the setting off—while retaining NVFP4 KV, FP8 indexing, MTP-3, prefix caching, and CUDA graphs at 92.7% of standard rollout throughput, or 6,322 tokens/s.

**「Takeaway」** The vLLM team&\#x27;s larger point is that very sparse, long-context models turn serving into a systems problem: architecture-aware memory placement and kernel orchestration can make a 1M-token context practical on one GPU. Its RL results further suggest that batch-invariant, bitwise-reproducible rollout need not require disabling the main serving optimizations, though the authors report a throughput cost.

**Tags**: `#vLLM`, `#LLM serving`, `#MoE`, `#sparse attention`, `#batch-invariant RL`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Relies on Human-Like Proofs, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for recent AI mathematics results is that models generate millions of candidate proofs and use Lean, a formal proof checker, to test them until one passes. That would make the achievement a matter of lucky search rather than creative mathematical reasoning.

**「Solution」** Sean Goedecke argues that the limited, largely secondhand evidence instead supports natural-language proof discovery followed by Lean formalization. He points to OpenAI’s August and October proof drops, which describe proofs being found and written up before formalization—the October post dates an ETH disproof to natural language on October 16 and its Lean formalization to October 17—and to Kevin Buzzard’s secondhand reports that an OpenAI Unit Distance disproof was formalized later by a separate group and that Akhil Mathew used Sol to find a counterexample before turning to Fable for Lean. Anthropic’s Riemann Hypothesis lower-bound work was reportedly produced informally first, and its released subagent transcript contains natural-language reasoning but no Lean code. Goedecke acknowledges formal-search efforts such as DeepMind’s AlphaProof and Harmonic’s hybrid Aristotle, but says they are not dominant or behind headline results. He also concedes a “brute force vibes” reading: LLMs try many human-like reasoning paths and recombine existing ideas, though so far no new mathematical ideas. He speculates that the brute-force story appeals because it protects the belief that AI cannot be creative.

**「Takeaway」** The author’s conclusion is that headline AI mathematics is better explained by human-like idea combination and later formal verification than by exhaustive proof search, and that the brute-force framing is a way of explaining away, not accurately describing, the capability.

**Tags**: `#AI mathematics`, `#LLM proof generation`, `#Lean formalization`, `#AI capability debate`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Media Borrows $450 Million From Coinbase and Blockchain.com Affiliates](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media &amp; Technology Group borrowed $450 million—$250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate—and pledged bitcoin as collateral to help meet an $883.5 million debt repayment deadline, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The repayment stemmed from $1 billion in convertible debt Trump Media raised in 2025 to fund bitcoin purchases; investors could demand their money back on Nov. 30, and the filing says all $883.5 million did. Coinbase&\#x27;s loan came less than a month after the Trump administration granted Coinbase final conditional approval to establish a national trust bank.

**「Impact」** Trump Media now faces regular interest payments—8.15% annually on Blockchain.com&\#x27;s loan and a Federal Reserve-linked rate on Coinbase&\#x27;s—and some bitcoin holdings are pledged as collateral, putting them at risk if it fails to repay.

**Tags**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#political-regulatory conflict`

---