# What Would Unlock a Decipherment

**Date:** 2026-11-28  
**Status:** Synthesized

Tags: **[PR]** peer-reviewed · **[PP]** preprint · **[REPO]** unreviewed repo · **[DATA]** we computed it · **[X]** our extrapolation

## Question we're trying to answer
- What cracked comparable scripts from 2022 to 2026, how much Indus material is still unpublished, and what concrete discovery or result would move Indus from structure to sound values?

## What we know (high confidence)

### Neighbouring decipherments: what transfers
- **Linear Elamite**: Desset, Tabibzadeh, Kervran, Basello & Marchesi, *ZA* 112(1):11–60 (2022), https://doi.org/10.1515/za-2022-0003 [PR]
  - The bilingual Puzur-Šušinak inscriptions "never translate" each other. They yielded only about 12 values (Bork 1905 onward; Fuls 2024).
  - The key was a set of **unprovenanced silver beakers**. Their texts share titles and whole clauses with Elamite cuneiform inscriptions of Sewe-palar-ḫuḫpak.
  - **3 names** guessed from historical context (Šilhaha, Eparti II, Napireša) gave about 9 values. In 13 steps this grew to **72 signs covering 96.3%** of 1,890 tokens.
  - It also relied on a known language (Elamite) and on texts up to about 160 signs long.
  - Still disputed:
    - Dahl, *Akkadica* 2023: Linear Elamite was a new creation, not descended from Proto-Elamite.
    - Mäder (second-hand report): about 30% of signs are logograms.
    - The beakers have no provenance.
    - Marchesi, *East and West* 2026: "many questions remain open".
  - Fuls 2024 (*IJAS* 14(1)): Indus conditions are "less favourable". Long texts are only 8% of the corpus, and no proper names from the period are known.
