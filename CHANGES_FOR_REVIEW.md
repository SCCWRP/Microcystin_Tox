# Changes for review — microcystin threshold dataset

Last updated 2026-12-14 (second pass). Baseline for every comparison below is
the state of the repository before this work began.

**Everything here is reversible and nothing has been published.** The point of
this document is to let you check the judgement calls, not just the arithmetic.

---

## 1. Where the numbers landed

| | Baseline | Now |
|---|---|---|
| ToxSummary rows | 104 | 62 |
| Studies | 48 | 23 |
| Species | 23 | 20 |
| CA-relevant rows | 52 | 62 |
| CA-relevant species / studies | 11 / 17 | 20 / 23 |
| CA-relevant acute / chronic rows | 20 / 16 | 37 / 25 |
| SSD species / families | 11 / 7 of 8 | 20 / 7 of 8 |
| **HC5** | **0.0810 µg/L** | **0.0717 µg/L** |
| FAV / FACR / FCV | not derivable (2 genera) | **not derived — 5 of 8 families missing** |

`ToxSummary.csv` now holds **California-relevant rows ONLY** (62 of them), so the
"ToxSummary rows" and "CA-relevant rows" lines are now the same number. The 76 rows
that were screened out live in `ToxSummary_removed_rows.csv`.

The HC5 moved down overall, i.e. more protective. It did not move smoothly:
0.0810 -> 0.1463 (adding *Hexagenia*, *C. dubia*, DeMott) -> 0.0496 (*Moina*) ->
0.0483 (*Dugesia* measured NOEC) -> 0.0608 (duplicate row removed) -> 0.0581
(*Hexagenia* measured NOEC) -> 0.0705 (*Lymnaea*, tolerant) -> 0.0772
(*Hexagenia* chronic row recovered from the workbook) -> 0.1310 (*Hexagenia* 21-d row
split; three non-apical Salmonid rows removed; *Xenopus laevis* added) -> 0.0859
(**Lamb 2019 corrected** - the single largest move of the later rounds) -> 0.0873
(*Cyprinus carpio*, Palikova 2003) -> **0.0717** (acute/chronic set by the published
duration rule: chronic at 21 d, or 28 d for fish and mollusks).

The ACR route changed character rather than value. It previously failed for
want of genera; there are now five (*Moina* 1.73, *Ceriodaphnia* 5.53,
*Hexagenia* 232, *Dugesia* 3557, *Daphnia* 14036 µg/L), but it still fails
because **only three of the eight EPA families have an acceptable Acute Value**
and no fish family contributes an ACR. `ACR.qmd` now refuses to compute FAV,
FACR or FCV at all in that situation, citing Sections III.B.1, III.B.2 and
III.D, instead of printing a number the data do not support.

---

## 2. What was added

**17 rows across 6 studies and 6 species**, plus two values recovered onto
existing rows. All other changes were edits or removals (sections 4 and 9).

| Species | New? | Study | New? | Rows | Values (ug/L) | EPA family | CA-rel. |
|---|---|---|---|---|---|---|---|
| *Hexagenia* spp. | **new** | Smith et al. 2008 | **new** | 4 | LC50 1100; LC50 49; NOEC 10 / LOEC 100; NOEC 10000 | Insect | Yes |
| *Moina macrocopa* | **new** | Nandini et al. 2021 | **new** | 3 | LC50 1.56; 1.30; 2.56 | Planktonic Crustacean | Yes |
| *Daphnia pulex* | **new** | DeMott et al. 1991 | already cited | 1 | LC50 9600 | Planktonic Crustacean | Yes |
| *Daphnia pulicaria* | **new** | DeMott et al. 1991 | already cited | 1 | LC50 21400 | Planktonic Crustacean | Yes |
| *Daphnia hyalina* | **new** | DeMott et al. 1991 | already cited | 1 | LC50 11600 | Planktonic Crustacean | **No** - Palearctic |
| *Lymnaea stagnalis* | **new** | Gerard et al. 2005 | **new** | 3 | NOEC 33; NOEC 33; LOEC 33 | Rotifera/Annelida/Mollusca | Yes* |
| *Lymnaea stagnalis* | **new** | Lance et al. 2011 | **new** | 3 | LOEC 33; LOEC 33; LOEC 33 | Rotifera/Annelida/Mollusca | Yes* |

