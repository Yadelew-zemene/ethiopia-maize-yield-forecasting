# Advisor Feedback and Action Plan

## Research Information

- **Research Title:** A Comparative Evaluation of Machine-Learning Algorithms for One-Year-Ahead Maize-Yield Forecasting in Ethiopia
- **Institution:** Addis Ababa University
- **Department:** Computer Science
- **Course:** Technical Report Writing in Computer Science
- **Advisor:** Dr. Wondimagegn Desta
- **Research Team:** Samuel Asmare, Yadelew Zemene, Melkamu Tsegaye, Natnael Tigistu
- **Approval Status:** Conditional Approval
- **Feedback Date:** November 16, 2026

## 1. Advisor's Main Requirements

The advisor has conditionally approved the proposal. Before final approval, the team must address five requirements:

| No. | Requirement                                                  | Responsible Member |
| --- | ------------------------------------------------------------ | ------------------ |
| 1   | Verify agricultural data availability and quality            | Samuel             |
| 2   | Establish a realistic forecast-issuance date                 | Melkamu            |
| 3   | Define and justify training, validation, and testing periods | Melkamu            |
| 4   | Demonstrate actual agricultural–climate data integration     | Yadelew            |
| 5   | Implement and explain the proposed algorithms                | Natnael            |

All members must understand the complete research methodology.

## 2. Required Tasks and Deliverables

### 2.1 Agricultural Data Feasibility — Samuel

**Tasks:**
- Obtain actual maize-yield data from reliable sources.
- Verify geographical coverage, years, and measurement units.
- Identify missing records and inconsistent data.
- Determine the number of usable areas, years, and observations.

**Deliverables:**
- Verified agricultural dataset.
- Data source documentation.
- Missing-data and feasibility report.

### 2.2 Forecast-Issuance Date — Melkamu

**Tasks:**
- Examine the Ethiopian maize-growing calendar.
- Investigate when official maize-yield statistics are published.
- Select a realistic forecast date.
- Define which agricultural and climate data are available by that date.

**Deliverables:**
- Justified forecast-issuance date.
- Forecast-origin definition.
- Predictor availability rules.

**Important:** No information published or observed after the forecast date should be used as an input.

### 2.3 Training, Validation, and Testing Design — Melkamu

**Tasks:**
- Examine the available historical data.
- Define the initial training period.
- Establish chronological expanding-window validation.
- Select the final test period based on actual data availability.
- Explain how data leakage is prevented.

**Deliverables:**
- Training, validation, and testing plan.
- Justification of the selected periods.
- Leakage-prevention explanation.

All administrative areas from the same agricultural year must remain in the same data partition.

### 2.4 Agricultural–Climate Data Integration — Yadelew

**Tasks:**
- Select an area with verified maize-yield data.
- Retrieve actual rainfall and temperature data from NASA POWER.
- Aggregate climate observations for the relevant period.
- Match agricultural and climate data by location and time.
- Combine them into at least one verified observation.

**Deliverables:**
- NASA POWER extraction code or notebook.
- Actual climate observations.
- At least one integrated agricultural–climate record.
- Data integration documentation.

The integrated record must have traceable sources, units, and matching procedures.

### 2.5 Algorithm Implementation — Natnael

**Required demonstrations:**
- Multiple Linear Regression.
- Random Forest Regression.
- XGBoost Regression.
- Persistence and historical-mean baselines.
- Chronological validation.
- Data leakage prevention.
- MAE, RMSE, and R² evaluation.

**Deliverables:**
- Python implementations.
- Supporting notebooks or scripts.
- Short explanations of the algorithms and evaluation methods.

Every member must be able to explain the main algorithms and research methodology.

## 3. Research Rules

The team must follow these principles:

1. Use real, verified data; never fabricate observations.
2. Record the source of every dataset.
3. Keep raw and processed data separate.
4. Document data cleaning, aggregation, and unit conversions.
5. Use only information available at the forecast date.
6. Prevent future information from entering model training or prediction.
7. Report missing data and research limitations honestly.
8. Document code, decisions, and AI-assisted work.

If the available data cannot support the proposed methodology, document the limitation and agree on an appropriate adjustment.

## 4. Responsibilities and Schedule

| Member          | Responsibility         | Main Deliverable                          |
| --------------- | ---------------------- | ----------------------------------------- |
| Samuel Asmare   | Agricultural data      | Verified dataset and feasibility report   |
| Yadelew Zemene  | Climate integration    | NASA POWER extraction and integrated data |
| Melkamu Tsegaye | Forecast design        | Forecast date and experimental design     |
| Natnael Tigistu | Model implementation   | Algorithm demonstrations                  |
| All Members     | Research understanding | Preparation for advisor discussion        |

### Target Schedule

| Date                 | Activity                                     |
| -------------------- | -------------------------------------------- |
| November 16–20, 2026 | Complete assigned tasks                      |
| November 20, 2026    | Submit individual deliverables               |
| November 21, 2026    | Internal review and presentation preparation |
| November 21, 2026    | Target advisor progress presentation         |

## 5. Completion Checklist

- [ ] Verified agricultural dataset and feasibility report.
- [ ] Documented data coverage and missing records.
- [ ] Evidence-based forecast-issuance date.
- [ ] Defined predictor availability rules.
- [ ] Justified chronological training, validation, and testing periods.
- [ ] At least one verified agricultural–climate observation.
- [ ] Reproducible NASA POWER extraction and integration code.
- [ ] Practical demonstrations of the proposed algorithms and baselines.
- [ ] All members understand the research methodology.

## 6. Final Objective

The goal is to demonstrate that the proposed research can be implemented using real data and a valid experimental methodology.

The GitHub repository will contain the datasets, code, documentation, research decisions, and evidence of completed work.

**Research Principle:** Use verified evidence, document every decision, and never claim results that have not been demonstrated.