# KP79: The Koskenniemi & Parpola 1979 Corpus, Digitized

**Date:** 2026-11-29  
**Status:** Synthesized (KP79 Rounds 1–2)

Tags: **[DATA]** we computed it from the raw files · **[EXT]** external source · **[REPO]** unreviewed repo

**Caveats:**
- Our scripts sat in the session scratchpad (`kp79-r1/`, `kp79-r2/`, with a shared cleaned table built by `kp79-r2/clean/make_clean.py`). It is temporary and the scripts may be gone.
- KP79 mostly re-transcribes objects already in M77 and ICIT, so agreement across the three shows robustness to a different transcription, **not** an independent sample.

## Question we're trying to answer
- What is in the newly digitized KP79 corpus, how reliable is it, and do our structural findings hold on it, including at sites outside Mohenjo-daro and Harappa?

## What we know (high confidence)

### The repo and its provenance
- **Repo:** `github.com/koskenni/indus`. A single commit `60f6e28` by Kimmo Koskenniemi (professor emeritus, Helsinki; HFST), 2026-11-17. It has **no LICENSE**, and we found no announcement anywhere (INDOLOGY list for Nov 2026, harappa.com, web search) [EXT].
- **Source book:** Koskenniemi & Parpola, *Corpus of Texts in the Indus Script* (Helsinki, Research Reports 1, 1979). **CC BY** according to Helda's own metadata (`dc.rights = cc_by`, open access), at http://hdl.handle.net/10138/342677 [EXT]. Attribute Koskenniemi & Parpola if we reuse the TSVs.
- **Contents** [DATA]:
  - `corpus_inscriptions.tsv`: 4,066 rows.
  - `corpus_signs_long.tsv`: 18,381 tokens, of which 16,001 are real signs and 2,380 are damage or uninscribed markers.
  - `sign_list.tsv`: 687 entries over 401 ranks, of which 392 are used; 654 distinct (rank, variant) pairs.
  - 114 proof sheets, and a pipeline with pickles that we did not open.
  - The pipeline **cannot be re-run**: stages are missing and paths are hard-coded to `/tmp/claude-1000/…`, so it was built in an AI-assisted session.
- **Encoding:**
  - Sign IDs are the 1979 ranks. `variant_code` is the 1965 code of the best-matching drawn variant.
  - Text is in reading order, with the rightmost sign first.
  - `*` marks an uncertain reading.
  - Ranks 395–400 are damage markers and 401 is an uninscribed object.
  - `lines_code`: blank = one line, 2/3 = lines, 6/7 = sides, 9 = other.
  - The meanings of `type_code` and `icon_code` are only in the 1973 concordance, which is not online.
- **Counts** [DATA]: mean length 4.52 signs, maximum 28 (inscription 1583). 2,660 distinct real-sign texts. The most repeated is `209 86 119 62 217`, 31 times.

### OCR error catalogue [DATA]
- **About 12 of the 26 low-confidence tokens are wrong:**
  - 7 tokens read as "sign 350" are a glyph missing from the sign list.
  - 2 are ink smudges (1290 position 9; 2826 position 8).
  - 3 are the hatched "?" damage glyph misread as a sign (3539, 4504, 7030).
  - We flagged 11 and relabelled one (7030 pos 1 → 395).
- **233 more tokens are weak matches** (match distance 0.2–0.3) and are not flagged. Treat signs 119, 255, 350 and 55/558 as unverified.
- **The `/` boundary marker comes from a hard 115 px gap cutoff.** About 63 are spurious and 10 real boundaries are missed. Use `lines_code` plus the largest gaps instead: that reproduces `/` in all 678 texts where its count is right, and hits all 191 of 191 side breaks recorded in M77.
- **Underline detection varies by page**, from 3.2% to 26.8%.
- Variant code 714 is shared by ranks 319 and 357.

### Linking to M77 and ICIT
- **The book has no concordance.** It defers the KP↔Mahadevan cross-reference to the 1980 volume (§3.4), which is not online [EXT].
- **An ID-based link works for 42% of the corpus (1,711 objects)** [DATA].
  - Rule: Mohenjo-daro KP number = M77 text number; Harappa M77 = KP + 1000; plus a check that the object types agree.
  - Source: the CISI "Basic data" second column, as used in open-indus `old_registers`.
  - Validation: 74% of linked pairs have equal sign counts, against 13.7% after shuffling.
