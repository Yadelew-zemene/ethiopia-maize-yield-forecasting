# Advisor Feedback and Action Plan

## Research Information

- **Research Title:** A Comparative Evaluation of Machine-Learning Algorithms for One-Year-Ahead Maize-Yield Forecasting in Ethiopia
- **Institution:** Addis Ababa University
- **College:** College of Natural and Computational Sciences
- **Department:** Computer Science
- **Course:** Technical Report Writing in Computer Science
- **Advisor:** Dr. Wondimagegn Desta
- **Research Team:** Samuel Asmare, Yadelew Zemene, Melkamu Tsegaye, Natnael Tigistu
- **Approval Status:** Conditional Approval
- **Feedback Received:** November 16, 2026

---

## 1. Purpose of This Document

This document records the advisor's feedback on our revised research proposal and translates the outstanding requirements into actionable research and implementation tasks.

The advisor has granted **conditional approval**. A complete proposal rewrite is not required. Instead, the research team must demonstrate that the proposed methodology is practically implementable, scientifically valid, and reproducible.

Our work must address all five outstanding requirements before final approval.

## 2. Summary of Advisor's Feedback

| No. | Requirement                      | Expected Evidence                                                             | Responsible Member |
| --- | -------------------------------- | ----------------------------------------------------------------------------- | ------------------ |
| 1   | Agricultural dataset feasibility | Verified agricultural data, coverage analysis, and missing-record report      | Samuel             |
| 2   | Forecast-issuance date           | Evidence-based forecast date and predictor availability rules                 | Melkamu            |
| 3   | Training and testing periods     | Justified chronological training, validation, and test design                 | Melkamu            |
| 4   | Agricultural-climate integration | Actual NASA POWER extraction and at least one verified integrated observation | Yadelew            |
| 5   | Methodology demonstrations       | Python implementations, explanations, and evaluation demonstrations           | Natnael            |

> **Important:** These assignments divide implementation responsibilities. Every member must understand and be able to explain the complete research methodology.

---

## 3. Detailed Requirements and Expected Deliverables

### 3.1 Requirement 1: Demonstrate Actual Dataset Feasibility

**Proposal References:** Pages 10–12 (Section 8.2) and Pages 27–29 (Appendix B).

#### Advisor's Concern

The proposal identifies possible agricultural data sources but does not demonstrate that a complete administrative-area-by-year maize-yield dataset can actually be collected, cleaned, and integrated.

#### Required Work

1. Identify and obtain actual official maize-yield observations.
2. Verify the source of each observation.
3. Record the administrative area, agricultural year, maize yield, and measurement unit.
4. Examine missing records, inconsistent units, and differences in administrative boundaries.
5. Determine the actual number of usable administrative areas, years, and observations.
6. Document the availability and publication dates of the source records.

#### Expected Deliverables

- Verified agricultural dataset.
- Agricultural data source documentation.
- Data cleaning and missing-record analysis.
- Dataset feasibility report.

#### Completion Criteria

We must be able to demonstrate the actual data coverage and explain whether it is sufficient for the proposed research.

We must not invent or substitute illustrative values for missing observations.

**Responsible Member:** Samuel Asmare.

---

### 3.2 Requirement 2: Finalize the Forecast-Issuance Date

**Proposal References:** Pages 2, 5–6, 11, and 16.

#### Advisor's Concern

The proposal introduces the forecast origin (`D_t`), but the actual forecasting date has not been established.

The research must distinguish between:

- The end of an agricultural growing season.
- The publication of official agricultural statistics.
- The date on which a forecast is issued.

#### Required Work

1. Examine the Ethiopian agricultural calendar relevant to maize production.
2. Investigate historical publication and release dates of official maize-yield statistics.
3. Establish a realistic forecast-issuance date.
4. Identify which historical agricultural and climate information would have been available by that date.
5. Apply the same forecasting rule consistently across experimental years.

#### Expected Deliverables

- Forecast-issuance date report.
- Evidence supporting the selected date.
- Predictor availability documentation.
- Clear definition of the forecast origin.

#### Completion Criteria

For every forecast year, we must establish that all predictors were genuinely available before the forecast was issued.

The target year's maize yield must not be used as an input.

**Responsible Member:** Melkamu Tsegaye.

---

### 3.3 Requirement 3: Justify the Final Training, Validation, and Testing Periods

**Proposal Reference:** Pages 16–17 (Section 8.6).

#### Advisor's Concern

The proposal suggests using the latest two or three agricultural years for final testing, depending on data availability, but does not provide a final evidence-based justification.

#### Required Work

1. Examine the actual agricultural dataset coverage.
2. Determine how many historical years are available for model development.
3. Establish the initial training period.
4. Define expanding-window chronological validation.
5. Select the final rolling test period based on the available observations.
6. Explain how the approach prevents future information from entering earlier forecasts.
7. Discuss the limitations of having a small number of independent test years.

#### Expected Deliverables

- Experimental design report.
- Chronological training, validation, and testing plan.
- Explanation of leakage prevention.
- Justification of the selected periods.

#### Completion Criteria

The final split must be based on actual data availability and forecast-release rules, not simply copied from the advisor's illustrative example.

All administrative areas from the same agricultural year must remain in the same temporal partition.

**Responsible Member:** Melkamu Tsegaye.

---

### 3.4 Requirement 4: Demonstrate Actual Agricultural–Climate Data Integration

