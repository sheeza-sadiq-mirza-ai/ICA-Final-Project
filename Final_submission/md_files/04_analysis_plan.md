# Analysis Plan

## Questions
1. **Purchasing power erosion:** How many kilograms of wheat flour and liters of milk could a daily unskilled wage buy in 2020 versus 2025 in each of Karachi, Lahore, Multan, Peshawar, and Quetta?
2. **Staples vs. Proteins & Dairy:** Which food category had steeper retail price growth between 2020 and 2025: Staples (Wheat flour, Rice (basmati, broken), Rice (coarse)) or Proteins & Dairy (Poultry, Eggs, Milk)?
3. **Fuel association:** How strongly do monthly retail diesel prices correlate with retail food prices (seven items) from 2020 to 2025, and is there a visible association across all city-months?

## Planned steps
1. Load `wfp_food_prices_pak.csv` with pandas and inspect its shape, columns, and data types.
2. Check missing values, duplicates, and the price type and flag (Retail, actual).
3. Parse `date`, extract `year`, and filter to 2020–2025 (72 months); save `Cleaned_data_pre_purchasing_power.csv`.
4. Separate the wage, diesel, and petrol benchmark rows from the 13 food items, left-join wage and diesel onto each food row by `['date', 'market']`, drop `petrol_price` and `usdprice`, and save `Purchasing_power.csv` (4,678 rows, 9 columns).
5. Engineer `%_food/wage`, `purchasing_power_units` (wage / price), and % change between the 2020 and 2025 annual means.
6. Build city-level pivot tables of 2020 vs. 2025 mean purchasing power for wheat flour and milk, with the 5-city average.
7. Make grouped bar charts (2020 vs. 2025) and year-by-year line charts (2020–2025) of purchasing power by city for wheat flour and milk.
8. Build a category pivot of mean price in 2020 and 2025 for the six Staples and Proteins & Dairy items, then calculate % price increase and group averages. Make a grouped bar chart.
9. Calculate Pearson correlation (r) between monthly diesel price and seven food items (Oil (cooking), Eggs, Rice (basmati, broken), Milk, Poultry, Wheat flour, Sugar), and make a ranked bar chart.
10. Aggregate to city-month averages (`avg_food`, n = 360) and make a scatter plot of `avg_food` against diesel price with a linear trendline.
11. Explain what each chart shows and state what it cannot establish.
12. Turn the findings into recommendations (What, Who, Where, How we will know) plus an illustrative target.

## Interpretation rules
- Describe the data as official PBS/WFP retail prices for five urban cities, 2020–2025, every time results are presented.
- Use non-causal language only ("correlates with", "co-moves with", "is strongly associated with"); do not claim that diesel prices cause food price increases.
- Do not build or present a forecasting model; the trendline is descriptive only, because food prices are affected by unmodeled shocks (wheat support prices, subsidies, trade bans, floods, PKR/USD changes).
- Treat `avg_food` as an unweighted basket mixing KG, L, and Dozen units, not a household consumption basket.
- Do not generalize beyond the five urban cities to rural areas, other towns, or Pakistan as a whole.
- Present the illustrative target as a target, not a statistical forecast.
- If a result appears surprising, check the underlying rows before interpreting it.
