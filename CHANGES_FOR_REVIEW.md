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
| **HC5** | **0.0810 µg/L** | **0.0714 µg/L** |
| FAV / FACR / FCV | not derivable (2 genera) | **not derived — 5 of 8 families missing** |

`ToxSummary.csv` now holds **California-relevant rows ONLY** (62 of them), so the
"ToxSummary rows" and "CA-relevant rows" lines are now the same number. The 74 rows
that were screened out live in `ToxSummary_removed_rows.csv`.

The HC5 moved down overall, i.e. more protective. It did not move smoothly:
0.0810 -> 0.1463 (adding *Hexagenia*, *C. dubia*, DeMott) -> 0.0496 (*Moina*) ->
0.0483 (*Dugesia* measured NOEC) -> 0.0608 (duplicate row removed) -> 0.0581
(*Hexagenia* measured NOEC) -> 0.0705 (*Lymnaea*, tolerant) -> 0.0772
(*Hexagenia* chronic row recovered from the workbook) -> 0.1310 (*Hexagenia* 21-d row
split; three non-apical Salmonid rows removed; *Xenopus laevis* added) -> 0.0859
(**Lamb 2019 corrected** - the single largest move of the later rounds) -> 0.0873
(*Cyprinus carpio*, Palikova 2003) -> 0.0717 (acute/chronic set by the published
duration rule: chronic at 21 d, or 28 d for fish and mollusks) -> 0.0711 (Freitas NOEC/LOEC removed) -> **0.0714** (Jin 2024 moved onto its SI Table S2).

The ACR route changed character rather than value. It previously failed for
want of genera; there are now eight (*Moina* 1.73, *Ceriodaphnia* 5.53,
*Bosmina* 26.3, *Hexagenia* 232, *Dugesia* 3557, *Artemia* 3800, *Daphnia* 10141,
*Aedes* 18110 µg/L), but it still fails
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
    - **Effect:** the SSD is untouched — HC5 stays 0.0717 µg/L (CI 0.0119–0.605; the 0.0639–3.14 interval quoted here earlier was the chronic-only panel's, not the headline panel's) and the chronic-only panel stays 0.332, because the SSD reads `noec_ug_l`, which already held 2000. On the acute side *Artemia* gains an SMAV of 3800, the SMAV table goes 12 → 13 species, usable acute rows 15 → 16, and the FAV ranking goes 7 → 8 genera, which shifts P = R/(N+1) for every genus. **The four lowest GMAVs do not change** (*Moina* 1.73, *Ceriodaphnia* 5.53, *Bosmina* 26.3, *Hexagenia* 232.2), so the FAV extrapolation would start from the same four values. Family coverage stays 3 of 8 taxonomic categories, so there is still no FAV, FACR or FCV.
    - `ToxSummary_removed_rows.csv`: the two byte-identical Gelinas et al. 2012 rows were merged into one, with both removal reasons preserved (removed once on 2026-12-11 as a duplicate, again on 2026-12-14 as non-apical). 75 → 74 rows.
    - `ToxSummary_removed_rows.csv`: the Best et al. 2001 row carried a literal `NA` where its paper-specific clause belonged. Restored, and its two inherited defects are now documented — the endpoint label `Development` stands over a cardiac measurement, and 5 µg/L was recorded as a LOEC when the workbook has 5 as the corresponding NOEC and 50 as the LOEC. The values are deliberately left as they were: this file records what `ToxSummary.csv` actually held, so correcting them would falsify that record.
13. **Freitas 2014 NOEC and LOEC removed; three `doses` counts corrected** — 2026-12-16.
    - *Freitas et al. 2014* (`10.1016/j.hal.2013.11.004`). The **LC50 is confirmed**:
      Table 2 gives 243.47 mg extract/L for the single-exposure hepatotoxic arm
      (*Microcystis aeruginosa* NPLJ-4, MC-LR = 80% of its hepatotoxins), MC-LR content
      was 6010 µg/g, and 243.47 × 6.010 = **1463.3 µg MC-LR/L** — the recorded value,
      which the paper also states directly. It is the single-toxin arm, not the
      hepatotoxin/neurotoxin mixture (1286.9 µg/L) and not the *Anabaena* neurotoxic arm.
    - **NOEC 1202 and LOEC 2404 removed on LTH's instruction**, leaving only the LC50.
      Worth recording precisely what they were, since it differs slightly from the
      premise: they were **not** the feeding-inhibition values (those are 31.25 and
      62.5 mg/L, i.e. 187.8 and 375.6 µg MC-LR/L) but the 200 and 400 mg/L steps of the
      **acute dose series** converted at 6.010. Either way they are unsupportable — the
      paper reports NOEC and LOEC **only for feeding inhibition**, a non-mortality
      endpoint, and states no mortality NOEC or LOEC at all. The removed NOEC also sat
      at 82% of the LC50.
    - **Effect:** *D. magna* keeps six other rows, so it stays in the SSD, but its
      per-species median NOEC-equivalent falls. **HC5 0.0717 → 0.0711 µg/L**; the
      chronic-only panel is unchanged at 0.332, and the SMAV table, Table 3 and the ACR
      are unchanged because the SMAV uses the LC50, which is retained.
    - **`doses` corrected in three places**, all of which had counted the control that
      the convention excludes: Freitas **8 → 7**, Lamb **7 → 6**. (See §7 item 3.)

