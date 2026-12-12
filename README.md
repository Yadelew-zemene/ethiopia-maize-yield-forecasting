# One-Year-Ahead Maize-Yield Forecasting in Ethiopia

**Research title:** A Comparative Evaluation of Machine-Learning Algorithms for One-Year-Ahead Maize-Yield Forecasting in Ethiopia  
**Institution:** Addis Ababa University, College of Natural and Computational Sciences  
**Department:** Computer Science  
**Course:** Technical Report Writing in Computer Science  
**Advisor:** Dr. Wondimagegn Desta  
**Status:** Data-feasibility and methodology-verification stage

## Research Overview

This project investigates the use of machine learning for one-year-ahead maize-yield forecasting in Ethiopia.

It proposes comparing three regression algorithms:

- Multiple Linear Regression (MLR)
- Random Forest Regression (RF)
- XGBoost Regression

The models will be evaluated against persistence and expanding historical-mean baselines using verified agricultural statistics and historical climate data.

## Research Objectives

1. Assess the availability and quality of historical Ethiopian maize-yield data.
2. Obtain and process relevant climate data from NASA POWER.
3. Integrate compatible agricultural and climate observations.
4. Define a forecast date and ensure predictors were available at that date.
5. Develop chronological validation procedures that prevent data leakage.
6. Compare model performance if the available data support a reliable evaluation.

## Data Sources

Potential data sources include:

| Source                             | Purpose                                     | Status        |
| ---------------------------------- | ------------------------------------------- | ------------- |
| Ethiopian Statistics Service (ESS) | Historical maize-yield statistics           | Candidate     |
| Demiss et al. (2021)               | Subnational agricultural yield observations | Candidate     |
| Cochrane & Bekele (2018)           | Published Ethiopian crop-yield statistics   | Reference     |
| TAMASA Ethiopia                    | Field-level maize-yield observations        | Supplementary |
| NASA POWER                         | Historical climate predictors               | Proposed      |
| FAOSTAT                            | National agricultural statistics            | Supplementary |

Proposed NASA POWER climate variables:

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| `PRECTOTCORR`       | Corrected precipitation                      |
| `T2M`               | Temperature at 2 metres                      |
| `T2M_MAX`           | Maximum temperature at 2 metres              |
| `ALLSKY_SFC_SW_DWN` | All-sky surface shortwave downward radiation |

All datasets, variables, units, coverage, and availability dates must be verified before use.

## Forecasting and Evaluation

The study will follow these principles:

- Use one consistent administrative level.
- Forecast one agricultural year ahead.
- Define the forecast issuance date using the crop calendar and historical data-release dates.
- Use only information available at each forecast origin.
- Keep observations from the same agricultural year in the same partition.
- Use chronological expanding-window validation instead of random splitting.
- Compare MLR, RF, and XGBoost against persistence and expanding historical-mean baselines.
- Use RMSE as the primary metric, with MAE and R² as supplementary metrics.
- Report limitations and avoid unsupported conclusions.

The final dataset, forecast origin, and training, validation, and test periods will be determined after the data audit.

## Repository Structure

```

├── README.md
├── data/
│   ├── raw/
│   │   ├── agricultural/
│   │   └── climate/
│   ├── sample/
│   └── processed/
├── docs/
├── notebooks/
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   └── evaluation/
├── tests/
├── proposal/
├── pyproject.toml
├── requirements.txt
└── LICENSE


## Data Integrity and Reproducibility

- Record each dataset's source, retrieval date, publication date, units, coverage, and licence.
- Preserve original data separately from processed data.
- Document cleaning, unit conversion, aggregation, and geographic matching.
- Do not silently remove or impute missing observations.
- Never present synthetic or unverified values as observed data.
- Exclude information unavailable at the forecast origin.
- Record software versions, random seeds, model configurations, and validation periods.
- Do not commit credentials or redistribute third-party datasets without checking their reuse conditions.

## Getting Started

**Requirements:** Python 3.11 or later.

Create a virtual environment:

```bash
python -m venv .venv

Activate it:
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Git Bash
source .venv/Scripts/activate

# Linux / macOS
source .venv/bin/activate

Install dependencies:
python -m pip install --upgrade pip
pip install -e ".[dev]"

Run tests:
pytest

Launch Jupyter:
jupyter lab
```
