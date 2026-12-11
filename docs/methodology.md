# Methodology Protocol

This document records the research methodology and decisions supported by evidence.

## 1. Forecast Origin

The forecast date is not yet finalized. Determine it using:
- The Ethiopian maize-growing calendar.
- Historical publication dates of official yield statistics.
- Availability dates of climate and other predictors.

Distinguish the crop-season end, yield publication date, and forecast-issuance date.

## 2. Data Availability

Use only information publicly available on or before each forecast date. Record the availability date of every predictor and exclude information published later.

## 3. Temporal Validation

- Use chronological expanding-window validation.
- Keep all administrative areas from the same agricultural year in one partition.
- Select training, validation, and test periods after checking actual data coverage and availability.
- Do not use random train/test splitting.

## 4. Models and Baselines

**Baselines:**
- Persistence
- Expanding historical mean

**Machine-learning models:**
- Multiple Linear Regression
- Random Forest Regression
- XGBoost Regression

## 5. Evaluation Metrics

- **RMSE:** Primary evaluation metric.
- **MAE:** Supplementary error metric.
- **R²:** Supplementary measure of model fit.

Report errors in the target yield unit and include the number of observations evaluated.

## 6. Data Leakage Prevention

Do not use:
- Target-year weather data unavailable at the forecast date.
- Target-year harvested area or production.
- Future maize-yield observations.
- Data revisions published after the forecast date.

All model inputs must be available at the time the forecast is issued.