14. **`doses` audit — complete for all 23 studies (2026-12-16).** LTH supplied the
    remaining PDFs, so every study except two has been checked against its source. Three
    corrections and one larger finding came out of it.

    **Corrected — the control was being counted:**
    - **Palikova 2003**, acute rows **4 → 3**. The paper divides eggs into "four groups",
      which is three extract treatments plus a toxin-free control.
    - **Palikova 2003**, chronic rows **3 → 2**. The 30-day arm ran only the low and
      medium treatments — "Both groups with high concentration were finished after 8 days
      because the mortality of embryos was very high", and Tables 3 and 4 list only
      medium, low and control.
    - **Huang 2012**, **8 → 7**. The series is 0, 0.001, 0.01, 0.1, 1, 10, 100, 200 µg/L —
      eight values *including* the zero control.

    **Confirmed as recorded:** Lance 2011 (1, 1, 1 — single dissolved-MC concentration of
    33 µg/L), Ondracek 2015 (1, 1, 1), Stankovich 2022 (3 — "1, 5 and 10 µg/L"), and the
    Smith 2008 rows carrying 3 and 5. Jin 2024's 19 is confirmed by SI Table S1 (above).

    **Smith 2008 and Wan 2021 closed 2026-12-16 — `doses` is now verified from source
    for all 23 studies, every one of them read from source.**
    - **Smith 2008** had two rows wrong, in opposite directions, because its three
      experiments were crossed. The **72-h and 96-h LC50 rows go 6 → 5**: those LC50s
      come from the *hatchling* exposure, whose series is "no MC-LR (control), 0.001,
      0.01, 0.1, 1.0, or 10 µg/mL", and the paper's Statistical Analysis section confirms
      it — "LC50 values for the hatchling nymphs … were determined using LOGIT
      analysis". The **7-day mortality row goes 5 → 7**: that is the *large nymph*
      exposure, with "a control (no MC-LR), 0.001, 0.01, 0.1, 1.0, 2.5, 5.0, and 10.0
      µg/mL". Its unbounded NOEC of 10000 µg/L is right — no large nymph died at any
      concentration. The 16-day egg row's `doses = 3` was already correct.
    - **Wan 2021** needed no change: `doses` 9, 4, 4 all confirmed from its Table 1. The
      acute MC-LR series runs 0, 1.56, 3.12, 6.25, 10.00, 12.50, 15.00, 25.00, 50.00 and
      100.00 mg/L (nine non-control), and the chronic series 0, 10, 50, 250, 1250 µg/L
      (four). The recorded EC50 of 13460 µg/L matches the paper's 13.46 mg/L.

    Both are purified-toxin studies — Smith used Alexis Biochemicals, Wan used MC-LR of
    ≥95% purity — so **all 23 studies are now classified against the Table 1
    quantification rule** (all 23 read from source), with no row in the excluded category (see item 4).
    Wan, like Ondracek and Stankovic, is a mixture study whose MC-LR-alone arm is the one
    used here.

    **Two reference strings corrected:** *Stankovich* → **Stankovic** (the first author is
    Stankovic N; the old string was a transliteration), and *Jin et al. 2024, Integrative
    Zoology* gains its volume, **19**. Jin's year was checked and left at 2024: volume 19
    carries 2024 issues, and Crossref's 2023 date is the online-first appearance.

    **A note on two study designs, since both could have gone wrong and did not.**
    **Ondracek 2015** is a *mixture* study — nine groups combining paraoxon, bromadiolone
    and MC-LR. The three dataset rows correctly use only the MC-LR-alone arm (500 µg/L,
    96 h, FETAX, purified toxin from Enzo Life Sciences). **Stankovich 2022** likewise
    runs a toxic *Trichormus variabilis* strain alongside other stressors; the dataset row
    is the purified-MC-LR arm, with concentrations confirmed by HPLC-DAD and ELISA. Both
    are admitted by Table 1, and both extend the item 4 classification — **21 of 23
    studies now classified, still with no row in Table 1's excluded "nominal (cell
    extracts)" category — Abdel-Latif 2017, the last candidate, was cleared on 2026-12-16.**

    **Palikova's 0.5/5/50 is correct, and I had it wrong at first.** The abstract gives
    130, 13 and 1.3 µg/L, which looks like a contradiction. It is not: those are the
    *cumulative total microcystins*, while 50, 5 and 0.5 µg/L are the *MC-LR* content of
    the same three treatments. The dataset uses the MC-LR basis, which is the paper's own
    figure and the right one. The extract's MC content was measured by HPLC, so Table 1
    admits it.

