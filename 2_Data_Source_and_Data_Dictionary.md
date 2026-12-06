# Data Source and Data Dictionary

## Dataset provenance
- **Raw file:** `wfp_food_prices_pak.csv` (14,430 rows × 16 columns; 2004-01-15 to 2026-10-15)
- **Analysis files:** `Cleaned_data_pre_purchasing_power.csv` (5,758 rows × 17 columns) and `Purchasing_power.csv` (4,678 rows × 9 columns, 0 nulls)
- **Creator:** Official monthly retail market observations collected by the Pakistan Bureau of Statistics (PBS), compiled and standardized by the UN World Food Programme (WFP)
- **Publisher:** Humanitarian Data Exchange (HDX)
- **Collection frequency:** Monthly retail surveys; analysis window January 2020 – December 2025 (72 months)
- **Access date:** November 2026
- **Source URL:** [https://data.humdata.org/dataset/wfp-food-prices-for-pakistan/resource/8cf7a8a2-58a1-4c3f-bafe-f38af68d971b]
- **License/permission:** Publicly available on HDX. [Insert the license stated on the HDX dataset page]
- **Important:** Every observation has `priceflag = actual` (observed market prices, not statistical estimates) and `pricetype = Retail` (end-consumer shop prices paid by households). The data are real and official; they cover five urban markets only: Karachi, Lahore, Multan, Peshawar, and Quetta.

## Data dictionary
Final analytical dataset: `Purchasing_power.csv` (4,678 rows, 0 nulls).

| Field | Meaning | Type | Unit / allowed values |
|---|---|---|---|
| `year` | Calendar year extracted from date | Integer | 2020–2025 |
| `date` | Monthly PBS survey observation date | Date | 2020-01-15 to 2025-12-15 (72 months) |
| `market` | Urban market city | Text | Karachi, Lahore, Multan, Peshawar, Quetta |
| `commodity` | Retail food item name | Text | 13 active food commodities (see below) |
| `food_price` | Monthly retail price of the food item | Float | PKR per unit; 35.25 to 702.00 (mean: 241.18) |
| `wage_price` | Daily unskilled non-agricultural cash wage | Float | PKR/day; 632.00 to 1,547.00 (mean: 1,089.26) |
| `diesel_price` | Monthly retail High-Speed Diesel price | Float | PKR/L; 80.46 to 321.23 (mean: 208.07) |
| `%_food/wage` | Share of a daily wage needed to buy 1 unit | Float | %; 4.20 to 86.03 (mean: 22.31) |
| `purchasing_power_units` | Physical units affordable per daily wage | Float | KG / L / Dozen; 1.16 to 23.82 (mean: 6.80) |

**Commodities (13) and units**
- **Per KG (10):** Beans (mash), Ghee (artificial), Lentils (masur), Lentils (moong), Poultry, Rice (basmati, broken), Rice (coarse), Sugar, Wheat, Wheat flour
- **Per L (2):** Milk, Oil (cooking)
- **Per Dozen (1):** Eggs

**Derived fields**
- `%_food/wage` = (`food_price` / `wage_price`) × 100
- `purchasing_power_units` = `wage_price` / `food_price`
- `avg_food` (in memory only, 360 rows × 4 columns): unweighted city-month mean of `food_price` (5 cities × 72 months), used for the scatter plot and trendline

## Data handling
- **Raw audit:** Checked with `.shape`, `.info()`, `.isna().sum()`, and `.duplicated().sum()`; 0 missing values, 0 duplicates, 18 commodities, 5 cities.
- **Temporal filter:** Parsed `date`, extracted `year`, and kept 2020–2025 (6 complete years) to avoid incomplete early-year coverage and partial 2026 data. Salt and Lentils (gram) had 0 observations in this window and were excluded, leaving 16 active commodities.
- **Reshaping and merging:** Separated the non-food benchmarks (Wage (non-qualified labour, non-agricultural), Fuel (diesel), Fuel (petrol-gasoline); 1,080 rows across 360 city-months) from the 13 food items, then left-joined wage and diesel prices onto each food row by `['date', 'market']`.
- **Dropped columns:** `petrol_price` and `usdprice` were dropped so all values stay in local PKR.
- **Privacy:** The file contains aggregated market-level prices only, so it includes no personally identifiable information (PII).
- **Tools:** All steps were run in Python (pandas, numpy) in `draft_final_project_1.5.ipynb`.
