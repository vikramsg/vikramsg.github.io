# Structure We Verified on the Raw Corpora (Rounds 3–4)

**Date:** 2026-11-28  
**Status:** Synthesized

Tags: **[DATA]** we computed it from the raw files · **[PP]** preprint · **[REPO]** unreviewed repo

**Data used:**
- M77 export (`paragorth/Indus-`).
- ICIT scrape (`yajnadevam/lipi`), reversed into reading order.
- mayig CISI.
- open-indus `corrected_concordance.csv` and `splits_v2_ids.json`.
- KP79 (`koskenni/indus`), used for the 2026-11-29 corrections and §6. See note 06.

**Caveats:**
- Our scripts sat in the session scratchpad (`r3-hale/`, `r3-copper/`, `r3-hidden/`, `r4-numerals/`, `r4-checks/`). It is temporary and the scripts may be gone.
- **M77 and ICIT transcribe largely the same objects.** Agreement between them shows a result survives a change of transcription, not that it holds on an independent sample.

## Question we're trying to answer
- What structure in Indus texts holds up when we test it ourselves, and does any of it carry meaning without assuming a language?

## What we know (high confidence)

### 1. Seal texts: stem + arrow/jar closer + optional post-closer
- **Signs:** W740 = M342, the "jar". W520 = M211, the "arrow". We checked both against Mahadevan's drawings.
- **Hale's result reproduces**
  - Source: Hale, Zenodo 23094130 (2 Oct 2026) [PP].
  - **701/726 = 96.6%**, from 797 eligible texts (138 arrow, 659 jar) [DATA].
  - But **predicting "jar" every time already scores 82.2%**.
  - **Hale's "leave-entire-scaffold-out" control is just plain leave-one-out.** Only 2 of 795 (scaffold, head) groups contain both endings [DATA].
  - Stricter exclusions keep it high: 95–97% [DATA].
- **It replicates in M77:** 98.0% leave-one-out against an 83.5% baseline, and **94.9% on the open-indus held-out families** (131/138) against 85.5% [DATA].
- **It is not object type or site.** Rules based on type or site alone stay at the 82–83% baseline. Within the arrow-taking heads, the arrow appears on 94/100 seal texts and 17/19 non-seal texts, and at Mohenjo-daro 65/66 and Harappa 28/31 [DATA].
- **It is not sandhi or case alternation. It is a lexicalised marked/default split.** [DATA]
  - The arrow follows only about 11 effective heads: **80% of its uses follow fish signs (W220/231/233/235/240), W033 or W070**. The jar follows about 65 effective heads.
  - The simple rule "arrow if the head is fish, W033 or W070" scores 95.6%.
  - Outside those families the lookup gains nothing: 97.24% against a 97.07% baseline.
  - **The real arrow-taker is the unit M336+M89**, ending in the arrow 32/33 (ICIT) and 36/37 (M77). M89 alone takes the arrow 3/27 and 0/15.
- **The split is two-way, not graded** (Round 4) [DATA]
  - Head class × final sign: V = 0.38 (ICIT) and 0.41 (M77). The arrow/jar/rest split carries 76–77% of the information.
  - Fish heads do not condition other closers when compared against non-closer heads (ICIT p = 0.13).
- **Post-closers** [DATA]
  - **M1 never follows the arrow:** 0/163 after the arrow against 66/919 after the jar (p = 2e-5). M77 replicates: 0/166 against 67/982.
  - M176 mostly follows the jar.
  - The arrow is extended by more signs less often than the jar: 15% vs 28%.
- **"Fish + jar" is a separate construction.** When a jar follows a fish sign, 84–92% of texts continue, usually with M1, against 24% for other heads [DATA].
- **"Tall stroke → M328" is a Harappa sealing and tablet formula, not a general rule** (corrected in KP79 Round 2; see note 06) [DATA]
  - The Round 4 figure of 10.8% against 0.6% (p = 2e-13) was too low. That loader split sealings by side, so the stroke field and M328 ended up in separate deduplicated pieces.
  - With the sides joined:
    - Harappa: 74/86 on KP79 and 129/157 on M77 (82–86%); sealings 54/54, tablets 64/68, but seals only 1/13.
    - **Mohenjo-daro: 0/31 on KP79 and 1/62 on M77.**
    - None at Lothal or Chanhudaro, and Kalibangan only 2/5.
  - M328 ends 31% of Harappa texts and 0.1% of Mohenjo-daro texts.
- **The grammar is pan-Indus** (KP79 Round 2, Angle D) [DATA]
  - Arrow vs jar, M1 after the jar only, and fish + jar continuing all hold at Lothal, Kalibangan and Chanhudaro, and in the unlinked Mohenjo-daro and Harappa blocks.
  - Outside Mohenjo-daro and Harappa: arrow-final after a family head 59% vs 2% (p = 4e-14). Lothal alone: 85% vs 4%.
  - M1 follows the jar in 85% of its occurrences (77/91) and follows the arrow 0 times out of 56.
