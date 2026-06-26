# RealGames Simulation Parameter Analysis

## Overview

**RealGames Simulation Parameter Analysis** is a comprehensive validation framework for evaluating an Agent-Based Market Simulation (ABMS) that models consumer purchasing behavior in the beverage industry.

The framework performs systematic parameter sensitivity analysis, validates mathematical formulas used by the simulation engine, and identifies the most influential parameters affecting business outcomes using machine learning explainability techniques.

The project automates simulation execution through REST APIs, performs exploratory data analysis, builds predictive models, ranks parameter importance, and generates business recommendations based on simulation results.

---

## Objectives

The project focuses on four primary goals:

* Validate the mathematical behavior of the simulation engine.
* Quantify the impact of key simulation parameters on market outcomes.
* Identify the most influential parameters using multiple machine learning techniques.
* Provide business recommendations for simulation tuning and optimization.

---

## Features

### Simulation Execution

* Automated REST API execution
* Fractional Factorial Design (Resolution IV)
* Multiple simulation runs
* Automatic parameter reset after execution
* Support for cached simulation results

### Parameter Sensitivity Analysis

Tests the impact of important simulation parameters including:

* Brand Resistance
* Brand Affinity
* Price Sensitivity
* Automaticity (Habit Formation)
* Marketing Awareness Decay
* TV Marketing Strength
* Digital Marketing Effectiveness
* Temperature Effects
* Thirst Threshold
* Base Physiological Increment
* Health Index

---

### Data Processing

The framework extracts:

* Daily market share
* Daily revenue
* Daily units sold
* Runtime statistics
* Brand-wise performance metrics

Outputs are automatically aggregated into summary and time-series datasets.

---

### Exploratory Data Analysis

The notebook performs:

* Dataset summaries
* Missing value analysis
* Distribution analysis
* Correlation analysis
* Pairwise relationships
* Temporal trend visualization
* KPI aggregation
* Consumer segment exploration

---

### Predictive Modeling

Two machine learning models are trained:

* Random Forest
* XGBoost

Target variables include:

* Brand Market Share
* Units Sold
* Revenue

Performance metrics:

* MAE
* MSE
* RMSE
* MAPE

---

### Explainability

The framework includes several explainability techniques:

* Random Forest Feature Importance
* XGBoost Gain
* SHAP Values
* Accumulated Local Effects (ALE)
* Leave-One-Feature-Out (LOFO)

---

### Consensus Parameter Ranking

Three independent methods are combined:

* Random Forest
* XGBoost
* SHAP

A voting strategy identifies the most influential simulation parameters.

---

## Project Structure

```text
RealGames-Simulation-Parameter-Analysis/
│
├── data/
│   ├── Bayes_Activity.csv
│   ├── Bayes_BeverageChoice.csv
│   ├── Bayes_DrinkingMoment.csv
│   └── Bayes_MarketingChannel.csv
│
├── simulation_results/
│   ├── experiment_results.rds
│   ├── experiment_results.csv
│   ├── final_sim_summary.csv
│   ├── final_sim_timeseries.csv
│   ├── consensus_parameter_ranking.csv
│   ├── business_insights_top5.csv
│   ├── final_top5_parameters.csv
│   └── parameter_analysis_results.rds
│
├── simulation_design.csv
├── RealGames_Parameter_Analysis.Rmd
├── README.md
└── LICENSE
```

---

## Simulation Workflow

```text
Bayesian Tables
        │
        ▼
Fractional Factorial Design
        │
        ▼
Simulation API Calls
        │
        ▼
Result Extraction
        │
        ▼
Data Cleaning
        │
        ▼
EDA
        │
        ▼
Random Forest
        │
        ├──────────────┐
        ▼              │
XGBoost               │
        │              │
        ▼              │
SHAP Analysis         │
        │              │
        ▼              │
Consensus Voting ◄────┘
        │
        ▼
Top 5 Parameters
        │
        ▼
Business Recommendations
```