15. **Palikova 2003 — three corrections after reading the source (2026-12-16).**
    - `doses` **4 → 3** (acute) and **3 → 2** (chronic); see item 14.
    - Chronic **Mortality** was re-examined and **left as recorded, at NOEC 0.5 /
      LOEC 5**. I had briefly changed it to LOEC 0.5 with an unbounded NOEC, reasoning
      from the abstract's statement that the low concentration "caused an increase in
      dead larvae only after the long-term exposure (p < 0.05)". **LTH overruled that:**
      in the percentage-of-dead-larvae column the **medium** dose is the LOEC and the
      **low** dose is the NOEC. That is the reading Table 4's letters actually support —
      medium 20.43 **A,a** differs from control 6.98 **B**, while low 11.17 **AB** shares
      a group with the control — and it matches the discussion, which attributes the
      long-term effect to the medium concentration "in particular". The change I had
      made required inferring a significance letter the journal omitted, which was an
      over-reading of the abstract against the table. No number moved either way.
    - **Not** a correction: the 0.5/5/50 µg/L series is right. The abstract's 130/13/1.3
      are cumulative *total* microcystins for the same three treatments; the dataset
      correctly uses the MC-LR basis.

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

*Each item was re-checked against the live data on 2026-12-16. Three of the five
have moved; the status line on each says how far it got and what, if anything, is
still needed from you.*

1. **Eight NOECs remain derived** as LC50/10 — three DeMott (*D. pulex*, *D. pulicaria*,
   *D. hyalina*), three *Moina* (Nandini 2021) and two *A. aegypti* (Kiviranta 1992).
   Each is labelled `DERIVED VALUE` in the `note` column.

   **Status: CLOSED 2026-12-16. All three papers were read; no measured NOEC is
   available in any of them, and all eight derived values stand.**

   - *DeMott et al. 1991*: Table 1 reports **only** 24-h and 48-h LC50s with 95% CIs.
     Per-concentration mortality appears only in figures, and only for *Diaptomus
     birgei*, which is excluded as non-CA. The three *Daphnia* LC50s in the dataset
     (9600, 21400, 11600 µg/L) match the paper's 48-h column exactly.
   - *Kiviranta et al. 1992*: "Dead larvae were recorded after 24 hr and 48 hr" and
     "LC50 values were calculated by the probit method (Finney, 1963)". Only the two
     fitted LC50s are reported.
   - *Nandini et al. 2021* (DOI `10.1016/j.ecohyd.2020.11.004`): the acute test used
     five bioassay concentrations plus a separate control, 24 h, with the LC50 fitted
     by probit. No per-concentration mortality, so nothing to read off. This also
     confirms `doses = 5`.

   **Decision on the *Moina* rows — LTH, 2026-12-16: "don't use that life table stuff.
   Just use the LC50s."** Nandini also ran a life table at 5% and 10% of the LC50.
   Those sub-lethal data are **not used**; the LC50s and the NOECs derived from them
   stand as recorded (0.156, 0.130, 0.256 µg/L). No value changed.

   **One point retained for disclosure, because a reviewer with the paper could raise
   it:** 10% of the LC50 numerically equals the derived NOEC in all three rows, and the
   life table reported significant effects at that concentration (life span, generation
   time, gross and net reproductive rates). The derived NOEC is therefore a conservative
   stand-in rather than an observed no-effect level — which is what the `DERIVED VALUE`
   label already says, and it is true of all eight rows, not only these three. Worth a
   sentence in the Limitations if the derived NOECs are described there.

   Two further things the Nandini PDF settled, both favourable:
   - **The source organism is *Microcystis*** — *M. aeruginosa* (June), *M. flos-aquae*
     + *M. wesenbergii* (September), *M. flos-aquae* (March), from the Virgilio Uribe
     Rowing Canal, Xochimilco, with microcystin quantified by ELISA before the
     bioassays. This is a genuine microcystin exposure. **Caveat:** the discussion
     notes *M. wesenbergii* contains "very little or no microcystins", which bears on
     the September sample — the one with the lowest LC50.
   - The workbook cites this paper as *Ecohydrology & Hydrobiology* **21(3)**;
     Crossref records it as **issue 2**, pages 333–340. The dataset's `reference`
     string carries no issue number, so nothing here is affected — but the workbook
     citation is wrong in one of the two.

   All eight rows are acute, so each takes the acute-to-chronic ÷10 **on top of** the
   datasheet's ÷10: the value entering SSD panel B is the reported LC50 divided by 100.
   SSD.qmd's Limitations states this is the intended combination of the two assessment
   factors, but it remains the largest extrapolation in the analysis, and *M. macrocopa*
   sets the lowest point in the distribution (0.0156 µg/L).