- **This is not new.** Bourdeau's CypherSolver notes (`github.com/dbourdeau/cyphersolver/targets/indus/NOTES.md`, 23 Sep 2026) reported the fish → 520 noun-class pattern before Hale [REPO].

### 2. "Number + counted item"
- **The base pattern** (Round 3, unique M77 lines) [DATA]
  - Plain fish **M59 is preceded by a numeral 37%** of the time (115/314).
  - The marked fish M70/M72 are preceded by a numeral 1–4% of the time.
  - Other numeral-led signs: M194 49%, M287 39%, M328 39%, M169 32%. The base rate is 10.4%.
  - Toppe's preregistered holdout (Zenodo 23607038) gives 30% vs 6%, q = 0.002 [PP].
- **Experiment A: which numbers precede each sign** [DATA]
  - Preregistered; the `PREREG.md` hash `05b0e722…` was verified and predates the results.
  - Tests: permutation chi-square with 10,000 shuffles, BH correction over 32 tests, stratified by site × object type.

  | Sign | Preferred numeral |
  |---|---|
  | M59 | long 2 (57%) |
  | M194 | the 7-stroke stack M112 (91%) |
  | M287 | short 3 or 5; never a long stroke |
  | M169 | short 4 (40%) |
  | M328 | long strokes only, mostly 3 |

  - Omnibus value V = 0.285 (M77) and 0.257 (ICIT); stratified p = 1e-4. **20 pairwise contrasts replicate.**
  - Strongest contrasts: M287 vs M328 on long/short (V = 1.00 / 0.82); M194 vs M287 on value (V = 0.92 / 0.93).
- **The negative control undercuts it** (post hoc). **8 of 10 frequent non-target signs also have distinct numeral profiles**, including the jar M342 (V = 0.41) and M162 (0.44). So sign-specific numeral ranges are a general collocation property, not a unit or commodity footprint.
- **M328 is tied to one context.** 20 of its 24 numeral-preceded tokens are on Harappa sealings or miniature tablets.

### 3. Harappa stroke-count minimal pairs
- **Reproduced exactly: 12 groups, 64 references** [DATA]. All 12 are at **Harappa**: 8 miniature-tablet groups and 4 sealing groups. In each group the main text on side 1 is identical and only the side-2 field `[N long strokes + M328]` varies. 241 of the 242 such field lines are from Harappa.
- **Best case:** **M48 M342 M176** appears with 2 strokes (2 tablets), 3 strokes (19) and 4 strokes (10). This is reference set 4548/4509/4508 [DATA].
- At least 27 of 184 references would have to be errors if the main text fixed the stroke count [DATA].
- **The numbers 2/3/4 can be swapped for arbitrary labels A/B/C with the same fit**, so "quantity" is not separated from "category" [REPO, chinmaymk].
- **Physical tests failed:**
  - A rule linking stroke count to tablet length failed on 5 held-out tablets.
  - A vessel constant of about 41 L per stroke fits 3 hand-picked pots and misses others by +83%, +74% and −22% [REPO].

### 4. Copper tablets tie whole texts to images
- **Toppe**, Zenodo 23563601 [PP]
  - 154 copper objects in ICIT.
  - **16/18 correct on a holdout split by hashed text ID**: 11/11 on specific images (hare, elephant, anthropomorph), plus 5 more on the catch-all "Othr".
  - Toppe concedes that Parpola 2008 (BAR 1826, pp. 132–139) already describes this as "pictorial bilinguals".
- **Our recount** [DATA]
  - Same-text pairs show the same image 96–98% of the time, against 10–21% when shuffled.
  - **Only 67–89% of distinct repeated texts always carry one image.**
  - Leave-one-out prediction is 82–94%.
- **Rigid sets (image: objects/texts in M77):**
  - hare 9/1, horned archer 5/1, knot 3/1, unicorn 3/1;
  - elephant 7/3;
  - the 26-copy "manger bovine" text `503 615 752 740` (M77 `204 245 358 342`).
- **Counterexamples:**
  - One text appears as a tiger on some copies and an ox-antelope on others.
  - A one-sign edit, `503 615 740` against `503 615 752 740`, changes the image.
- **Copies differ in size by 0.5–4.8 mm**, so they were engraved by hand from a template. **The real sample is about 26–38 distinct texts.**
- **It anchors whole strings to images, not single signs to meanings.** G706, in the elephant text, appears on none of the 23 elephant seals.

