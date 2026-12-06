# Product Purchase Prediction & Demand Intelligence

**Course:** IT3081 – Statistical Modelling  
**Project type:** Group Consultancy Project  
**Case organization:** BladeGen Tech – Multi-Outlet Food & Beverage (F&B) Chain  
**Language:** R

## Project Overview

This project analyses point-of-sale (POS) transaction data from a multi-outlet F&B business to understand customer purchasing behaviour, identify meaningful statistical patterns, predict product-category preferences, and forecast order demand.

The project combines descriptive analytics, statistical hypothesis testing, classification modelling, dimensionality-reduction evaluation, Bayesian analysis, and seasonal time-series forecasting. The findings are used to propose a Customer Intelligence Framework (CIF) that connects checkout recommendations with demand and inventory planning.

## Project Objectives

- Explore transaction data and assess data quality.
- Describe customer purchasing patterns, product-category shares, payment preferences, and time-based demand patterns.
- Conduct six statistical hypothesis tests to investigate differences and associations in customer and transaction behaviour.
- Compare four classification models and identify a suitable model for product-category recommendations.
- Evaluate whether Principal Component Analysis (PCA) improves classification performance.
- Examine Bayesian methods and seasonal ARIMA forecasting for the business problem.
- Develop practical recommendations for checkout prompts, demand planning, and reducing perishable-product waste.

## Dataset

The analysis uses the `Data/restaurant_transactions.csv` transaction dataset described in the project report.

| Dataset characteristic | Description |
|---|---:|
| Coverage period | 1 January – 31 March 2026 |
| Number of days | 90 |
| Transaction line items | 29,465 |
| Distinct customer orders | 20,476 |
| Retail outlets | 80 |

The dataset contains transaction, product, customer-segment, payment, outlet, and date/time information. The analysis includes data cleaning, category standardisation, feature engineering, and an audit of missing or inconsistent values.

> **Data notice:** The dataset included in this repository is an anonymised dataset.

## Analytical Methods

### 1. Data Preparation and Exploratory Data Analysis

- Date and time parsing and order-type standardisation.
- Creation of derived variables such as revenue, total bill, and loyalty membership indicators.
- Data-quality checks and outlier analysis using the interquartile-range method and Z-scores.
- Exploration of category distribution, payment preferences, and daily/weekly purchasing patterns.

### 2. Statistical Inference

Six hypothesis-testing analyses are included:

- Welch's two-sample t-test.
- Fisher's F-test.
- One-way ANOVA.
- Pearson's chi-square test of independence.
- Kruskal–Wallis test.
- Pearson and Spearman correlation analysis.

The tests use a significance level of **α = 0.05**.

### 3. Product-Category Classification

Four classification approaches are compared using an 80/20 train/test split:

- Linear Discriminant Analysis (LDA).
- Multinomial Logistic Regression.
- Quadratic Discriminant Analysis (QDA).
- Naïve Bayes.

The comparison considers Top-1 accuracy, Top-2 recommendation hit rate (Hit@2), multi-class ROC-AUC, macro precision, macro recall, and macro F1.

### 4. Further Statistical Evaluation

- Experimental design: Completely Randomized Design (CRD) and Randomized Complete Block Design (RCBD).
- PCA: comparison of classification performance using original features and PCA-reduced feature sets.
- Bayesian analysis: evaluation of prior probabilities and Naïve Bayes, including Laplace smoothing.

### 5. Demand Forecasting

Daily order demand is analysed using STL decomposition and a seasonal ARIMA model with a seven-day seasonal cycle. Model diagnostics include residual checking, RMSE, and MAPE.

## Key Findings

- Beverages account for **52.17%** of the recorded item volume, followed by Food (**33.71%**), Deals (**8.73%**), and Merchandising (**5.39%**).
- The Welch's t-test identifies a statistically significant but very small difference in mean line-item spending between Foreign and Local customers (mean difference **LKR 14.57**, *p* = **0.04275**, Cohen's *d* = **0.0328**).
- Payment method is associated with customer segment (chi-square = **4,270.20**, *p* < **0.0001**).
- LDA achieves the highest Top-1 accuracy in the four-model comparison (**76.29%**). Multinomial Logistic Regression records the highest Hit@2 (**98.51%**), while LDA records **98.39%**.
- In the PCA comparison, reduced feature sets achieve lower Top-1 accuracy than the original 18-feature set (**76.29%**), with accuracy reductions ranging from **8.47 to 11.91 percentage points**.
- The selected seasonal ARIMA model captures weekly demand patterns. The report records an RMSE of **26.64 orders**, MAPE of **9.92%**, and a Ljung–Box test *p*-value of **0.3982**.

## Proposed Business Application

The proposed **Customer Intelligence Framework (CIF)** combines the classification and forecasting findings:

1. Use the selected LDA model to estimate likely product categories from transaction information available at checkout.
2. Display a concise recommendation only when it does not slow down service.
3. Combine demand forecasts with current stock information to support replenishment and identify possible surplus perishable stock.
4. Pilot the approach in selected outlets and measure recommendation acceptance, sales impact, checkout time, forecast accuracy, and food waste before considering wider deployment.

The commercial benefits described in the report are proposed targets and require validation through a real pilot.

## Technology

- **R (version 4.5.1)** – data preparation, statistical analysis, classification, PCA, Bayesian analysis, and time-series modelling.
- **R packages used in the scripts:** `tidyverse`, `lubridate`, `janitor`, `scales`, `MASS`, `caret`, `nnet`, `e1071`, `glmnet`, `pROC`, and `forecast`.
- **CSV** – transaction data and analytical outputs.

Install any missing packages before running the scripts.

## Running the Analysis

1. Clone or download this repository.
2. Open the R project or scripts in R/RStudio.
3. Make sure the dataset is available at the file path expected by the scripts. Update the path in the scripts if your folder arrangement is different.
4. Run the data-cleaning script before running analyses that depend on the cleaned data.
5. Run the relevant descriptive-analysis, visualisation, inference, modelling, PCA, Bayesian, and time-series scripts.
6. Review the generated tables, figures, and summaries alongside the final report.

## Repository Contents

The repository is organised around the following folders and files:

- **`Data/`:** the transaction dataset (`restaurant_transactions.csv`), where sharing is permitted.
- **`R_Scripts/`:** numbered R scripts for data cleaning (`01`), descriptive statistics (`02`), visualisations (`03`), statistical inference (`04`), classification and spend regression (`05`), PCA evaluation (`07`), Bayesian evaluation (`08`), and time-series forecasting (`09`).
- **`R_Scripts/outputs/`:** analytical CSV summaries, text reports, and `figures/` containing 13 PNG visualisations.
- **`Reports_and_Documentation/`:** the final consultancy report (`IT3081_Consultancy_Report.pdf`).

## Limitations

- The findings reflect the dataset's 90-day observation period and may not represent all seasons or future business conditions.
- Statistical significance does not necessarily imply a practically large business effect; the Foreign–Local spending difference is statistically significant but has a very small effect size.
- Model results depend on the available features, data preparation, and train/test split.
- Forecasts and proposed business benefits should be monitored against actual outcomes and validated through a pilot before operational deployment.

## Report

See Reports_and_Documentation/IT3081_Consultancy_Report.pdf for the detailed methodology, hypothesis-test results, model comparison, experimental design, PCA and Bayesian evaluation, time-series analysis, and business recommendations.

---

**Product Purchase Prediction & Demand **