2. **Acute Values that do not meet the Section IV.E duration rules.**

   **Status: this item was wrong and is now corrected.** It previously read "five of
   ten" and named only *C. dubia*, *Moina* and *Hexagenia*. The live figure computed
   by `ACR.qmd` is **8 of 16**, and the list was missing both *Aedes aegypti* rows from
   the outset; *Artemia salina* joined them on 2026-12-16. `ACR.qmd` has been right all
   along — it computes this — so only this summary was stale. The full list:

   | Species | Test | Required | Rule | Direction |
   |---|---|---|---|---|
   | *Aedes aegypti* | 24 h | 96 h | IV.E.3 | shorter |
   | *Aedes aegypti* | 48 h | 96 h | IV.E.3 | shorter |
   | *Artemia salina* | 24 h | 96 h | IV.E.3 | shorter |
   | *Ceriodaphnia dubia* | 168 h | 48 h | IV.E.1 | longer |
   | *Hexagenia* spp. | 72 h | 96 h | IV.E.3 | shorter |
   | *Moina macrocopa* ×3 | 24 h | 48 h | IV.E.1 | shorter |

   Retained because removing them would leave too few genera to demonstrate anything.
   Half the Acute Values in the derivation now fail a duration rule, which is a stronger
   statement than the one this document previously carried.

3. **Mehinto-inherited rows never independently verified** against the primary
   literature.

   **Status: CLOSED 2026-12-16. Every Mehinto-inherited row in the live file has now
   been read against its primary source.** The old figure of "22 of 84" predated several
   rounds of trimming; the live file holds 62 rows, of which 26 are `source = Mehinto`
   across 11 studies. All 11 have now been checked against the PDF.

   The final four, read on 2026-12-16:
   - **Shahmohamadloo et al. 2020** (`10.1016/j.ecoenv.2019.109945`) — **confirmed**.
     LC50 5.53 µg/L for *C. dubia* and 85.72 µg/L for *D. magna* match the abstract,
     and the reported reproductive effects at 2.5 µg/L are consistent with the LOECs
     recorded on the Growth and Reproduction rows. Microcystins quantified by LC-MS/MS.
   - **Abdel-Latif & Khashaba 2017** (`10.14202/vetworld.2017.955-963`) — **confirmed**.
     The immersion arm used a single concentration of 500 µg MC-LR/L for 21 d, so
     `doses = 1` is right; the paper states "No fish died throughout the whole
     exposure", so the NOEC of 500 is correctly unbounded with no LOEC; and `acute` is
     right, since 21 d is below the 28 d a fish needs to count as chronic.
   - **Lamb et al. 2019** (`10.1371/journal.pone.0219342`) — LC50 of 26.3 µg/L
     confirmed (48 h, 25 °C, Finney probit, purified MC-LR). **`doses` corrected 7 → 6**:
     the series is 0, 0.005, 0.05, 0.5, 5.0, 50, 100 µg/L and the 0 is the control,
     which this dataset's convention excludes — independently confirmed by the paper's
     `F5,30`, i.e. six treatment groups. The NOEC/LOEC were **left as recorded**: the
     paper says 0.5, 5.0 and 50 µg/L differ "from each other", not from the control,
     so it neither confirms nor refutes the NOEC; the control comparisons are letter
     codes in Fig. 1. Also settled: the temperature experiment held concentration fixed
     at 26.3 µg/L, so there is no temperature-specific LC50 to choose between.
   - **Freitas et al. 2014** (`10.1016/j.hal.2013.11.004`) — see §4 item 13; the LC50
     was confirmed but the NOEC and LOEC were removed on LTH's instruction.

   **A pattern worth noting:** three of the studies checked today had `doses` counts
   that included the control — Freitas (8 → 7), Lamb (7 → 6) — against a convention
   that excludes it. Worth a spot-check of the remaining counts if the column is
   reported in Table S1, which it is.

