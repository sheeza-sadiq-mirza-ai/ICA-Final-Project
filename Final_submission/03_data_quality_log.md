# Data Quality Log

## Files inspected
- `wfp_food_prices_pak.csv` — raw file, 14,430 rows and 16 columns (2004-01-15 to 2026-10-15)
- `Cleaned_data_pre_purchasing_power.csv` — filtered to 2020–2025, 5,758 rows and 17 columns
- `Purchasing_power.csv` — final analytical file, 4,678 rows and 9 columns

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect `.shape` at each stage | 14,430 × 16 → 5,758 × 17 → 4,678 × 9 | Recorded |
| Missing values (raw) | `.isna().sum()` | 0 in every column | No imputation needed |
| Duplicate records (raw) | `.duplicated().sum()` | 0 duplicate rows | No rows removed |
| Data types | `.info()`; parse `date` with `pd.to_datetime()` and extract `year` | Dates parsed; prices and wages numeric; market and commodity text | Accepted |
| Coverage of key fields | Count unique commodities, cities, and date range | 18 commodities, 5 cities, 2004-01-15 to 2026-10-15 | Recorded |
| Price type and flag | Confirm `pricetype` and `priceflag` values | All rows are Retail and actual (observed, not estimated) | Accepted |
| Temporal filter | Keep 2020–2025 only | 5,758 rows kept; 6 complete 12-month years (72 months); partial 2026 and incomplete early years excluded | Filtered |
| Commodities with no data | Count observations per commodity after the filter | Salt and Lentils (gram) have 0 observations in 2020–2025 | Excluded; 16 active commodities remain |
| Benchmark separation | Split Wage, Fuel (diesel), and Fuel (petrol-gasoline) from food items | 1,080 benchmark rows across 360 city-months; 5,758 − 1,080 = 4,678 food rows | Accepted |
| Merge integrity | Left joins (`how='left'`) on `['date', 'market']` | Every food row has its own `wage_price` and `diesel_price`; 0 nulls across all 9 columns | Accepted |
| Currency consistency | Check for non-PKR fields | `petrol_price` and `usdprice` dropped | All values kept in PKR |
| Plausible ranges | Prices, wages, and diesel must be positive; shares and units must be consistent with the formulas | `food_price` 35.25–702.00 PKR; `wage_price` 632–1,547 PKR/day; `diesel_price` 80.46–321.23 PKR/L; `%_food/wage` 4.20–86.03%; `purchasing_power_units` 1.16–23.82 | Accepted |
| Units | Confirm unit per commodity | 10 items per KG, 2 per L (Milk, Oil (cooking)), 1 per Dozen (Eggs); stated in the data dictionary | Recorded |
| City-month aggregation | Group by `['date', 'market', 'diesel_price']` | 360 rows × 4 columns (5 cities × 72 months) | Accepted |
| Personal information | Review fields for PII | Aggregated market-level prices only; no PII | Accepted |

## Cleaning decisions
- No missing values or duplicate rows were found, so no imputation or deduplication was needed.
- Rows outside 2020–2025 were filtered out (14,430 → 5,758 rows).
- Salt and Lentils (gram) were excluded because they had no observations in the analysis window.
- Wage, diesel (fuel), and petrol benchmark rows were separated from the food rows and merged back as columns; petrol and USD prices were dropped (5,758 → 4,678 rows).
- No individual price values were changed, imputed, or removed.

## Remaining concerns
- Coverage is limited to five urban cities, so rural areas, smaller towns, and non-food living costs are not represented.
- `avg_food` (n = 360) is an unweighted average of 13 food items across mixed units (KG, L, Dozen), not a consumption-weighted basket.
- Salt and Lentils (gram) are missing for 2020–2025, so they cannot be analyzed.
- All values are in PKR; exchange-rate changes are treated only as outside context.
- Strong correlations between diesel and food prices show co-movement, not causation.
