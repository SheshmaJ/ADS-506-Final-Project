
# ADS-506: Regional Short-Term Electricity Demand Forecasting

**Project Team:** Team 4

**Team Members:** Sheshma Jaganathan, Caly Nguyen, Harshali Gaikwad

**Course:** ADS-506 – Time Series Analysis and Forecasting

### 🔗 Project Links

- 📊 **[Interactive Dashboard](https://electricity-demand-forecasting-tx-ca-ny.streamlit.app)** — Explore regional electricity demand, forecasts, and model accuracy.
- 📁 **[Project Report and Presentation](https://github.com/SheshmaJ/ADS-506-Final-Project/tree/main/docs)** — View the final report and supporting documents.

## Project Overview

This project focuses on forecasting daily average electricity demand (MW) for California (CAL), Texas (TEX), and New York (NY) using historical electricity demand data from the U.S. Energy Information Administration (EIA).

The goal is to forecast electricity demand for the next 7 days (Days 1–7), compare different time series forecasting models, and identify the most accurate forecasting approach across the three regions.

## Business Problem

Electricity demand changes by day of the week and season, making energy planning challenging. Accurate short-term forecasts can help electricity providers prepare for changes in demand, improve resource planning, and manage high-demand periods.

## Research Questions

1. How do trends and seasonal patterns differ across California, Texas, and New York?
2. How does the forecasting accuracy of regression-based models compare with the weekly seasonal naïve baseline?
3. Do calendar and Fourier predictors improve forecasting performance?
4. How accurately does the selected model predict high-demand days?

## Dataset

**Source:** [U.S. Energy Information Administration (EIA) – Electricity Grid Monitor](https://www.eia.gov/electricity/gridmonitor/)

**Data Period:** July 2015 – September 2026

**Training Period:** July 1, 2015 – September 30, 2025

**Holdout Period:** October 1, 2025 – September 30, 2026

**Forecast Horizon:** 1–7 days ahead

**Evaluation:** Rolling-origin cross-validation on the training data, followed by independent holdout testing.

| Column | Purpose |
|---|---|
| Region | Identify California, Texas, or New York |
| Local date | Aggregate hourly demand into daily observations |
| UTC time | Check duplicates, missing hours, and daylight saving time |
| Demand | Actual demand in MW (the forecasting target) |
| Time zone | Verify local-time handling per region |

## Tools and Libraries

- Python
- VS Code
- Quarto and Jupyter
- Streamlit and Plotly
- pandas and NumPy
- Matplotlib
- statsmodels
- fpppy
- statsforecast

## Project Workflow

1. **Data Preparation:** Clean and combine the three regional datasets.
2. **Exploratory Data Analysis:** Examine demand trends, seasonality, and unusual values.
3. **Time Series Analysis:** Apply decomposition, stationarity tests, and transformations.
4. **Model Development:** Explore Seasonal Naïve, ETS, ARIMA, and regression-based approaches, then select four models for systematic cross-validation.
5. **Cross-Validation:** Evaluate forecasting accuracy using rolling-origin cross-validation.
6. **Holdout Evaluation:** Assess the selected forecasting model using unseen data.
7. **Results:** Compare model performance across regions, forecast horizons, and high-demand periods.
8. **Interactive Dashboard:** Present electricity demand patterns, forecasts, model accuracy, and high-demand risk through Streamlit.

## Key Findings

The regression model combining trend, weekday indicators, and annual Fourier terms (**TSLM_fourier**) achieved the lowest cross-validation MASE across all three regions.

### Cross-Validation Results

| Region | Seasonal Naïve MASE | TSLM_fourier MASE | MAE Improvement |
|---|---:|---:|---:|
| California | 1.001 | 0.821 | 18.0% |
| New York | 1.012 | 0.795 | 21.5% |
| Texas | 1.092 | 0.895 | 17.9% |

Compared with the weekly seasonal naïve baseline, TSLM_fourier reduced cross-validation MAE by approximately 18%–22% across the three regions.

### Holdout Evaluation

The selected model was evaluated using independent holdout data.

| Region | Day-1 MAE (MW) | Day-1 RMSE (MW) | Day-1 MASE |
|---|---:|---:|---:|
| California | 2,131 | 2,742 | 1.078 |
| New York | 1,225 | 1,641 | 0.925 |
| Texas | 3,901 | 4,737 | 1.031 |

These results show that forecasting performance differed across regions. The model also tended to underestimate electricity demand, particularly during high-demand periods.

### High-Demand Forecasting

- Forecasting errors were approximately 2–3 times higher during high-demand periods than on normal-demand days.
- Texas recorded an average underforecasting of approximately 5,952 MW on high-demand days.
- Calendar and seasonal predictors helped capture regular demand patterns but were less effective during unusually high-demand periods.
- Monitoring high-demand forecasting errors separately from overall accuracy can support better-informed electricity planning.

## Repository Layout

```text
ADS-506-Final-Project/
├── README.md
├── requirements.txt
├── data/                    # EIA-930 Excel datasets
│   ├── Region_CAL.xlsx
│   ├── Region_TEX.xlsx
│   └── Region_NY.xlsx
├── notebook/                # Python Quarto files
│   └── ADS506_Final_Project_team4.qmd
├── dashboard/               # Interactive Streamlit dashboard
│   ├── app.py
│   ├── config.toml
│   ├── requirements.txt
│   └── data/                # Forecasts and model evaluation results
├── docs/                    # Project documentation
│   ├── Final_Report.pdf
│   └── Final_Presentation.pptx
└── .gitignore
```

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/SheshmaJ/ADS-506-Final-Project.git
cd ADS-506-Final-Project
```

**2. Open the project in VS Code**

Install Python, Quarto, and the Python, Jupyter, and Quarto VS Code extensions.

**3. Install required libraries**

```bash
py -m pip install -r requirements.txt
```

Use the same Python environment for package installation and the Jupyter kernel.

**4. Run the analysis**

Open `notebook/ADS506_Final_Project_team4.qmd` in VS Code.

Confirm the data paths, select the Python kernel, and run the code cells in order. The report can also be rendered using Quarto.

## 📊 Interactive Streamlit Dashboard

The Streamlit dashboard provides an interactive way to explore electricity demand and forecasting results for California, Texas, and New York.

**Dashboard features:**

- **Demand History:** Explore daily electricity demand and seasonal patterns.
- **Forecast Comparison:** View short-term forecasts for Days 1–7 with exploratory 80% and 95% uncertainty bands.
- **Model Accuracy:** Compare forecasting models using MAE and RMSE.
- **High-Demand Risk:** Flag forecast periods where projected demand or the upper uncertainty band crosses the historical high-demand threshold.
- **Interactive Settings:** Select regions, forecasting models, and forecast horizons.
- **Download Results:** Export forecast tables as CSV files.

The dashboard is intended for exploratory analysis and planning support. Its uncertainty bands have not been formally calibrated and should not be interpreted as validated operational risk estimates.

### ▶️ How to Run the Dashboard

**1. Open the project folder**

```bash
cd ADS-506-Final-Project
```

**2. Install dashboard dependencies**

```bash
python -m pip install -r dashboard/requirements.txt
```

**3. Launch the Streamlit dashboard**

```bash
python -m streamlit run dashboard/app.py
```

**4. Open the dashboard**

Streamlit will display a local URL, usually:

http://localhost:8501

Open this URL in your browser to explore the dashboard.

## Team Contribution Summary

**Sheshma Jaganathan:** Data preparation, preprocessing, initial exploratory data analysis, evaluation setup, and dashboard development.

**Caly Nguyen:** Time series decomposition, feature engineering, additional exploratory analysis, transformations, and diagnostics.

**Harshali Gaikwad:** Forecasting model development, cross-validation, model comparison, holdout evaluation, and final results.

**Team Collaboration:** All team members collaborated on the final project report and presentation, including reviewing results, making improvements, and preparing the final deliverables.

## References

U.S. Energy Information Administration. (n.d.). *Electricity Grid Monitor*. https://www.eia.gov/electricity/gridmonitor/
