# Boston Housing Price Analysis

Analyzing the factors that affect housing prices in Boston using multiple linear regression in Python.

## Overview
This is a university team project (5 members) for an Econometrics course. We used the Boston Housing dataset (506 observations, 13 variables) to measure how structural, neighborhood, and environmental factors affect the median house price (MEDV).

## Methods
- Exploratory data analysis: descriptive statistics, skewness, outliers, correlation matrix
- OLS regression and hypothesis testing (t-test, F-test, confidence intervals)
- Model diagnostics: VIF (multicollinearity), Breusch-Pagan (heteroskedasticity), Jarque-Bera (normality), Durbin-Watson (autocorrelation)
- Model improvements: removing collinear variables, log transformation, robust standard errors (HC3), squared terms for non-linear effects

## Key Findings
- The number of rooms (RM) has the strongest positive effect on house prices (r = 0.70).
- The share of lower-status population (LSTAT) has the strongest negative effect (r = -0.74).
- Crime rate, air pollution (NOX), and pupil-teacher ratio also lower house prices.
- After fixing model violations, the log-lin model explains about 78% of the variation in house prices (R² = 0.782).

## My Contribution
- Exploratory data analysis and data visualization
- Detecting and fixing violations of regression assumptions
- Building the extended log-lin model

## Tools
Python, Pandas, Statsmodels, Seaborn, Matplotlib, Google Colab

## How to Run
Open `boston_housing_analysis.ipynb` and click **Open in Colab**. The data loads directly from an online source, so no extra files are needed.
