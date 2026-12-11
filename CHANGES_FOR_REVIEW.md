# Changes since the original dataset — for review

Generated 2026-12-11. This is **not** the change log in the workbook. The change log
is organised by *item* and mixes corrections, candidate additions that were **not**
made, confirmed exclusions and open questions. This document answers a narrower
question: **what is actually different now from what we started with, and what do I
need from you.**

Baseline for everything below is commit `c7f8b94` ("Editing explanatory text and
rendering html files") — the last state before this round of work.

---

## Part 1 — `Data/ToxSummary.csv`: what actually changed

Verified by diffing the current file against `git show c7f8b94:Data/ToxSummary.csv`,
matching rows on species + reference + endpoint + duration + exposure type.

| | Original | Current |
|---|---|---|
| Rows | 104 | 69 |
| Unique studies | 48 | 32 |
| Species | 23 | 18 |
| CA-relevant rows | 52 | 36 |
| Columns | 18 | 18 (identical names) |

**Rows added: none.** No new data was introduced into the analysis dataset.

### 1a. Thirty-five non-apical rows removed  *(intended — you approved this)*

| Endpoint removed | Rows |
|---|---|
| Histology | 11 |
| Subcellular (gene and protein) | 11 |
| Subcellular (protein) | 6 |
| Behavior | 4 |
| Subcellular (gene) | 3 |

Retained endpoints: Growth, Development, Growth + Development, Reproduction, Mortality.

These rows were already filtered out up front by both documents, so **no result
changed**. The filter is now a guard rather than a working filter. All 35 rows are
preserved in the merged workbook, which was built from the pre-trim CSV.

Note this is where the study and species counts move: 48 → 32 studies and 23 → 18
species. Those are the numbers Section 3.1 of the manuscript quotes, so **Section 3.1
describes the post-trim dataset** — it was already counting apical endpoints only.

### 1b. Three values corrected — Wan et al. 2021, *Daphnia magna*  *(intended)*

A 1000× unit error. The paper reports mg/L; the dataset had recorded the numbers as
µg/L.

| Field | Was | Now |
|---|---|---|
| `noec_ug_l` | 6.25 | 6250 |
| `loec_ug_l` | 10 | 10000 |
| `other_dose_ug_l` | EC50 = 13.46 | EC50 = 13460 |

Verified three ways in the PDF: the abstract, the results text and Table 2 all state
13.46 mg/L; Table 1's acute series runs 0–100 mg/L with nine non-zero doses, matching
`doses = 9`; the text reports no overt toxicity at ≤6.25 mg/L and 23.3% immobilisation
at 10 mg/L. The chronic rows from the same paper were checked and are correct as they
stand — that test really did run at 0–1250 µg/L.

**Downstream effect:** *D. magna* SMAV 13.46 → 13,460; most sensitive genus changes
from *Daphnia* to *Dugesia*; ACR 0.3022 → 302.2, so the Section VI.K.4 override
(ratios below 2 → assume 2) no longer applies; SSD panel B HC5 0.0744 → 0.0810 µg/L.
No FAV and no FCV either way.

### 1c. Two `note` values were lost and have been restored  *(NOT intended — please check)*

**This one is mine and you should look at it.** Commit `e91957f` silently emptied the
`note` column on two rows. I found it while building this document, not at the time.

| Row | Species | Reference | Endpoint | Note |
|---|---|---|---|---|
| 9 | *Pelophylax nigromaculatus* | Liu et al. 2024, *Env. Sci. Technol.* 58 | Development | `NOEC from EC50` |
| 17 | *Daphnia magna* | Wan et al. 2021, *Ecotox. Environ. Saf.* 220 | Mortality | `NOEC from EC50` |

Both are restored. A third row carried the same note (*Pelophylax*, Zhang et al. 2024,
Subcellular) but was legitimately removed by the apical trim, so nothing to restore
there.

After restoring, the full diff against the original is **exactly** the 35 removed rows
plus the 3 Wan cells — nothing else. Both documents re-run clean and all results are
unchanged.

**But the restored note on the Wan row looks wrong on its face.** It says the NOEC was
derived from the EC50, yet 6250 is not a simple function of 13460, and my reading of
the PDF was that the NOEC and LOEC are *measured* concentrations straight off Table 1's
dose series. If that's right the note is mislabelled — it predates us, but it's worth
correcting while we're here. Same question applies to the Liu 2024 row, where the
`noec_ug_l` field is actually empty.

---

## Part 2 — `Data/microcystin_toxicity_values_LTH_merged.xlsx`: what it is

This file did not exist before; it is new. 148 rows, five sheets. The `Record status`
column carries the provenance:

| `Record status` | Rows |
|---|---|
| `ADDED - LTH 'New' papers` | 73 |
| `Alvina - original (unchanged)` | 67 |
| `ADDED - UNIT ERROR CORRECTED IN SOURCE DATA` | 3 |
| `FLAG FOR REVIEW - inclusion undecided` | 4 |
| `Alvina - VALUE CORRECTED (see change log)` | 1 |

The single corrected value is the *Hexagenia* NOEC, 300 → 100 µg/L (Shahmohamadloo et
al. 2020). Verified against the full text: Methods 2.2 gives the *Hexagenia* series as
6.25, 12.5, 25, 50 and 100 µg/L; the 300 is the abstract's overall range across all
three species. Jar count confirms it.

The four flagged rows are *Moina macrocopa* (Nandini et al. 2021) — see Part 3.

**Known gap:** *Macrobrachium rosenbergii* has 5 rows in `ToxSummary.csv` but none in
this workbook, because the added rows were built from `source == "New"` only. It is the
only species affected. Those rows are `ca_relevant = No` and enter no analysis. I have
**not** copied them across — see Part 3.

---

## Part 3 — What I need from you

### Decisions

1. **_Moina macrocopa_ (Nandini et al. 2021)** — include or not? Three LC50s,
   1.30–2.56 µg/L, plus a life-table LOEC. These would be the most sensitive values in
   the dataset by an order of magnitude. Crude bloom extract, but ELISA-quantified.
   Shahmohamadloo 2020 is an accepted precedent for cell-bound exposure with measured
   concentrations. Currently flagged, not used.

2. **The three candidate additions** — *Hexagenia* (Smith et al. 2008), *C. dubia*
   (Shahmohamadloo 2020) and *D. pulex/pulicaria/hyalina* (DeMott 1991). Adding all
   three takes acute genera from 2 to 4 and makes a FAV calculable for the first time:
   FAV 0.0528 µg/L, FCV 0.0002 µg/L. That FCV is not usable — roughly 5000× below the
   lowest measured effect concentration — and the data requirements still fail either
   way. The SSD HC5 moves *up*, 0.0810 → 0.1008 µg/L. The paper's central finding
   survives, but Section 3.2's "two out of eight taxa" wording would need changing.

3. **_Dugesia japonica_ NOEC** — the dataset derives it as LC50/10 (356 µg/L); Jin et
   al. 2024 reports a measured no-mortality concentration of 2000 µg/L (LOEC 2400).
   Affects the SSD only.

4. **The two `NOEC from EC50` notes** (Part 1c) — keep as-is, reword, or drop?

### Things I need from you

5. **The two Zhang et al. 2019 PDFs** (*Chemosphere* 222 and *Fish and Shellfish
   Immunology* 89). `ToxSummary.csv` carries three reference strings, two of which
   share the same journal **and** volume and are probably one paper cited two ways. If
   they are one paper, then (a) two rows contradict — Reproduction, 7 d, acute, with a
   NOEC of 5 µg/L on one row and a LOEC of 0.5 µg/L on the other, which is impossible;
   and (b) the 32 unique reference strings behind Section 3.1's "32 studies" become
   **31**. No threshold is affected. Logged as row 18 of the workbook change log.

6. **The Smith et al. 2008 full text** (*Environmental Toxicology* 23:499). The
   *Hexagenia* 96-h LC50 of 49 µg/L is verified from the abstract only, and the
   abstract is genus-level — it does not say which *Hexagenia* species, which matters
   for an SMAV. Needed before that value can be added.

### Manuscript fixes (in the Downloads .docx, not in the repo)

7. Section 3.2 says the FACR pairing was available for *O. mykiss*. It is
   ***D. magna***. *O. mykiss* has a paired chronic NOEC-LOEC but no acute LC50, so it
   yields no ratio. Table 3 is correct.
8. Section 3.2's ACR passage still describes a ratio below 1, acclimation, and a Final
   ACR of 2 — all consequences of the Wan unit error. The ratio is 302.2.
9. Section 3.1's "one native + eight native-genus + eight resident" sums to 17, but
   there are only 11 CA-relevant species. The categories overlap.
10. Section 3.2 says the modified SSD spans "six different families". I compute
    **seven** EPA categories (only Benthic Crustacean missing). May be a different
    counting convention — worth a check rather than an assumed error.

---

## Still outstanding in the repo

- `ACR.html` and `SSD.html` are stale and need re-rendering from Positron. The HTML
  still shows the pre-correction ACR of 0.3022 and the removed variant sections.