---

## Bayesian Data Tables

The simulation depends on four Bayesian probability tables:

| Dataset                    | Purpose                          |
| -------------------------- | -------------------------------- |
| Bayes_Activity.csv         | Daily activity probabilities     |
| Bayes_DrinkingMoment.csv   | Beverage consumption contexts    |
| Bayes_BeverageChoice.csv   | Beverage category selection      |
| Bayes_MarketingChannel.csv | Marketing response probabilities |

These tables drive realistic consumer behavior throughout the simulation.

---

## Experimental Design

The project uses a **Resolution IV Fractional Factorial Design**.

Configuration:

* 11 key parameters
* 64 factorial runs
* 3 center points
* Total simulations: 67

Advantages:

* Efficient parameter exploration
* Independent estimation of main effects
* Detection of important interactions
* Reduced computational cost

---

## Machine Learning Pipeline

Input Parameters

* Resistance Beta
* Affinity Weight
* Price Sensitivity
* Health Index
* Automaticity Rate
* Awareness Decay
* TV Impact
* Digital Coefficient
* Thirst Threshold
* Temperature Factor
* Base Increment

↓

Prediction Models

* Random Forest
* XGBoost

↓

Explainability

* SHAP
* ALE
* LOFO

↓

Consensus Ranking

↓

Business Insights

---

## Outputs

The framework produces:

### Simulation Outputs

* Market Share
* Revenue
* Units Sold
* Runtime

### Visualizations

* Histograms
* Correlation Matrix
* Pair Plots
* Daily KPI Trends
* Feature Importance
* SHAP Summary
* ALE Plots

### Reports

* Model Performance
* Parameter Rankings
* Consensus Analysis
* Business Recommendations

---

## Installation

Install the required R packages automatically:

```r
required_packages <- c(
  "httr",
  "jsonlite",
  "randomForest",
  "xgboost",
  "ggplot2",
  "dplyr",
  "tidyr",
  "caret",
  "SHAPforxgboost",
  "iml",
  "FrF2",
  "DoE.base",
  "DT",
  "summarytools",
  "skimr"
)
```

The notebook installs missing packages automatically during execution.

---

## Running the Project

1. Clone the repository.

2. Place the Bayesian CSV files inside the `data/` directory.

3. Ensure the RealGames Simulation API is running.

4. Open the R Markdown notebook.

5. Knit the notebook to HTML.

Simulation results will automatically be saved under:

```
simulation_results/
```

---

## API Requirements

Default API endpoint:

```
http://172.25.3.200:8080
```

Endpoints used:

```
POST /start-compact
POST /reset
```

---

## Generated Outputs

The framework exports:

* Experiment Results (CSV)
* Experiment Results (RDS)
* Daily Time-Series Dataset
* Simulation Summary Dataset
* Consensus Parameter Ranking
* Business Insights
* Top 5 Parameters
* Model Performance Metrics

---

## Technologies Used

* R
* R Markdown
* ggplot2
* dplyr
* tidyr
* Random Forest
* XGBoost
* SHAP
* ALE
* DT
* DiagrammeR
* FrF2
* DoE.base
* Caret

---

## Key Outcomes

The framework enables:

* End-to-end simulation validation
* Parameter sensitivity analysis
* Machine learning-based feature ranking
* Explainable AI for simulation interpretation
* Consensus-based parameter selection
* Automated report generation
* Business-focused simulation optimization

---

## Future Improvements

Potential enhancements include:

* Bayesian Optimization for parameter tuning
* Parallel simulation execution
* Multi-objective optimization
* Dashboard-based visualization (Shiny)
* Docker deployment
* CI/CD integration
* Automated hyperparameter optimization
* Support for additional consumer segments

---

## Author

**Nimesh Bhavsar**

Data Scientist | Machine Learning | Agent-Based Simulation | Explainable AI

---

## License

This project is intended for research and simulation validation purposes.
