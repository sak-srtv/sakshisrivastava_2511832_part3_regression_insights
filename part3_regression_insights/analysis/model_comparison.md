# Model Comparison

This comparison reviews two simple linear models and one multiple regression model predicting `monthly_sales`.

## Model details

### monthly_sales ~ marketing_spend

- Dependent variable: `monthly_sales`
- Independent variables: `marketing_spend`
- R-squared: `0.1672`
- Adj. R-squared: `0.1646`
- Intercept: `560777.35`
- Key coefficient: `2.12958`
- P-value (key coefficient): `2.48e-14`
- Significant variables: `marketing_spend`
- Business usefulness: Direct sales driver estimation for one variable.
- Limitations: No control for other predictors; omitted-variable risk.

### monthly_sales ~ footfall

- Dependent variable: `monthly_sales`
- Independent variables: `footfall`
- R-squared: `0.7363`
- Adj. R-squared: `0.7355`
- Intercept: `446410.58`
- Key coefficient: `35.67803`
- P-value (key coefficient): `4.75e-94`
- Significant variables: `footfall`
- Business usefulness: Direct sales driver estimation for one variable.
- Limitations: No control for other predictors; omitted-variable risk.

### monthly_sales ~ marketing_spend + footfall + customer_rating + region_North

- Dependent variable: `monthly_sales`
- Independent variables: `marketing_spend, footfall, customer_rating, region_North`
- R-squared: `0.7833`
- Adj. R-squared: `0.7805`
- Intercept: `360270.76`
- Key coefficient: `1.14798`
- P-value (key coefficient): `8.763e-15`
- Significant variables: `marketing_spend, footfall`
- Business usefulness: Controls for major drivers and regional effects.
- Limitations: May still omit other sales drivers and has weak region/ratings terms.

## Comparison

- The simple `footfall` model has highest explanatory power among the simple models with R-squared = `0.7363`.
- The simple `marketing_spend` model has lower explanatory power (R-squared = `0.1672`) and captures only direct spend-sales linkage.
- The multiple model has the highest R-squared of `0.7833` and provides more context by controlling for traffic, satisfaction, and region.
- Significant variables in the multiple model indicate the strongest predictors of sales after adjustment for others; weak variables should be treated cautiously.
- The multiple model is more useful for decision-making because it separates the contribution of marketing, footfall, customer rating, and region.
- All models are limited by omitted variables, possible measurement error, and the short four-month time frame.
- None of the models captures longer-term seasonality, store-specific fixed effects, or operational costs that affect profitability.
