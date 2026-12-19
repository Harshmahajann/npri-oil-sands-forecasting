<img src="assets/card.svg" width="100%" alt="Oil Sands Release Forecasting: mined vs in-situ facilities, from Canada's NPRI open data">

# Oil sands release forecasting from NPRI data

A team case study from NorQuest College's CMPT 2400: can a facility's reporting history predict **next year's** pollutant releases and tailings disposals, and do mined and in-situ oil sands operations behave differently?

> This repository is a write-up of work in progress. The source data is public: Environment and Climate Change Canada's [National Pollutant Release Inventory](https://www.canada.ca/en/environment-climate-change/services/national-pollutant-release-inventory.html).

## From 981K records to 14 rows

The unit of analysis changes at every step, and the final dataset is small. That shapes everything else.

| Step | Rows |
|---|---|
| NPRI records, 2000–2024 | 980,973 |
| Oil sands records | 23,276 |
| Kept for forecasting | 10,605 |
| Facility-year rows | 340 |
| Labelled rows per target (mined / in-situ by year) | 14 |

12,671 records (54.4% of the oil sands set) were left out because no reliable extraction-type label existed **at the time of reporting**. Each label uses only information from that reporting year or earlier, so the model can't learn from hindsight.

## Approach

- **Three kinds of missing values, handled differently:** fields that don't apply stay blank; missing release details use the reported "under 1 tonne" summary or stay unknown; missing model inputs are filled with the training median and flagged.
- **Joining the reports:** releases, disposals and transfers aggregated per facility, year and extraction type, then joined one-to-one with checks on unique keys and matching totals.
- **Skew:** quantities are heavy-tailed, so targets use log(1 + tonnes). Skewness fell from 19.17 to 0.74 for stack releases and from 8.00 to 0.63 for tailings disposals; plausible high values were kept.
- **Split by prediction year:** 2018–2021 for training, 2022 for validation, 2023–2024 for test. Imputation and scaling are fitted on training rows only.
- **Feature selection:** 28 candidates screened for constant or highly correlated inputs, then ranked by training F-score, separately per target.

## Early results

On 2022 validation (two rows per target), a Ridge model had lower mean absolute error than carrying the last known amount forward: 1,301 vs 4,725 tonnes for releases, and 24,125 vs 29,270 tonnes for disposals.

**Two rows cannot establish that the model is better.** The honest conclusion so far is that the pipeline produces two leakage-safe datasets ready for supervised learning, and that more reporting years are needed to judge the model.

## Team

Three students, Fall 2026.

**Tools:** Python, pandas, scikit-learn

<sub>Part of <a href="https://github.com/Harshmahajann">Harsh Mahajan's portfolio</a>.</sub>
