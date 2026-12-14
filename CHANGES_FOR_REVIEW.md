# Changes for review — microcystin threshold dataset

Last updated 2026-12-14. Baseline for every comparison below is commit `c7f8b94`,
the state of the repository before this work began.

**Everything here is reversible and nothing has been published.** The point of
this document is to let you check the judgement calls, not just the arithmetic.

---

## 1. Where the numbers landed

| | Baseline | Now |
|---|---|---|
| ToxSummary rows | 104 | 82 |
| Studies | 48 | 35 |
| Species | 23 | 24 |
| CA-relevant rows | 52 | 50 |
| CA-relevant species / studies | 11 / 17 | 16 / 22 |
| CA-relevant acute / chronic rows | 20 / 16 | 27 / 23 |
| SSD species / families | 11 / 7 of 8 | 16 / 7 of 8 |
| **HC5** | **0.0810 µg/L** | **0.0705 µg/L** |
| FAV / FACR / FCV | not derivable (2 genera) | **not derived — 5 of 8 families missing** |

The HC5 moved down overall, i.e. more protective. It did not move smoothly:
0.0810 → 0.1463 (adding *Hexagenia*, *C. dubia*, DeMott) → 0.0496 (*Moina*) →
0.0483 (*Dugesia* measured NOEC) → 0.0608 (duplicate row removed) → 0.0581
(*Hexagenia* measured NOEC) → **0.0705** (*Lymnaea*, which is tolerant and pulls
the curve back up).

The ACR route changed character rather than value. It previously failed for
want of genera; there are now five (*Moina* 1.73, *Ceriodaphnia* 5.53,
*Hexagenia* 232, *Dugesia* 3557, *Daphnia* 14036 µg/L), but it still fails
because **only three of the eight EPA families have an acceptable Acute Value**
and no fish family contributes an ACR. `ACR.qmd` now refuses to compute FAV,
FACR or FCV at all in that situation, citing Sections III.B.1, III.B.2 and
III.D, instead of printing a number the data do not support.

---

## 2. Scientific decisions you made, and what each one did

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

## 3. Corrections found in the data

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
6. **Zhang 2019 reference strings** — two papers, not three.
7. **Two `note` values silently lost** by commit `e91957f` and restored.
8. ***Moina* duration** — workbook recorded 48 h; the paper says 24 h.
9. ***Lymnaea* citation** — the change log attributed these rows to
   "Gerard & Poullain 2005" and called it a paper already cited. Both wrong:
   Gerard & Poullain 2005 is the *Potamopyrgus* paper, and the rows come from
   **two** papers — Gerard, Brient & Le Rouzic 2005 and Lance et al. 2011.

---

## 4. The *Lymnaea* addition — judgement calls to check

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

## 5. Open items — your call

1. **Six NOECs remain derived** as LC50/10 (three DeMott, three *Moina*). Each
   is labelled in the `note` column. Both papers report only LC50s for
   mortality, so there may be nothing to pull.
2. **Five of ten Acute Values are duration-non-compliant** — *C. dubia* 168 h
   and *Moina* 24 h against IV.E.1's 48 h; *Hexagenia* 72 h against IV.E.3's
   96 h. Computed and reported in `ACR.qmd`. Retained because removing them
   would leave too few genera to demonstrate anything.
3. **22 of 82 rows are Mehinto-inherited and never independently verified**
   against the primary literature — including the Gelinas rows that produced
   the duplicate above.
4. **Nominal-concentration rule cannot be audited from the data.**
   `ToxSummary.csv` records no quantification method.

---

## 6. Manuscript errors on record

These are in the Word document, not the repository:

1. §3.2 says the FACR pairing is available for *O. mykiss* — it is *D. magna*.
2. §3.2's ACR passage still describes a ratio below 1, acclimation, and
   FACR = 2 — all consequences of the Wan unit error.
3. §3.1's "one native + eight native-genus + eight resident" sums to 17 but
   there are now 16 CA-relevant species.
4. §3.2 says the modified SSD spans "six different families" — it is seven.
5. §3.1's counts need refreshing: **35 studies**, **16 CA-relevant species**,
   **27 acute + 23 chronic** CA-relevant rows.

---

## 7. Where to look

- `Data/ToxSummary.csv` — column 19, `revision_since_2026_12_10`, says for every
  row whether it was added, changed (with the specific edit) or untouched:
  **59 unchanged, 7 changed, 10 added 2026-12-11, 6 added 2026-12-14**.
- `Data/ToxSummary_removed_rows.csv` — all 38 removed rows with a
  `removal_reason`. 17 of them were CA-relevant.
- `Data/microcystin_toxicity_values_LTH_merged.xlsx`, "LTH change log" — 23
  entries with full reasoning.
- `ACR.qmd`, *Departures from EPA (1985) test acceptability rules* — the
  computed duration-compliance check.

**Both documents run clean. `ACR.html` and `SSD.html` are both stale — the
*Lymnaea* rows landed after the last `ACR.html` render, and `SSD.html` has not
been re-rendered since October.**
