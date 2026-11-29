# Open Corpora, Concordances & the 2026 Falsifiability Bar

**Date:** 2026-11-28  
**Status:** Synthesized

Tags: **[PR]** peer-reviewed · **[PP]** preprint · **[REPO]** unreviewed repo · **[DATA]** checked by us against the raw files

## Question we're trying to answer
- What Indus data can we actually download, what traps does it contain, and what must a proposed reading pass before anyone should take it seriously?

## What we know (high confidence)

### No official open corpus exists
Every usable corpus is a third-party scrape of one of two editions:
- **M77**: Mahadevan's 1977 concordance.
- **ICIT**: Wells & Fuls's *Interactive Corpus of Indus Texts*.

None of them states a licence for the data. Plan to publish derived tables only.

| Resource | Contents | Size | Access / licence | Traps |
|---|---|---|---|---|
| **ICIT** — `www.indus.epigraphica.de` | The fullest corpus: sequences, site, find-spot, object type, iconography | ~4,700 objects | Login required (401). Guests limited to 10 records per query. Access by request to A. Fuls. | Gated. ICIT terms forbid redistributing rows. |
| **ICIT scrape** — `github.com/yajnadevam/lipi` `src/assets/data/inscriptions.csv` (mirror: `field-cady/indus_valley_script_corpus`) | 37 columns: CISI number, site, area/block/room, depth, material, type, direction, dimensions, `text` like `+410-017+` | 5,679 rows; ~19.9k tokens; 714 codes [DATA] | No data licence | **Texts are stored end-first; reverse them for reading order** [DATA: 261 vs 55 numeral→target adjacencies]. `000` = unknown. Drop the `sanskrit`/`translation` columns. The two copies differ, so pin a commit. |
| ICIT SQL dump — `yajnadevam/indus-website/population-script.sql` | SEAL, INSCRIPTION, GLYPHSEQUENCE, ICONOGRAPHY, FEATURE, GLYPH tables (glyph → private-use code point) | 2,543 inscriptions, 52 sites | GPL-3 repo; data terms unstated | Contains its author's decipherment rows |
| **M77 export** — `github.com/paragorth/Indus-` `data/im77/im77_corpus_lines.csv` | text_no, site, object type, side, line, direction, field symbol, level, locus, signs in reading order | 3,916 lines; 2,906 texts; **13,372 signs; 417 types**; 781 `0` markers [DATA] | Code MIT. The corpus is Mahadevan's and not covered by the licence. | `0` = illegible, `*` = doubtful. **M77 "sealing" includes moulded tablets** [DATA]. |
| indusscript.in (RMRL; M77/IDF-80) | Official online concordance | 2,906 objects | Google sign-in required. Sign drawings are public at `indusscript.in/assets/images/<1–417>.png`. | — |
| **mayig CISI corpus** — `github.com/mayig/indus-valley-script-corpus` | JSON per object; 396 sign files each listing Parpola, Wells and Mahadevan IDs | 179 objects (M-1 to M-199) | **MIT**, 14 stars | Work in progress |
| **KP79** — `github.com/koskenni/indus` | Koskenniemi–Parpola 1979 corpus, machine-read | 4,066 inscriptions; 18,381 signs; 687-sign list | Book is **CC BY** (Helda metadata); repo TSVs have no licence; not fully proofread | **Not an independent third witness.** Where M77 and ICIT disagree it follows M77 64–68% of the time. Only 42% (1,711 objects) can be linked to M77 by ID. About 12 bad OCR tokens. Use `lines_code`, not `/`. See note 06. |
| **open-indus** — `github.com/HarshInvader/open-indus` (Garlapati) | Corrected concordance; family split; 41 open tables (1931–40 registers, find-spots, tablets) | 198 experiments; ~14,100 tests in a ledger | MIT / CC BY. **Sign texts are stripped out** (rebuild with `datasets/fetch.py corpus`). | Rebuilding the split is non-deterministic: ~220 of 571 held-out texts change. Use the committed `datasets/splits/splits_v2_ids.json` (seed 1977, 2,270 texts, 1,477 families, 571 held out). |
| `shaunmortal/indus` `data/` | ICIT tables as CSV, `mahadevan_appendixV.json`, Mackay/Vats seal sizes, `bridge_WM.json` | — | MIT / CC BY | — |
| HF `joyboseroy/indus-sequences-nulls` | Real sequences plus named null corpora | — | MIT code | Ready-made test material |
| **Fuls & Merriam Dravidian DB v1.2** — Zenodo 22682542 (10 Sep 2026) | 15,629 Proto-Dravidian reconstructions linked to 72,091 DEDR entries; CLDF word list | 19 MB | **CC BY 4.0** (verified) | 1,870 reconstructions are the authors' own and partly AI-assisted |
| CISI photo benchmark — `Majeedkhan05/indus-cisi-benchmark`, Zenodo 23624505 | Annotations for 3,389 photos / 2,017 inscriptions; grouped splits; unseen-text subset | — | MIT / GPL-3 | Images not included; you need the CISI volumes |
| tngraffiti.in API — `api.tamilknowledgecampus.in/graffiti/` | Totals only: 53 sites, 9,349 occurrences, table mapping Tamil Nadu base signs to M77 | — | Open, no terms stated | No sequences per sherd |

