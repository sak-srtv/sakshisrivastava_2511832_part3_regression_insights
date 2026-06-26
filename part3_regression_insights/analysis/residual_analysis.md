# Residual Analysis

This analysis uses the selected multiple regression model predicting `monthly_sales` with the following independent variables:

- `marketing_spend`
- `footfall`
- `customer_rating`
- `region_North` (East is reference)

- Records used: 312

## Prediction and residual calculation

- `predicted_sales` is the model estimate of sales using the selected predictors.
- `residual` is `actual monthly_sales - predicted_sales`.

## Top 5 largest positive residuals

- `STR-1028` | 2025-04-01 | East | Mall | actual `713611.16` | predicted `589329.26` | residual `124281.90`
- `STR-1075` | 2025-02-01 | West | High Street | actual `763162.45` | predicted `652598.09` | residual `110564.36`
- `STR-1064` | 2025-02-01 | South | Airport | actual `799046.94` | predicted `693086.48` | residual `105960.46`
- `STR-1026` | 2025-04-01 | East | Mall | actual `625514.04` | predicted `523858.00` | residual `101656.04`
- `STR-1027` | 2025-03-01 | West | High Street | actual `795153.84` | predicted `696673.00` | residual `98480.84`

## Top 5 largest negative residuals

- `STR-1009` | 2025-01-01 | North | Residential | actual `641865.03` | predicted `779832.47` | residual `-137967.44`
- `STR-1012` | 2025-01-01 | West | Residential | actual `595467.60` | predicted `721885.30` | residual `-126417.70`
- `STR-1006` | 2025-01-01 | North | Residential | actual `415721.82` | predicted `536771.84` | residual `-121050.02`
- `STR-1017` | 2025-03-01 | West | High Street | actual `685379.08` | predicted `804523.10` | residual `-119144.02`
- `STR-1023` | 2025-02-01 | South | Mall | actual `627171.90` | predicted `745321.60` | residual `-118149.70`

## Business interpretation of residuals

Positive residuals mean the model under-predicted sales for those stores and time periods. In business terms, this suggests these locations may have had stronger-than-expected demand, better-than-average traffic, promotional success, seasonal lift, or other advantages not fully captured by the model. For example, stores in Mall, Airport, and High Street locations appear in the largest positive residuals, which may indicate that these environments generate more sales than the model expected based on the current predictors alone.

Negative residuals mean the model over-predicted sales. This can happen when a store under-performed relative to its expected level because of weaker footfall, lower conversion, service issues, local competition, or other conditions that reduced sales. The largest negative residuals are concentrated around Residential stores, which may suggest that the model is too optimistic for this store type when it relies mainly on broad variables such as marketing spend and footfall.

## Possible under-prediction or over-prediction by store type

The residual pattern suggests the model may be under-predicting some high-visibility or high-traffic store formats such as Mall, Airport, and High Street stores. These stores may benefit from stronger spontaneous demand, more customer exposure, or a different sales pattern than the current model captures.

At the same time, the model may be over-predicting Residential stores, especially where the local customer base is smaller or less responsive to marketing and traffic changes. This does not mean the model is wrong in every case, but it does suggest that store format and local context may matter more than the current variables capture. Adding store-type interactions, location-specific effects, or other operational variables could improve accuracy and reduce these systematic errors.