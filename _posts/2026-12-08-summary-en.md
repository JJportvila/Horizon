---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 14 items, 4 important content pieces were selected

---

**Technology News**
1. [Reported 21-year-old Linux kernel IPv6 flaw enables firewall bypass](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux 4.11+ bug lets unprivileged users hijack some TCP ports](#item-tech-news-2) ⭐️ 7.0/10
3. [Cohere releases Apache-2.0 Transcribe 2 models, plus live transcription web app](#item-tech-news-3) ⭐️ 7.0/10

**Financial News**
1. [Fed expected to lift rates to 4%-4.25%, with further hikes in doubt](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported 21-year-old Linux kernel IPv6 flaw enables firewall bypass](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

Orca Security has reported a 21-year-old Linux kernel flaw that allows crafted IPv6 packets to bypass firewalls. The report is described as involving IPv6 fragmentation and Netfilter connection tracking. The supplied material does not identify a CVE, affected kernel versions, or a working exploit, and it does not establish whether a fix has shipped.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** Stateful firewall rules rely on Linux Netfilter&\#x27;s connection tracking to match packets to an existing allowed flow, and IPv6 fragmentation requires reassembly before that match can be trusted. Earlier coverage identifies the flaw as CVE-2026-139281, rates it 9.1 on CVSS, and dates disclosure to December 3, 2026.

**「Patch or filter IPv6 fragments」** Operators who rely on Netfilter-based stateful filtering \(iptables/nftables\) should check their kernel builds against CVE-2026-139281 and apply the vendor fixes, because crafted IPv6 fragments can otherwise reach services the firewall policy is meant to block. A published stopgap is to drop IPv6 fragments with nftables, but that can break legitimate fragmented traffic and should be treated as a temporary measure until the kernel is patched.

**「Community Discussion」** Commenters focused on fragmentation as a recurring source of networking bugs, with one embedded-networking developer saying IPv4 and IPv6 fragments frequently caused “packets-of-death” and similar failures. Another commenter argued that fragmentation appears to be involved in almost every firewall bypass, while others debated how IPv6 fragmentation is supposed to work and whether it should be removed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/">Critical 21 - year - old Linux flaw lets hackers bypass IPv 6 firewall rules</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21 - Year - Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>
<li><a href="https://sec.okta.com/articles/2026/12/linux-kernel-netfilter-flaw-cve-2026-139281/">Linux Kernel Netfilter Flaw CVE -2026-139281 | Okta Security</a></li>
<li><a href="https://www.secpod.com/learn/security-research/cve-2026-139281-21-year-old-linux-netfilter-flaw-bypasses-i-pv6-firewalls">CVE-2026-139281: Linux IPv6 Netfilter Firewall Bypass | SecPod</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/">Critical 21-year-old Linux flaw lets hackers bypass IPv6 ...</a></li>
<li><a href="https://computingforgeeks.com/cve-2026-139281-conntrack-ipv6-firewall-bypass/">CVE-2026-139281: Check and Patch the IPv6 Firewall Bypass</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#IPv6`, `#firewall bypass`, `#security vulnerability`, `#Netfilter`

---

<a id="item-tech-news-2"></a>
### [Linux 4.11+ bug lets unprivileged users hijack some TCP ports](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 7.0/10

According to a published technical writeup, an unprivileged local user can hijack a TCP port on Linux kernels since 4.11 under specific conditions. The issue is not a universal remote compromise: exploitability depends on the legitimate service&\#x27;s IPv6 support and on whether the attacker can bind to the port despite its existing use. The writeup prompted discussion of which shared systems are exposed and how to detect or mitigate the behavior.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Preconditions and provenance」** The flaw is a local, configuration-dependent issue rather than a remote compromise, and the comment thread focuses on the preconditions. josephcsible argues the exposure is narrow: a service that also listens on IPv6 is not affected, and ports below 1024 stay out of reach because of the existing privilege check, while gumbo reports the mirror case also works — if the victim holds an IPv6-only \[::\]:port, an attacker can seed 0.0.0.0:port and then bind the dual-stack \[::\]:port. Because the underlying behaviour is reported to date back to kernel 4.11, remediation comes through ordinary distribution kernel updates; Bender says the changelog entry was terse enough that they had already installed the fixed kernel without realising the bug existed.

**「Who is exposed and how to reduce risk」** Administrators of multi-user Linux hosts, particularly shared bastion or jump boxes, should treat services bound to the IPv4 wildcard address 0.0.0.0 as vulnerable to local port hijacking; a published proof of concept can take over another user&\#x27;s TCP service and read what its clients send. The attack depends on the victim listening on 0.0.0.0 and on the attacker being able to bind the same port, so binding services to a specific address or using an IPv6 listener removes the condition, while ports below 1024 remain protected by the privileged-port check. A fixed kernel is available, though at least one commenter noted the changelog entry is terse and gave no obvious hint that this bug was being patched.

**「Community discussion」** Commenters debated the practical risk: one focused on shared bastion or jump hosts and suggested auditd rules for detection, while another argued the bug is much narrower because IPv6-capable services and bind restrictions such as privileged ports prevent exploitation. Others raised SELinux port labeling as a possible mitigation and noted that an IPv6-only listener can also be targeted through a dual-stack bind.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE - 2026 - 143532 : Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#privilege escalation`, `#port hijacking`

---

<a id="item-tech-news-3"></a>
### [Cohere releases Apache-2.0 Transcribe 2 models, plus live transcription web app](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released its Transcribe 2 speech-to-text family — a full-sized model and a Nano variant — under the Apache 2.0 license, with model downloads of 4.32 GB and 933 MB respectively. Simon Willison built a web app, cohere-transcribe-ui, with help from Claude Opus 5.5 that can transcribe uploaded audio or microphone recordings with either model or both for comparison. The app adds a live transcription mode not native to the models: it detects short pauses, transcribes from the start to each pause, and reprocesses the growing clip up to a 20-second cap, sometimes revising earlier words as more audio arrives.

rss · Simon Willison · Dec 7, 21:46

**「How live transcription is built」** The Transcribe 2 models do not expose a native streaming interface, so live transcription has to be built on top of clip-based inference. The app detects short pauses, transcribes the accumulated audio, and re-runs the growing clip up to a 20-second cap, allowing earlier guesses to be corrected as more context arrives.

**「Streaming requires a workaround」** Developers cannot use Transcribe 2 for live transcription as-is: the demo app detects short pauses in the audio, re-runs inference over everything from the start of the clip, and keeps re-processing as the clip grows up to a 20-second cap. The practical consequence is that displayed text is provisional — the author&\#x27;s demo visibly replaces &quot;ocean&quot; with &quot;oceanography&quot; once later audio clarifies it — so anyone building a streaming interface on these models should plan for retroactive word corrections instead of assuming stable incremental output.

**Tags**: `#speech-to-text`, `#open-source models`, `#Cohere`, `#live transcription`, `#web app`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed expected to lift rates to 4%-4.25%, with further hikes in doubt](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 7.0/10

The Federal Reserve is expected to raise its benchmark interest rate by a quarter point at Wednesday&\#x27;s meeting to a range of 4% to 4.25%, a move markets have fully priced. Traders also price another quarter-point increase in January, even though November payrolls fell by 6,000 and economists David Kelly of JPMorgan Asset Management and Torsten Slok of Apollo Global Management each said further increases would be a mistake.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The decision comes in Kevin Warsh&\#x27;s first year as Federal Reserve chairman — he took office on May 22, 2026 — with the benchmark rate currently around 3.89% and a December increase already widely expected by investors.

**「Impact」** The benchmark rate sets a floor for many consumer and business borrowing costs, and Kelly argues its effects are now concentrated in a housing market he calls &quot;in the doldrums,&quot; rather than in an economy he says is being driven by technology investment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/aboutthefed/bios/board/warsh.htm">Federal Reserve Board - Kevin Warsh, Chairman</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#US labor market`, `#inflation`

---