---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 17 items, 8 important content pieces were selected

---

**Technology News**
1. [iOS camera-permission bypass CVE-2026-86990 fixed in October updates](#item-tech-news-1) ⭐️ 8.0/10
2. [Hacker News discussion reports the end of Anna&\#x27;s Archive](#item-tech-news-2) ⭐️ 8.0/10
3. [Canada Passes Bill C-22; Windscribe Exits Over Surveillance Mandates](#item-tech-news-3) ⭐️ 7.0/10
4. [fast.ai Essay Argues AI Makes Problem Finding the Key Skill](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis Confirms Breach: 8.4 MB Taken From 26 Customer Databases](#item-tech-news-5) ⭐️ 7.0/10
6. [Google announces Gemini Live 1 and Duplex 1 voice-agent models](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [DOJ report accuses five major banks of politically motivated debanking, finds no federal law broken](#item-finance-news-1) ⭐️ 7.0/10
2. [Bank stocks enter bear market after record 12-day losing streak](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [iOS camera-permission bypass CVE-2026-86990 fixed in October updates](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A security writeup reports that an app could still reach the iOS camera after the user tapped &quot;Don&\#x27;t Allow&quot; on the permission prompt, tracked as CVE-2026-86990. A commenter quoting the post notes that Apple fixed the flaw on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The supplied material does not include the article&\#x27;s full technical explanation of the bypass mechanism or the affected app, so the exact trigger conditions remain unverified here. Users on versions older than the fixed releases would need to update to receive the patch.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** CVE-2026-86990 is described in CVE summaries as an access issue that Apple addressed with improved access restrictions, allowing a malicious app to access the camera without permission on affected OS builds. Normally, iOS relies on the system permission prompt to gate camera-capture APIs, so the flaw undermines that control until the fixed versions are installed.

**「Required updates」** Users on affected platforms need to install iOS/iPadOS 18.7.11, 26.7.2, or 27.2, macOS 26.7.2 or 27.2, and visionOS 27.2 to receive the fix for CVE-2026-86990, which OpenCVE describes as allowing a malicious app to access the camera without user permission.

**「Community discussion」** A commenter who says they worked on Apple&\#x27;s FaceTime team argued that the green camera indicator was historically controlled by the app using the camera rather than enforced independently, and another pointed to Apple&\#x27;s secure enclave documentation to note that hardware-enforced capture indicators appear only on the iPhone 18 and Duo. Other commenters reported unrelated cases where denied permissions seemed to be ignored — apps that appeared to know their location without location access, and an Instagram ad deep-linking into Amazon even after &quot;Don&\#x27;t Allow&quot; — though these are anecdotes rather than confirmed instances of the same flaw.

<details><summary>References</summary>
<ul>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://watchstack.io/intel/cve/CVE-2026-86990">CVE - 2026 - 86990 - Malicious app accesses camera ... | WatchStack.io</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86990">CVE-2026-86990 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-86990">NVD-CVE-2026-86990</a></li>
<li><a href="https://cve.now/CVE-2026-86990">CVE-2026-86990: Apple iOS and iPadOS access control bypass</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#camera permission bypass`, `#CVE`, `#Apple`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [Hacker News discussion reports the end of Anna&\#x27;s Archive](https://annas-archive.gl/) ⭐️ 8.0/10

A Hacker News post reports that Anna&\#x27;s Archive, a widely used shadow library, has ended, though the supplied material contains no official announcement or primary source content. Commenters described the service as a valued resource for researchers and the general public and discussed efforts to preserve its collections through torrents. One commenter said they had spent about €11,000 on second-hand server hardware to mirror portions of the archive and that copies still exist and are being seeded.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「Context: Anna&\#x27;s Archive」** Anna&\#x27;s Archive was among the largest &quot;shadow libraries&quot; — search-and-download indexes for books and academic papers that circulated outside formal publishing channels. Reports on December 16, 2026 say the administrators announced the site would cease operations after losing access to its servers, which they described as an enforcement action.

**「Practical fallout」** With the site reported gone, readers and preservationists lose its unified search and routing to books and papers, forcing them onto overlapping alternatives: commenters point to WeLib as a mirror of much of the collection, and to Libgen and Z-Library for substantial coverage. Existing torrent copies remain available, but one commenter says poor categorization made selective seeding difficult, leaving redundancy uneven.

**「Community discussion」** Commenters focused on resilience and preservation: one cited David Graeber&\#x27;s argument that informal underground systems arise when formal institutions underserve people, while another said Anna&\#x27;s Archive&\#x27;s torrents were not categorized well enough to attract broader seeding. Others pointed to Z-Library, Libgen, and WeLib as partial alternatives, and a commenter who mirrored parts of the collection reported that copies survive, though the thread offers no independent confirmation of how complete or widely seeded they are.

<details><summary>References</summary>
<ul>
<li>Anna’s Archive shuts down following suspected enforcement action | CyberInsider</li>
<li>Anna&#x27;s Archive - Wikipedia</li>
<li>Anna&#x27;s Archive Admins Admit Enforcement Action Against Website</li>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://alternativeto.net/software/z-lib/?p=3">Great Z - Library Alternatives : Top Ebook Libraries in... | AlternativeTo</a></li>

</ul>
</details>

**Tags**: `#digital preservation`, `#shadow libraries`, `#open access`, `#file sharing`, `#internet policy`

---

<a id="item-tech-news-3"></a>
### [Canada Passes Bill C-22; Windscribe Exits Over Surveillance Mandates](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada has passed Bill C-22, according to a Hacker News post citing the Canadian Civil Liberties Association and VPN provider Windscribe. The CCLA says the bill lets the government order any digital service—including messaging apps, smart-home devices, laptops, and phones—to build surveillance capabilities without judicial authorization, potentially requiring retention of location, contact, and app-use data for up to six months under secret obligations. Windscribe said it will not comply and is pulling out of Canada, and the post says the bill was opposed by all opposing parties in Canada&\#x27;s legislature. The item is advocacy-framed and relies on secondary claims rather than primary reporting.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Bill C-22 is Canada’s “lawful access” legislation, which Windscribe says is now law and says would make staying in Canada mean weakening the privacy protections its users rely on. The Canadian VPN provider responded by announcing it would not comply and would leave the country.

**「Impact」** Canadian VPN and digital-service providers now face a compliance choice between building the access capabilities authorized by Bill C-22 and moving operations outside Canada, which can force users to migrate or accept changed jurisdictional protections. Windscribe has said it will not comply and is leaving, while NordVPN has stated that if subject to mandatory obligations it would not compromise its no-logs architecture or encryption protections.

**「Community discussion」** Commenters focused on the security risks of mandated access and the bill&\#x27;s quiet passage: one cited the Salt Typhoon compromise of US telecom wiretap systems as evidence that compelled access creates an attack surface, while another expected Charter challenges under Section 8. Windscribe&\#x27;s Yegor said the bill was tabled in March and advanced with little media or public attention, urging Canadians to follow legislation earlier.

<details><summary>References</summary>
<ul>
<li>Windscribe is Leaving Canada</li>
<li>Canadian tech company leaving country over Liberal ‘lawful access’ bill | EverythingGP</li>
<li><a href="https://stateofsurveillance.org/news/canada-bill-c22-lawful-access-act-encryption-backdoor-signal-vpn-exit-2026/">Canada&#x27;s Bill C-22 Would Force Encryption Backdoors</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#canada-policy`, `#vpn`, `#security`

---

<a id="item-tech-news-4"></a>
### [fast.ai Essay Argues AI Makes Problem Finding the Key Skill](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay argues that as AI systems become capable of solving well-defined problems with clear constraints, identifying which problems are worth solving becomes the critical human skill. It contends that this shift challenges assumptions in traditional problem-solving research, illustrating the point with a design exercise in which some students quickly began sketching while others spent much longer exploring arrangements. This is an argumentative essay, not a new technical result.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Context」** The essay builds on a distinction from design and problem-solving research between solving a clearly specified problem and finding or framing the right one. It points to a design-study exercise in which students had one hour and 27 objects to produce a sketch, with some choosing and arranging objects quickly while others spent much of the hour exploring different objects and arrangements before settling on a design.

**「Impact」** For engineers and teams using current models, the practical implication is that humans should retain responsibility for framing problems, while using AI to explore alternatives, check hypotheses, and generate solutions.

**「Community Discussion」** Several commenters argued that AI can assist problem finding when a human provides direction, but disputed the title: gavmor said it reverses the essay&\#x27;s argument, which he read as claiming that current AI neglects decades of problem-framing research, while iainmerrick said frontier models are valuable collaborators if users accept responsibility for identifying the right problem.

**Tags**: `#AI`, `#problem solving`, `#software engineering`, `#AI education`, `#human-AI collaboration`

---

<a id="item-tech-news-5"></a>
### [Redis Confirms Breach: 8.4 MB Taken From 26 Customer Databases](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed that backups from 26 customer databases totaling 8.4 MB were taken in a breach. Details on how the data was accessed or which customers were affected were not provided.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Earlier disclosure」** Redis’s incident notice describes a December 14 incident affecting its development systems, and secondary reporting says attackers used stolen GitHub tokens and that Redis is rotating its APT signing key. The notice also says the 26 affected databases were entry-level instances purchased through third-party services, which scopes the 8.4 MB backup exposure confirmed on December 16.

**「Impact」** For Redis customers, the practical consequence is limited to 26 entry-level databases purchased through third-party services; Redis says the exposure does not extend to any other tier, so operators elsewhere have no indicated exposure from this incident. Customers who bought databases through those third-party channels should confirm whether their instance is among the 26 and review what data those backups held, since backup data was taken.

**「Community Discussion」** Commenters focused on access design and disclosure: one suggested adding data-volume limits to access keys alongside read/write restrictions and expiration, while acknowledging that quantity-based permissions would be complicated to implement; another praised the transparency and contrasted it with HashiCorp/IBM. Another commenter questioned why users would not host Redis themselves.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://quantum.or.id/en/articles/redis-confirms-breach-84-mb-of-backups-from-26-customer-databases-taken">Redis Confirms Breach: 8.4 MB of Backups from 26 Customer ...</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>
<li>Security Incident: Redis development systems | Redis</li>
<li>Redis confirms GitHub token breach hit 26 customer databases | MLQ.ai</li>

</ul>
</details>

**Tags**: `#Redis`, `#security incident`, `#data breach`, `#access control`, `#cloud security`

---

<a id="item-tech-news-6"></a>
### [Google announces Gemini Live 1 and Duplex 1 voice-agent models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1, two models aimed at developers building real-time voice agents. Google said Gemini Live 1 can upgrade production voice agents in Google AI Studio and the Gemini API as gemini-live-1, while Duplex 1 can be tried in AI Studio or built through the Live Interactions API as gemini-live-duplex-1 over WebRTC and WebSocket, with asynchronous tool calling and Google Search grounding.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Real-time voice agents depend on a persistent audio channel and a way to invoke tools during a conversation. Google’s Live Interactions API exposes those capabilities over WebRTC and WebSocket, with asynchronous tool calling and Google Search grounding.

**「Pricing and testing considerations」** Developers choosing between the two models face different billing structures: Duplex 1 is billed for every minute a session stays open, while Live 1 charges $0.005 per minute for audio sent, according to The New Stack&\#x27;s report, so an always-on duplex session costs money on idle time rather than on audio volume. Since both are available starting today in AI Studio and the Live Interactions API, teams piloting voice agents should test real hardware before committing, given the audio lag and speaker-to-microphone feedback reported by early users in the HN thread.

**「Community discussion」** On Hacker News, one tester reported that after a couple of minutes with gemini-live-duplex-1 in AI Studio, the audio lagged a couple of sentences behind the always-current transcript and said they hoped it was a UI problem rather than a model issue. Another reported that Gemini Live 1 talked to itself in a feedback loop with a USB microphone and computer speakers at maximum volume, while a third said Gemini Live 1 seemed good in a quick test.

<details><summary>References</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google&#x27;s Gemini Live Duplex 1 can listen, watch, and talk at the same time - The New Stack</li>

</ul>
</details>

**Tags**: `#Gemini`, `#voice AI`, `#Google`, `#real-time API`, `#voice agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [DOJ report accuses five major banks of politically motivated debanking, finds no federal law broken](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

Jeanine Pirro, the U.S. Attorney for the District of Columbia, accused JPMorgan Chase and Capital One of improperly cutting off President Donald Trump&\#x27;s accounts after he lost the 2020 election, in a 38-page DOJ report that also named Bank of America, Wells Fargo and TD Bank as denying services over political or religious beliefs. Pirro acknowledged the conduct did not violate federal law, saying it is up to Congress to create such protections.

rss · CNBC Finance · Dec 16, 23:48

**「Background」** The probe followed President Trump&\#x27;s August 2025 executive order directing regulators to investigate debanking, and an earlier review by the Office of the Comptroller of the Currency. Trump and his businesses have raised similar claims in private lawsuits against the banks.

**「Impact」** Because the report found no federal law violation, none of the five named banks faces penalties from its findings, and any new customer protections based on political or religious beliefs would have to come from Congress, which now has the report.

<details><summary>References</summary>
<ul>
<li>Watch: Pirro Says Five Big Banks Debanked Americans Over Their Beliefs... And It Was Perfectly Legal | ZeroHedge</li>
<li><a href="https://www.politico.com/news/2026/12/16/pirro-debanking-conservatives-allegations-01215112">Pirro decries alleged conservative ‘debanking’ — but says ...</a></li>

</ul>
</details>

**Tags**: `#debanking`, `#JPMorgan Chase`, `#Capital One`, `#DOJ investigation`, `#banking regulation`

---

<a id="item-finance-news-2"></a>
### [Bank stocks enter bear market after record 12-day losing streak](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 7.0/10

Bank stocks have entered a bear market — a fall of 20% or more from a recent peak — after the SPDR S&amp;P Bank ETF \(KBE\) posted a record 12 consecutive losing sessions and dropped 13%, with analysts pointing to a flattening yield curve and rising cybersecurity risks.

rss · CNBC Finance · Dec 16, 22:44

**「Background」** A flattening yield curve narrows the gap between 2-year and 10-year Treasury yields — it was 0.20 percentage point on Wednesday — which can raise banks&\#x27; funding costs and squeeze net interest income, while cyberattacks and outages add expense and risk to customer trust.

**Tags**: `#bank stocks`, `#bear market`, `#yield curve`, `#cybersecurity`, `#Federal Reserve`

---