**Dead ends:**
- The ICIT database itself.
- IMSc / Sinha group data.
- The CISI print volumes.
- The full dataset of Dixit 2025 (on request only).
- `field-cady/IndusScript.ttf`, which is a 14-byte "404" file.

**The zero-padding bug** [REPO, isramos `AUDIT.md`]: Wells IDs written `W017` against corpus codes `G17` silently drop **52 of 498 signs**. Check every join.

### Sign-ID concordances: all partial, all third-party
- **Garlapati's corrected map**, `experiments/consensus_corpus/corrected_concordance.csv`: covers 178 of 417 Mahadevan signs. Built by aligning signs position by position on 395 objects matched through excavation registers, where both editions give texts of equal length.
- **shaunmortal `bridge_WM.json`**: 176 Wells signs, about 88.6% of ICIT tokens.
- **Garg `bridge.json`** (Zenodo 21497936): 85 signs.
- **mayig**: 307 Parpola signs carry both a Wells and a Mahadevan ID.
- **Our KP79 ↔ M77 ↔ Wells crosswalk** (KP79 Round 1, note 06) [DATA]
  - Held-out over 50 splits: 93.9% of KP79 tokens mapped, 84.4% agreement by rank, 88.0% by drawn variant.
  - It independently confirms the corrected fish pairing (M65=W235, M67=W240, M72=W233, M59=W220).

### Automated allograph consolidation: what context can and cannot do
Source: KP79 Round 2, Angle A, using K&P's drawn variants with M77 as ground truth [DATA].
- **Different signs separate almost perfectly from context:** 99.2% of 4,355 different-sign pairs. Power is ≥0.94 at 20 occurrences per sign.
- **Variants of the same sign only partly do:** **about 70% agreement** with M77's split-or-merge decisions (75% when stratified by site and object type). Small sample: 20 labelled pairs.
  - With at least 20 occurrences of the rarer variant: 80–88%.
  - Below 20 occurrences: 43%.
- **"Distinct" means "different distribution", not "different sign".** The test also fires on splits by site (64%) and by object type (75%), and on positional variants such as M267 (KP rank 383, variant 420 opens texts 85% of the time) and on repeated formulae.
- **Rule:** use context only to raise flags. Require at least 20 unique occurrences per variant, stratify by site and object type, and check for positional or formula explanations before splitting a sign.

### Where the 12.9% M77–ICIT disagreement comes from
Source: Garlapati, Zenodo 24371567, read in full [PP].
- **Sample:** 469 objects (342 seals, 81 tablets, 46 sealings), matched through the 1930s registers of Mackay and Vats without looking at the signs.
- **Concordance errors inflated the first figure to 19.4%:**
  - five fish signs were cross-wired;
  - M389 was unmapped;
  - where Mahadevan writes a sign twice and Wells has one "double" sign, it was counted as two errors.
