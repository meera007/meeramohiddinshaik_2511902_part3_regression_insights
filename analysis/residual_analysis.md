# Residual Analysis

The residual analysis uses the final multiple regression model. Residual = actual sales - predicted sales.

## Largest Positive Residuals

| store_id | month | store_type | region | actual_sales | predicted_sales | residual |
| --- | --- | --- | --- | --- | --- | --- |
| STR-1030 | 2025-02 | Residential | West | 820,519.04 | 712,863.12 | 107,655.92 |
| STR-1073 | 2025-03 | Residential | East | 813,316.71 | 710,743.06 | 102,573.65 |
| STR-1028 | 2025-04 | Mall | East | 713,611.16 | 615,096.53 | 98,514.63 |
| STR-1032 | 2025-01 | High Street | South | 914,544.17 | 820,285.03 | 94,259.14 |
| STR-1026 | 2025-04 | Mall | East | 625,514.04 | 531,605.80 | 93,908.24 |

## Largest Negative Residuals

| store_id | month | store_type | region | actual_sales | predicted_sales | residual |
| --- | --- | --- | --- | --- | --- | --- |
| STR-1017 | 2025-03 | High Street | West | 685,379.08 | 839,367.38 | -153,988.30 |
| STR-1012 | 2025-01 | Residential | West | 595,467.60 | 719,855.23 | -124,387.63 |
| STR-1023 | 2025-02 | Mall | South | 627,171.90 | 742,440.87 | -115,268.97 |
| STR-1007 | 2025-02 | Mall | West | 800,451.94 | 904,299.21 | -103,847.27 |
| STR-1001 | 2025-04 | Residential | East | 658,920.30 | 760,358.83 | -101,438.53 |

## Residuals by Store Type

| store_type | mean_residual | median_residual | count |
| --- | --- | --- | --- |
| Airport | 0.00 | -4437.64 | 28 |
| High Street | 0.00 | 273.58 | 116 |
| Mall | 0.00 | 1845.81 | 76 |
| Residential | 0.00 | 3249.12 | 100 |

## Residuals by Region

| region | mean_residual | median_residual | count |
| --- | --- | --- | --- |
| East | -10747.36 | -11229.17 | 104 |
| North | -3265.01 | -6108.65 | 64 |
| West | 7915.64 | 10452.48 | 92 |
| South | 9974.11 | 5833.14 | 60 |

The model tends to under-predict some Residential and Mall stores and over-predict some Airport stores. Regionally, East is more often over-predicted while West and South lean toward under-prediction.
