# New Zealand Electricity Demand Forecasting

## Project Overview

This data science project investigates historical electricity consumption in New Zealand and develops machine learning and statistical forecasting models to estimate future national electricity requirements.

The project incorporates historical electricity consumption, population growth and real Gross Domestic Product (GDP) to develop a reproducible forecasting framework.

The current phase establishes a baseline electricity consumption forecast for 2026–2035.

Future phases will investigate additional electricity demand associated with electric vehicle adoption, data centre expansion and emerging technologies.

## Project Objectives

- Analyse historical electricity consumption patterns.
- Investigate demographic and economic predictors.
- Develop statistical and machine learning forecasting models.
- Compare forecasting performance against a naive baseline.
- Evaluate models using time-series cross-validation.
- Produce a ten-year national electricity consumption forecast.
- Establish a foundation for future electricity demand scenarios.

## Data Sources

The project incorporates data from:

- New Zealand Electricity Authority (EMI).
- Ministry of Business, Innovation and Employment (MBIE).
- Stats NZ.
- Reserve Bank of New Zealand (RBNZ).
- World Bank.

### Data sources used in the 2026–2035 scenario analysis

| Source | Project file | Data used |
|---|---|---|
| MBIE | `data/raw/electricity-quarterly-webtable-june-2026.xlsx` | Historical annual electricity consumption used for the national model |
| World Bank via FRED | `data/raw/nz_population_worldbank_1960_2025.csv` | Historical New Zealand population |
| Reserve Bank of New Zealand | `data/raw/nz_real_gdp_rbnz_1987_present.xlsx` | Historical real GDP |
| New Zealand Treasury | `data/raw/ltfm-htm-sep25.xlsx` | Population projections and GDP forecasts |
| Ministry of Transport | `data/raw/VFM202405_outputs_summary_V3.xlsx` | Slow, base and fast EV uptake scenarios, vehicle travel and reported electricity use |
| MBIE EDGS 2024 | `data/raw/electricity-demand-generation-scenarios-2024-assumptions.xlsx` | Data centre electricity consumption scenarios |
| MBIE EDGS 2024 | `data/raw/electricity-demand-generation-scenarios-2024-results.xlsx` | National and sector demand projections used for comparison |

The EV and data centre workbooks provide projections rather than
observations for the full forecast period. Their publication year,
scenario names, units and assumptions are documented in notebook 10.
Raw workbooks are retained unchanged. Processed CSV files and forecast
outputs are stored under `data/processed/` and `outputs/`.

### Historical Annual Dataset

| Variable | Description |
|---|---|
| `Year` | Observation year |
| `Consumption_GWh` | Annual electricity consumption |
| `Population_Millions` | National population in millions |
| `Real_GDP_Billion_NZD` | Real GDP in billions of NZD |

- **Historical period:** 1988–2025
- **Annual observations:** 38
- **Final model training observations:** 35
- **Forecast period:** 2026–2035
- **Forecast frequency:** Annual
- **Electricity consumption unit:** GWh

## Methodology

The project follows a structured data science workflow:

1. Data collection and cleaning.
2. Exploratory data analysis.
3. Historical consumption analysis.
4. Feature engineering.
5. Statistical forecasting.
6. Machine learning model development.
7. Expanding-window cross-validation.
8. Holdout evaluation.
9. Model selection.
10. Long-term forecasting.
11. Model export and reproducibility testing.

## Models Investigated

- Naive forecasting baseline.
- Linear regression.
- Autoregressive models.
- ARIMA models.
- Random Forest with historical consumption lags.
- Random Forest with population.
- Random Forest with population and GDP.
- Growth-based regression models.
- Dynamic growth-based regression.
- Growth-based Random Forest.

## Model Performance

### Six-Year Cross-Validation and Holdout Evaluation

| Model | CV MAPE | Holdout MAE (GWh) | Holdout RMSE (GWh) | Holdout MAPE |
|---|---:|---:|---:|---:|
| Naive Baseline | 1.68% | 779.00 | 807.17 | 1.94% |
| Random Forest — 3 Lags | 1.56% | 322.52 | 366.26 | 0.80% |
| Random Forest + Population | 1.44% | 384.11 | 421.62 | 0.96% |
| Random Forest + Population + GDP | 1.33% | 381.12 | 418.94 | 0.95% |

