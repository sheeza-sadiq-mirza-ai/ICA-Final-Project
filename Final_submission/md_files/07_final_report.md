# Final Report: Wages, Diesel, and Food Prices: Real Food Purchasing Power Across Five Pakistani Cities (2020–2025)

**Team:** 101444-4  
**Course:** Introduction to Computer Applications  
**Dataset:** Official monthly retail food prices from the Pakistan Bureau of Statistics (PBS), standardized by the UN World Food Programme (WFP) and published on the Humanitarian Data Exchange (HDX)  
**Status:** Final report; results describe five urban cities from 2020 to 2025 and show association, not causation.

## Executive summary
Between January 2020 and December 2025, urban households in five Pakistani cities faced steep increases in everyday food prices. Using 4,678 cleaned monthly observations of 13 retail food items, we measured real food purchasing power: the kilograms of wheat flour and liters of milk that a daily unskilled wage can buy. Purchasing power fell in every city. On average across the five cities, a daily wage bought 14.94 kg of wheat flour in 2025 compared with 17.32 kg in 2020, and 6.44 L of milk compared with 8.55 L. Multan was hit hardest (−32.2% for milk, −24.1% for wheat flour), and Peshawar had the lowest milk affordability in 2025 (4.88 L/day). Retail prices of Proteins & Dairy (+120.3% average) and Staples (+119.1% average) more than doubled. Monthly diesel prices correlated strongly with all seven tested food items (r = 0.736 to 0.933). These patterns show co-movement, not causation, and cover only the five cities studied.

## Research question
How have retail food prices and real food purchasing power diverged across Karachi, Lahore, Multan, Peshawar, and Quetta from 2020 to 2025, and how strongly do diesel price surges correlate with retail food inflation?

1. **Sub-question 1:** How many kg of wheat flour and liters of milk could a daily unskilled wage buy in 2020 versus 2025 in each city?
2. **Sub-question 2:** Which food category had steeper price growth between 2020 and 2025: Staples (Wheat flour, Rice (basmati, broken), Rice (coarse)) or Proteins & Dairy (Poultry, Eggs, Milk)?
3. **Sub-question 3:** How strongly do monthly retail diesel prices correlate with retail food prices across the five cities?

## Data and method
**Data.** The raw file `wfp_food_prices_pak.csv` has 14,430 rows (2004–2026). Every observation is an actual, retail price, and the file contains no personally identifiable information. We filtered it to 2020–2025 (5,758 rows, 72 months) and merged daily unskilled wages and diesel prices with 13 food items, producing `Purchasing_power.csv` (4,678 rows × 9 columns, 0 nulls). Salt and Lentils (gram) had no observations in this window and were excluded.

**Method.** We checked dimensions, missing values, duplicates, data types, and value ranges in Python (pandas, numpy). We then engineered three metrics:
1. **Daily wage share:** `%_food/wage` = (`food_price` / `wage_price`) × 100
2. **Real purchasing power:** `purchasing_power_units` = `wage_price` / `food_price`
3. **Cumulative % change (2020 vs. 2025):** (Mean₂₀₂₅ − Mean₂₀₂₀) / Mean₂₀₂₀ × 100

Our analysis uses descriptive and diagnostic methods (pivot tables, grouped bar charts, line charts, and Pearson correlation), followed by prescriptive recommendations. We also plotted a scatter plot with a linear trendline of unweighted city-month average food prices (n = 360) against diesel prices. We did not build a forecasting model, because retail food prices in Pakistan are heavily affected by unmodeled shocks such as wheat support-price revisions, subsidies, trade bans, monsoon floods, and PKR/USD volatility.

## Findings

