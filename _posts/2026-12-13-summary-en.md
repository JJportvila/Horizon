---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 11 items, 4 important content pieces were selected

---

**Technology News**
1. [Claimed abc conjecture proof posted with large Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [TableTop-Beamer: Atmospheric Projection Mapping for Board Games](#item-tech-news-2) ⭐️ 7.0/10
3. [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs as Socially Constructed Relationships](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Claimed abc conjecture proof posted with large Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

A paper posted to OpenAI&\#x27;s \`math\` repository claims a proof of the abc conjecture and reportedly comes with a large Lean formalization. Commenters identify roughly 100,000 lines of Lean in total—about 27,000 for ABC and 70,000 for Transcendence, excluding Mathlib—and say the same batch also claims results involving the Extended Riemann Hypothesis and Schanuel&\#x27;s conjecture. These claims have not been independently verified in the supplied material.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture, posed by Joseph Oesterlé and David Masser in 1985, is a statement about three positive integers a, b and c satisfying a + b = c, relating the primes dividing their product to the size of c. It is considered unusually simple to state relative to its depth, and earlier claimed proofs — notably Shinichi Mochizuki&\#x27;s 2012 work — have not been accepted by the wider number-theory community, so new claims are treated with caution until checked.

**「What changes and what must be checked」** If the argument holds, a long-standing conditional result would become unconditional: the abc conjecture is known to imply that x^n + y^n = z^n has only finitely many coprime solutions for n &gt; 3. For now, the practical consequence is verification load rather than a settled theorem — commenters report the accompanying Lean development at roughly 100k lines in total, about 27k in the ABC development and 70k in Transcendence, excluding mathlib, so any assessment depends on compiling and checking that formalization, and the claims have not been independently verified.

**「Community Discussion」** Commenters highlighted the repository&\#x27;s broader claims, including the Extended Riemann Hypothesis and Schanuel&\#x27;s conjecture, and debated the timing relative to Levent Alpöge&\#x27;s earlier preannouncement. One questioned why Alpöge announced without releasing results, while another quoted a repository note saying Alpöge and a colleague had used Claude on related Lean problem statements.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://www.huffpost.com/entry/abc-conjecture-shinichi-mochizuki-prime-numbers_n_1877692">ABC Conjecture : Mathematician Shinichi Mochizuki... | HuffPost Impact</a></li>
<li><a href="https://web.archive.org/web/20000819203144/http://www.math.unicaen.fr/~nitaj/abc.html">The abc conjecture</a></li>

</ul>
</details>

**Tags**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for math`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [TableTop-Beamer: Atmospheric Projection Mapping for Board Games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source GitHub project for atmospheric projection mapping on tabletop board games. The available material does not include release notes, a supported-hardware list, or setup instructions, so its readiness and compatibility are not established. It drew Hacker News discussion comparing the approach with earlier projector-camera and AR tabletop systems.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**「Background」** The project follows a lineage of projector-camera tabletop systems such as Dynamicland&\#x27;s Realtalk, which uses overhead projectors and cameras to interpret physical paper and objects placed on a table. Dynamicland describes Realtalk primarily as a programming system for real-world materials, not merely as projection mapping. Tilt Five pursued a related tabletop mixed-reality idea using AR glasses and a handheld wand rather than an overhead projector.

**「Community Discussion」** Animats compared the projector-and-camera setup to DynamicLand/Realtalk and Tilt Five, saying the gaming environment has potential even though the programming-environment approach was not very useful. SubiculumCode argued that elaborate projected assets can shift hours of preparation and cost onto game masters, while lincon127 saw a better fit for convention or tournament booths than ordinary board-game nights.

<details><summary>References</summary>
<ul>
<li><a href="https://dynamicland.org/2024/FAQ/">Dynamicland FAQ</a></li>
<li><a href="https://omar.website/posts/notes-from-dynamicland-programming-raspberry-pis/?ref=sheracaolity.ghost.io">Notes from Dynamicland : programming Raspberry Pis</a></li>
<li><a href="https://www.tiltfive.com/">Tilt Five | AR Made To Crowd Around</a></li>

</ul>
</details>

**Tags**: `#projection mapping`, `#tabletop gaming`, `#human-computer interaction`, `#open-source hardware`, `#computer vision`

---

<a id="item-tech-news-3"></a>
### [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer&\#x27;s article describes a GPU-based image-forensics pipeline that matched every image region against every other region from the same researcher across Alzheimer&\#x27;s papers, looking for the same pixels after cropping, rescaling, rotation, mirroring, recoloring, or contrast inversion. The investigation reports finding reused images, a signal relevant to research-integrity screening. A commenter summarized the reported scale as under $100 and a few days on one GPU. The post is a personal analysis rather than a peer-reviewed journal finding, and commenters noted that missing figure files—especially from retracted papers and some NIH manuscripts—limit what such checks can cover.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Alzheimer&\#x27;s research has already seen figure-manipulation cases: a 2006 Nature study identifying the protein Aβ\*56 as a driver of memory loss was retracted in 2024 after a Science investigation into alleged image manipulation by first author Sylvain Lesné, who resigned from the University of Minnesota in 2025 after a university investigation, with the article noting no public misconduct finding was issued. Handmer&\#x27;s write-up places its GPU-based screen of re-used image regions against that backdrop of individual, case-by-case investigations rather than systematic screening of published figures.

**「Journal screening options」** Publishers already have commercial automated image-integrity screening available—Proofig markets submission-time checks and Imagetwin markets detection of duplication and manipulation—so the low-cost GPU matching approach described in the article offers research-integrity teams another option for screening figures, though the source does not show that any journal has adopted this specific pipeline. Authors submitting to journals that run such checks should expect figure-level screening during review.

**「Community discussion」** Commenters pressed why journals do not run comparable checks on every submission if the reported cost is under $100 and a few days on one GPU. A self-identified Alzheimer&\#x27;s researcher argued that the common claim that falsified papers sent the field down a dead-end amyloid path is incorrect, describing amyloid&\#x27;s role as one of the most replicated findings in medicine.

<details><summary>References</summary>
<ul>
<li><a href="https://newwww.poz.com/blog/amyloid-now">Landmark Alzheimer Paper Retracted After Investigation</a></li>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>
<li><a href="https://www.proofig.com/image-integrity-in-life-science/integrating-image-integrity-checks-into-your-editorial-workflow-a-guide-for-jour/">Integrating Image Integrity Checks into Your Editorial ...</a></li>
<li><a href="https://imagetwin.ai/solutions/publishers/">Image Integrity Screening for Publishers | Imagetwin</a></li>
<li><a href="https://www.proofig.com/image-integrity-in-life-science/seamlessly-integrating-image-integrity-checks-into-automated-publishing-systems/">Seamlessly Integrating Image Integrity Checks into Automated ...</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#image-forensics`, `#GPU-accelerated-analysis`, `#Alzheimer&\#x27;s-research`, `#scientific-publishing`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs as Socially Constructed Relationships](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that software bugs are not brute facts like speed or memory use but socially constructed judgments about the relationship between a program and its users and maintainers. This matters because it challenges the assumption that bugs are objective defects that better engineering could eliminate.

**「Solution」** The author’s example is a “bug feature”: he hid onboarding settings users could not manage, but users reported a “weird intermittent visual bug” because a colleague could see them, so the change was reverted as a fix. He places missing functionality and “you’re holding it wrong” cases on the same spectrum—users care that something does not work, not whether it was attempted—while professional tools like Linux may let only skilled users decide what counts as a bug. He argues even crashes and 500 errors are obvious because people agree they are bugs, not because the label exists independently of human judgment; the decisive question is which humans count, with developers defining bugs on small projects, users on larger ones, and owners or managers in big companies, sometimes favoring an enterprise customer over free users. Goedecke concludes that bug-free code is conceptually impossible because it would require developers, bosses, and users to agree perfectly on what the program should be and how it should be used.

**「Takeaway」** The broader point is that bugs are an irreducible social negotiation: teams can reduce obvious defects but cannot eliminate bug reports, which should temper self-blame and expectations about better engineers or AI agents.

**Tags**: `#software quality`, `#bug triage`, `#user expectations`, `#product management`, `#engineering culture`

---