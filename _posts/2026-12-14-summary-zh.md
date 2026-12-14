---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 9 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Gravity Linux 发布：为 M4 Mac 带来 Linux 与 Vulkan 1.4](#item-tech-news-1) ⭐️ 7.0/10

**科技博客**
1. [Atlas 950 SuperPoD 上的 DeepSeek-V4.1-Flash 解码优化](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Gravity Linux 发布：为 M4 Mac 带来 Linux 与 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux 发布新版本，为搭载 M4 芯片的 Mac 提供 Linux 支持，并附带 Vulkan 1.4 图形支持。条目标题同时列出「M5 即将发布」这一看点，但提供的材料中没有正文或具体细节，因此 M5 相关说法无法核实，该版本的可用时间、M4 机型覆盖范围和已知限制同样无法确认。已提供的讨论集中在 Gravity 在 Apple Silicon 上的音频架构，而非 M4 支持或 Vulkan 1.4 的实际测试结果。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「背景」** 在 Apple Silicon Mac 上，Linux 的图形能力依赖社区实现的 GPU 驱动和 Vulkan 等 API 支持；缺少这些，游戏与 GPU 加速应用无法运行。Gravity Linux 的 alpha 发布说明将 Vulkan 1.4 和 D3D12 支持列为核心变化，并称在 M4 Mac mini 上《艾尔登法环》1080p 可跑 40–45fps，这属于厂商自测数据。

**「对使用者的影响」** 对在 M4 Mac 上运行 Linux 的用户来说，Gravity 提供的是 Asahi Linux 之外的另一套音频保护实现：据评论描述，它用内联 DSP 处理输出样本，而 Asahi 依赖独立的 speakersafetyd 监测进程，两者机制不可互换，切换发行版时不应假定扬声器保护行为一致。评论中提出的上游化诉求目前没有证据表明已经落实，因此使用者仍需依赖该发行版自带的内核与驱动。

**「社区讨论」** 评论者 amluto 认为 Gravity 的音频路径明显优于 Asahi：Asahi 的 speakersafetyd 属于越界监测，只在扬声器有风险时读取传感数据并切断或衰减音频，而 Gravity 的 beatdropd 是真正的内联 DSP，直接处理输出样本并监测传感数据。另有评论者希望这类 Mac 移植工作能进入上游，从而在任意 Mac 上运行任意 Linux 发行版，并指出 macOS 似乎无法被完全移除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>

</ul>
</details>

**标签**: `#Apple Silicon Linux`, `#M4 Macs`, `#Vulkan 1.4`, `#Gravity Linux`, `#open-source graphics`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Atlas 950 SuperPoD 上的 DeepSeek-V4.1-Flash 解码优化](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** 大模型解码的瓶颈往往在每步时延和专家并行的通信开销。作者在 64 个 NPU 的 Atlas 950 SuperPoD 上，用 vLLM Ascend 评估 DeepSeek-V4.1-Flash 的 128K/1K 解码，并采用 Mock KV、合成接受长度和强制均衡路由等条件，考察宽专家并行与框架优化能否提升吞吐。

**「方案」** 作者把 384 个路由专家分散到更多 NPU：DEP8 到 DEP64 使单卡本地专家从 49 降到 7，目标 MegaMoE 每步从 18.16 ms 降到 5.06 ms；每 NPU 32 个并发请求时，输出吞吐从 3,409.63 升到 6,604.65 tok/s/NPU（+93.7%），平均解码步从 30.13 ms 降到 15.80 ms。EP16 起 Engram 留在 HBM 后，EP64 较 EP16 每 NPU 吞吐高 39.4%、步时短 5.66 ms，其中 MegaMoE 贡献约 95% 的净降幅；但 DEP32 到 DEP64 吞吐只再增 10.29%，非 MoE 部分开始占主导。框架侧，作者合批注意力元数据、复用缓冲区、把 indexer 元数据准备放到独立流，称每 DP rank 8 请求时中位解码时延降 20%，高吞吐场景每步省 400 µs 以上；还把各 rank 的 EngineCore/worker 绑定到本地 NUMA CPU 池，并对注意力输出投影和 LM head 做细粒度 TP。MegaMoE 的 W4A4 路径让 MegaMHC 直接把 MXFP4 激活和缩放写入通信缓冲，GMM1/GMM2 均用 FP4×FP4，AIV 融合 SwiGLU、路由权重和再量化；Combine 用 URMA 直接写专家输出到 token 所有者缓冲区，并以 BF16 哨兵做 Data-as-Flag 完成检测。作者报告相对 W4A8 的 MegaMoE 内核加速从 batch 128 的 1.065× 升到 batch 1024 的 1.276×，但这些是厂商基准，DeepInfer 对照点也是从图表近似读取。

**「启示」** 作者的核心结论是：宽专家并行能摊薄 MoE 计算，配合元数据合批、CPU 绑定和 W4A4 MegaMoE/URMA 优化，可显著缩短解码步并提升吞吐；但 EP 扩大的边际收益递减，结论仍需在真实路由和非合成负载下验证。

**标签**: `#vLLM Ascend`, `#wide expert parallelism`, `#MoE inference`, `#NPU serving`, `#quantization`

---