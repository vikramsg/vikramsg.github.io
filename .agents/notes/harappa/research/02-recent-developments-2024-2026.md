# Recent Developments in Indus Script Research (2024–2026)

**Date:** 2026-11-28  
**Status:** Synthesized

Tags: **[PR]** peer-reviewed · **[PP]** preprint/report · **[REPO]** unreviewed repo/blog · **[NEWS]** news/prize · **[DISP]** critiqued/disputed

## Question we're trying to answer
- What happened in 2024–2026 (prizes, claims, papers, finds) that could help decipher the Indus script, and what holds up under scrutiny?

## What we know (high confidence)

**Overall:** there is no accepted decipherment, no new bilingual, and no new inscription of 10 or more signs from 2023–2026. In 2026 the field moved from asking "does language X fit?" to asking "can the test tell a right reading from a wrong one?".

### Tamil Nadu prize and graffiti study
- **US$1M prize** [NEWS]
  - Announced 5 Jan 2025 by CM M.K. Stalin at the Indus centenary conference in Chennai (5–7 Jan).
  - Stated criterion: decipher "to the satisfaction of archaeological experts".
  - Coverage: Smithsonian, 30 Jan 2025 — https://www.smithsonianmag.com/smart-news/officials-are-offering-1-million-to-anyone-who-can-decode-this-ancient-script-180985922/ ; BBC, 16 Jan 2025 — https://www.bbc.com/news/articles/c70q44zn18wo
  - **Status, Aug 2026: no mechanism exists for submitting or judging claims.** RMRL director Sundar Ganesan reports at least 60 claims received and no locus standi to judge them. Rajesh Rao received about 200 claim emails. Bryan Wells: "would never have to really cough up the million dollars." Source: Indian Express, A. Roychowdhury, 12 Aug 2026 — https://indianexpress.com/article/long-reads/indus-code-cracking-script-ai-statistics-10829038/ (verified)
  - The article refers to "the then DMK government"; the current government's position is unknown.
  - Also announced: a ₹2 crore Iravatham Mahadevan Chair at RMRL's Indus Research Centre (https://indusstudies.in/about), and a Sir John Marshall statue at Egmore, unveiled around 19–20 Mar 2025.
- **Rajan & Sivanantham, *Indus Signs and Graffiti Marks of Tamil Nadu: A Morphological Study*** (TN Dept of Archaeology, Jan 2025) [PP][DISP]
  - PDF: https://tamildigitallibrary.in/assets/docs/uploads/catalogue_article_file/BOK/upload/2025/08/TVA_BOK_0065888_Indus_Signs_and_Graffiti_Marks_of_Tamil_Nadu_A_Morphological_Study.pdf
  - Data: 15,184 potsherds from 140 sites, classified into 42 base signs, 544 variants and 1,521 composites.
  - Claims: "nearly 60%" of base signs have Indus parallels, and ">90%" of graffiti have parallels in **Indus graffiti** (the press turned this into "90% match with the script").
  - Method is shape comparison only. There is no per-sign match table, no control set and no statistics.
  - Critique: a gap of about 1,000 years, undated sherds, and simple marks that can arise independently — https://harappa.com/content/indus-signs-and-graffiti-marks-tamil-nadu
  - The open API at `api.tamilknowledgecampus.in/graffiti/` returns aggregates only, so the claim cannot be re-tested.
  - Vol. 2, *Inscribed Potsherds of Tamil Nadu*, appeared Feb 2026.
- **Thelunganur bowls** [NEWS]: two black-and-red ware bowls carry the same 5 graffiti signs in different orders, the longest graffiti sequence in Tamil Nadu. Times of India, 9 Oct 2026.
- **"Antiquity of Iron" claim of 3345 BCE** (Rajan & Sivanantham 2025) [PP][DISP]
  - The early dates come from **charcoal, not iron**; rice from the same trench gives about 1155 BCE.
  - Dates measured on iron itself (Mangadu and Thelunganur swords) fall around 1600–1200 BCE.
  - Source: Outlook, P.A. Krishnan, 12 Feb 2025. Not checked against the scanned primary PDF.

