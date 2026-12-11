# Data

This directory contains the datasets used in the maize-yield forecasting research.

## Directory Structure

- `raw/`: Original agricultural and climate data.
- `sample/`: Small samples provided for inspection and testing.
- `processed/`: Cleaned and integrated datasets prepared for analysis.

## Data Sources

- **Agricultural:** Ethiopian Statistical Service (ESS) and other published maize-yield sources.
- **Climate:** NASA POWER and other relevant environmental datasets.

## Data Guidelines

- Preserve original datasets in `raw/`.
- Store processed datasets separately.
- Document data sources, units, coverage, and licences.
- Never replace missing observations with invented values.
- Keep large datasets out of Git unless an appropriate storage method is used.

See `../docs/data_sources.md` for source details.