### 5. Do the same texts cross object types? Pot ↔ seal dead end
- **Texts rarely cross object types** [DATA]. Sequences of 3+ signs appear on different object types 66 times in M77, against 140 ± 6 when type labels are shuffled. In ICIT the figures are 64 against 192 ± 5. Genres draw on largely separate sets of texts.
- **Seal ↔ sealing matches are mostly shared formulae, not the same seal used twice.** For example, `267 99 113 342` appears on a unicorn seal at Mohenjo-daro and on 9 elephant sealings at Lothal [DATA].
- open-indus estimates that excavated seals are almost never the dies behind surviving sealings (f = 0.003) [REPO].
- **The pot ↔ seal "owner label" candidates fail** (Round 4) [DATA]
  - `267 99 48 342` (pot 2930 / M-2060; seals 2580 / M-1755, 1232 / M-963, and 2177): all in DK, but **in four different blocks or houses**, with depths spanning 14.4 ft. At Mohenjo-daro 61% of random object pairs share DK anyway. The final pair `48 342` appears on 114 objects.
  - Harappa pot 4843 / seal 5100 is the only unique string, but **locus 59 is a no-provenance code**: all 202 texts carrying it are at level 0.
  - Pot 4805 shares line 1 of a two-line tablet formula. Those tablets are spread over Mounds D and F.
  - Pots have exact twins on other objects at the ordinary rate: 25% against 38% for other objects.
- **Side finding: same-text tablets cluster in space at Harappa** [DATA]
  - Tablet pairs share a grid square 54% of the time against 7.1% for random pairs.
  - Seal–tablet pairs share a section 73% of the time against 7.9%.
  - At Mohenjo-daro, same-text pairs share a house 13.5% of the time against 1.3%.
  - This rests on a few texts with many copies, so it fits batches from a workshop or archive.

### 6. Two-sided objects and the shape of a text (KP79 Round 2, Angles B and C) [DATA]
- **Two-sided tablets and sealings are a two-field formula.**
  - **Field A (side 1) ends like a normal text:** a closer 79% of the time, most often M176.
  - **Field B (side 2) ends in M328 in 70% of cases** and starts with stroke signs rather than openers.
  - This is the same structure as the Harappa stroke + M328 field in §3.
- **Signs before a boundary are closers** at about three times the random-gap rate: 0.74 vs 0.25 for sides, 0.44 vs 0.16 for lines.
  - Signs after a boundary are rarely openers: 6% against 23–28% for real text starts.
  - The sign pair spanning a boundary is attested in single-line texts only 30–39% of the time, against 77% for internal pairs.
  - Lines on seals are mixed: about 60% behave like text endings.
- **Texts have a closed final slot, a weak opener formula and an open middle.**
  - H(last) − H(first) = −1.61 bits (z = −25.7).
  - The five most common final signs end 52% of texts; the five most common first signs start 26%.
  - Middle positions carry 0–0.6 bits of constraint, so this is **not a rigid slot template**.
  - After family dedup the ending is no more predictable from the stem than the start is from what follows, so this is **not evidence of suffixing morphology**.
  - **The closest control is the word sequences of Ur III seal legends**, a label genre that ends in a title or relation word. Indus is closer to it than to any suffixing language tested (Tamil, Finnish, Sanskrit, Linear B).

### 7. Longest texts and the signboard
- **Longest texts** [DATA]: the moulded prisms M-494/495 (24/23 signs in ICIT, 26 in M77), a 7-sided seal M-326 with 19 signs, and two 15-sign objects. In KP79 the longest are 1583 (28) and 2757 (27). They are near-copies of each other on three rows, and both end in `M328 M328 M328 M162`.
- **The Dholavira signboard** (ICIT entry 144): none of its 3- or 4-sign sub-sequences recurs anywhere. ICIT has 9 signs where Bisht reports 10 [DATA].

## Open or contested
- Is the arrow/jar split a noun-class marker or a set of fixed collocations?
  - **Test:** run Hale's pipeline unchanged on Ur III seal legends and Linear B, where the answer is known.
- Are numeral-follower profiles predictive out of sample better than control signs of matched frequency?
- Copper sets: confirm with a second reader working from photographs (CISI vol. 3), and preregister predictions for one-sign edits.
- M328 stroke fields: quantity or category? This needs an arithmetic or physical correlate on 10 or more objects. The convention is Harappa-specific, so the correlate must also come from Harappa.
- Is the closed final slot a title or classifier (as in the Ur III legend match) or a grammatical suffix? Directional statistics cannot tell these apart.

## New words added to glossary
- None. Proposed, pending approval: *terminal / closer*, *head (penultimate sign)*, *counted item*, *field symbol*, *miniature tablet*.

## Next question
- What external evidence would turn this structure into sound values? See note 05.
