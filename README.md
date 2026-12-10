# Boston Housing Price Analysis

Analyzing the factors that affect housing prices in Boston using multiple linear regression in Python.

## Overview
This is a university team project (5 members) for an Econometrics course. We used the Boston Housing dataset (506 observations, 13 explanatory variables) to measure how structural, neighborhood, and environmental factors affect the median house price (MEDV).

## Methods
- Exploratory data analysis: descriptive statistics, skewness, outliers, correlation matrix
- OLS regression and hypothesis testing (t-test, F-test, confidence intervals at 90%, 95%, 99%)
- Model specification tests: omitted variable test and joint significance test for dropping variables
- Model diagnostics: VIF (multicollinearity), Breusch-Pagan (heteroskedasticity), Jarque-Bera (normality), Durbin-Watson and Breusch-Godfrey (autocorrelation)
- Model improvements: removing insignificant and collinear variables (INDUS, AGE, ZN, TAX), log transformation of MEDV, squared terms (RM², LSTAT²), robust standard errors (HC3)

## Key Findings
- The final model is a log-lin regression with squared terms and HC3 robust standard errors, explaining about 81% of the variation in house prices (R² = 0.813, Adjusted R² = 0.808).
- The number of rooms (RM) and the share of lower-status population (LSTAT) have non-linear (U-shaped) effects on house prices. Prices rise faster once the average number of rooms passes about 5.5.
- Crime rate (CRIM), air pollution (NX), distance to employment centers (DIS), and pupil-teacher ratio (PTRATIO) lower house prices, while being near the Charles River (CHAS) raises them.
- Limitation: the final model still shows signs of autocorrelation (Durbin-Watson = 1.102).

## Final Model
ln(MEDV) = 6.5298 - 0.0113 CRIM + 0.1066 CHAS - 0.7755 NX - 0.7119 RM - 0.0391 DIS + 0.0048 RAD - 0.0333 PTRATIO + 0.0004 B - 0.0445 LSTAT + 0.0625 RM² + 0.0004 LSTAT²

## My Contribution
- Exploratory data analysis and data visualization
- Detecting and fixing violations of regression assumptions
- Contributed to building the extended log-lin model

## Tools
Python, Pandas, Statsmodels, Seaborn, Matplotlib, Google Colab

## How to Run
Open `boston_housing_analysis.ipynb` and click **Open in Colab**. The data loads directly from an online source, so no extra files are needed.