The three-lag Random Forest achieved the lowest holdout error, while the model incorporating population and GDP achieved the lowest six-year cross-validation MAPE.

### Ten-Year Cross-Validation

| Model | Average MAPE |
|---|---:|
| Naive Baseline | 1.292% |
| Random Forest — 3 Lags | 1.002% |
| **Random Forest + Population + GDP** | **0.889%** |

The selected model achieved a **31.2% reduction in average MAPE** relative to the naive baseline.

![Cross-Validation Performance](outputs/figures/ten_year_cross_validation.png)

### Actual vs Predicted Consumption

![Actual vs Predicted](outputs/figures/actual_vs_predicted_cross_validation.png)

The selected model captures the general level of national electricity consumption but demonstrates limitations in predicting individual annual fluctuations.

## Final Model

**Random Forest + Population + GDP**

The selected model incorporates five predictors:

| Predictor | Description |
|---|---|
| `Lag_1` | Electricity consumption one year earlier |
| `Lag_2` | Electricity consumption two years earlier |
| `Lag_3` | Electricity consumption three years earlier |
| `Population_Millions` | National population |
| `Real_GDP_Billion_NZD` | Real GDP |

### Model Hyperparameters

| Parameter | Value |
|---|---:|
| `n_estimators` | 100 |
| `max_depth` | 5 |
| `random_state` | 42 |
| `n_jobs` | 1 |

### Final Model Evaluation

| Metric | Result |
|---|---:|
| Ten-year CV MAE | 359.97 GWh |
| Ten-year CV RMSE | 447.99 GWh |
| Ten-year CV MAPE | 0.889% |
| Holdout MAE | 381.12 GWh |
| Holdout RMSE | 418.94 GWh |
| Holdout MAPE | 0.95% |
| MAPE reduction relative to naive baseline | 31.2% |
| Reproducibility test | PASSED |

### Feature Importance

Historical consumption lags collectively account for approximately 60% of total feature importance.

Population and real GDP collectively account for approximately 40%.

Feature importance describes the contribution of predictors within the fitted model but does not establish causality or guarantee sensitivity to future population and GDP growth.

## Final Electricity Consumption Forecast

### Forecast Period: 2026–2035

The forecast incorporates population projections and the central GDP growth scenario.

![Final Electricity Consumption Forecast](outputs/figures/final_electricity_forecast_2035.png)

### Annual Forecasts

| Year | Predicted Consumption (GWh) | Population (Millions) | Real GDP (NZD Billion) |
|---|---:|---:|---:|
| 2026 | 40,530.43 | 5.388 | 288.976 |
| 2027 | 40,366.33 | 5.441 | 297.508 |
| 2028 | 40,276.77 | 5.495 | 306.023 |
| 2029 | 40,238.69 | 5.550 | 313.941 |
| 2030 | 40,295.26 | 5.605 | 320.848 |
| 2031 | 40,331.60 | 5.659 | 327.906 |
| 2032 | 40,329.10 | 5.714 | 335.120 |
| 2033 | 40,295.59 | 5.767 | 342.493 |
| 2034 | 40,263.17 | 5.821 | 350.028 |
| 2035 | 40,295.26 | 5.873 | 357.728 |

### Key Forecast Findings

- Actual electricity consumption in 2025: 40,589.76 GWh.
- Predicted electricity consumption in 2035: 40,295.26 GWh.
- Total predicted change between 2025 and 2035: -0.73%.
- Annual electricity consumption remains relatively stable throughout the forecast period.

The forecast represents a baseline based on historical consumption patterns and demographic and economic predictors.

It does not explicitly incorporate future structural changes associated with emerging electricity-intensive technologies.

### Electricity demand with EV and data centre growth

![National electricity demand forecast from 2026 to 2035, with annual contributions from EVs and data centres](outputs/figures/national_demand_ev_data_centres_2035.png)

Under base EV uptake and MBIE’s Reference data centre scenario, New Zealand’s annual electricity demand reaches **43,164 GWh in 2035**, **7.12% above the baseline forecast**. EV growth contributes **1,828 GWh** and data centre growth contributes **1,041 GWh**, both measured from their modelled 2025 levels. The scenario assumes both increases are additional to demand captured by the baseline.