- **The corrected rate is 12.9%** (95% CI 11.1–14.9; 14.0% out of sample):

  | Kind | Rate | Notes |
  |---|---|---|
  | Different sign | 7.3% | |
  | Present in one edition only | 5.0% | Concentrated at text starts: 6.4% initial vs 2.8% medial |
  | Adjacent swap | 0.6% | 9 of 12 swaps involve M328 at Harappa |

- **By site and object:** Harappa 17.5%, Mohenjo-daro 10.8%; sealings 24%, tablets 18%, seals 11%.
- 34.5% of texts differ somewhere; 2.1% are read in opposite directions.
- It is a lower bound. Errors shared by both editions are invisible, because ICIT drew on M77 and the same photographs.

### Unicode and fonts
- **Nothing is encoded.** The only formal proposal is Everson, WG2 N1959 / L2/99-057 (1999): 386 characters following Parpola's list.
- SEI lists Indus as "Inactive – others", readiness Medium-High (verified): https://linguistics.berkeley.edu/sei/scripts-not-encoded.html
- No Pandey proposal and no UTC action in 2023–26 were found. The L2 register itself could not be queried.
- Fonts:
  - Sarkar's "ida" font and private-use proposal, Zenodo 7804585 / 7794001 (2023, CC BY-SA). It is tied to the author's own decipherment.
  - The ICIT glyph-to-private-use mapping in the SQL GLYPH table.
  - The NFM 1,800-sign font: download not verified.

### The 2026 falsifiability checklist (condensed from 34 items)
**NS** = necessary but not sufficient · **LS** = would actually separate language from code.

**A. Data hygiene (do these first; all NS)**
1. Report results on **both editions**, or under noise matching the 12.9% disagreement (Garlapati G1).
2. Validate the concordance out of sample. A bad map produced 19.4%.
3. Count **distinct texts**, not objects. Moulded tablets are 73–85% duplicates.
4. **Split by near-copy family**: within one edit when both texts have ≥4 signs, or contained when the shorter has ≥3. Random splits leak 37% (62% before deduplication).
5. Run cross-validation with duplicates grouped, plus a size-matched random-group control. Never bootstrap with replacement, which gave a spurious +0.68 bits (Bose).
6. Check robustness to alternative sign lists, to flipping 10% of direction labels, and to the zero-padding bug.
7. Preregister the statistic, null, bar and minimum sample, with a hash, before running. Fix gates before calibration.
8. Release code and data. SIGIL, Nair and Zenil have not, so their numbers are unreplicated.

**B. Statistical tests (all NS; none language-specific)**

9. Within-text shuffle null. Always passed, including by SIGIL and weather icons.
10. Sign-order statistic against size-matched codes. The bar is 0.30 and Indus scores 0.40, but weather 0.98, chess 0.63, emoji 0.60 and heraldry 0.49 also pass.
11. The standard battery (Rao/Yadav entropy, Zipf, network, Lee classifier, restoration). SIGIL matches Indus on all 6 exactly-scored rules.
12. Real non-linguistic comparators. Blazons match Indus on positional rigidity (V = 0.149).
13. Synthetic baselines (≥100 corpora each) whose generators are validated. Nair's miss their targets.
14. Matched linguistic and non-linguistic generators must be separable (Bose §5.3).
15. A language-vs-code classifier, evaluated leaving one code out. The gate is ≥0.80 with ≤1/6 codes called "language". **All attempts fail (0.57–0.69).** Would be LS if one passed.
16. Calibrate sample size on known languages. Sumerian and Sanskrit need about 3–5k sequences; Indus has 2,270 distinct texts.
17. Plant known answers to measure power for any null result, at 80%. A genre difference needs 0.57 bits/text; a "son of" test is 3/100.
18. Keep a multiple-testing ledger with false-discovery correction.

