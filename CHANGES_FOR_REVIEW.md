# Changes for review — microcystin threshold dataset

Prepared 2026-12-11. Baseline for every comparison below is commit `c7f8b94`,
the state of the repository before this work began.

**Everything here is reversible and nothing has been published.** The point of
this document is to let you check the judgement calls, not just the arithmetic.

---

## 1. Where the numbers landed

| | Baseline | Now |
|---|---|---|
| ToxSummary rows | 104 | 76 |
| Studies | 48 | 33 |
| Species | 23 | 23 |
| CA-relevant rows | 52 | 44 |
| SSD species / families | 11 / 7 of 8 | 15 / 7 of 8 |
| **HC5** | **0.0810 µg/L** | **0.0581 µg/L** |
| FAV / FACR / FCV | not derivable (2 genera) | **not derived — 5 of 8 families missing** |

The HC5 moved down, i.e. more protective. The trajectory across the day was
0.0810 → 0.1463 (adding *Hexagenia*, *C. dubia*, DeMott) → 0.0496 (*Moina*) →
0.0483 (*Dugesia* measured NOEC) → 0.0608 (duplicate row removed) → 0.0581
(*Hexagenia* measured NOEC).

The ACR route changed character rather than value. It previously failed for
want of genera; it now has five genera but still fails because **five of the
eight EPA families have no acceptable Acute Value**, and no fish family
contributes an ACR. `ACR.qmd` now refuses to compute FAV, FACR or FCV at all
in that situation, citing Sections III.B.1, III.B.2 and III.D, instead of
printing a number that the data do not support.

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

---

## 3. Corrections found in the data

1. **Wan 2021 unit error (1000×)** — NOEC 6.25→6250, LOEC 10→10000,
   EC50 13.46→13460 µg/L. Changed the ACR from 0.3022 to 302.2 and removed the
   VI.K.4 override.
2. **Duplicate row** — *O. mykiss* / Gelinas 2012 appeared twice, identical in
   every field, **in the source dataset**. Found by audit 2026-12-11. Removing
   it moved the HC5 from 0.0483 to 0.0608 — a 26% shift from one duplicated row.
3. ***Dugesia* NOEC** — 356 (derived as LC50/10) → **2400 measured**, LOEC 2600,
   from Jin et al. 2024 Table S1. A 6.7× change. **An earlier version of this
   document and the change log stated 2000/2400; that was wrong** and had been
   carried forward without checking it against the paper.
4. ***Hexagenia* hatchling NOEC** — 110 and 4.9 (derived) → **10 measured**,
   LOEC 100, from the paper's own dose series.
5. ***Macrobrachium* duration** — a week-3 result recorded as 7 d → 21 d.
6. **Zhang 2019 reference strings** — two papers, not three. The two
   *Chemosphere* 222 strings are the same paper.
7. **Two `note` values silently lost** by commit `e91957f` and restored.
8. ***Moina* duration** — Alvina's workbook recorded 48 h; the paper says 24 h.

---

## 4. Open items — your call

1. **Six NOECs remain derived** as LC50/10 (three DeMott, three *Moina*). Each
   is now labelled in the `note` column. Both papers report only LC50s for
   mortality, so there may be nothing to pull.
2. **Five of ten Acute Values are duration-non-compliant** — *C. dubia* 168 h
   and *Moina* 24 h against IV.E.1's 48 h; *Hexagenia* 72 h against IV.E.3's
   96 h. Computed and reported in `ACR.qmd`. Retained because removing them
   would leave too few genera to demonstrate anything.
3. **22 of 76 rows are Mehinto-inherited and never independently verified**
   against the primary literature — including the Gelinas rows that produced
   the duplicate above.
4. **Nominal-concentration rule cannot be audited from the data.**
   `ToxSummary.csv` records no quantification method.
5. **Git remote** — GitHub reports the repository moved to
   `SCCWRP/Microcystin_Tox`. The local remote still points at `leahth/`.

---

## 5. Manuscript errors on record

These are in the Word document, not the repository:

1. §3.2 says the FACR pairing is available for *O. mykiss* — it is *D. magna*.
2. §3.2's ACR passage still describes a ratio below 1, acclimation, and
   FACR = 2 — all consequences of the Wan unit error.
3. §3.1's "one native + eight native-genus + eight resident" sums to 17 but
   there are 15 CA-relevant species.
4. §3.2 says the modified SSD spans "six different families" — it is seven.
5. §3.1's study count needs refreshing: **33** studies, **15** CA-relevant
   species, 27 acute + 17 chronic CA-relevant rows.

---

## 6. Where to look

- `Data/ToxSummary.csv` — column 19, `revision_since_2026_12_10`, says for every
  row whether it was added, changed (with the specific edit) or untouched.
- `Data/ToxSummary_removed_rows.csv` — all 38 removed rows with a
  `removal_reason`. 17 of them were CA-relevant.
- `Data/microcystin_toxicity_values_LTH_merged.xlsx`, "LTH change log" — 23
  entries with full reasoning.
- `ACR.qmd`, *Departures from EPA (1985) test acceptability rules* — the
  computed duration-compliance check.

**Both documents run clean. `ACR.html` and `SSD.html` are stale and need
re-rendering in Positron.**