### Decipherment claims
- **Yajnadevam (Bharath Rao), "A cryptanalytic decipherment of the Indus script"** (self-published, 13 Nov 2024) [PP][DISP]
  - https://www.academia.edu/78867798/ ; code: github.com/yajnadevam/ScriptDerivation (~10 KB, no corpus)
  - Claims post-Vedic Sanskrit, 76 base signs, and a "unicity distance" proof.
  - Presented at the Gyan Bharatam conference, 11 Sep 2025, which produced "no credible breakthrough" (Indian Express).
  - Critiques:
    - Raghavendra arXiv:2608.02999 (§2026 wave below).
    - thewisecrab [REPO]: on a full Sanskrit parse his key scores 0.579 on real text and 0.591 on shuffled text. Correct keys lose 16.5–20.1 points when shuffled. His held-out readings lose 13.9 points under shuffle but only **4.6 under positional re-deal**, against ≥20.9 for correct keys.
    - **The same fitted procedure reads the US Constitution as "Sanskrit" at 100% on held-out text**, and random strings at 92–93%.
    - Savirinc rounds 46–47 [REPO]: null at percentile 0.29; refitting his labels does as well for Finnish and Basque.
    - Pseudonymous Reddit critique (u/TeluguFilmFile, Jan 2025): the auxiliary dictionary file `aux.txt` is an untested free parameter.
- **Raj 2026, AI-assisted Old Tamil reading**, Zenodo 24383779 (v0.7, 19 Nov 2026) [PP][DISP]
  - Reads 150 signs. Its "language contest" scores Tamil +223 and Sanskrit −13.
  - Garlapati replication, Zenodo 24579268 (verified) [PP]:
    - Moving the picture words onto the wrong signs scores the same (+224, p = 0.51).
    - Japanese family names score 60% of Tamil.
    - Tamil personal names alone score +2.9, and freshly rebuilt Tamil name lists score +4 to +49.

### Scholarship
- **Mukhopadhyay**
  - *HSSC* 10:972 (19 Dec 2023), https://www.nature.com/articles/s41599-023-02320-7 [PR]: inscriptions read as tax, licence, commodity and access-control records; the script as **non-phonetic**; **no personal names**. This contradicts the reading of Gulf seals as foreign names.
  - *HSSC* 8:193 (2021) [PR]: *pīru/pīl*, a Proto-Dravidian "tooth/tusk" word.
  - SocArXiv 10.31235/osf.io/6mb39 (v2, 4 Jul 2026) [PP]: asymmetric vessel signs read as copper-smelting crucibles. A hypothesis with no controls.
- **Frenez**
  - "Were the Cretulae from Lothal Part of an Administrative Archive?", *South Asian Studies* 40(2):214–234 (2024), https://doi.org/10.1080/02666030.2024.2401206 [PR] (citation verified): the Lothal sealings form a storehouse-management archive comparable to West Asian ones.
  - "Branding Authority", SSRN 6103846 (Jan 2026; forthcoming in *Archaeologies*) [PP]: seals as institutional branding.
- **Surdi & De Graef**, *South Asia* 48(2):256–273 (2025), https://doi.org/10.1080/00856401.2025.2488137 [PR]: four Ur III tablets naming Meluhhans (Nanaza, Samar, Ali-ahi).
  - chinmaymk audit [REPO]: two of the seals are drawn as "illegible", one is a cuneiform seal with the names lost, and one tablet has no seal. **Not one authenticated Indus spelling of a name.**
- **Jamison, Uesugi & Yamaguchi**, *Archaeological Research in Asia* 36 (2023), https://doi.org/10.1016/j.ara.2023.100486 [PR]: 827 unicorn seals; attribute combinations change over time.
- **Fuls**, "Comparison of Linear Elamite and Indus Writing Systems", *IJAS* 14(1):3–16 (2024), https://ijas.usb.ac.ir/article_8463.html [PR]
  - The two scripts are probably not related.
  - ICIT (Apr 2024): 4,674 objects, 5,659 texts, 17,993 legible signs, 713 sign types, 87% of texts read right to left.
- **Parpola**
  - Interview, 12 Dec 2025, https://www.harappa.com/content/interview-asko-parpola: still holds the Dravidian view; CISI 3.4 is pending.
  - INDOLOGY list, 10 Mar 2025: "some two dozen signs" interpreted; "complete decipherment… impossible" with the current material.

### The 2026 computational and placebo wave
Almost all of this is AI-agent-assisted and unreviewed. The signal is where independent groups converge.
- **Raghavendra, arXiv:2608.02999** (4 Aug 2026), "On the Non-Specificity of Statistical Measures…" [PP] (verified)
  - SIGIL is an artificial 3,000-text emblem system that carries meanings but has no sounds.
  - On all **6 exactly-scored** methods (out of a 54-method registry), SIGIL gets the same verdict as Indus.
  - A sequential decipherment of SIGIL reaches high dictionary coverage for English, Sanskrit and Tamil.
  - No code or data has been located.
- **Nair, arXiv:2604.17828** (20 Apr 2026) [PP] (verified)
  - 1,916 deduplicated inscriptions, 584 signs; **24% exact duplicates**.
  - Indus falls between artificial heraldic and administrative generators.
  - Replicates a Zipf slope of −1.49 and conditional entropy of 3.23 bits.
  - Code available "on request".
