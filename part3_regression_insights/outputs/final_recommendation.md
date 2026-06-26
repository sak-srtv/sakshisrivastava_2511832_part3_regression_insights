# Final Recommendation

## 1. Which factors appear most strongly associated with monthly sales?

The regression results show that `footfall` is the strongest and most consistent factor associated with monthly sales. The simple model for footfall had a very high R-squared value (`0.7363`), and the coefficient was strongly positive (`35.67803`), meaning each additional customer visit was associated with about $33.68 more in monthly sales.

The multiple regression model also supports `footfall` as a key sales driver: it remains positive and meaningful when combined with other predictors. `marketing_spend` is also positively associated with sales, though it explains less variance by itself than footfall.

## 2. Which variables should leadership focus on?

Leadership should prioritize actions that increase store traffic and customer visits, since footfall is most strongly linked to sales volume. At the same time, maintaining or improving marketing spend is important because the multiple regression model indicates every additional dollar of marketing investment contributes positively to sales.

Customer experience, reflected by `customer_rating`, is another area to watch. The multiple regression coefficient is positive (`9052.13`), suggesting higher customer ratings are associated with higher sales. Even though this variable is not the strongest driver, it supports the business case for improving service quality.

## 3. Which variables should not be over-interpreted?

The dummy variable `region_North` should not be over-interpreted. In the multiple regression model, it has a small positive coefficient (`1368.56`) and a weak statistical signal, so the evidence is not strong enough to conclude that North region performance is inherently better than the East baseline.

Similarly, `customer_rating` is useful as a directional signal, but its statistical strength is weaker than footfall and marketing spend. Leadership should treat improvements in customer rating as a supportive factor rather than the primary lever for sales growth.

## 4. What business action would you recommend?

Recommended action:

- Invest in tactics that drive customer traffic into stores, such as local promotions, event activations, and partnerships that increase footfall.
- Keep marketing spend aligned with sales goals, since the analysis indicates marketing investment tends to pay off in higher monthly sales.
- Monitor and improve the customer experience, but focus operational energy first on traffic-driving activities.
- Use the regression model as a planning tool: forecast how changes in marketing spend, footfall, and customer satisfaction may affect monthly sales.

## 5. What risks or limitations should leadership keep in mind?

Leadership should keep in mind the following risks and limitations:

- Regression measures association, not causation. The positive relationships do not prove that increasing spend or footfall will definitely cause sales to rise.
- The dataset may omit other important drivers, such as price changes, promotions, inventory availability, or competitive factors.
- The model is based on historical data. Future changes in the market, store operations, or customer behavior may weaken these relationships.
- The intercept value and some coefficients reflect a mathematical baseline and are not always realistic in isolation.

## 6. Why does regression show association but not automatically prove causation?

Regression shows how variables move together in the data, but it does not prove one variable causes the other. In this analysis, higher footfall and marketing spend are associated with higher sales, but there may be other underlying reasons:

- Successful stores may both attract more customers and invest more in marketing.
- External factors could drive both footfall and sales at the same time.
- The model does not control for every possible influence.

Because of those possibilities, the regression evidence should inform business strategy, but leadership should also validate changes through controlled tests, experiments, or additional analysis before assuming a direct cause-and-effect relationship.