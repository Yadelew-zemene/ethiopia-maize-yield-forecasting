# Methodology protocol

This document records the operational protocol. Update it only when the team has evidence supporting a decision.

## Forecast origin
Not yet finalized. Establish the date from the Ethiopian maize crop calendar and archived publication/availability dates. Distinguish the crop-year end, publication date of official yield statistics, and forecast issuance date.

## Information-availability rule
For each forecast origin, record the latest date on which each candidate predictor was publicly available. Exclude predictors that were not available by that origin.

## Temporal validation
Use chronological expanding-window validation. Keep all administrative areas for a given agricultural year in the same partition. Select final periods only after auditing coverage and availability dates.

## Baselines and models
- Persistence baseline
- Expanding historical-mean baseline
- Multiple Linear Regression
- Random Forest Regression
- XGBoost Regression

## Metrics
RMSE (primary), MAE, and R² (supplementary). Interpret errors in the target yield unit and report the number of observations behind each result.

## Leakage checks
Never use target-year weather, target-year harvested area/production, future yield observations, or post-origin revisions as predictors for that forecast.
