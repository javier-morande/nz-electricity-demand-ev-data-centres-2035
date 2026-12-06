# New Zealand Electricity Demand Forecasting to 2050

**Project:** Statistical and Machine Learning Forecasting  
**Target:** Annual Electricity Demand (GWh)  
**Forecast Horizon:** 2050  
**Status:** 2026–2035 analysis complete; 2050 extension planned

---

## PROJECT PROGRESS

### Phase 1 — Project Setup
- [x] Download five government datasets
- [x] Create project folder structure
- [x] Organise raw datasets
- [x] Configure Python environment
- [x] Create first Jupyter Notebook

### Phase 2 — Data Exploration
- [x] Inspect historical electricity consumption
- [x] Inspect GDP and population data
- [x] Inspect electric vehicle projections
- [x] Inspect EDGS assumptions
- [x] Inspect EDGS results
- [x] Identify variables and date ranges

### Phase 3 — Data Cleaning
- [x] Extract historical electricity consumption
- [x] Clean GDP and population data
- [x] Standardise dates and measurement units
- [x] Handle missing values
- [x] Combine historical datasets
- [x] Export cleaned dataset

### Phase 4 — Exploratory Data Analysis
- [x] Visualise historical electricity demand
- [x] Analyse annual demand growth
- [x] Investigate GDP relationships
- [x] Investigate population relationships
- [x] Calculate correlations
- [x] Identify long-term trends

### Phase 5 — Feature Engineering
- [x] Create GDP growth features
- [x] Create population growth features
- [x] Calculate electricity demand per capita
- [x] Create lagged demand features
- [x] Select modelling variables

### Phase 6 — Statistical Modelling
- [x] Develop baseline forecast
- [x] Train multiple linear regression
- [x] Train ARIMA model
- [x] Evaluate statistical models

### Phase 7 — Machine Learning
- [x] Train Random Forest
- [x] Train Gradient Boosting / XGBoost
- [x] Tune model hyperparameters
- [x] Evaluate machine learning models

### Phase 8 — Model Evaluation
- [x] Perform time-based validation
- [x] Calculate MAE
- [x] Calculate RMSE
- [x] Calculate MAPE
- [x] Compare model performance
- [x] Select forecasting approach

### Phase 9 — Forecasting to 2050
- [x] Prepare future GDP projections
- [x] Prepare future population projections
- [x] Prepare EV adoption scenarios for 2026–2035
- [x] Generate lower, central and higher EV/data centre scenarios for 2026–2035
- [x] Visualise forecasts through 2035
- [ ] Extend integrated scenarios through 2050
- [ ] Model industrial electrification (future extension)

### Phase 10 — Results and Documentation
- [x] Compare forecasts against MBIE EDGS 2024
- [x] Analyse forecast uncertainty
- [x] Produce final visualisations
- [x] Write project conclusions
- [x] Complete README.md
- [x] Publish project to GitHub

---

## CURRENT POSITION

**Current Phase:** EV and data centre scenario analysis completed

**Current Task:** Maintain the published project and consider the optional 2050 extension.

**Next Phase:** Extend integrated scenarios through 2050 if required.

Notebook 09 contains the selected 2026–2035 baseline and an exploratory
forecast through 2050. The scenario analysis will start with 2026–2035;
extending integrated scenarios through 2050 remains part of the project aim.

---

## PROJECT DATASETS

| Dataset | Source | Status |
|---|---|---|
| Historical electricity consumption | MBIE | Downloaded |
| GDP and population | NZ Treasury | Downloaded |
| Electric vehicle projections | Ministry of Transport | Downloaded |
| EDGS 2024 assumptions | MBIE | Downloaded |
| EDGS 2024 results | MBIE | Downloaded |

## SCENARIO DATA AND NEXT STEPS

### Data already available

| Data | Project file | Use |
|---|---|---|
| 2026–2035 baseline | `outputs/forecasts/final_model_forecasts_2026_2035.csv` | Starting point for scenarios |
| Historical consumption | `data/processed/electricity_consumption_cleaned.csv` | Historical demand and 2025 starting point |
| Population and GDP | `data/processed/` population and GDP files | Historical and projected baseline predictors |
| Vehicle fleet projections | `data/raw/VFM202405_outputs_summary_V3.xlsx` | Inspect vehicle numbers, zero-emission shares and kilometres travelled |
| EDGS assumptions | `data/raw/electricity-demand-generation-scenarios-2024-assumptions.xlsx` | Inspect EV travel, data centre and fuel switching assumptions |
| EDGS results | `data/raw/electricity-demand-generation-scenarios-2024-results.xlsx` | Compare total and sector demand where definitions are compatible |