**C. Checks on a proposed key or reading (all NS)**

19. Coverage on grouped held-out texts against a random-key floor, compared with SIGIL: English 83/74/6.5%, Sanskrit 88/61/5.8%, script-level Sanskrit 97/93/28%.
20. **Arbitrary-text control.** If the US Constitution or random strings parse equally well, coverage means nothing.
21. Shuffle and positional re-deal benchmark (`thewisecrab tools/evaluate_key.py`; `Savirinc docs/TEST-YOUR-KEY.md`). A correct key loses ≥16.5 points under shuffle and ≥20.9 under re-deal.
22. **Key stability across bootstrap resamples.** It must be well above chance, including for rare signs. SIGIL keys agree on 9.3%, and on 1.64% for rare signs, below the 1/49 chance rate.
23. **Refute-only dictionary test.** It can count against a key, never for it: a Linear B key with a Spanish lexicon passes 20/20.
24. Picture-permutation placebo, requiring p ≤ 0.05. Raj scores p = 0.51.
25. Wrong-language placebo with the same naming style, plus sensitivity to how the list was built.
26. Void-test rule: a comparison counts only if at least about 5 signs are read.
27. Object-mark tests counted per distinct text, against random reassignment.
28. Layout claims need positive code gain under family and site holdout, not just AUC.

**D. Tests that could be language-specific (none passed)**

29. Predict **new or unpublished** inscriptions with values fixed beforehand (Toppe's and Garg's sealed predictions). **LS**
30. **Blind expert rating** of readings of real texts mixed with readings of look-alike fakes. **LS**
31. Calibrate the whole pipeline on a deciphered logographic corpus and on a planted wrong language. **LS**
32. **External anchor plus held-out prediction.** The open-indus bar is ≥10 values; the name-pair check needs about 15 pairs. **LS, the strongest route.**
33. A calibrated likelihood ratio over a weighted family of non-languages. Not yet buildable.
34. Semantic recovery against an ontology declared in advance. Blocked: no shared ontology exists.

### The 2026 test-bench repos (all [REPO], AI-agent built)
- **open-indus** (Garlapati):
  - Of 65 published claims, none is anchored or forward-predicted.
  - Language-vs-code gates fail.
  - The Linear B lesson: "fit can count against a key, never for it".
- **Savirinc/indus-script** (A.P. Jain): 65 preregistered rounds.
  - No published key passes.
  - Round 52: a pure alphabet or syllabary is excluded at matched size; nearest are oracle-bone Chinese and Ur III Sumerian.
  - **Round 50: no Indus-sign impression on any inscribed cuneiform tablet in Gadd, Hallo & Buchanan, Collon or CDLI.**
- **thewisecrab/indus-valley-script**: a key-shuffle benchmark, a preregistered held-out test (7 of 8 hypotheses), and the arbitrary-text control.
- **chinmaymk/indus-script**: very large audit trail, no licence.
  - Fuls's numeral equations have two valid solutions, (10,8,6) and (36,20,4).
  - Meluhhan-tablet and BM120573 audits.
- **ArnavGoel98/indus-blind-benchmark (IBDB)**: without a related language, at most ~5% of tokens are recovered at Indus scale. A Rao-style entropy classifier scores balanced accuracy 0.57 (CI 0.32–0.81).
- **RN-Top/Indus-Research-** (Toppe) and **Zenodo 23094130** (Hale): hash-frozen held-out structural tests (see note 04).

## Open or contested
- Whether ICIT and M77 can ever be reconciled without a joint re-edit from the original objects.
- Whether any 2026 AI-agent result survives independent human replication. None is peer-reviewed.
- SIGIL's 54-method registry and code are unpublished, so the paper's own numbers cannot be replicated.

## New words added to glossary
- None. Proposed, pending approval: *concordance*, *family split*, *allograph*, *preregistration*, *M77 / ICIT / CISI*.

## Next question
- What structure survives when we run the tests ourselves on the raw corpora? See note 04.
