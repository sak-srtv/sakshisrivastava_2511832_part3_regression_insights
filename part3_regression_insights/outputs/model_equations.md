# Model Equations and Final Model Selection

## Simple regression equations

### Model 1: marketing_spend only
`monthly_sales = 560777.35 + 2.12958 * marketing_spend`

### Model 2: footfall only
`monthly_sales = 446410.58 + 35.67803 * footfall`

These equations estimate monthly sales using a single business driver. The intercept is the baseline sales level when the predictor is zero, and the slope shows how much sales change when the predictor increases by one unit.

## Multiple regression equation

The selected multiple regression model is:

`monthly_sales = 360270.76 + 1.14798 * marketing_spend + 33.67240 * footfall + 9052.12551 * customer_rating + 1368.55662 * region_North`

In this model, the effect of each variable is measured while holding the others constant, which gives a more complete picture of what moves sales.

## Explanation of each coefficient

- `360270.76` (intercept): This is the baseline monthly sales estimate for a store in the reference region East when marketing spend, footfall, and customer rating are all zero. In business terms, it is the starting sales level before the current marketing, traffic, and customer experience are accounted for.
- `1.14798 * marketing_spend`: For every additional dollar spent on marketing, monthly sales are estimated to increase by about $1.15, holding footfall, customer rating, and region constant. This shows marketing investment has a positive incremental effect on sales.
- `33.67240 * footfall`: Each additional customer visit is associated with about $33.67 more in monthly sales, after controlling for marketing spend, customer rating, and region. This highlights the strong revenue value of foot traffic.
- `9052.12551 * customer_rating`: Each one-point increase in customer rating is associated with roughly $9,052 additional monthly sales, holding the other factors fixed. A better customer experience appears to support higher revenue.
- `1368.55662 * region_North`: North stores are estimated to generate about $1,369 more in monthly sales than East stores, after controlling for marketing spend, footfall, and customer rating.

## Explanation of dummy variables

The model includes one dummy variable for regional segmentation:

- `region_North`: equals 1 when the store is in the North region, and 0 otherwise.

A dummy variable turns a category into a numeric signal. In this case, `region_North` captures whether a store is in the North and measures how that regional difference impacts sales relative to the baseline.

## Reference category used

- Reference region: `East`

Because dummy encoding drops one category, the East region is the baseline. The intercept represents the expected sales for East-region stores when all numeric predictors are zero. Other region effects, like `region_North`, are interpreted relative to that East baseline.

## Final model selected

The final model selected for reporting is the multiple regression model with:

- `marketing_spend`
- `footfall`
- `customer_rating`
- `region_North`

This model balances customer traffic, marketing investment, customer satisfaction, and regional differences to explain monthly sales.

## Reason for selecting the final model

The multiple regression model was selected because it uses the most relevant business drivers together: marketing investment, store traffic, and customer satisfaction. It explains more of the sales variation than any simple one-variable model, while still remaining interpretable for business decision making.

The selected model also provides a practical formula managers can use to forecast sales and compare performance across East and North stores, making it useful for planning marketing and operational priorities.