**All six species are new to the dataset**; four of the five studies are new
(DeMott 1991 was already cited for *Diaptomus birgei*). Endpoints are listed in
section 5 and in the `note` column rather than here, to keep the table readable.

Species count moved 23 -> 24 overall, because these six arrived while **five
were lost** to the apical-endpoint trim: *Lithobates catesbeianus*,
*Corbicula fluminea*, *Radix swinhoei*, *Litopenaeus vannamei* and
*Brachionus calyciflorus*.

\* *Lymnaea*'s California relevance rests on a native-genus call that needs
checking - see section 7, item 5.

**Which of these actually moved a number:**

- ***Moina*** became the most sensitive genus in the dataset (GMAV 1.73 ug/L)
  and drove the single largest drop in the HC5, 0.1463 -> 0.0496.
- ***Lymnaea*** is tolerant (16.5 ug/L in the SSD) and pushed it back up,
  0.0581 -> 0.0705.
- ***Hexagenia*** supplies the Insect family and a third acute genus.
- **DeMott** added two CA-relevant *Daphnia*; they are insensitive, so they
  raised the HC5. *D. hyalina* is recorded but enters no analysis.

**Two families were newly represented - and neither closed the gap.** Insect
(*Hexagenia*) and Rotifera/Annelida/Mollusca (*Lymnaea*) now appear in the
dataset, but a family only counts toward the FAV if it has an acceptable
**Acute Value**, i.e. a reported LC50 or EC50. Every *Lymnaea* row is a chronic
limit test with no LC50, so the count stands at **3 of 8** and the FAV, FACR
and FCV remain suppressed.

---

## 3. Scientific decisions you made, and what each one did

| Decision | Effect |
|---|---|
| *Hexagenia* (Smith 2008) **included** — commercial-grade toxin | Supplies the Insect family and a third acute genus |
| GSI and HSI are **not apical** | 2 *Macrobrachium* Reproduction rows removed |
| "Growth" means **body weight** | *Macrobrachium* F&SI row → NOEC 0.5 / LOEC 5 |
| *C. dubia* LC50 and EC50 **added** | Most sensitive species before *Moina* |
| DeMott *Daphnia* **added** | *D. hyalina* flagged Palearctic → `ca_relevant = No` |
| *Diaptomus birgei* **not** CA-relevant | Not added |
| **Nandini *Moina* included** | Now the most sensitive genus (GMAV 1.73 µg/L) |
| **Measured values beat derived values** | Applied to *Dugesia* and *Hexagenia* |
| **No value when taxonomic criteria unmet** | FAV/FACR/FCV suppressed entirely |
| ***Lymnaea stagnalis* is CA-relevant** — native genus | 6 rows, 2 new studies; HC5 0.0581 → 0.0705 |
| **Oberemm species confirmed not CA-relevant** | Not added; no threshold effect |

---

## 4. Corrections found in the data

1. **Wan 2021 unit error (1000×)** — NOEC 6.25→6250, LOEC 10→10000,
   EC50 13.46→13460 µg/L. Changed the ACR from 0.3022 to 302.2 and removed the
   VI.K.4 override.
2. **Duplicate row** — *O. mykiss* / Gelinas 2012 appeared twice, identical in
   every field, **in the source dataset**. Removing it moved the HC5 from
   0.0483 to 0.0608 — a 26% shift from one duplicated row.
3. ***Dugesia* NOEC** — 356 (derived as LC50/10) → **2400 measured**, LOEC 2600,
   from Jin et al. 2024 Table S1. A 6.7× change. **An earlier version of this
   document stated 2000/2400; that was wrong** and had been carried forward
   without being checked against the paper.
4. ***Hexagenia* hatchling NOEC** — 110 and 4.9 (derived) → **10 measured**,
   LOEC 100, from the paper's own dose series.
