# Model Comparison

| Model name | Variables used | R-squared | Significant variables | Business usefulness | Limitations |
| --- | --- | ---: | --- | --- | --- |
| Simple Model 1 - Footfall | monthly_sales vs footfall | 0.736 | footfall | Very strong single-driver model for traffic driven sales planning. | Only explains traffic, so it ignores spend, staffing, and store format. |
| Simple Model 2 - Marketing Spend | monthly_sales vs marketing_spend | 0.167 | marketing_spend | Useful for checking whether marketing is connected to sales uplift. | Moderate fit only; spend alone does not explain store traffic or format. |
| Simple Model 3 - Avg Discount | monthly_sales vs avg_discount_pct | 0.008 | none at 5% level | Low value for decision-making because the relationship is weak. | Does not explain most of the monthly sales variation. |
| Multiple Model - Traffic, Spend, Staffing, Inventory, Store Type | monthly_sales vs footfall, marketing_spend, staff_count, inventory_availability_pct, store_type dummies | 0.822 | footfall, marketing_spend, staff_count, inventory_availability_pct, Airport, Residential | Best overall decision model because it balances fit and interpretability. | Still observational, so it shows association and not clean causation. |
