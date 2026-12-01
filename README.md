# Housing Market Prediction

## Project Overview

A machine learning project investigating the prediction of annual House Price Index (HPI) changes using historical economic indicators.

## Dataset

- Period: 1984–2024
- Original observations: 41
- Modeling observations: 39
- Features: median income, mortgage rate, inflation, historical HPI and historical HPI changes
- Target: annual HPI change (HPI delta)

## Methodology

- Data cleaning and feature engineering
- Exploratory data analysis
- K-Means clustering and PCA
- Classical regression models
- Neural networks using MLPRegressor
- Time-series cross-validation
- Hyperparameter tuning
- Model evaluation and error analysis

## Results

| Model | CV RMSE |
|---|---:|
| Ridge Regression | 13.69 |
| Tuned Ridge | 13.79 |
| Linear Regression | 18.61 |
| SVR | 22.31 |
| Dummy Baseline | 22.49 |
| MLP Regressor | 25.73 |
| Random Forest | 27.04 |
| Gradient Boosting | 27.82 |

The tuned Ridge model achieved a final holdout RMSE of 55.01 and an R² of -1.19.

The results highlight the difficulty of predicting annual housing market changes using a small historical dataset.

## Future Improvements

- Use monthly instead of annual data.
- Include additional housing market indicators.
- Improve time-series modeling and evaluation.
- Evaluate on a genuinely unseen future period.

## Technologies

Python, Pandas, NumPy, Matplotlib, Scikit-learn and Jupyter Notebook.