5. ***Macrobrachium* duration** — a week-3 result recorded as 7 d → 21 d.
6. **Zhang 2019 reference strings** — two papers, not three. **Resolved 2026-12-16** against the Chemosphere PDF (Zhang et al. 2019, *Chemosphere* 222:584–592, DOI 10.1016/j.chemosphere.2019.01.146). That paper exposed *Macrobrachium rosenbergii* to 0, 0.5 and 5 µg/L MC-LR and sampled at 1, 2 and 3 weeks. Its section 3.1 reports: no significant effect on body weight, testicular weight or GSI at either dose in weeks 1–2; at week 3, body weight down at 5 µg/L only, and testicular weight and GSI down at both doses. Three consequences for the five *Macrobrachium* rows in `ToxSummary_removed_rows.csv`:
    - The string `Zhang et al 2019b, Chemosphere 222` was spurious — there is only one Chemosphere paper. Unified to `Zhang et al 2019, Chemosphere 222`.
    - That same row carried `exp_days = 7`, which made it report a LOEC of 0.5 µg/L for the same paper, endpoint and duration as a row with a NOEC of 5 µg/L — a LOEC below a NOEC, which is impossible. It is in fact the **week 3** GSI result. Corrected to 21 d and reclassified chronic; the contradiction disappears.
    - The row attributed to `Zhang et al 2019, Fish and Shellfish Immunology 89` (Growth, 21 d, NOEC 0.5 / LOEC 5) is a **duplicate of the Chemosphere week-3 body-weight row, misattributed**. The F&SI paper used the same species, the same two doses and the same 3-week duration, which is how the two came to be confused, but it concerns immune function and hepatopancreas ultrastructure; the body-weight result is demonstrably Chemosphere's. **Deleted 2026-12-16 on LTH's instruction**; the removed-rows file goes from 76 to 75 rows. The Chemosphere row it duplicated is retained.
    - All five rows now carry `doses = 2`.
    - No analysis number moves: all five rows are `ca_relevant = No` and were already excluded from the SSD, the ACR and every table.
7. **Two `note` values silently lost** by commit `e91957f` and restored.
8. ***Moina* duration** — workbook recorded 48 h; the paper says 24 h.
9. ***Lymnaea* citation** — the change log attributed these rows to
   "Gerard & Poullain 2005" and called it a paper already cited. Both wrong:
   Gerard & Poullain 2005 is the *Potamopyrgus* paper, and the rows come from
   **two** papers — Gerard, Brient & Le Rouzic 2005 and Lance et al. 2011.
10. ***Diaptomus birgei* LOEC 500 — a value that is not in the paper.** The
    row carried `LOEC 500 µg/L`, present and byte-identical in `75ebcfc`, the
    earliest commit holding `ToxSummary.csv`, and Mehinto-inherited. The PDF
    confirms DeMott's Table 1 gives 48-h LC50 **0.45 µg/mL** (95% CI
    0.29–0.58) single-species and **1.00** (0.69–1.46) multispecies — i.e.
    **450 and 1000 µg/L** — and the abstract calls *D. birgei* the most
    sensitive species tested. **No 500 appears anywhere.** Most likely 0.45
    rounded to 0.5 and put in the wrong column. Every *Daphnia* value in the
    same table matches both Alvina's extraction and Smith 2008's independent
    reproduction of it. **Fixed:** replaced by two rows, one per test design.