- **The other 58% (2,355 objects) cannot be linked by ID:**
  - 0001–0999 and 4000s (Mohenjo-daro and Harappa);
  - 5xxx Chanhudaro;
  - 6xxx Lothal;
  - 7xxx Kalibangan;
  - 8xxx other sites;
  - 9xxx West Asia.
  
  Matching sign text against M77 site labels confirms the site blocks (Lothal 28/31, Kalibangan 13/14, Chanhudaro 8/9). Matching on metadata alone is useless: 88% of objects have 5 or more candidates.
- **Crosswalk to M77** (held-out half, 50 splits) [DATA]:
  - 93.9% of tokens mapped.
  - 84.4% agreement by rank, 88.0% by drawn variant.
  - By site: Mohenjo-daro 86.8%, Harappa 79.2%. By object: seals 86.7%, tablets 66.3%.
  - It independently confirms the corrected pairing of the five fish signs (KP60=M65=W235, KP62=M67=W240, KP58=M72=W233, KP50=M59=W220). KP rank 56 is a coarse fish class.
- **KP79 is not an independent third witness** [DATA, EXT]:
  - Where M77 and ICIT disagree, KP79 follows M77 **64–68%** of the time, follows ICIT 13–24%, and neither 10–19%. The pattern holds whether M77 or ICIT is used as the reference.
  - The book itself says it revised its texts "taking into account the divergencies of Mahadevan's edition".

### Angle A: does context recover K&P's own allograph key? [DATA]
- **Different signs separate almost perfectly** (99.2% of pairs; power ≥0.94 at 20 occurrences each).
- **Variants within a rank only partly do:**
  - About 70% agreement with M77's split-or-merge decisions (75% when stratified by site and object type), on 20 labelled pairs.
  - 80–88% when the rarer variant has at least 20 occurrences; 43% below that.
- **Splits recovered:**
  - rank 86 (variant 126 → M162, variant 127 → M169);
  - rank 123 (variant 3 → M102, variant 766 → M89);
  - rank 124 (variant 4 → M104, variant 767 → M95);
  - rank 121 (M86 / M97 / M98);
  - rank 210 (M204 / M205).
- **Instructive false alarm: M267 (KP 383).** Variant 420 opens a text 85% of the time, against 56% for variant 162. This is a variant whose use depends on position, which is how real allographs behave, but a context test calls it "distinct".
- **The test also fires on site and object-type differences** (64–75% of controls), so "distinct" means a different distribution, not a different sign.
- **Converse test:** context keeps K&P's separate ranks apart for the jar (324/325/326), M86, M59 and M15. The only candidate over-split by K&P is 123.766 vs 147.10 (both M89).

### Angle B: lines and sides [DATA]
- **Two-sided tablets and sealings are a two-field formula:**
  - side 1 ends in a closer 79% of the time, most often M176;
  - side 2 ends in **M328 in 70%** of cases and starts with stroke signs.
- **Signs before a boundary are closers:** sides 0.74 vs a random-gap null of 0.25 (z +25.6); lines 0.44 vs 0.16.
  - Signs after a boundary are rarely openers: 6% against 23–28%.
  - The sign pair across a boundary is attested in single-line texts only 30–39% of the time, against 77% for internal pairs.
  - Controls: shifting the boundary by one sign gives null or below; splitting single-line texts at their largest gap gives no effect.
- **Lines on seals are mixed:** about 60% behave like text endings.
- **Caveat:** sides are mostly on tablets and sealings, lines on seals.

### Angle C: the shape of a text [DATA]
- **Closed final slot:**
  - H(last) − H(first) = **−1.61 bits** (z = −25.7). The reversed corpus mirrors it, and it holds in every stratum.
  - The five most common final signs end 52% of texts; the five most common first signs start 26%.
- **Position profile** (entropy deficit vs shuffled texts, length 5): 0.26 / 1.00 / 0.41 / 0.02 / 1.68 bits.
  - The last position is fixed.
  - The second position is fixed by an opener + M99/M123 formula.
  - The middle is free. It is **not a rigid template**.
- **Not suffixing morphology:**
  - After family dedup, the extra predictability at the end disappears (+0.01 bits).
  - Removing six closers shrinks the gap from −1.58 to −0.36 bits.
