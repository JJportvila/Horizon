---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 9 items, 2 important content pieces were selected

---

**Technology News**
1. [Gravity Linux adds M4 Mac support with Vulkan 1.4](#item-tech-news-1) ⭐️ 7.0/10

**Technology Blog**
1. [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](#item-tech-blog-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gravity Linux adds M4 Mac support with Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux has published a release that brings Linux support for Apple M4 Macs, paired with Vulkan 1.4. The post&\#x27;s headline also points to an imminent M5 launch, a claim that is unverified in the supplied material. In the accompanying discussion, a commenter reads Gravity&\#x27;s audio stack as using an inline DSP called beatdropd that processes output samples and monitors speaker sense data, rather than Asahi Linux&\#x27;s approach of an out-of-band monitor that cuts or attenuates audio when a speaker is at risk.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Gravity Linux&\#x27;s alpha targets all M4-class Macs and the MacBook Neo, and its release notes describe Vulkan 1.4 and D3D12 support as new additions to the GPU driver, alongside external-monitor output over USB-C, a new audio stack, and a rewritten installer. The project says that work lets most modern AAA games run at acceptable speeds, citing Elden Ring at roughly 40–45 fps at 1080p on an M4 Mac mini.

**「Impact」** For anyone weighing a current Apple laptop as a Linux-only machine, the practical questions raised in the thread are whether Gravity&\#x27;s M4 work reaches upstream kernels and drivers, and the reported inability to fully remove macOS from the hardware. Upstreaming determines whether users can pick an arbitrary distribution on M4 Macs instead of depending on Gravity&\#x27;s own tree.

**「Community Discussion」** Commenters focused on the audio design and on portability. One argued Gravity&\#x27;s beatdropd inline DSP is &quot;dramatically superior&quot; to Asahi&\#x27;s speakersafetyd, which he described as an unnecessarily limiting and unsafe out-of-band monitor, while others said they hope the Mac support is upstreamed so any distribution can run on any Mac, with NixOS cited as a goal. Another commenter called the work appealing for Apple hardware but said it appears macOS still cannot be fully removed.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://tldr.tech/story/c1bb83fd-af69-4539-89ba-455fdba27859">Linux For All M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/gravity-linux-brings-vulkan-gaming-to-m4-macs">Gravity Linux brings Vulkan gaming to M4 Macs | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#Apple Silicon Linux`, `#M4 Macs`, `#Vulkan 1.4`, `#Gravity Linux`, `#open-source graphics`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** Decoding a 384-expert Mixture-of-Experts model like DeepSeek-V4.1-Flash at 128K context forces a choice about how far to spread experts across devices: wider expert parallelism shrinks each rank&\#x27;s expert workload but adds dispatch/combine traffic. The Ascend team set out to measure that tradeoff on a 64-NPU Atlas 950 SuperPoD and to find where the remaining decode step time actually goes.

**「Solution」** The benchmark used DEP64 \(DP64 with EP64, TP1\) across 64 NPUs on eight nodes, a 131,072-token Mock KV input with 1,024 output tokens, forced balanced routing, one redundant expert per NPU, and DSpark drafting three tokens at a synthetic 3.25 acceptance length, with all batch sizes measured in steady state. At 32 requests per NPU, vLLM-Ascend reached 6,604.65 output tok/s/NPU; scaling from DEP8 to DEP64 raised throughput 93.7% and cut the mean step from 30.13 ms to 15.80 ms as local experts dropped from 49 to 7 and target MegaMoE fell from 18.16 ms to 5.06 ms per step — roughly 95% of the EP16-to-EP64 step reduction, while the non-MoE portion stayed near 8.2 ms. Framework work attacked host-side cost: sharing attention metadata across compatible KV cache groups via two batched kernels cut median step latency 20% at 8 requests per rank and saved over 400 µs per step, while per-rank CPU pools on the NPU-local NUMA node reduced submission jitter from late ranks. Fine-grained TP shards the attention output projection and LM head across DP ranks using all-to-all and reduce-scatter. In MegaMoE, MegaMHC writes packed MXFP4 directly into the communication buffer, the Vector-core epilogue fuses SwiGLU, routing weight and MXFP4 requantization for the second GEMM, URMA writes finished tiles straight into the owner&\#x27;s receive buffer, and a BF16 sentinel plus double-buffered slots flags completion; the W4A4 kernel beat a W4A8 baseline by 1.065× to 1.276× across batch sizes.

**「Takeaway」** The team&\#x27;s measurements suggest wider expert parallelism pays off but flattens past DEP32, and with MegaMoE down to 5.06 ms of a 15.80 ms step, further gains must come from the surrounding model layers and system-level kernel and scheduling work — results the authors note are vendor-run and benchmarked against approximate DeepInfer reference points.

**Tags**: `#vLLM Ascend`, `#wide expert parallelism`, `#MoE inference`, `#NPU serving`, `#quantization`

---