- **Proto-Elamite**: Born, Monroe, Kelley & Sarkar [PR] — 2019 (https://aclanthology.org/W19-2516.pdf), 2021 (https://aclanthology.org/2021.findings-acl.362.pdf), 2022 (https://aclanthology.org/2022.emnlp-main.620/), 2023 (arXiv 2502.00090), and *NEA* 88(4) 2025.
  - Partly decoded **without knowing the language**:
    - sign clusters from context (name signs, livestock);
    - image-plus-context embeddings that find variant forms of the same sign and show complex signs are compositional;
    - header / entry / total structure;
    - disambiguating which numeral system is in use.
  - This was helped by long accounting texts of about 27 signs, full of numbers.
- **Unknown Kushan script**: Bonmann, Halfmann, Korobzow & Bobomulloev, *TPS* 121(2):293–329 (2023), https://doi.org/10.1111/1467-968X.12269 [PR]
  - Cracked through a Bactrian bilingual (Almosi) and trilingual (Dašt-i Nāwur), the name Vema Takhtu, and the title "king of kings". The script has only 25–30 signs.
  - Sims-Williams 2025 and Halfmann et al. 2026 (*TPS*, doi:10.1111/1467-968x.70032) reassign the language to **Bactrian**. Most sign values survive.
- **Computational decipherment** [PR]
  - Every method that recovered sound values needed a **known related language and lexicon, and usually word boundaries**:
    - Snyder–Barzilay–Knight 2010 (Ugaritic);
    - Luo et al. 2019 and *TACL* 2021 (Linear B, Gothic; for Iberian, no strong support for Basque);
    - Tamburini, *Front. AI* 2025.
  - Grouping variant sign forms works without a language: Corazza et al., *PLOS ONE* 17(7):e0269544 (2022), for Cypro-Minoan, scores top-1 0.69 / top-2 0.81.
  - Ithaca (2022) and Aeneas (*Nature* 2025, 176k Latin inscriptions) restore and date texts in known languages. They do not decipher.
  - No accepted decipherment exists for Linear A, rongorongo or Voynich.
- **Methods that transfer to Indus, ranked:**
  1. Grouping variant sign forms with image-plus-context models.
  2. Parsing texts into positional slots.
  3. Clustering with object type as a covariate.
  4. Treating complex signs as compositions.
  5. Numeral constraints.
  6. Planted-answer and null controls.
  7. Cognate matching, but only as a falsification test.
- **Preconditions that do not transfer** (Indus has none of them): a bilingual, datable names, a known language, long texts, a small set of signs, word dividers, long accounting texts with numbers.

### Achievable at Indus scale
The corpus has about 2,270 distinct texts, about 13–18k tokens, a mean of 4–5 signs per text, about 400–700 sign types, no word division and an unknown language.

| Level | Status |
|---|---|
| (a) Grouping variant forms and consolidating the sign list | **Achievable now, partly.** The 12.9% disagreement between editions is the main bottleneck. Tested on K&P's drawn variants, context alone agrees with M77 about 70% of the time, and only at ≥20 occurrences per variant (notes 03, 06). |
| (b) Structural segmentation (slots, closers, numeral + counted item) | **Partly done** (note 04). |
| (c) Meaning classes from context, images and object type | **Weak.** Copper tablets tie whole strings to images, not single signs. |
| (d) Sound values | **Not achievable without external anchors.** |

### The hidden corpus
- **Published vs total** [PR], from Fuls 2022 (review of CISI 3.3, *IJAS* 12(2)):
  - The CISI volumes publish **4,093** inscribed objects: vol. 1 has 1,244, vol. 2 1,358, vol. 3.1 1,290, vol. 3.2 198 and vol. 3.3 3.
  - The total is **at least 4,674**.
  - **So about 581 objects are known but not printed**, awaiting CISI 3.4.
- **ICIT objects with no CISI number: 620 of 4,695** [DATA]:
  - Dholavira 228 (CISI has essentially none);
  - Harappa 188, of which 144 are pottery graffiti;
  - Mohenjo-daro 50;
  - Rakhigarhi 9, Kanmer 8, Farmana 7, and others.
- **Harappa's HARP excavations, 1986–2007:** ICIT holds 598 of the 1,063 CISI 3.1 numbers in the range H-1521–2583. The gaps are mostly objects without inscriptions [DATA].
- **Finds after 2010:** open-indus `new_finds` checked about 190 objects. **Only 12 are genuinely new and 2 readable**: a Binjor seal `M1 M342 M1` and a Khirsara graffito [REPO].
- **Excavated but never reported:** no source counts these. Our estimate is tens to a few hundred objects, mostly short [X].
- **No long texts are known or expected.** The maximum is 24–26 signs, on moulded prisms.
- **Most valuable unpublished material:**
  1. **Dholavira**: about 225 seals and about 60 sealings from one stratified site. It is the only place where a proper test of seals against their impressions could be run.
  2. Harappa: the HARP seasons of 2008–10 and the 188 objects without CISI numbers.
  3. Rakhigarhi: only 12 objects in ICIT despite recent seasons; a 7-sign sealing remains unpublished.
  4. CISI 3.4.
- **Gulf and Mesopotamia:** ICIT has 42 objects from West and Central Asia. **Savirinc round 50 found no Indus-sign seal impressed on any inscribed cuneiform tablet** [REPO].
- **The round Gulf seals' foreign sign order holds on a third transcription** (KP79 Round 2, note 06) [DATA]
  - 14 round Gulf-type seals use ordinary Indus signs (98% are known), but **only 34% of their sign pairs occur in the heartland, against 81%** (length-matched null, p = 0.0005).
  - Non-round Indus-type objects found abroad are normal (74%, p = 0.30).
  - In West Asian texts M1 is the most frequent sign (8.5%), against 0.5–0.8% in the heartland.
  - This is still the best evidence that Indus signs were used to write non-Indus sequences, possibly foreign names. It is now confirmed across M77, ICIT and KP79, but on only 14 texts.
- **The text shape points to a label genre** (note 04 §6). The closed final slot best matches Ur III seal legends, whose final word is a title or relation word. Any anchor-based decipherment should expect seal texts to be names plus titles or classifiers, not sentences.

### Quantified unlock conditions
| Route | Threshold | Source |
|---|---|---|
| **External anchor (the only realistic route)** | ≥10 sound values anchored outside the texts and confirmed on held-out texts | open-indus README [REPO] |
| | A name-pair cross-check needs **about 15 pairs** for power near 1.0, or 0.8 at 10 pairs (calibrated on Ur III) | open-indus `docs/prereg/anchor_crossread.md` [REPO] |
| | 10 values cover only about 2 runs of ≥4 signs in M77 | open-indus [REPO] |
| | **About 40 anchored signs** to read texts at Indus density (72% recovery) | Savirinc round 32, exploratory [REPO] |
| Seal-length bilinguals | Each covers "only a few signs" | Parpola, Dec 2025 |
| | So 2–3 non-overlapping bilinguals of about 4–5 signs would give about 10 values. If text cores are word-signs, a name may anchor a word rather than a sound. | [X] |
| Known language + word division | ≥16.5 tokens per sign with word boundaries (≤528 sign types), ≥21 without (≤414). Indus has 541 types, 16.1 tokens per sign, and 52% of signs occur ≤2 times. | Savirinc round 63b, language supplied [REPO] |
| Without a related language | ≤~5% of tokens recovered; "more texts barely help" | IBDB [REPO] |
| Corpus growth alone | Not sufficient. A joining-sign test would need about 4× the texts. | Garlapati, Zenodo 24371567 [PP] |
| Internal route (Parpola) | "Some two dozen signs" interpreted; further progress "very difficult" | Parpola, INDOLOGY, 10 Mar 2025 |
| Reference class | Of 26 deciphered scripts, the rule "external names or values, or a known language plus word division" fits 24–26. **No script has the Indus profile.** | open-indus [REPO] |

**Most plausible unlock:** a dated object or archive that pairs an Indus inscription with a cuneiform or Linear Elamite personal name. The likeliest places are Gulf, Susa or Ur III contexts. Several such pairs would be needed, roughly 10–15, to reach the anchor threshold [X].

### Highest-payoff work we can do now (open data only)
1. **Calibrate the arrow/jar split.** Run Hale's pipeline unchanged on Ur III seal legends and Linear B, to tell a noun-class marker from fixed collocations.
2. **Predict numeral profiles out of sample.** Fit them on `splits_v2` training families and predict held-out families, scored against control signs of matched frequency.
3. ~~Score frozen predictions against KP79.~~ **Done for Garg** (note 06). P3, his main falsifier, passes (74% vs 25–36% under shuffling), as do P7–P9. P1 and P2 pass only after merging KP's three jar ranks, and P4–P6 depend on how his wording is read. Caveat: KP79 mostly re-transcribes the same objects, so this shows the predictions survive a different transcription, not that they hold on new objects. Toppe's sealed predictions remain to be scored.
4. **Group variant sign forms** with image-plus-context models. Sign drawings are at `indusscript.in/assets/images/<n>.png`. Model on Proto-Elamite and Cypro-Minoan methods.
5. **Test the Tamil Nadu graffiti claim properly.** This would need sequences per sherd from RMRL, plus a control set of random geometric marks.
6. **Request legitimate access** from ICIT (A. Fuls) and RMRL (IDF-80), to escape the scrape and licence problems.
7. **Find Koskenniemi & Parpola, *Documentation and Duplicates of the Texts in the Indus Script*** (Helsinki 1980, ISBN 951-45-2149-8). It holds the KP↔Mahadevan cross-reference that would link the remaining 58% of KP79 (2,355 objects), including Lothal, Kalibangan, Chanhudaro, the small sites and West Asia. It is not online, so this means a library or interlibrary-loan request.

## Open or contested
- Whether the beaker-style route could work for Indus: an unprovenanced object carrying Indus signs alongside a known name. Any candidate would face authenticity disputes, as the Linear Elamite beakers did.
- Parpola's position that "a bilingual is exaggerated" and internal evidence can suffice, against the 2026 repos' view that sound values are "unreachable without a bilingual".
- Whether Indus text cores are logograms (open-indus: 34% of cores are a single sign). If so, a name anchors a word rather than a sound, and phonetic recovery is harder still.

## New words added to glossary
- None. Proposed, pending approval: *biscriptual / digraphic*, *external anchor*, *logo-syllabic*, *Proto-Elamite*, *Linear Elamite*.

## Next question
- Of the "work now" list, which is the cheapest real test? With #3 done, it is #1: run the arrow/jar and closed-final-slot analyses unchanged on Ur III seal legends.
