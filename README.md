# Forecasting-Global-Data-Center-Energy-Consumption-in-the-Age-of-AI
How much electricity will AI consume by 2030??This project builds prediction models to quantify the energy consumption of the global AI expansion on data center infrastructure.
# ⚡ Forecasting Global Data Center Energy Consumption in the Age of AI

> How much electricity will AI consume by 2030? This project builds data-driven prediction models to quantify the energy impact of the global AI expansion on data center infrastructure.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

---

## Background

The rapid scaling of AI — from billion-parameter models to trillion-parameter frontier systems — is driving an unprecedented surge in data center electricity demand. Global data centers consumed approximately **415 TWh** in 2024, accounting for **1.5%** of worldwide electricity use. The IEA projects this figure could more than double to **945 TWh by 2030**, with AI identified as the single most important driver of this growth.

Yet most existing forecasts rely on scenario-based assumptions rather than quantitative, data-driven modeling. **This project bridges that gap** by combining open-source datasets on AI compute trends, GPU deployments, and energy consumption to build predictive models for data center energy demand through 2030.

## Objectives

- Quantify the relationship between AI growth indicators (model scale, training compute, GPU capacity) and data center energy consumption
- Compare multiple forecasting approaches — from traditional time series to machine learning models
- Generate scenario-based projections (conservative / baseline / aggressive) for 2025–2030
- Produce clear visualizations communicating key findings to both technical and non-technical audiences

## Data Sources

| Source | Description | Type |
|--------|-------------|------|
| [Epoch AI — Notable AI Models](https://epoch.ai/data/ai-models/) | Training compute (FLOP), parameters, training power draw, cost for 700+ models | CSV |
| [Epoch AI — GPU Clusters](https://epoch.ai/data/gpu-clusters/) | 500+ GPU clusters: performance, power capacity, hardware quantity | CSV |
| [Epoch AI — ML Hardware](https://epoch.ai/data/machine-learning-hardware/) | 170+ AI accelerators: performance per watt, power draw, pricing | CSV |
| [IEA — Energy and AI Report](https://www.iea.org/reports/energy-and-ai) | Global data center electricity consumption by region and equipment type (2020–2030) | Report + Data |
| [Kaggle — Global Data Centre Energy Footprints](https://www.kaggle.com/datasets/thedevastator/global-data-centre-energy-footprints) | Data center energy footprint metrics across countries | CSV |
| [EIA — U.S. Energy Outlook](https://www.eia.gov/) | U.S. commercial computing electricity consumption projections | Report + Data |
| Tech Company Filings | Capital expenditure data from AWS, Google, Microsoft, Meta | Manual Collection |

## Methodology

```
Data Collection → Preprocessing → EDA → Feature Engineering → Modeling → Scenario Analysis
```

**Exploratory Analysis**
- Trend visualization of AI compute growth vs. energy consumption
- Correlation analysis between GPU deployment metrics and electricity demand
- Identification of structural breaks (e.g., the 2022–2023 generative AI inflection point)

**Models**
- **Baseline**: Linear Regression, Exponential Growth Curve Fitting
- **Time Series**: Prophet, ARIMA
- **Machine Learning**: XGBoost, Random Forest
- **Scenario Analysis**: Conservative / Baseline / Aggressive projections to 2030

**Evaluation**: RMSE, MAE, MAPE with time-series cross-validation

##Project Structure

```
ai-energy-forecast/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── data/
│   ├── raw/                          # Original downloaded datasets
│   └── processed/                    # Cleaned and merged data
│
├── notebooks/
│   ├── 01_data_collection.ipynb      # Data loading and initial inspection
│   ├── 02_eda.ipynb                  # Exploratory data analysis
│   ├── 03_modeling.ipynb             # Model training and evaluation
│   └── 04_scenario_analysis.ipynb    # Future projections and scenarios
│
├── src/
│   ├── data_processing.py            # Data cleaning and merging utilities
│   ├── feature_engineering.py        # Feature construction
│   ├── models.py                     # Model definitions and training
│   └── visualization.py              # Plotting functions
│
└── outputs/
    ├── figures/                      # Charts and visualizations
    └── report.pdf                    # Final research report
```

## Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ai-energy-forecast.git
cd ai-energy-forecast

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Requirements

```
# AI Data Center Energy Forecast - Dependencies
# Install: pip install -r requirements.txt

# Data manipulation
pandas>=2.0
numpy>=1.24

# Machine learning
scikit-learn>=1.3
xgboost>=2.0
lightgbm>=4.0
statsmodels>=0.14

# Time series
prophet>=1.1

# Visualization
matplotlib>=3.7
seaborn>=0.12
plotly>=5.15

# Jupyter
jupyter>=1.0
notebook>=7.0
ipykernel>=6.25

# Utilities
openpyxl>=3.1
requests>=2.31
tqdm>=4.65
```

## Key Findings

*In progress — results will be updated as analysis is completed.*

<!-- Placeholder for key visualizations
![Energy Forecast](outputs/figures/forecast_2030.png)
![Feature Importance](outputs/figures/feature_importance.png)
-->

## References

- IEA (2025). *Energy and AI*. International Energy Agency.
- Epoch AI (2025). *Data on Notable AI Models; GPU Clusters; Machine Learning Hardware*.
- U.S. EIA (2025). *Annual Energy Outlook 2025*.
- Pew Research Center (2025). *What We Know About Energy Use at U.S. Data Centers Amid the AI Boom*.

## Author

**[Dongni Lin]**

McGill University
Faculty of Arts-Stat and Econ

📧 [your.email@example.com]
🔗 [LinkedIn](https://linkedin.com/in/your-profile)

---

*This project was developed as an independent research initiative exploring the intersection of AI and energy sustainability.*