**2035 scenario comparison**

| Case | EV uptake | Data centre scenario | Annual demand (GWh) | Above baseline |
|---|---|---|---:|---:|
| Lower growth | Slow | Constraint | 41,629 | 3.31% |
| Central | Base | Reference | 43,164 | 7.12% |
| Higher growth | Fast | Innovation | 46,495 | 15.39% |

The choice of data centre scenario accounts for about 76% of the difference between the higher and lower cases. [View annual results for all three scenarios (CSV)](outputs/forecasts/ev_data_centre_scenarios_2026_2035.csv).

### Scenario conclusions

The completed scenario analysis combines the Random Forest baseline with
explicit EV and data centre adjustments. In 2035, annual demand ranges
from **41,629 GWh** in the lower-growth case to **46,495 GWh** in the
higher-growth case. The central case reaches **43,164 GWh**, which is
**7.12% above the baseline forecast**.

The project central forecast grows by **6.34%** from the 2025 historical
estimate to 2035. MBIE's national Reference scenario grows by **21.24%**
over the same period and reaches **50,503 GWh**. MBIE covers broader
industrial, commercial, residential and transport demand. The project
uses MBIE as a national benchmark while presenting the EV and data centre
adjustments as a focused scenario analysis.

Industrial electrification remains a future extension because it would
require additional assumptions and broaden the scope beyond the current
EV and data centre analysis.

### Project forecast compared with MBIE

![Project central forecast and MBIE national Reference scenario for 2025 and 2035](outputs/figures/project_vs_mbie_2025_2035.png)

The project central forecast and MBIE Reference scenario use different
modelling scopes. The project explicitly adds EV and data centre growth
to a machine learning baseline. MBIE provides a broader national
projection across industrial, commercial, residential and transport
demand.

### MBIE sector growth context

![MBIE Reference sector contributions to demand growth from 2025 to 2035](outputs/figures/mbie_reference_sector_growth_2025_2035.png)

Industrial and commercial demand account for most of MBIE’s projected
growth between 2025 and 2035. This provides context for the difference
between the project central forecast and the MBIE national benchmark.

## Future Extensions

### EV electricity demand analysis — complete

The project estimates additional EV electricity demand for 2026–2035
using the Ministry of Transport Vehicle Fleet Model's slow, base and
fast uptake scenarios.

The analysis will incorporate:

- Historical EV adoption trends.
- Projected annual electric vehicle ownership.
- Annual kilometres travelled per vehicle.
- Average electricity consumption per kilometre.
- Annual electricity consumption per electric vehicle.
- National electricity demand associated with EV charging.
- Residential and commercial charging patterns.
- Low, central and high EV adoption scenarios.

The analysis produces annual EV electricity growth and lower, central
and higher national demand cases.

### Data centre electricity demand analysis — complete

The project estimates data centre electricity growth for 2026–2035 using
MBIE's EDGS 2024 assumptions and its Constraint, Reference, Environmental,
Growth and Innovation scenarios.

The analysis will incorporate:

- Existing data centre infrastructure.
- Announced and planned data centre developments.
- Projected data centre capacity.
- Computing infrastructure electricity requirements.
- Facility utilisation rates.
- Cooling system electricity requirements.
- Low, central and high national demand scenarios.

The analysis compares the data centre scenarios with the national
baseline and the EV adjustments.

### Industrial electrification — future extension

Industrial electrification is retained as a future extension. It would
require additional assumptions about fuel switching and sector demand
before it can be added to the integrated forecast.

### Phase 4 — Integrated Electricity Demand Forecasting

The extended forecasting framework will combine:

1. Baseline national electricity consumption.
2. Incremental electric vehicle electricity demand.
3. Incremental data centre electricity demand.
4. Combined national electricity demand scenarios.

Additional electricity demand will be estimated relative to consumption already represented in the baseline model to avoid double counting.

The framework will evaluate low, central and high growth scenarios to investigate how emerging technologies may affect New Zealand's future electricity requirements.

### Additional Research Opportunities

- Industrial electrification.
- Electricity prices and price elasticity.
- Energy efficiency improvements.
- Regional electricity demand.
- Climate-related consumption patterns.
- Industrial and manufacturing activity.
- Probabilistic forecasting.
- Prediction intervals.
- Alternative machine learning models.

