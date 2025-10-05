# Multiple Linear Regression Analysis (R Project)

This project explores **multiple linear regression modeling** using a simulated dataset. The goal is to evaluate how different predictors (e.g., supernatant, peptides, temperature, enzyme activity) affect the response variable (Activation capacity).

## Project Overview
- The analysis was performed in RMarkdown and exported to PDF.
- Models were built and compared to evaluate their explanatory power and predictive performance.
- Classical assumptions of linear regression (linearity, multicollinearity, normality of residuals, homoscedasticity, and independence) were tested.

## Key Steps
1. **Data Loading**: Importing the dataset (`DataAM.xlsx`) using `readxl`.
2. **Model Building**: 
- Model 1: Includes all predictors.
- Model 2: Reduced model with selected predictors.
- Comparison of Adjusted R² values to select the best model.
3. **Parameter Significance**:
- Identified that supernatant, peptides, and temperature were significant predictors.
- Enzyme1 was not statistically significant.
4. **Confidence Intervals**: Generated 95% confidence intervals for model coefficients.
5. **Assumption Checking**:
- **Linearity**: Visual inspection of predictor–response plots.
- **Normality of Residuals**: QQ plot and Shapiro–Wilk test.
- **Homoscedasticity**: Residuals vs. fitted values and Breusch–Pagan test.
- **Independence**: Durbin–Watson test and residual plots.

## Requirements
- R (≥ 4.0)
- Packages:
    - `readxl`
    - `car`
    - `MASS`
    - `lmtest`
    - `dplyr` (optional for correlations)

## Running the Analysis
1. Place the dataset `DataAM.xlsx` inside a `res/` folder in the project directory.
2. Open the RMarkdown file (`Multiple_Regression.Rmd`).
3. Knit the document to **PDF** or **HTML**.

Since the dataset is not real, results are illustrative and should not be interpreted as scientific findings.

## Learning Goals
- Practice building and comparing multiple regression models in R.
- Evaluate assumptions of linear regression (linearity, multicollinearity, homoscedasticity, independence, and normality).
- Interpret regression coefficients, significance, and model fit (Adjusted R²).