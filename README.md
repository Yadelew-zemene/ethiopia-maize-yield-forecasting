# One-Year-Ahead Maize-Yield Forecasting in Ethiopia

**Research title:** A Comparative Evaluation of Machine-Learning Algorithms for One-Year-Ahead Maize-Yield Forecasting in Ethiopia  
**Institution:** Addis Ababa University, College of Natural and Computational Sciences  
**Department:** Computer Science  
**Course:** Technical Report Writing in Computer Science  
**Advisor:** Dr. Wondimagegn Desta  
**Status:** Data-feasibility and methodology-verification stage

## 1. Research purpose

This repository contains the documentation, data workflows, code, and evidence for a study comparing machine-learning methods for one-year-ahead maize-yield forecasting in Ethiopia.

The proposed models are Multiple Linear Regression, Random Forest Regression, and XGBoost Regression. They will be compared with persistence and expanding historical-mean baselines. The study will use historical agricultural statistics and climate information, subject to verified data availability.

The repository is intended to support transparent, reproducible research. It is not evidence that the proposed dataset or forecasting experiment has already been completed.

## 2. Research objectives

1. Audit the availability and quality of historical maize-yield observations.
2. Extract and process relevant historical climate data from NASA POWER.
3. Demonstrate a verified agricultural–climate data integration.
4. Establish a historically defensible forecast-issuance date and predictor-availability rule.
5. Design chronological validation that prevents future information from entering earlier forecasts.
6. Compare the proposed models and baselines only if the verified data support a defensible experiment.

## 3. Proposed data sources

Potential sources include the Ethiopian Statistical Service (ESS), NASA POWER, and FAOSTAT for supplementary national-level comparison. These are candidate sources: each dataset, variable, unit, geographic level, temporal coverage, and release date must be verified before use.

Climate variables under consideration:

| NASA POWER parameter | Description |
|---|---|
| `PRECTOTCORR` | Corrected precipitation |
| `T2M` | Temperature at 2 metres |
| `T2M_MAX` | Temperature at 2 metres, daily-maximum statistic |
| `ALLSKY_SFC_SW_DWN` | All-sky surface shortwave downward radiation |

The final predictor set and aggregation periods depend on the forecast-origin rule and actual data availability.

## 4. Forecasting and evaluation protocol

- Forecast one agricultural year ahead.
- Use one consistent administrative level; do not mix regional and zonal aggregates as independent observations.
- Define a forecast-issuance date only after checking the crop calendar and archived data-release dates.
- Use only information demonstrably available at each historical forecast origin.
- Keep all areas from the same agricultural year in the same temporal partition.
- Prefer chronological expanding-window validation over random train/test splitting.
- Compare against persistence and expanding historical-mean baselines.
- Use RMSE as the primary metric, with MAE and R² as supplementary metrics.
- Report data limitations and avoid unsupported model-ranking claims.

The final training, validation, and test periods will be selected after the data and release-date audit. No dates or sample sizes are assumed in advance.

## 5. Repository layout

```text
docs/             Research overview, decisions, advisor feedback, methodology
data/             Raw, processed, and small shareable sample data
notebooks/        Auditable data exploration and integration workflows
src/              Reusable data, feature, model, and evaluation code
reports/          Feasibility, forecast-origin, integration, and design reports
demonstrations/   Small practical demonstrations for the oral discussion
tests/            Checks for critical data and temporal-validation behavior
proposal/         Proposal and advisor-feedback documents (if shareable)
presentation/     Presentation materials
```

## 6. Reproducibility and data integrity

- Record the original source, access date, release/publication date, units, spatial level, and licence or terms for every dataset.
- Preserve original files separately from transformed data.
- Never silently overwrite raw data or silently drop missing observations.
- Record every cleaning, conversion, aggregation, and geographic-matching decision.
- Keep source identifiers and traceability fields in processed datasets where possible.
- Never present synthetic, illustrative, or unverified values as observed data.
- Do not use target-year weather, target-year harvested area/production, or information published after the forecast origin as predictors.
- Record software versions, random seeds, model settings, and validation windows for experiments.
- Do not commit credentials, personal data, or large third-party datasets without checking permission and repository policy.

## 7. Team

| Member | Student ID | Section |
|---|---|---|
| Samuel Asmare | UGR/0705/16 | 2 |
| Yadelew Zemene | UGR/5025/16 | 2 |
| Melkamu Tsegaye | UGR/5993/16 | 2 |
| Natnael Tigistu | UGR/2732/16 | 2 |

**Advisor:** Dr. Wondimagegn Desta

## 8. Getting started

Use Python 3.11 or later. From the repository root:

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Git Bash
source .venv/Scripts/activate

# macOS / Linux
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

Run the checks:

```bash
pytest
```

Launch notebooks:

```bash
jupyter lab
```

## 9. Collaboration workflow

1. Create a GitHub Issue for each task, with an owner and acceptance criteria.
2. Work on a focused branch, for example `feature/nasa-power-extraction`.
3. Commit small, meaningful changes.
4. Open a pull request (PR) to `main`; describe evidence and checks.
5. Ask another member to review before merging.
6. Keep `main` in a coherent, reproducible state.

Suggested branch names: `docs/...`, `data/...`, `feature/...`, `fix/...`.

Do not commit directly to `main` except for an agreed initial setup or urgent correction. Never commit another person's unfinished work without coordination.

## 10. Current priorities

1. Verify actual agricultural data coverage and source metadata.
2. Extract a small real NASA POWER sample and document the request parameters.
3. Integrate at least one verified yield observation with preceding climate data.
4. Establish the forecast-origin and predictor-availability rule.
5. Determine the experimental split from actual coverage.
6. Prepare clear demonstrations of the models, baselines, metrics, and leakage prevention.

**Research integrity rule:** if a requirement cannot be verified by the deadline, document what was checked, what remains uncertain, and the consequence for the study. Do not manufacture evidence or results.
