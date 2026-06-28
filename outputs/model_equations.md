# Model Equations

## Dummy Variable Setup

I used store_type as the categorical variable for dummy coding.

Reference category: **High Street**

Dummy variables created:
- dummy_Airport: value is 1 when the store type is Airport, otherwise 0
- dummy_Mall: value is 1 when the store type is Mall, otherwise 0
- dummy_Residential: value is 1 when the store type is Residential, otherwise 0

This avoids dummy-variable redundancy because High Street is left out of the equation and acts as the baseline.

## Simple Regression Equations

### 1) Footfall model
monthly_sales = 446,410.58 + 35.68 × footfall

### 2) Marketing spend model
monthly_sales = 560,777.34 + 2.13 × marketing_spend

### 3) Average discount model
monthly_sales = 697,835.63 - 138,730.45 × avg_discount_pct

## Multiple Regression Equation

Final model selected:
monthly_sales = 108,823.70 + 28.94 × footfall + 1.16 × marketing_spend + 2,636.17 × staff_count + 3,100.12 × inventory_availability_pct + 22,404.39 × dummy_Airport + 11,427.23 × dummy_Mall - 17,557.64 × dummy_Residential

Interpretation of dummy terms in plain language:
- The dummy_Airport coefficient compares Airport stores against the High Street reference group.
- The dummy_Mall coefficient compares Mall stores against the High Street reference group.
- The dummy_Residential coefficient compares Residential stores against the High Street reference group.

## Final Model Choice

I selected the multiple regression model because it had the highest explanatory power while still staying understandable for business users.
