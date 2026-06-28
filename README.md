# Part 3 Regression Insights

## Business Problem Summary

The retail leadership team wants to understand what is driving monthly sales across stores. The goal is to use regression analysis to identify which business factors are most strongly associated with monthly sales and turn those results into a practical recommendation.

## Dataset Description

Source file: `data/business_regression_data.xlsx`

The workbook contains two sheets:
- store_performance
- data_dictionary

The main dataset has 320 monthly store records with variables for traffic, marketing, staffing, discounts, inventory availability, competition, customer rating, store type, region, sales, and profit.

## Variables Used

Dependent variable:
- monthly_sales

Potential independent variables:
- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- region
- store_type

Variables treated as identifiers or not used in regression:
- store_id
- month

Variables that needed cleaning or transformation:
- competitor_distance_km and customer_rating had missing values in the raw file
- store_type was converted into dummy variables
- month was standardized in the cleaned sheet for readability

## Regression Approach

I ran simple linear regression models using one predictor at a time and one multiple regression model using several operational drivers and a dummy variable.

The final model uses:
- footfall
- marketing_spend
- staff_count
- inventory_availability_pct
- dummy variables for store_type

## Dummy Variable Approach

store_type was converted into dummy variables.

Reference category used:
- `High Street`

Dummy variables created:
- Airport
- Mall
- Residential

This avoids redundancy because one category must be left out as the baseline.

## Model Comparison Summary

The simple footfall model was the strongest single-variable model. Marketing spend was positive but weaker. Discount rate was not a reliable predictor on its own.

The final multiple regression model had the highest explanatory power and gave the most useful business interpretation.

## Final Model Selected

Final model:
- monthly_sales ~ footfall + marketing_spend + staff_count + inventory_availability_pct + store_type dummies

Why it was selected:
- Highest R-squared among the tested models
- Strong business interpretability
- Mixes traffic, staffing, inventory, marketing, and format effects
- Gives leadership a practical decision tool instead of a single-variable view

## Business Recommendation

Leadership should focus on traffic generation, staffing alignment, and inventory availability first. Marketing still matters, but it is secondary to footfall. Store format also matters: Airport stores outperform the High Street baseline, while Residential stores lag.

## Assumptions and Limitations

- Regression shows association, not causation
- Important variables may be missing from the dataset
- Store-level and region-level effects are only partially captured
- A few residuals are still large, so the model is useful but not perfect

## Screenshots Included

- `screenshots/simple_regression_output.png`
- `screenshots/multiple_regression_output.png`
- `screenshots/residuals_preview.png`
- `screenshots/model_comparison_preview.png`

## Key Files Produced

- `analysis/regression_workbook.xlsx`
- `outputs/regression_summary.xlsx`
- `analysis/model_comparison.md`
- `analysis/residual_analysis.md`
- `outputs/model_equations.md`
- `outputs/final_recommendation.md`