**Proposal References:** Pages 10–14 (Sections 8.2–8.4).

#### Advisor's Concern

The proposal describes NASA POWER parameters, climate aggregation methods, unit conversions, and geographical matching, but does not demonstrate a completed integration.

#### Required Work

1. Select an administrative area with a verified maize-yield observation.
2. Identify the relevant preceding climate period.
3. Retrieve actual rainfall and temperature observations from NASA POWER.
4. Apply the documented climate aggregation procedures.
5. Verify geographical and temporal matching.
6. Combine the agricultural and climate observations into one dataset record.
7. Preserve references to the original agricultural and climate sources.

#### Expected Deliverables

- Python extraction and processing code or notebook.
- Actual NASA POWER climate observations.
- Verified agricultural observation.
- At least one completed integrated agricultural–climate record.
- Data integration documentation.

#### Completion Criteria

We must demonstrate at least one real integrated observation with traceable source information, units, geographical matching, temporal matching, and climate aggregation methods.

Illustrative values must not be presented as actual observations.

**Responsible Member:** Yadelew Zemene.

---

### 3.5 Requirement 5: Demonstrate Understanding of the Research Methodology

**Proposal References:** Pages 15–18 (Sections 8.5–8.7).

#### Advisor's Concern

The proposal explains the algorithms and evaluation procedures conceptually, but written descriptions alone do not demonstrate that each member can independently explain and implement them.

#### Required Work

Prepare practical demonstrations covering:

1. Multiple Linear Regression.
2. Random Forest Regression.
3. XGBoost Regression.
4. Persistence and historical-mean baselines.
5. Chronological validation.
6. Data leakage and prevention.
7. Evaluation using MAE, RMSE, and R².

Each member should be prepared to:

- Explain at least one algorithm in detail.
- Demonstrate a basic Python implementation.
- Explain the advantages and limitations of the algorithm.
- Explain why chronological validation is appropriate.
- Identify an example of data leakage.
- Interpret evaluation metrics in the context of maize-yield forecasting.

#### Expected Deliverables

- Python demonstrations.
- Supporting notebooks or scripts.
- Technical explanations.
- Individual presentation readiness.

#### Completion Criteria

Every group member must understand the complete research design and be able to explain the major technical decisions, even when another member implemented a particular component.

**Responsible Member:** Natnael Tigistu coordinates the model demonstrations. All members participate.

---

## 4. Research Integrity and Implementation Rules

Throughout the implementation, the research team must follow these principles:

1. **Verified data only:** Do not fabricate agricultural or climate observations.
2. **Source traceability:** Every observation must have an identifiable source.
3. **Reproducibility:** Document data processing and provide executable code.
4. **Temporal validity:** Use only information available at the forecast issuance date.
5. **Leakage prevention:** Exclude future information from training and prediction.
6. **Consistent geographical coverage:** Do not mix incompatible administrative levels.
7. **Honest reporting:** Report missing data and methodological limitations.
8. **AI transparency:** Document AI-assisted work according to the advisor's requirements and institutional expectations.

If the available data cannot support the original experimental design, the team must document the limitation and discuss an appropriate adjustment rather than manufacture evidence.

---

## 5. Team Responsibilities and Deadline

| Member          | Main Responsibility                          | Expected Deliverable                                 |
| --------------- | -------------------------------------------- | ---------------------------------------------------- |
| Samuel Asmare   | Agricultural data feasibility                | Verified agricultural dataset and feasibility report |
| Yadelew Zemene  | NASA POWER climate integration               | Climate extraction code and integrated dataset       |
| Melkamu Tsegaye | Forecast design and chronological validation | Forecast-origin and experimental-design reports      |
| Natnael Tigistu | Algorithm implementation and evaluation      | Model demonstrations and technical explanations      |
| All Members     | Overall research understanding               | Readiness for technical discussion                   |

### 5.1 Target Schedule

| Date                  | Milestone                                             |
| --------------------- | ----------------------------------------------------- |
| November 16–20, 2026  | Complete assigned tasks and document evidence         |
| Friday, November 20   | Submission deadline for individual deliverables       |
| Saturday, November 21 | Internal review and progress presentation preparation |
| Saturday, November 21 | Target date for presenting progress to the advisor    |

---

## 6. Definition of Completion

The advisor's outstanding requirements will be considered addressed when the team can demonstrate:

- [ ] Verified agricultural data and documented feasibility.
- [ ] Actual agricultural data coverage and missing-record analysis.
- [ ] Evidence-based forecast-issuance date.
- [ ] Clearly defined predictor availability rules.
- [ ] Justified chronological training, validation, and testing periods.
- [ ] At least one verified agricultural–climate integrated observation.
- [ ] Reproducible NASA POWER extraction and integration code.
- [ ] Practical demonstrations of the proposed algorithms and baselines.
- [ ] Understanding of chronological validation, leakage prevention, and evaluation metrics.
- [ ] Documentation of sources, decisions, limitations, and AI-assisted work.

---

## 7. Final Objective

Our objective is not simply to satisfy the advisor's comments by producing additional documents.

We must demonstrate that the proposed maize-yield forecasting research can be implemented using real, traceable data and a scientifically valid experimental methodology.

The repository will serve as the central record of our research activities, implementation, decisions, evidence, and progress toward final approval.

> **Research Principle:** Demonstrate with evidence, document every decision, and never claim results that have not been verified.