- **Tiwari, ACL NLP4DH 2026**, pp. 314–319, https://aclanthology.org/2026.nlp4dh-1.28/ [PR, workshop] (verified): structure "not easily explained by random generation"; no claim about language.
- **Bose, SSRN 7436801** (Sep 2026) [PP]: the order-3 predictive gain is +0.143 / +0.158 bits, but becomes **−0.088 / −0.083 once duplicates are kept out of cross-validation folds**.
- **Garlapati, Zenodo 24371567** (19 Nov 2026) [PP]:
  - The two standard editions disagree on **12.9%** of signs (details in note 03).
  - **37%** of test texts in random splits have a near-copy in the training data.
  - A language-vs-code classifier scores 0.61, against a gate of 0.80.
- **Zenil & Uthamacumaran, arXiv:2610.08861** [PP]: Indus row-break prediction has AUC 0.81 but code gain −0.075 bits/gap after embargo. Layout is recoverable; meaning is not.
- **Deep-learning OCR**: Dixit et al., *JCAA* 8(1):156–169 (2025), https://doi.org/10.5334/jcaa.175 [PR]. A sign and motif recogniser; full data available on request only.

### Round 4 web checks
- **Sequeira et al., "Novel 4400-year-old ancestral component in a tribe speaking a Dravidian language"**, *EJHG*, 24 Oct 2025, https://doi.org/10.1038/s41431-025-01963-1 [PR]
  - 29 Koraga samples.
  - The "4,400 years" figure is the median of an admixture range spanning about 5,988–2,800 BP.
  - ADMIXTURE at K=8 is labelled "Proto-Dravidian".
  - **No Indus Periphery link in the best admixture graph.**
  - **The Jan 2026 correspondence is not about the genetics.**
    - Sitaraman, s41431-025-01997-5 (8 Jan 2026), disputes one sentence dating Indo-European arrival to the 2nd millennium BC.
    - The authors reply that this is the consensus: s41431-025-01998-4 (9 Jan).
    - Sitaraman's rejoinder: s41431-026-02056-3 (20 Feb).
  - No formal critique of the genetics found.
- **Meluhhan loanwords**
  - No new peer-reviewed etymology for 2023–26. Parpola points Aug 2026 queries back to Parpola & Parpola 1975.
  - The only robust parallel is sesame (Sumerian/Akkadian *ellu* ~ Dravidian *eḷḷu*).
  - Savirinc round 51 [REPO], a preregistered test of 11 proposed loanwords: "no family attributable".
  - **A loanword never gives an Indus sign its sound value.**
- **Re-imaging**
  - No RTI, multispectral or micro-CT study of doubtful Indus signs exists. The nearest is a Kanmer 3D-scanning poster (EASAA 2010).
  - Fuls 2024: about 9.5–9.7% of ICIT sign positions are illegible.
  - Estimate (extrapolation): re-imaging could resolve about 3–6 of the 12.9 points of disagreement, at most about 8–10. The rest is editorial classification.

### Finds, 2023–2026
- **Rakhigarhi** [NEWS]
  - A 7-sign elephant sealing is still unpublished (The Hindu, 29 Sep 2022).
  - 2025–26 season: 8 burials on Mound 7; no inscriptions reported (PIB PRID 2276489).
- **Mohenjo-daro** [NEWS], Sindh archaeology dept with Kenoyer: the perimeter wall dates to about 2700–2600 BCE, with Kot Diji layers below (Arab News, 22 Mar 2026). No seals reported.
- **Gulf** [PR]
  - The Umm al-Quwain seal (*PAM* 33, 2024) is Dilmun type, not Indus.
  - Bahrain tokens (*JNES* 85(1), 2026) carry Dilmun cuneiform.
  - Rahmstorf (MAAO 9, 2023): a possible Indus cube weight at Nippur.

## Open or contested
- Whether the 2024–25 Tamil Nadu graffiti similarity means anything beyond shape coincidence: there is no control comparison, and the data cannot be exported.
- Mukhopadhyay's "no names" thesis against the Laursen/Vidale/Parpola reading of Gulf seals as foreign names. Both remain untested against each other.
- Whether any 2026 AI-agent repo results survive human review. None is peer-reviewed.
- Who will judge the Tamil Nadu prize, and whether it still stands under the new government.

## New words added to glossary
- None. Proposed, pending approval: *placebo control*, *unicity distance*, *sealing*.

## Next question
- Which of these claims can we test ourselves on open data? See note 03.
