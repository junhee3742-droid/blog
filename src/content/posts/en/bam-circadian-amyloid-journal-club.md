---
title: "[Journal Club] The Brain's Night-Shift Cleanup Crew: How Border-Associated Macrophages Clear Amyloid on a 24-Hour Clock"
subtitle: "Immunity 2026 · Inside Beth Stevens' lab study showing BAMs scavenge amyloid-beta 11-fold faster than microglia via Bmal1 and CD206"
description: "Why do circadian disruption and poor sleep raise Alzheimer's risk? A journal club breakdown of the November 2026 Immunity study from Beth Stevens' lab showing how brain border-associated macrophages (BAMs) rhythmically clear amyloid-beta via Bmal1 and CD206."
date: 2026-12-21
lang: en
category: science
tags:
  - journal-club
  - neuroimmunology
  - border-associated-macrophages
  - circadian-rhythm
  - alzheimers
  - sleep
draft: true
cover: /images/posts/cover_bam_circadian.jpg
coverAlt: "Neuroni observing brain border-associated macrophages sweeping amyloid-beta droplets along a blood vessel under a 24-hour circadian clock"
translationKey: bam-circadian-amyloid-journal-club
---

![Happy](/stickers/happy.svg)

By now, most people have heard that chronic sleep loss and circadian disruption increase the risk of Alzheimer's disease. For years, neuroscience has explained that link primarily through **glymphatic fluid drainage** during sleep or waste clearance by parenchymal **microglia**.

> In November 2026, a study published in *Immunity* by Helena Barr, Beth Stevens, and colleagues at Boston Children's Hospital and the Broad Institute added a major new piece to this puzzle. Immune cells stationed along the brain's blood vessels and meninges, known as **border-associated macrophages (BAMs)**, run on a tight 24-hour clock that peaks during the rest phase to scavenge fluid-borne amyloid-beta (Aβ). Disrupting that clock significantly worsens vascular and leptomeningeal amyloid pathology.

Think of parenchymal microglia as **neighborhood street sweepers** patrolling inside brain tissue, while BAMs act like a **night-shift filtration plant** stationed right at the city's drainage pipes, ramping up pumps during rest to pull waste out of circulation. Drawing on the peer-reviewed *Immunity* abstract (PMID 43044601) and the detailed quantitative methods from the authors' open-access preprint (PMC12713129), let's unpack how this border-immunity clock works and where its limits lie.

---

## 1. Mapping the 24-hour schedule of brain immune cells

The authors started with a straightforward question: among all immune populations residing in the brain, which cells actually keep the strongest 24-hour transcriptional rhythm?

To answer this cleanly, they profiled adult C57BL/6J mouse brain immune cells at four time points across the day-night cycle: **ZT0 and ZT6** (the light/rest phase for nocturnal mice) and **ZT12 and ZT18** (the dark/active phase), generating a single-cell RNA sequencing atlas of **70,073 cells** (3 mice per time point). To avoid artifactual activation during tissue processing, they included transcriptional and translational inhibitors throughout dissection and labeled intravascular leukocytes with CD45-PE right before perfusion to exclude blood contamination.

![Idea](/stickers/idea.svg)

One cell type stood out immediately:

* **BAMs are the brain's most rhythmic immune cells:** Pseudobulk DESeq2 comparisons between ZT0 and ZT12 identified **144 differentially expressed genes (DEGs)** in BAMs, the highest of any brain immune population even after cell-number-matched subsampling. By comparison, parenchymal microglia showed roughly half as many diurnal DEGs.
* **Rest-phase specialization for endocytosis:** Rather than classic inflammatory programs, the genes peaking in BAMs during the rest phase were heavily enriched for **clathrin-mediated endocytosis (CME)** and scavenger machinery, including *Mrc1*, which encodes the mannose receptor **CD206**.

---

## 2. Scavenging Aβ 11-fold faster than microglia, peaking at rest

To test whether transcriptional rhythms translate into functional cleanup, the team exposed acutely isolated brain immune cells for 30 minutes to fluorescently labeled **pHrodo-Aβ1-42 fibrils** and fluid-borne substrates (dextran and ovalbumin, OVA).

![Surprised](/stickers/surprised.svg)