### 1. Real purchasing power fell in every city
| Commodity | City | 2020 Mean (Units/Day) | 2025 Mean (Units/Day) | % Change |
|---|---|---|---|---|
| **Milk (L/day)** | Karachi | 8.95 | 6.61 | −26.1% |
| | Lahore | 10.59 | 8.17 | −22.9% |
| | Multan | 7.82 | 5.30 | −32.2% |
| | Peshawar | 6.44 | 4.88 | −24.2% |
| | Quetta | 8.96 | 7.24 | −19.2% |
| | **5-City Average** | **8.55** | **6.44** | — |
| **Wheat flour (kg/day)** | Karachi | 16.81 | 15.39 | −8.4% |
| | Lahore | 21.26 | 19.05 | −10.4% |
| | Multan | 16.29 | 12.37 | −24.1% |
| | Peshawar | 14.28 | 12.63 | −11.6% |
| | Quetta | 17.96 | 15.27 | −15.0% |
| | **5-City Average** | **17.32** | **14.94** | — |

- Milk affordability fell more sharply than wheat flour affordability in every city.
- **Wheat flour:** Affordability dropped sharply in every city during the 2023 inflation peak and partly recovered by 2025, but no city returned to its 2020 level. Lahore remained highest in absolute terms (19.05 kg/day).
- **Milk:** Affordability declined steadily over the six years with no broad recovery after 2023, except in Quetta, which dipped in 2023 and then rebounded past Karachi by 2025. Peshawar and Multan ended with the lowest affordability.

*See Charts 1A–2B in `ICA_Team_project_Sheeza Sadiq Mirza, Nameera, Khizra Ahmed, Sheraz Ali Khan.ipynb` and the final PDF report: wheat flour and milk purchasing power, 2020 vs. 2025 (grouped bars) and 2020–2025 trends (lines).*

### 2. Staples and Proteins & Dairy rose at nearly the same pace
| Food Category | Commodity | 2020 Mean (PKR) | 2025 Mean (PKR) | % Price Increase |
|---|---|---|---|---|
| **Proteins & Dairy** | Poultry (KG) | 182.39 | 419.56 | +130.0% |
| | Eggs (Dozen) | 131.68 | 300.57 | +128.3% |
| | Milk (L) | 102.76 | 208.25 | +102.7% |
| | *Group Average* | — | — | **+120.3%** |
| **Staples (Carbs)** | Rice (basmati, broken) (KG) | 92.13 | 231.68 | +151.5% |
| | Rice (coarse) (KG) | 69.77 | 157.60 | +125.9% |
| | Wheat flour (KG) | 50.75 | 91.30 | +79.9% |
| | *Group Average* | — | — | **+119.1%** |

- Within Staples, both rice varieties rose by +125.9% to +151.5%, while wheat flour rose by +79.9%, likely cushioned by domestic wheat and flour price controls.
- Proteins & Dairy cost much more per unit in rupees (208.25 to 419.56 PKR in 2025 versus 91.30 PKR for wheat flour). When both groups double in price, low-income families are more likely to cut back on milk, eggs, and poultry first.

*See Chart 3 in `ICA_Team_project_Sheeza Sadiq Mirza, Nameera, Khizra Ahmed, Sheraz Ali Khan.ipynb` and the final PDF report: retail price growth, Staples vs. Proteins & Dairy.*

### 3. Diesel prices correlate strongly with food prices
| Food Commodity | Correlation with Diesel Price (r) |
|---|---|
| **Oil (cooking)** | 0.933 |
| **Eggs** | 0.874 |
| **Rice (basmati, broken)** | 0.872 |
| **Milk** | 0.849 |
| **Poultry** | 0.831 |
| **Wheat flour** | 0.807 |
| **Sugar** | 0.736 |

Across all 360 city-months (5 cities × 72 months), the scatter plot shows higher diesel prices (80.46 to 321.23 PKR/L) co-occurring with higher average retail food prices, with observations clustering in a lower-diesel band (about 80–150 PKR/L) and a higher-diesel band (about 225–321 PKR/L).

*See Charts 4–5 in `ICA_Team_project_Sheeza Sadiq Mirza, Nameera, Khizra Ahmed, Sheraz Ali Khan.ipynb` and the final PDF report: diesel correlation ranking and average food price vs. diesel price with trendline.*