### Data to find or verify

- [x] Identify EV numbers or electric kilometres travelled by year and scenario.
- [x] Find or verify EV electricity use per kilometre and charging losses.
- [x] Identify existing and projected data centre electricity demand.
- [ ] Identify industrial fuel switching and associated electricity demand (future extension).
- [x] Document low, central and high assumptions and their sources.
- [ ] Assess demand already represented in the historical baseline and document any remaining double-counting risk.
- [x] Check units, years and demand definitions before comparing with EDGS.

### Notebook 10 workflow

- [x] Load and validate the 2026–2035 baseline forecast.
- [x] Inspect the vehicle fleet workbook, including years, scenarios and units.
- [x] Estimate EV electricity demand using documented assumptions.
- [x] Investigate data centre demand.
- [ ] Investigate industrial electrification demand (future extension).
- [x] Develop and visualise low, central and high scenarios.
- [x] Compare compatible results with EDGS 2024 and discuss uncertainty.
- [x] Document methods, sources, limitations and conclusions for GitHub.

---

## IMPORTANT MODELLING RULES

1. Train models using historical observations, not future projections.
2. Use chronological validation rather than random train/test splits.
3. Keep raw government datasets unchanged.
4. Treat forecasts through 2050 as uncertain scenarios.
5. Compare model forecasts with MBIE projections without treating those projections as actual outcomes.

## Long-Term Electricity Demand Forecasting (2026–2050)

### Forecasting Strategy

This project will use a hybrid approach combining:

1. Statistical forecasting models
2. Machine learning models
3. Projected electricity demand from emerging technologies
4. Low, medium and high demand scenarios

The objective is to forecast New Zealand's annual electricity
consumption through 2050.

### Historical Forecasting Models

Historical electricity consumption, GDP and population data
will be used to train and evaluate statistical and machine
learning models.

Candidate models include:

- Naive forecasting
- ARIMA
- Linear regression
- Random Forest
- Gradient Boosting

Models will be evaluated using chronological validation
and compared against the naive forecasting baseline.

### Future Electricity Demand Drivers

The following projected variables will be incorporated
into the 2026–2050 forecasts:

**1. Electric Vehicles**
- Projected number of EVs in New Zealand
- Average annual kilometres travelled
- Electricity consumption per kilometre
- Charging efficiency and energy losses

**2. Data Centres and Artificial Intelligence**
- Projected data centre electricity consumption
- Expansion of AI computing infrastructure
- Changes in computing energy efficiency

**3. Industrial Electrification**
- Replacement of fossil-fuel processes with electricity
- Electrification of industrial heating
- Additional electricity requirements from industry

**4. Population and Economic Growth**
- Official population projections
- GDP forecasts and long-term economic scenarios

**5. Energy Efficiency**
- Improvements in household and commercial efficiency
- More efficient industrial equipment
- Reduced electricity consumption from efficiency measures

### Hybrid Forecasting Framework

Total future electricity demand will be estimated as:

Total Demand =
    Baseline Forecast
    + Additional EV Demand
    + Additional Data Centre Demand
    + Additional Industrial Electrification Demand
    - Additional Efficiency Savings

All adjustments must represent changes not already
included in the baseline forecast to avoid double-counting.

### Forecast Scenarios

Three scenarios will be developed:

**Low Demand**
- Slower electrification
- Lower economic growth
- Greater energy efficiency improvements

**Medium Demand**
- Central economic and population projections
- Expected EV adoption
- Moderate industrial and data centre growth

**High Demand**
- Rapid EV adoption
- Accelerated industrial electrification
- Strong data centre expansion

### Final Outputs

The project will produce:

- Annual electricity consumption forecasts from 2026 to 2050
- Low, medium and high demand scenarios
- Comparison of statistical and machine learning models
- Estimated electricity consumption by emerging demand driver
- Visualisations of projected electricity demand
- Discussion of uncertainty and forecasting limitations

### Data Sources to Investigate

- MBIE electricity demand and energy outlook publications
- Ministry of Transport EV adoption data and projections
- Stats NZ population projections
- New Zealand Treasury economic forecasts
- Electricity Authority electricity demand information
- Published data centre and industrial electrification studies

All projections and assumptions will be documented,
including their sources and limitations.
