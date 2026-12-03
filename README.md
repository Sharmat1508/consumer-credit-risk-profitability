# Consumer Credit Risk & Lending Profitability Optimization

## Project Overview

An end-to-end consumer credit analytics project designed to identify credit default risk, understand customer repayment behavior, and evaluate risk-adjusted lending strategies using statistical modeling, SQL, and financial scenario analysis.

The project combines predictive analytics with business strategy to support responsible credit risk management and portfolio profitability.

## Business Objectives

- Identify key behavioral drivers of credit card default.
- Develop and evaluate predictive credit risk models.
- Segment customers based on predicted default probability.
- Evaluate risk-adjusted profitability and expected credit losses.
- Develop actionable customer-support and risk management strategies.

## Key Findings

| Business KPI | Result |
|---|---:|
| Credit Card Accounts Analyzed | 30,000 |
| Historical Default Rate | 22.12% |
| Best Performing Model | Gradient Boosting |
| Holdout ROC-AUC | 0.788 |
| Holdout Average Precision | 0.574 |
| Brier Score | 0.132 |
| Defaults Captured by Highest-Risk 20% | 52.4% |
| Modeled Expected Loss Reduction | 8.75% |
| Modeled Incremental Contribution | NT$3.23M |

## Technical Skills & Tools

- Python
- SQL and SQLite
- Pandas and NumPy
- Scikit-learn
- Logistic Regression
- Gradient Boosting
- Hypothesis Testing
- Predictive Modeling
- Customer Segmentation
- Financial Modeling
- Profitability Analysis
- Scenario and Sensitivity Analysis
- Matplotlib
- Google Colab

## Dataset

The project uses the UCI Default of Credit Card Clients dataset, containing 30,000 historical credit card customer records from Taiwan.

Key variables include:

- Credit limits
- Historical repayment behavior
- Monthly bill amounts
- Payment amounts
- Payment delays
- Next-month default status

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

## Project Methodology

### 1. Data Cleaning & Feature Engineering

- Validated 30,000 customer records.
- Engineered credit utilization and repayment behavior variables.
- Identified historical payment delays and outstanding exposure.
- Excluded demographic variables from model predictors.

### 2. SQL & Exploratory Data Analysis

- Analyzed customer repayment patterns.
- Identified high-risk customer segments.
- Evaluated relationships between credit utilization and default rates.
- Examined portfolio-level credit exposure.

### 3. Statistical Hypothesis Testing

Conducted a chi-square test to evaluate the relationship between recent payment delays and subsequent credit default.

Customers with recent payment delays demonstrated a 50.3% default rate, compared with 13.7% for customers without recent delays in the training sample.

### 4. Credit Risk Modeling

Compared calibrated Logistic Regression and Gradient Boosting models using independent training, validation, and holdout datasets.

| Model | Validation ROC-AUC |
|---|---:|
| Logistic Regression | 0.747 |
| Gradient Boosting | 0.775 |

Gradient Boosting was selected based on validation Brier score and achieved a ROC-AUC of 0.788 on 6,000 independent holdout accounts.

### 5. Customer Risk Segmentation

| Risk Segment | Accounts | Observed Default Rate |
|---|---:|---:|
| Low | 1,781 | 6.79% |
| Moderate | 2,582 | 15.18% |
| High | 954 | 35.43% |
| Very High | 683 | 69.69% |

The highest-risk 20% of holdout customers accounted for 52.4% of observed defaults, highlighting an opportunity for targeted risk management.

### 6. Profitability & Scenario Analysis

Evaluated financial strategies using predicted default probability, estimated exposure, assumed loss severity, lending spread, and intervention costs.

| Scenario | Modeled Incremental Contribution |
|---|---:|
| Base Case | NT$3,230,036 |
| Stress Scenario | NT$1,984,513 |
| Optimistic Scenario | NT$5,584,518 |
| No Intervention Effect | -NT$184,700 |

The base scenario identified a potential 8.75% reduction in modeled expected credit losses under illustrative assumptions.

## Business Recommendations

- Prioritize high-risk customers for proactive repayment support.
- Monitor payment delays and credit utilization as early risk indicators.
- Pilot targeted customer outreach through controlled experiments.
- Evaluate profitability against intervention costs and potential credit losses.
- Continuously monitor model calibration, customer outcomes, and subgroup disparities.

## Data Visualizations

The accompanying notebook includes:

- Credit default distribution
- Repayment behavior analysis
- ROC-AUC curves
- Model calibration
- Feature importance analysis
- Customer risk segmentation
- Financial scenario comparisons

## How to Run the Project

1. Download the Jupyter Notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Select Runtime > Run all.

Dataset acquisition, library installation, data processing, model training, visualization, and report generation are automated.

## Limitations

This independent portfolio project uses historical Taiwanese credit card data from 2005 and is not representative of current U.S. consumer credit behavior.

Financial outcomes are modeled estimates based on illustrative assumptions, not realized savings or experimentally validated results. The analysis is intended for educational and strategic exploration, not actual lending decisions (Personal project for analysis)