| Metric (Acute 30-min Ex Vivo & In Vivo Assays) | BAMs | Microglia / MDMs | Statistical Result |
| --- | --- | --- | --- |
| **pHrodo-Aβ1-42 uptake** | **11-fold higher than microglia**, **4-fold higher than MDMs** | Baseline | *F*2,18 = 256.56, *p* < 0.0001 (n = 10) |
| **Diurnal Aβ1-42 modulation (ZT0 vs. ZT12)** | **+28% higher** at rest onset (ZT0) | No consistent diurnal rhythm | *p* = 0.0372 (n = 5/time point) |
| **Diurnal OVA fluid-borne uptake** | **27.5% drop** at ZT12 vs. ZT0 (95% CI 21.9–33.1%) | No consistent diurnal rhythm | *p* = 0.0071 |
| **In vivo Aβ engulfment (pre-plaque 5xFAD, P61–63)** | Higher % Aβ+ BAMs & signal at **ZT6 (rest)** vs. ZT18 | No significant diurnal difference | % Aβ+ *p* = 0.0014; intensity *p* = 0.0059 |

Notably, BAMs showed no advantage when challenged with larger phagocytic *E. coli* BioParticles, underscoring that their specialty is **rapid endocytosis of fluid-borne soluble/fibrillar waste** rather than bulk bacterial phagocytosis.

Two control experiments confirmed this rhythm is truly circadian rather than merely light- or sleep-driven: the ZT0-to-ZT12 drop persisted in **constant darkness** (CT0 vs. CT12), and 6 hours of acute sleep deprivation showed no interaction with time of day (*p* = 0.9988).

---

## 3. The molecular machinery: *Bmal1* and the CD206 gatekeeper

### CD206 (*Mrc1*): the essential endocytic receptor
BAMs accounted for roughly **90%** of all CD206+ cells recovered from healthy adult brain and leptomeninges. Surface CD206 levels on BAMs were significantly higher at ZT0 than ZT12 (*p* = 0.0033). Deleting *Cd206* completely (*Cd206* KO) **abolished BAMs' Aβ-scavenging advantage** over microglia and MDMs (*p* < 0.0001) and cut OVA uptake by **nearly 90%**, without altering BAM numbers or *E. coli* phagocytosis. Even heterozygous mice (*Cd206* ko/wt), which lost ~40% of surface CD206, lost their ZT0-versus-ZT12 rhythmicity altogether (*p* = 0.0380).

### *Bmal1* conditional knockout and vascular amyloid pathology
To turn off the intrinsic clock selectively in BAMs, the authors crossed *Pf4Cre* with *Bmal1* floxed mice (*Pf4ΔBmal1*). *Pf4Cre* recombines in nearly all BAMs and ~25% of monocyte-derived macrophages, while sparing over **98% of microglia**.

| Experimental Condition | Diurnal Scavenging Rhythm (ZT0 vs. ZT12) | Surface Markers & Uptake | 5xFAD Plaque Pathology (4 Months, P120) |
| --- | --- | --- | --- |
| **Young Adult Control BAMs** | **26.4% ± 5.2% drop** at ZT12 (*p* = 0.0009) | High rest-phase CD206 | Baseline |
| **BAM *Bmal1* KO (*Pf4ΔBmal1*)** | **8.0% ± 4.6%** (*p* = 0.11, rhythm abolished) | Lower surface CD206 (*p* = 0.0391); BAM count unchanged | **Increased leptomeningeal plaque density** (*p* = 0.0108) & **worse cortical/LM vascular (CD31+) plaques**; parenchymal plaque load unchanged |
| **Aged Mouse BAMs (2 Years Old)** | Amplitude narrowed from **~30% to ~10%** (*p* = 0.0227 vs. adult) | **~50% lower CD206** (*p* = 0.0018), **~2× higher MHC-II** (*p* = 0.0015), **~30% lower Aβ uptake** (*p* < 0.0001) | Blunted border clearance and diurnal timing with age |

The pathological specificity in 5xFAD mice is striking. Deleting *Bmal1* in BAMs did **not** change total parenchymal plaques in the cortex or hippocampus, nor did it alter APP levels. Instead, it specifically increased **leptomeningeal plaque density** and **perivascular/vascular (CD31-colocalized) amyloid burden** in cortex and leptomeninges, closely resembling cerebral amyloid angiopathy (CAA).

---

## 4. Aging delivers a double hit

Comparing 2.5-month-old adult mice with 2-year-old aged mice revealed **289 differentially expressed genes** in aged BAMs, marking a clear functional shift:

* **Loss of cleanup machinery:** Core endocytosis genes (*Itsn1*, *Mrc1*, *Cltc*, *Dab2*) declined, surface CD206 dropped by **nearly 50%**, and acute Aβ uptake fell by **~30%**.
* **Shift toward antigen presentation:** Meanwhile, MHC-II genes (*H2-Ab1*, *H2-Aa*, *H2-Eb1*) and interferon-gamma pathways rose, **nearly doubling** surface MHC-II protein on aged BAMs.
* **Flattened clock:** The diurnal scavenging swing shrank from **~30%** in young adults to **~10%** in aged mice.

With age, BAMs appear to shift away from quiet, rhythmic waste disposal toward a more blunted, antigen-presenting state.

---

## 5. Journal club critique: strengths and key caveats

![Thinking](/stickers/thinking.svg)

In a lab meeting, four discussion points jump out immediately:

**1. A natural partnership with glymphatic clearance**
This study fits seamlessly alongside the glymphatic model. As cerebrospinal fluid flushes solutes along perivascular channels during rest, BAMs lined up along those exact vessels ramp up CD206-mediated endocytosis right on schedule to capture and clear incoming Aβ.

**2. *Pf4Cre* specificity**

![Caution](/stickers/caution.svg)

As the authors transparently note, while *Pf4Cre* avoids microglia (<2% recombination), it also targets bone-marrow megakaryocytes and ~25% of monocyte-derived macrophages. The team verified that 5xFAD bone marrow lacked detectable human APP and brain APP was unchanged, reducing concern about platelet-derived amyloid artifacts, though even more BAM-selective genetic drivers will be valuable for follow-up work.

**3. Mouse-only data and nocturnal-vs-diurnal biology**
No human experimental data were generated in this study. Because mice are nocturnal, their rest phase occurs during the light period (ZT0–ZT6), opposite to diurnal humans. Although conserved clock-binding E-box motifs exist in the human *MRC1* promoter and prior human datasets suggest declining border endocytosis with age, direct confirmation of rhythmic Aβ scavenging in human BAMs remains an open question.

**4. Translational relevance to CAA and ARIA**
While 5xFAD is an aggressive amyloid-overproduction model that does not capture the full spectrum of human Alzheimer's disease, **vascular amyloid (CAA)** is directly tied to **ARIA (edema and microhemorrhages)**, the major safety bottleneck of current anti-amyloid antibodies. Restoring BAM circadian timing or CD206-driven vascular clearance could eventually represent an orthogonal strategy to protect brain vessels.

---

## Summary

![Thumbs up](/stickers/thumbs-up.svg)

* **Brain border-associated macrophages (BAMs)** display the strongest 24-hour transcriptional rhythm among brain immune cells (144 ZT0 vs. ZT12 DEGs) and scavenge acute Aβ1-42 **11-fold more efficiently than microglia**.
* Clearance peaks during the rest phase (+28% Aβ uptake) and depends on the circadian clock gene ***Bmal1*** and the endocytic scavenger receptor **CD206**.
* Deleting *Bmal1* in BAMs selectively worsened **leptomeningeal and perivascular amyloid pathology** in 5xFAD mice without changing parenchymal plaque load, and natural aging similarly cut BAM CD206 by ~50% while flattening diurnal rhythms.
* Although demonstrated in mice, these findings provide a compelling neuroimmune mechanism linking circadian disruption, aging, and vascular amyloid accumulation.

> **Disclaimer:** This journal club note summarizes and discusses recent scientific research for educational purposes and does not constitute medical advice, diagnosis, or treatment.

---

## References

* Barr, H. J., Caldwell, S. K., Colville-Reimertz, J. M., Depp, C., et al., & Stevens, B. (2026). Brain border-associated macrophages rhythmically scavenge amyloid-beta and regulate vascular amyloid pathology. *Immunity*, published online November 17, 2026. [DOI: 10.1016/j.immuni.2026.10.014](https://doi.org/10.1016/j.immuni.2026.10.014) · [PubMed (PMID: 43044601)](https://pubmed.ncbi.nlm.nih.gov/43044601/)
* Barr, H. J., et al. (2025). The circadian clock regulates scavenging of fluid-borne substrates by brain border-associated macrophages (*bioRxiv* preprint v1; source of detailed quantitative methods and assay values). [PMC12713129](https://pmc.ncbi.nlm.nih.gov/articles/PMC12713129/) · [DOI: 10.64898/2025.12.08.693074](https://doi.org/10.64898/2025.12.08.693074)
