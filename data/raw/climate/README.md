# Raw Climate Data

This directory stores original climate datasets used to prepare forecasting predictors.

## Planned Source

**NASA POWER**

The planned climate variables are:

| Variable          | Description             | Expected Unit               |
| ----------------- | ----------------------- | --------------------------- |
| PRECTOTCORR       | Corrected precipitation | mm/day or API-reported unit |
| T2M               | Mean air temperature    | °C                          |
| T2M_MAX           | Maximum air temperature | °C                          |
| ALLSKY_SFC_SW_DWN | Surface solar radiation | Verify API unit             |

## Data Processing

- Retrieve observations for the selected geographical areas.
- Record coordinates and retrieval dates.
- Verify API units and temporal coverage.
- Aggregate monthly observations into the required climate periods.
- Document all unit conversions and aggregation methods.

## Current Status

NASA POWER extraction and integration with verified maize-yield observations are still pending.

Keep original API responses unchanged. Store processed climate data in `data/processed/`.