4. **Nominal-concentration rule cannot be audited from the data.**
   `ToxSummary.csv` records no quantification method, so Table 1's distinction between
   nominal purified/commercial-grade toxin (admitted) and nominal cell extracts
   (excluded) cannot be checked from the file itself.

   **Status: CLOSED 2026-12-16.** The premise holds — only 4 of 62 rows name a toxin
   form in `congener`, the rest say just "Microcystin-LR" or "Microcystins". But the
   underlying worry is now answered for **every study in the set**, by reading each paper's
   methods directly. **All 23 studies have been read from source (the last, Gerard et al.
   2005, *Environmental Toxicology* 20, was supplied by LTH on 2026-12-16).**

   - **Purified or commercial-grade toxin — admitted by Table 1 (17 studies):**
     DeMott 1991 (>98% by HPLC), Kiviranta 1992 (ODS-HPLC purified), Delaney 1995
     (HPLC purified), Fischer 2000 (Calbiochem, nominal in FETAX solution),
     Dvorakova 2002 (purified MCYST-LR), Jin 2024 (≥95% by HPLC, purchased),
     Lamb 2019 (Sigma-Aldrich), Gerard & Poullain 2005 and Gerard et al. 2005 (both
     Alexis, 33 µg/L), Huang 2012 (purified), Lance 2011 (dissolved MC-LR, 33 µg/L),
     Ondracek 2015 (Enzo Life Sciences), Smith 2008 (Alexis Biochemicals), Stankovic
     2022 (purified, HPLC-DAD and ELISA confirmed), Wan 2021 (≥95% purity), Oberemm
     1999 (purified arm, concentrations confirmed by HPLC), Bury 1995 (purified arm).
   - **Cell material or extract, but with microcystin content MEASURED (7 studies):**
     Tencalla 1994 (freeze-dried algae, MC-LR content quantified), Bury 1995 (lysed
     toxic cells arm, 41–68 µg MC-LR/L measured), Shahmohamadloo 2020 (LC-MS/MS),
     Nandini 2021 (ELISA), Freitas 2014 (ELISA, 6010 µg/g), Palikova 2003 (crude
     extract, MC content by HPLC), Abdel-Latif 2017 (crude extract; LTH confirmed the
     doses were measured).

   Bury contributes a row from each category, which is why the two counts sum to 24
   rather than 23.

   **Nothing in the set is "nominal (cell extracts)", the category Table 1 excludes.**
   Every extract-based exposure had its microcystin content measured, which Table 1
   admits. Note that Oberemm and Bury each ran *both* a purified and an extract arm, so
   the arm matters: Oberemm's rows are the purified arm, and Bury contributes one row
   from each.

   **Abdel-Latif & Khashaba 2017 — resolved 2026-12-16.** This was the one row where the
   rule looked like it might bite. The paper says plainly "Fish were immersed in the
   crude extract" at 500 µg MC-LR/L, with the lyophilised cells stated at 3500 µg/g, and
   the text does not say whether the 500 µg/L was measured in the water or computed from
   the cell content. **LTH ruled that the doses were measured, so the row passes the
   Table 1 screening criteria.**

   **Item 4 is therefore CLOSED.** All classified studies are placed, and **no row in the
   dataset falls in Table 1's excluded "nominal (cell extracts)" category.** Every
   extract-based exposure in the set had its microcystin content measured, which Table 1
   admits.

   **A quantification-method column was considered and ruled out** by LTH on
   2026-12-16. The findings are recorded in the row notes instead.