## Interpretation
Measuring food in purchasing power rather than rupees shows the human impact of inflation: a day's unskilled wage buys less wheat flour and much less milk than it did in 2020. Milk and other protein and dairy items fell furthest out of reach, and Multan and Peshawar were hit hardest. Strong correlations between diesel and food prices are consistent with food supply chains that rely on road transport, diesel-powered machinery, and backup mill generators. However, correlation does not prove causation. Policy changes, subsidies, weather, and exchange rates could also matter, but they were not measured in this analysis.

## Recommendations and illustrative target
**Action 1: Periodic food-basket indexing of urban minimum wages**
- **What:** Review and adjust statutory daily unskilled minimum wages on a regular schedule linked to a local essential food basket (wheat flour, milk, and cooking oil), instead of irregular one-off increases.
- **Who:** Provincial Labour Departments and Minimum Wage Boards.
- **Where:** First in Multan (−32.2% milk, −24.1% wheat flour) and Peshawar (lowest 2025 milk affordability at 4.88 L/day).
- **How we will know:** Track monthly `purchasing_power_units` (`wage_price` / `food_price`) using PBS monthly price bulletins.

**Action 2: Targeted dairy and protein support alongside flour subsidies**
- **What:** Pair wheat flour subsidies with targeted cash transfers or nutrition vouchers for milk, eggs, and poultry, since Proteins & Dairy rose +120.3% on average and cost more per unit.
- **Who:** Federal and Provincial Social Protection agencies (such as BISP) and Provincial Food Departments.
- **Where:** Low-income urban daily-wage households in all five cities, prioritizing Multan, Peshawar, and Karachi (−26.1% milk).
- **How we will know:** Monitor monthly `%_food/wage` shares for milk and eggs alongside household nutrition indicators.

**Illustrative target (not a forecast).** Provincial authorities could aim to bring daily-wage purchasing power in Multan and Peshawar back toward their 2020 baselines over 24 months:
- **Multan:** Milk from 5.30 L/day toward 7.82 L/day; wheat flour from 12.37 kg/day toward 16.29 kg/day.
- **Peshawar:** Milk from 4.88 L/day toward 6.44 L/day; wheat flour from 12.63 kg/day toward 14.28 kg/day.

## Limitations
1. **Five urban cities only:** Rural areas, smaller towns, and non-food costs such as rent, utilities, and healthcare are not covered.
2. **No causal claims:** Correlations and the linear trendline show co-movement between diesel and food prices, not causation.
3. **Unweighted basket in the scatter plot:** `avg_food` (n = 360) averages 13 food items equally across mixed units (KG, L, Dozen), not by household consumption.
4. **Excluded items:** Salt and Lentils (gram) had no observations in 2020–2025.
5. **Local currency only:** `usdprice` was dropped, so all calculations are in PKR and exchange-rate changes are only outside context.

## Conclusion
From 2020 to 2025, urban daily-wage workers in Karachi, Lahore, Multan, Peshawar, and Quetta lost real food purchasing power for both wheat flour and milk. Staples (+119.1% average) and Proteins & Dairy (+120.3% average) more than doubled in price, with Multan seeing the sharpest drop and Peshawar ending 2025 with the lowest milk affordability. Diesel prices moved closely with food prices (r = 0.736 to 0.933). Tracking real purchasing power, rather than nominal wages or prices alone, shows policymakers where low-income urban households need the most support.

## Team contribution statement
- **Sheeza Sadiq Mirza (368081):** group lead and data lead — project coordination, milestone tracking, final verification, data ingestion, quality auditing, cleaning, and merging
- **Nameera (36155):** analysis lead — feature engineering, statistical aggregation, correlation analysis, and visualization
- **Khizra Ahmed (35982):** story lead — report narrative, poster design, prescriptive recommendations, and documentation
- **Sheraz Ali Khan (36083):** story lead — report narrative, poster design, prescriptive recommendations, and documentation

All members reviewed the final report and can explain the analysis. Generative AI use is disclosed in `05_genai_use_log.md`.
