# Project 2: Predict to Invest (Multiple Linear Regression)

This project builds a Multiple Linear Regression model on the 50 Startups dataset to predict startup profit using R&D Spend, Administration, Marketing Spend, and State.

## Key Result
- Model performance: R2 Score = 0.8987 (strong fit on test data).

## Business Insight
- Profit is largely predictable from spending patterns.
- R&D Spend is the strongest driver of profit, so investment decisions should prioritize startups with efficient and higher R&D allocation.
- State/location effect is relatively smaller compared to core spending strategy.

## Limitation
- Small dataset (50 rows) and linear-model assumptions can miss complex nonlinear relationships and be sensitive to outliers.

## Next Steps
- Collect more startup data and features to improve robustness.
- Evaluate Polynomial Regression, Ridge, and Lasso with cross-validation.
- Compare models using MAE, RMSE, and R2 before deployment.