- **Closest control: word sequences of Ur III seal legends** (−1.10 bits). The suffixing languages tested sit at −0.25 to −0.73 (Tamil, Finnish, Sanskrit, Linear B syllables). Ur III legends end in a title or relation word.
- **Segmentation recovers formulae, not morphemes:** M267+M99 (217), M347+M342 title + jar (93), M336+M89, M342+M1.
  - The jar is split off from the sign before it 74% of the time.
  - Stability is κ 0.82 across bootstraps and 0.69 across family splits.

### Angle D: grammar across sites, Garg's predictions, regional differences [DATA]
- **Arrow vs jar** (arrow-final after a fish, M89 or M155 head, vs after other heads):

  | Region | Family heads | Other heads | Fisher p |
  |---|---|---|---|
  | Linked Mohenjo-daro / Harappa | 51% | 1% | |
  | Unlinked Mohenjo-daro / Harappa | 30% | 0% | |
  | Lothal | **85%** | 4% | 4e-9 |
  | Kalibangan | 3/5 | 0/30 | |
  | Chanhudaro | 36% | 0% | |
  | All outside Mohenjo-daro / Harappa | 59% | 2% | 4e-14 |

  Reading M77 directly, with no crosswalk, agrees.
- **M1 follows only the jar:** 77 of 91 M1 tokens follow a jar, and none of 56 arrows is followed by M1 (Lothal 10/11, Kalibangan 5/5).
- **Fish + jar continues:** 88% outside Mohenjo-daro / Harappa, against 34% after other heads; Lothal 10/10.
- **"Tall stroke → M328" is Harappa-only:**
  - Harappa 74/86 (sealings 54/54, tablets 64/68, seals 1/13).
  - **Mohenjo-daro 0/31**, and none at Lothal or Chanhudaro.
  - This corrects note 04. An earlier loader had split sealings by side.
- **Garg's nine frozen predictions** (`paragorth/Indus-/prereg/preregistration-frozen.json`, 2026-07-22; 1,663 deduplicated stamp seals):

  | Prediction | Result |
  |---|---|
  | **P3, his primary falsifier** | **Pass**: 74% vs 25–36% under shuffling |
  | P7, P8, P9 | Pass. P8: West Asia +1.56 bits/token, round Gulf seals +2.04. P9: JSD 0.041, matching his 0.042. |
  | P1, P2 | Pass only after merging KP's three jar ranks |
  | P5, P6 | Depend on how his wording is read |
  | P4 | Reconstructed only (his stroke grouping isn't in the frozen file) |

- **Gulf seals:**
  - 14 round Gulf-type seals use ordinary Indus signs (98% known), but **only 34% of their sign pairs occur in the heartland, against 81%** (p = 0.0005).
  - Non-round Indus-type objects found abroad are normal (74%).
  - **In West Asian texts M1 is the most frequent sign (8.5%)**, against 0.5–0.8% in the heartland.
- **Regional endings:**
  - Lothal has almost no M176 endings (0.7%) and more M1 endings (6.6%).
  - M328 and M176 endings are a Harappa feature.
  - Jar-final share is flat at 26–31% everywhere.

### Angle E: the missing volumes [EXT]
- **Not online:**
  - *Documentation and Duplicates of the Texts in the Indus Script* (1980, ISBN 951-45-2149-8, 98 pp.), which holds the KP↔Mahadevan cross-reference;
  - the 1973 *Materials for the Study of the Indus Script I* (Seppo Koskenniemi, A. Parpola, S. Parpola), which holds the type-code and icon-code tables II and IV;
  - the 1969–70 reports.
  
  Checked: Helda, Internet Archive, HathiTrust and Open Library.
- **Usable bridge:** the "Basic data" tables in CISI volumes 1–2, in a user-uploaded archive.org scan with no stated rights (e.g. `M-1 1067 HR 2406`). The page has no column header saying the second column is the KP number.

## Open or contested
- Whether the 1980 volume can be obtained (library or interlibrary loan) to link the unlinked 58%, especially Lothal, Kalibangan and West Asia.
- Whether M267's positional variant (KP 383, variant 420) is a true allograph conditioned by text-initial position, or a separate opener sign.
- Whether K&P over-split M89 (123.766 vs 147.10).
- West Asia and the small sites are too small to test the grammar (n ≤ 25).
- Whether the closed final slot is a title or classifier or a suffix (see note 04).

## New words added to glossary
- None. Proposed, pending approval: *variant code*, *witness (textual)*, *branching entropy*, *two-field formula*.

## Next question
- Do Ur III seal legends, run through exactly the same pipeline, reproduce the Indus pattern of arrow/jar-like closers, a closed final slot and an open middle?