5. ***Lymnaea*'s `ca_native_genus` flag is weakly supported — but it is not
   load-bearing.**

   **Status: CLOSED 2026-12-16.** The disposal proposed below was carried out: the flag
   stays `Yes`, and all six *Lymnaea* rows now carry a note recording that it rests on a
   family-level claim and a contested genus concept, that GBIF's current backbone makes
   it effectively circular, and that `ca_relevant` does not depend on it. No number
   moves either way. The detail and the GBIF evidence follow.


   **Status: checked against GBIF on 2026-12-16. The concern is substantiated, and the
   item is also smaller than it looked.**

   Taking the smaller part first, because it governs what follows: §11 records LTH's
   2026-12-14 ruling that *L. stagnalis* **is** a California native species. The row
   carries `ca_native = Yes`, and `ca_relevant` is `Yes` on that flag alone. So
   `ca_native_genus` is **redundant for this species** — flipping it would not change
   `ca_relevant`, would not drop a single row, and would not move the HC5. This is a
   data-accuracy question about one flag, not a decision with a number attached.
   The earlier "if *Lymnaea* were dropped the HC5 returns to ~0.0581 µg/L" scenario
   applies only if the **species-level** ruling were reversed, and that ruling is yours
   and already made.

   What GBIF shows, for the record (California; `familyKey` 2852, `genusKey` 2291251):
   - **The family is genuinely well represented** — 2001 California records across 12
     genera, led by *Ladislavella* (608), *Galba* (555), *Lanx* (222), *Radix* (170),
     *Stagnicola* (103) and *Pseudosuccinea* (74). The workbook's sentence is true
     *as a statement about the family*.
   - **The genus is not.** *Lymnaea* has 133 California records in five species, and
     once the basis of each record is examined the list nearly collapses:
     *L. lawsoni*, *L. alamosensis* and *L. contracosta* are **fossil specimens only**;
     *L. leai* has 3 undated museum lots; and the remaining 29 records are
     ***L. stagnalis* itself**. So every non-*stagnalis* record in the genus is a
     fossil or an undated lot.

   **A separate finding, and it cuts the other way.** Of the 29 *L. stagnalis*
   records, 12 carry a year, spanning 1879–2025, and **two are 1984 or later**: a 2001
   preserved specimen at the California Academy of Sciences from Papoose Meadow,
   Lassen County, and a **2025 research-grade iNaturalist observation**. So the species
   *is* recently recorded in California. That **supports your 2026-12-14 ruling** and
   **contradicts the FWGNA account the workbook cites**, which reports no recent
   Californian records — worth knowing, since the workbook quotes that account as a
   reason for doubt.

   On the genus question, though, GBIF's current backbone leaves the native-genus basis
   effectively circular: strip out the fossils and *L. stagnalis* itself and almost
   nothing remains.

   **The counter-argument still stands.** Correa et al. (2010) argued *Lymnaea* should
   absorb much of what is now *Stagnicola*. GBIF currently treats *Stagnicola*,
   *Ladislavella* and *Hinkleyia* as separate accepted genera; under Correa's broader
   concept they would fall inside *Lymnaea* and the flag would be sound. So the only
   live question is **which genus concept to adopt**, and the answer changes nothing
   downstream.

   **Suggested disposal:** leave `ca_native_genus` as `Yes` but record in the row note
   that it rests on a family-level claim and a contested genus concept, and that the
   inclusion does not depend on it. Say so once in the manuscript if the nativity
   basis is described per species.

---

## 8. Manuscript edits — LTH is handling these separately

**Not a repository to-do.** LTH took these on directly on 2026-12-16; they are recorded here only so the findings are not lost, and they are no longer tracked as open items. Every one of them is in the Word document, not in this repository, so nothing in the code or data depends on them. The five below were the state of the manuscript as of 2026-12-15; check them against the current draft before acting, since item 5's counts in particular have moved more than once:

1. §3.2 says the FACR pairing is available for *O. mykiss* — it is *D. magna*.
2. §3.2's ACR passage still describes a ratio below 1, acclimation, and
   FACR = 2 — all consequences of the Wan unit error.
3. §3.1's "one native + eight native-genus + eight resident" sums to 17; the live
   data give **20 CA-relevant species**, which split **5 native species + 11
   native-genus + 4 resident-only** on a native > native-genus > resident
   precedence. (Raw flag totals overlap and do not sum: 5 native, 16 native-genus,
   13 resident.)
4. §3.2 says the modified SSD spans "six different families" — it is seven.
5. §3.1's counts need refreshing. **Recomputed from the live data 2026-12-16:**
   **23 studies**, **20 CA-relevant species**, **37 acute + 25 chronic** rows (62 total).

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
