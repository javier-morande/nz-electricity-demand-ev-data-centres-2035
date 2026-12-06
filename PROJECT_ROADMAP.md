# New Zealand Electricity Demand Forecasting to 2050

**Project:** Statistical and Machine Learning Forecasting  
**Target:** Annual Electricity Demand (GWh)  
**Forecast Horizon:** 2050  
**Status:** In Progress

---

## PROJECT PROGRESS

### Phase 1 — Project Setup
- [x] Download five government datasets
- [x] Create project folder structure
- [x] Organise raw datasets
- [ ] Configure Python environment
- [ ] Create first Jupyter Notebook

### Phase 2 — Data Exploration
- [ ] Inspect historical electricity consumption
- [ ] Inspect GDP and population data
- [ ] Inspect electric vehicle projections
- [ ] Inspect EDGS assumptions
- [ ] Inspect EDGS results
- [ ] Identify variables and date ranges

### Phase 3 — Data Cleaning
- [ ] Extract historical electricity consumption
- [ ] Clean GDP and population data
- [ ] Standardise dates and measurement units
- [ ] Handle missing values
- [ ] Combine historical datasets
- [ ] Export cleaned dataset

### Phase 4 — Exploratory Data Analysis
- [ ] Visualise historical electricity demand
- [ ] Analyse annual demand growth
- [ ] Investigate GDP relationships
- [ ] Investigate population relationships
- [ ] Calculate correlations
- [ ] Identify long-term trends

### Phase 5 — Feature Engineering
- [ ] Create GDP growth features
- [ ] Create population growth features
- [ ] Calculate electricity demand per capita
- [ ] Create lagged demand features
- [ ] Select modelling variables

### Phase 6 — Statistical Modelling
- [ ] Develop baseline forecast
- [ ] Train multiple linear regression
- [ ] Train ARIMA model
- [ ] Evaluate statistical models

### Phase 7 — Machine Learning
- [ ] Train Random Forest
- [ ] Train Gradient Boosting / XGBoost
- [ ] Tune model hyperparameters
- [ ] Evaluate machine learning models

### Phase 8 — Model Evaluation
- [ ] Perform time-based validation
- [ ] Calculate MAE
- [ ] Calculate RMSE
- [ ] Calculate MAPE
- [ ] Compare model performance
- [ ] Select forecasting approach

### Phase 9 — Forecasting to 2050
- [ ] Prepare future GDP projections
- [ ] Prepare future population projections
- [ ] Prepare EV adoption scenarios
- [ ] Incorporate electrification assumptions
- [ ] Generate low-demand scenario
- [ ] Generate central-demand scenario
- [ ] Generate high-demand scenario
- [ ] Visualise forecasts through 2050

### Phase 10 — Results and Documentation
- [ ] Compare forecasts against MBIE EDGS 2024
- [ ] Analyse forecast uncertainty
- [ ] Produce final visualisations
- [ ] Write project conclusions
- [ ] Complete README.md
- [ ] Publish project to GitHub

---

## CURRENT POSITION

**Current Phase:** EV and data centre scenario analysis completed

**Current Task:** Finalise documentation and prepare the project for GitHub.

**Next Phase:** Extend the analysis to industrial electrification if required.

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

- [ ] Identify EV numbers or electric kilometres travelled by year and scenario.
- [ ] Find or verify EV electricity use per kilometre and charging losses.
- [ ] Identify existing and projected data centre electricity demand.
- [ ] Identify industrial fuel switching and associated electricity demand (future extension).
- [ ] Document low, central and high assumptions and their sources.
- [ ] Assess demand already represented in the historical baseline and document any remaining double-counting risk.
- [ ] Check units, years and demand definitions before comparing with EDGS.

### Notebook 10 workflow

- [ ] Load and validate the 2026–2035 baseline forecast.
- [ ] Inspect the vehicle fleet workbook, including years, scenarios and units.
- [ ] Estimate EV electricity demand using documented assumptions.
- [x] Investigate data centre demand.
- [ ] Investigate industrial electrification demand (future extension).
- [ ] Develop and visualise low, central and high scenarios.
- [ ] Compare compatible results with EDGS 2024 and discuss uncertainty.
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
