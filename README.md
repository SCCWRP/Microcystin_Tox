# Microcystin_Tox

This repository summarizes and analyzes aquatic toxicity data for microcystins to support
water quality criteria development for California freshwater species.

It implements the three threshold-derivation approaches evaluated in the manuscript,
all at the California-relevant species scope:

1. **Chronic SSD** — log-normal fit to median chronic NOECs (`SSD.qmd`, panel A)
2. **Modified SSD** — the same fit with acute data converted to chronic equivalents
   (`SSD.qmd`, panel B)
3. **Acute-to-chronic ratio** — the US EPA (1985) FAV/FACR method (`ACR.qmd`)

The EPA method follows *Guidelines for Deriving Numerical National Water Quality
Criteria for the Protection of Aquatic Organisms and Their Uses* (Stephan et al. 1985).

## Repository Contents

| File / Folder | Description |
|---|---|
| `ACR.qmd` | Acute-to-chronic ratio approach — step-by-step EPA 1985 method in base R, plus the species coverage table |
| `SSD.qmd` | Chronic and modified SSDs — log-normal fits at the California-relevant scope using `ssdtools` |
| `Data/ToxSummary.csv` | Compiled microcystin toxicity dataset (see below) |
| `Data/microcystin_toxicity_values_LTH_merged.xlsx` | Cross-check of this dataset against an independently compiled value list, with a change log |
| `repo-map.json` | Machine-readable map of the repository: entry points, the regeneration pipeline, which script produces which output, and the `ToxSummary.csv` data dictionary. Hand-maintained — update it when files, inputs or outputs change |

## Data: `ToxSummary.csv`

Each row is a single toxicity test result. The file holds **California-relevant records only**: non-relevant rows were moved to `Data/ToxSummary_removed_rows.csv` on 2026-12-14, in the same way non-apical rows had been. Every row therefore has `ca_relevant = Yes`, and the three component flags below say on which ground.

Key columns:

| Column | Description |
|---|---|
| `source` | Source database or review (e.g., Mehinto) |
| `Species` | Common name with scientific binomial in parentheses |
| `reference` | Full literature citation |
| `life_stage` | Life stage tested (e.g., Embryonic, Juvenile, Adult) |
| `endpoint` | Biological endpoint (Growth, Development, Reproduction, Mortality, Growth + Development). Non-apical endpoints are excluded by the Table 1 screening criteria and are not present. |
| `congener` | Microcystin congener tested (e.g., Microcystin-LR) |
| `exp_days` | Exposure duration in days |
| `chronic_acute` | Whether the exposure is chronic or acute |
| `noec_ug_l` | No Observed Effect Concentration (µg/L) |
| `loec_ug_l` | Lowest Observed Effect Concentration (µg/L) |
| `other_dose_ug_l` | Other reported dose values (µg/L) |
| `doses` | Number of non-control test concentrations used in the study (controls excluded). Blank where the source has not yet been checked. Reported in Table S1 as `Concentrations tested` |
| `group` | Broad taxonomic group (e.g., Chordata, Crustacea, Insecta) |
| `ca_resident` | `Yes` if the species has an established California population |
| `ca_native` | `Yes` if the species is native to California |
| `ca_native_genus` | `Yes` if the genus is native to California |
| `ca_relevant` | Always `Yes` in this file. A species is California relevant if it is **native**, if its **genus is native**, or if it is a **known resident** (established invaders and naturalised species included) |
| `note` | Free text. A note **beginning** `Invasive` marks an invasive species; a note containing `DERIVED VALUE` marks a NOEC derived as LC50/10 rather than measured |

## Analyses

### Acute-to-chronic ratio (`ACR.qmd`)

Implements the EPA FAV/FACR method:

1. Load data and parse genus from species names
2. Filter to apical endpoints (Growth, Development, Reproduction, Mortality, Growth + Development)
3. Apply the `ca_relevant == "Yes"` scope filter
4. **Chronic side** — compute Chronic Values (√NOEC×LOEC), Species Mean Chronic Values (SMCV), and Genus Mean Chronic Values (GMCV)
5. **Acute side** — restricted further to Mortality endpoint; Acute Values must be a reported EC50/LC50 (Section IV.E), with no surrogate substituted; compute SMAV, GMAV
6. Fit EPA's log-triangular extrapolation to the four lowest GMAVs to produce the Final Acute Value (FAV)
7. Compute the Final Acute-Chronic Ratio (FACR)
8. FCV = FAV / FACR

> **Note:** No threshold can be derived from this dataset under the guidelines.
> Only 2 California-relevant acute mortality tests report an EC50 or LC50,
> leaving 2 genera where the Final Acute Value procedure requires four, so the
> derivation stops at step 6. Both sides separately fail EPA's 8-family
> minimum (2 genera / 2 categories each), and only one species supplies an
> acute-chronic ratio against the three families Section III.B.2 asks for.
> Several retained data points also depart from EPA's test-acceptability
> rules; these are set out in a dedicated section of `ACR.qmd`.

The document also builds the manuscript's species coverage table, which
separates the **taxon gaps** (no data at all, as for benthic crustaceans)
from the **reporting gaps** (the test was run but not reported as an LC50 or
as a bounded NOEC–LOEC pair).

### SSDs (`SSD.qmd`)

Fits log-normal SSDs at the `ca_relevant == "Yes"` scope using `ssdtools`,
producing a two-panel figure:

| Panel | Data | Manuscript approach |
|---|---|---|
| A | chronic NOECs only | chronic SSD |
| B | chronic plus acute-converted NOECs | modified SSD |

Data preparation steps applied before fitting: apical endpoint filter, LOEC/2
substitution for missing NOECs, acute values divided by 10 (fixed ACR), and
per-species median collapse.

## Reproducing the Analyses

The analyses are written as Quarto (`.qmd`) documents. To render them:

1. Install [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/docs/get-started/).
2. Install required R packages:
   ```r
   install.packages(c("tidyverse", "ssdtools", "ggplot2"))
   ```
   `ACR.qmd` uses only base R — no additional packages needed.
3. Render from the terminal:
   ```bash
   quarto render ACR.qmd
   quarto render SSD.qmd
   ```
   Or open in RStudio and click **Render**.

Output is written as self-contained HTML and Word (`.docx`) files.

## Acknowledgments

Code and document text in this repository were developed with assistance from
Claude (Anthropic), an AI assistant. All code, analytical methods, and written
content were reviewed and verified for accuracy by Leah Thornton Hampton prior
to publication.

## Contact

**Leah Thornton Hampton**
Southern California Coastal Water Research Project (SCCWRP)
[leahth@sccwrp.org](mailto:leahth@sccwrp.org)

For questions about the dataset, analysis methods, or California-specific
scoping decisions, please reach out via email.
