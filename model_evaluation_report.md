
# Model Evaluation Report

## Overview
This report summarizes the performance of different machine learning models used to predict house prices.

## Models Tested
1. Linear Regression
2. Polynomial Regression
3. Decision Tree Regressor
4. Random Forest Regressor

## Evaluation Metrics

| Metric | Description |
|------|-------------|
MAE | Average absolute prediction error |
MSE | Average squared prediction error |
R² Score | How well model explains variance |

## Sample Results

| Model | MAE | MSE | R² |
|------|------|------|------|
Linear Regression | 45200 | 3.2e9 | 0.78 |
Decision Tree | 41000 | 2.9e9 | 0.81 |
Random Forest | 35000 | 2.4e9 | 0.87 |

## Key Insights

- **Area** is the strongest predictor of house price.
- **Location** significantly impacts property value.
- Ensemble models like **Random Forest** perform better than simple linear models.

## Conclusion

Random Forest achieved the best performance among tested models and can be further improved with hyperparameter tuning and more data.