11. **The Tencalla citation is two papers merged, and the value belongs to
    neither as cited.** The *O. mykiss* row is referenced as "Tencalla et al.
    1994, Toxicon, 35" with a 4-d mortality NOEC of 73 µg/L. *Toxicon* volume
    35 is **1997**, not 1994, and the 1997 paper (Tencalla & Dietrich,
    *Toxicon* 35(4):583–595, "Biochemical characterization of microcystin
    toxicity in rainbow trout") is a **single-dose gavage study** — one oral
    dose of 5700 µg MC-LR/kg bw over 72 h, with **no mortality** and no
    waterborne concentration anywhere in it. The string "73" does not occur
    in that paper. The 73 µg/L almost certainly comes from Tencalla, Dietrich
    & Schlatter 1994, *Aquatic Toxicology* 30:215–224, a different study.
    **Fixed 2026-12-16.** The 1994 *Aquatic Toxicology* paper was obtained and
    confirms it: Table 1's waterborne arm exposed yearling trout to 8 and
    16 mg freeze-dried algae/L, equivalent to **36.60 and 73.10 µg
    microcystin-LR/L**, with no lethality and no liver damage at either over
    96 h (n = 10 per group). So the value, the 4-d duration and the mortality
    endpoint were all right, and the NOEC of 73 µg/L is the highest
    concentration tested — an unbounded NOEC, not a bounded one. Only the
    citation was wrong; it now reads "Tencalla et al. 1994, Aquatic
    Toxicology, 30", and the row's `note` records the correction.

---

12. **Artemia salina LC50 restored, and two removed-rows defects fixed** — 2026-12-16.
    - The *A. salina* row (Delaney & Wilkins 1995) had `other_dose_ug_l` empty while the screening workbook held an LC50 of 3800 µg/L. Verified against the paper ("24 hr LD50 values of 3.8 µg ml⁻¹ for MC-LR"; an immersion bioassay, so it functions as an LC50) and added. Same class of omission as the *C. dubia* and *D. magna* LC50s restored on 2026-12-14.
    - **Effect:** the SSD is untouched — HC5 stays 0.0717 µg/L (CI 0.0639–3.14) and the chronic-only panel stays 0.332, because the SSD reads `noec_ug_l`, which already held 2000. On the acute side *Artemia* gains an SMAV of 3800, the SMAV table goes 12 → 13 species, usable acute rows 15 → 16, and the FAV ranking goes 7 → 8 genera, which shifts P = R/(N+1) for every genus. **The four lowest GMAVs do not change** (*Moina* 1.73, *Ceriodaphnia* 5.53, *Bosmina* 26.3, *Hexagenia* 232.2), so the FAV extrapolation would start from the same four values. Family coverage stays 3 of 8 taxonomic categories, so there is still no FAV, FACR or FCV.
    - `ToxSummary_removed_rows.csv`: the two byte-identical Gelinas et al. 2012 rows were merged into one, with both removal reasons preserved (removed once on 2026-12-11 as a duplicate, again on 2026-12-14 as non-apical). 75 → 74 rows.
    - `ToxSummary_removed_rows.csv`: the Best et al. 2001 row carried a literal `NA` where its paper-specific clause belonged. Restored, and its two inherited defects are now documented — the endpoint label `Development` stands over a cardiac measurement, and 5 µg/L was recorded as a LOEC when the workbook has 5 as the corresponding NOEC and 50 as the LOEC. The values are deliberately left as they were: this file records what `ToxSummary.csv` actually held, so correcting them would falsify that record.
## 5. The *Lymnaea* addition — judgement calls to check

All six rows are **single-concentration limit tests at 33 µg/L**, so no row is
bounded on both sides and **none yields a ChV under Section VI.F**.

- **Locomotion was dropped.** The Gerard row bundled survival, growth and
  locomotion; locomotion is behavioural and non-apical, consistent with your
  GSI/HSI ruling. The row was split into separate Mortality and Growth
  entries — which does give the 33 µg/L NOEC two rows' weight in the species
  median.
- **Egg-mass duration recorded as 14 d.** The paper gives no fixed figure
  ("from laying to end of hatching"); 14 d is the observed treatment hatching
  span against 7 d in controls.
- **Neither PDF is in the project folders.** Both rows are marked "Verified —
  full text" by Alvina, so this addition rests on her extraction and has not
  been independently checked against the primary text.
- ***Lymnaea* supplies the Rotifera/Annelida/Mollusca family** — one of the five
  missing an acceptable Acute Value — but every row is chronic with no LC50, so
  **the family count stays at 3 of 8** and the FAV/FCV remain suppressed.

---

## 6. Workbook-to-dataset coverage check (2026-12-14)

Prompted by noticing that *Hexagenia* read as a new species even though the
change log recorded correcting a *Hexagenia* NOEC. It did: that row was in the
workbook and had never been carried into `ToxSummary.csv`.

Of **148 workbook values, 63 appear in the dataset and 85 do not.** Most of the
85 are legitimate: non-apical endpoints, non-CA species, shorter-duration
duplicates, crude-extract studies, and plants/algae (*Lemna*, *Wolffia*,
*Cladophora*), which the screening criteria exclude outright - **plants are not
included in this analysis, and no Final Plant Value is derived under XI.C**. After filtering to apical endpoints on CA-relevant species, **22 remain**,
and those reduce to **four** real gaps (see the correction below - it was first reported
as three):

| Gap | Status |
|---|---|
| *D. magna* (Shahmohamadloo) 21-d LC50 85.72, EC50 45.85 | **ADDED** - the rows existed but the dose metrics had never been carried across. Same omission as the *C. dubia* fix. No numerical effect: both rows are chronic, so they create no Acute Value. |
| *Hexagenia* (Shahmohamadloo) 21-d NOEC 100 | **ADDED** - HC5 0.0705 -> 0.0772. Unbounded, so it yields no ChV under VI.F and the ACR is unchanged. Family count stays 3 of 8. |
| *Brachionus calyciflorus* (Huang 2012) LOEC 1, LOEC 0.001, NOEC 200 | **NOT ADDED** - endpoints are mictic rate and sex ratio, ruled non-apical. Worth noting the LOEC of 0.001 µg/L is three orders of magnitude below anything else here and would have dominated the SSD. |
| *Diaptomus birgei* (DeMott 1991) 48-h LC50 450 and 1000 | **CORRECTED** - found only when the user asked. The row carried `LOEC 500`, a value absent from the paper (correction 10). Replaced by two rows, one per test design. No numerical effect: **LTH confirmed on 2026-12-14 that it is not California-relevant** - neither the species nor any other species of the genus occurs in California. The workbook, which had said otherwise, was corrected. |

One correction to the check itself: it first flagged *O. mykiss* Tencalla
NOEC 73.1 as missing. It is not - the dataset holds 73. The matcher was
comparing at full precision.

### The check had a blind spot, and the user found it

It matched workbook values **numerically**. For values that are not clean
numbers it fell back to asking only *"does this species appear in the dataset
at all"* and marked them present without checking the value. **Five workbook
values** sit in that blind spot: both *Diaptomus birgei* LC50 ranges, the
*Lampsilis* unbounded NOEC, the *Salmo trutta* `41-57` LOEC, and the
*O. mykiss* congener-split LOEC.

All five were re-checked by hand. *O. mykiss* and *Salmo trutta* are present
and correct. **The *Diaptomus* LC50s were not** - that is the fourth gap, and
it turned out to be a value that does not exist in its source paper
(correction 10 in section 4).

> **A retraction.** An earlier version of this section, and the commit message
> of `e8f4484`, stated that *Lampsilis siliquoidea* had no row in the dataset
> and that the gap was open. **That was wrong.** The study is **Gene et al.
> 2019** (Shahmohamadloo is a co-author, and the search keyed on co-author
> names); the dataset **does** hold two *Lampsilis* rows, a 3-d NOEC of 22 and
> a 28-d NOEC of 0.97 µg/L; and the species is **correctly excluded and could
> never have been included** - the workbook flags both species *and* genus as
> `No`, on the basis that *"California's native freshwater mussels are
> Anodonta, Gonidea angulata and Margaritifera falcata; there is no native
> Lampsilis."* Unlike *Diaptomus* and *Lymnaea* there is no "Uncertain" and no
> group-level claim, so it is not a judgement call. Only the two LC50 dose
> metrics are uncarried, on non-CA rows, with no effect on any analysis. The
> pushed commit message cannot be amended; change log row 28 is the correction
> of record.

The lesson is narrow: the check is reliable for clean numeric values,
unreliable for ranges and free text, and its follow-up must read the
California flags before calling anything a gap.

### A silent-failure mode was found and closed

The *Hexagenia* row reports one unbounded NOEC covering two endpoints ("no
lethality and no growth impairment"), so it was first labelled
`Mortality + Growth`. **Both documents ran clean and the number did not move.**
Each filters endpoints against a fixed whitelist and drops anything
unrecognised *without warning* - the row was in the data and invisible to the
analysis. Only checking the HC5 caught it.

`ACR.qmd` and `SSD.qmd` now **stop with an explicit error** naming any
unrecognised endpoint label. The guard was tested by re-injecting
`Mortality + Growth`: both documents fail loudly. Any future label - a typo or
a new category - is now caught rather than silently ignored.

The row was originally recorded as a single `Mortality` row with the growth result
in the `note`, so one test contributed one datum. **It was split into separate
Mortality and Growth rows on 2026-12-14**, which moved *Hexagenia* from 10 to 55 and
the HC5 from 0.0734 to 0.0772. (An earlier draft of this document gave both figures as
0.0772 and described the split as hypothetical; both are corrected here.)

That 16-d *Hexagenia* row has since been reclassified **acute** under the duration
rule, and it was the genus's only bounded chronic NOEC/LOEC pair - so *Hexagenia* now
yields **no ACR at all**. See section 1.

---

## 7. Open items — your call

1. **Eight NOECs remain derived** as LC50/10 — three DeMott (*D. pulex*,
   *D. pulicaria*, *D. hyalina*), three *Moina* (Nandini 2021) and two
   *A. aegypti* (Kiviranta 1992, added 2026-12-15 and missed when this item
   said six). Each is labelled `DERIVED VALUE` in the `note` column. All three
   papers report only LC50s for mortality, so there may be nothing to pull.

   All eight are acute, so each takes the acute-to-chronic ÷10 **on top of**
   the datasheet's ÷10: the value entering SSD panel B is the reported LC50
   divided by 100. SSD.qmd's Limitations states this is the intended
   combination of the two assessment factors, but it is the largest
   extrapolation in the analysis, and it sets the lowest point in the
   distribution (*M. macrocopa*, 0.0156 µg/L from an LC50 of 1.56).
2. **Five of ten Acute Values are duration-non-compliant** — *C. dubia* 168 h
   and *Moina* 24 h against IV.E.1's 48 h; *Hexagenia* 72 h against IV.E.3's
   96 h. Computed and reported in `ACR.qmd`. Retained because removing them
   would leave too few genera to demonstrate anything.
3. **22 of 84 rows are Mehinto-inherited and never independently verified**
   against the primary literature — including the Gelinas rows that produced
   the duplicate above.
4. **Nominal-concentration rule cannot be audited from the data.**
   `ToxSummary.csv` records no quantification method.
5. ***Lymnaea*'s native-genus basis needs checking.** The workbook justifies
   it with "Lymnaeid pond snails generally are native to California" - that is
   a claim about **Lymnaeidae, the family**, not about *Lymnaea*, the genus.
   A California species list for the family runs heavily to *Galba*,
   *Stagnicola*, *Lanx*, *Radix* and *Pseudosuccinea*; the only *Lymnaea* on it
   is *L. stagnalis* itself. If so, "native species in genus" is circular - it
   reduces to the species claim, which the FWGNA account the workbook cites
   says has no recent Californian records. NatureServe ranks it SNR (unranked)
   in California. COUNTER-ARGUMENT: the genus concept is contested, and Correa
   et al. (2010) argued *Lymnaea* should absorb much of what is now called
   *Stagnicola* - under that reading the basis holds. Worth a definitive check
   in GBIF or CNDDB rather than a web search. **If *Lymnaea* were dropped the
   HC5 would return to roughly 0.0581 µg/L** and CA-relevant counts to 15
   species across 20 studies.

---

## 8. Manuscript errors on record

These are in the Word document, not the repository:

1. §3.2 says the FACR pairing is available for *O. mykiss* — it is *D. magna*.
2. §3.2's ACR passage still describes a ratio below 1, acclimation, and
   FACR = 2 — all consequences of the Wan unit error.
3. §3.1's "one native + eight native-genus + eight resident" sums to 17 but
   there are now 16 CA-relevant species.
4. §3.2 says the modified SSD spans "six different families" — it is seven.
5. §3.1's counts need refreshing: **35 studies**, **16 CA-relevant species**,
   **27 acute + 24 chronic** CA-relevant rows.

---

## 9. Where to look

- `Data/ToxSummary.csv` — column 19, `revision_since_2026_12_10`, says for every
  row whether it was added, changed (with the specific edit) or untouched:
  **59 unchanged, 7 changed, 17 added**.
- `Data/ToxSummary_removed_rows.csv` — all 38 removed rows with a
  `removal_reason`. 17 of them were CA-relevant.
- `Data/microcystin_toxicity_values_LTH_merged.xlsx`, "LTH change log" — 23
  entries with full reasoning.
- `ACR.qmd`, *Departures from EPA (1985) test acceptability rules* — the
  computed duration-compliance check.

**Both documents run clean. `ACR.html` and `SSD.html` are both stale — the
*Lymnaea* rows landed after the last `ACR.html` render, and `SSD.html` has not
been re-rendered since October.**

## 10. Two decisions closed on 2026-12-14

**1. *Diaptomus birgei* is not California-relevant.** LTH: *"neither the
species nor other species from the same genus are in California."* This closes
the *Diaptomus*/*Lymnaea* consistency question raised when the corrected DeMott
values were entered.

**The workbook was the file in error, not the dataset.** It had recorded
"Native to California (species): Uncertain" and "native species in genus: Yes";
both are now `No` and the basis text is replaced. `ToxSummary.csv` already
carried all four flags as `No`, and has since the earliest commit - **no data
change was needed there and no number moved.**

The old basis read *"Diaptomid copepods generally are native and abundant in
California"* - a claim about the **family** Diaptomidae, not about the genus,
which is the test the column actually applies. It also said the species is
"now generally placed in *Aglaodiaptomus*"; GBIF's backbone places it in
***Onychodiaptomus*** - accepted name ***Onychodiaptomus birgei* (Marsh,
1894)**, with *Diaptomus birgei* Marsh, 1894 as its synonym.

***Lymnaea stagnalis* is unaffected** and stays California-relevant. The two
species were raised together because their workbook flags were identical, but
the determinations differ on the facts: there are native lymnaeids in
California, and per LTH there is no *Diaptomus*. Its accepted name is
***Lymnaea stagnalis* (Linnaeus, 1758)**, verified.

**2. The *Hexagenia* 21-day row is split into Mortality and Growth.** The
Shahmohamadloo test reported one unbounded NOEC of 100 µg/L covering both no
lethality and no growth impairment, and had been entered as a single Mortality
row. It is now two rows from the same test.

| | *Hexagenia* value | HC5 |
|---|---|---|
| single row (previous) | 10 | 0.0734 |
| **split (now)** | **55** | **0.0772** |

The NOEC is still unbounded, so it yields no Chronic Value under VI.F, the ACR
is unchanged, and the family count stays 3 of 8.

**The *Lymnaea* row split was checked, and is correct.** The workbook holds 5
rows and the dataset 6. The mapping is one-to-one except a single Gerard row
reading *"survival, growth and locomotion all unaffected"* (NOEC 33), which
became a **Mortality** row and a **Growth** row, locomotion correctly dropped
as non-apical. That is one test reporting two apical endpoints - exactly the
*Hexagenia* case decided the same day, so the two are now consistent. No
change made. *Caveat:* neither the Gerard 2005 nor the Lance 2011 PDF is in
the project folders, so this rests on Alvina's notes, marked "Verified - full
text" for all five rows, not on the papers themselves.
NA
> happens to agree with it, but it was never explicitly reviewed.

## 11. *Lymnaea stagnalis* confirmed a California native species (2026-12-14)

LTH: ***Lymnaea stagnalis* is a California native species and is therefore**
**California relevant.** Species-level status goes from *Uncertain* to **Yes**
in the workbook (5 rows) and `ca_native` from `No` to **`Yes`** in the dataset
(6 rows).

**No number moves** - `ca_relevant` was already `Yes`, so the HC5 stays
**0.0772 µg/L**. What changes is the *ground* of the inclusion: it no longer
depends on the native-genus argument at all.

That matters because the native-genus argument is precisely what failed for
*Diaptomus*. The superseded *Lymnaea* basis closed with *"Lymnaeid pond snails
generally are native to California"* - a **family**-level claim offered against
a genus-level column, the same conflation found in the *Diaptomus* basis. It
had also noted that the Freshwater Gastropods of North America account reports
no recent Californian records. **Neither is load-bearing now.**

Accepted name verified against GBIF: ***Lymnaea stagnalis* (Linnaeus, 1758)**,
basionym *Helix stagnalis* Linnaeus, 1758.