## Practical Applications

The project could support:

- National electricity demand planning.
- Energy infrastructure assessments.
- Electricity generation capacity planning.
- Energy policy analysis.
- Long-term economic and demographic analysis.
- Emerging technology demand assessments.
- Alternative electricity demand scenario modelling.

## Project Structure

```text
Electricity/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── models/
├── outputs/
│   ├── figures/
│   └── forecasts/
├── PROJECT_AIM.md
├── PROJECT_ROADMAP.md
└── README.md
```

## Model and Forecast Outputs

| File | Description |
|---|---|
| `models/final_random_forest_gdp_population.joblib` | Saved final Random Forest model |
| `outputs/forecasts/final_model_forecasts_2026_2035.csv` | Final annual forecasts |
| `outputs/forecasts/ten_year_cross_validation.csv` | Cross-validation results |
| `outputs/figures/final_electricity_forecast_2035.png` | Final forecast visualisation |
| `outputs/figures/ten_year_cross_validation.png` | Cross-validation comparison |
| `outputs/figures/actual_vs_predicted_cross_validation.png` | Historical validation predictions |

## Reproducibility

The exported Random Forest model was reloaded and used to reproduce all ten annual forecasts.

| Test | Result |
|---|---|
| Forecast observations | 10 |
| Maximum prediction difference | 0.0000000000 GWh |
| Reproducibility test | PASSED |

The reproducibility test confirms that the saved model generates identical forecasts when supplied with the same historical consumption data and future predictor values.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Joblib
- Visual Studio Code

## Limitations

- Limited historical annual observations.
- Random Forest has limited extrapolation capability.
- Recursive forecasts may converge towards stable values.
- Historical validation windows overlap.
- Future population and GDP projections are uncertain.
- Holdout evaluation uses observed external predictors.
- Ten-year cross-validation uses estimated external predictors.
- Historical forecasting errors are not prediction intervals.
- Emerging electricity demand drivers are not yet explicitly incorporated into the baseline model.
- Future structural changes may substantially affect demand.

## Project Status

| Phase | Status |
|---|---|
| Data collection and preparation | Complete |
| Exploratory data analysis | Complete |
| Statistical forecasting | Complete |
| Machine learning development | Complete |
| Model evaluation and selection | Complete |
| Baseline forecasting 2026–2035 | Complete |
| Model reproducibility testing | Complete |
| Full project verification | Pending |
| Electric vehicle demand modelling | Complete for 2026–2035 |
| Data centre demand modelling | Complete for 2026–2035 |
| Integrated demand forecasting | Complete for EV and data centre scenarios |
| Industrial electrification modelling | Future extension |

## Conclusion

This project establishes a reproducible machine learning baseline for forecasting New Zealand's annual electricity consumption.

The selected Random Forest model achieved a historical ten-year cross-validation MAPE of 0.889%, representing a 31.2% reduction in average MAPE relative to the naive forecasting baseline.

The current model projects relatively stable electricity consumption through 2035. However, future developments in transport electrification, artificial intelligence, data centres and other electricity-intensive technologies may substantially influence national electricity demand.

Future phases of this project will estimate the projected annual increase in electric vehicle ownership and associated electricity consumption, alongside the electricity requirements of existing and planned data centres in New Zealand.

These sector-specific forecasts will be integrated with the baseline model to evaluate alternative national electricity demand scenarios while avoiding double counting.

The baseline model therefore provides the foundation for a broader electricity demand forecasting framework incorporating emerging technologies, economic developments and structural changes in national electricity consumption.

## Author

**Javier Morande Gonzalez**

Second-year Bachelor of Information Sciences student majoring in Data
Science, with interests in artificial intelligence, data analytics and
software development.  

Massey University, New Zealand  
Project completed: End of first year studies,December 2026  
Estimated project time: approximately 80 hours

## AI Assistance

AI assistance was used during this project to support notebook planning,
Python and Markdown drafting, error diagnosis, visualisation design and
documentation editing. 

The project author selected the data sources, checked the calculations,
ran the notebooks, interpreted the results and made the final modelling
decisions. AI generated suggestions were reviewed before being included
in the project.
