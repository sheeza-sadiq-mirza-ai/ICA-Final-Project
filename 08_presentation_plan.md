# Presentation Plan (5 minutes)

## Slide 1 — Question and scope
**Headline:** Are daily wages keeping up with food prices? Real purchasing power in five Pakistani cities, 2020–2025  
State the research question and the scope: Karachi, Lahore, Multan, Peshawar, and Quetta, January 2020 – December 2025. Say that the data are official PBS/WFP retail prices and that the analysis shows association, not causation.

## Slide 2 — Dataset and quality checks
Show the data flow: 14,430 raw rows, then 5,758 rows after filtering to 2020–2025, then 4,678 clean rows across 13 food items and 72 months. Report 0 missing values, 0 duplicates, and actual retail prices only. Explain that these checks make the data reliable but do not make it representative of rural areas or all of Pakistan.

## Slide 3 — Purchasing power fell everywhere
Show the grouped bar chart of wheat flour and milk purchasing power, 2020 vs. 2025. State the exact values: wheat flour fell from 17.32 to 14.94 kg/day and milk from 8.55 to 6.44 L/day on average. Highlight Multan (−32.2% milk, −24.1% wheat flour) and Peshawar (lowest milk affordability, 4.88 L/day).

## Slide 4 — Prices and diesel
Show Staples vs. Proteins & Dairy price growth (+119.1% vs. +120.3%) and the diesel scatter plot with trendline. State the correlation range (r = 0.736 to 0.933, highest for cooking oil). Explain that diesel and food prices move together but that this does not prove diesel causes food price increases.

## Slide 5 — Recommendations, limits, and learning
Present two actions: index minimum wages to a food basket (starting in Multan and Peshawar) and pair flour subsidies with dairy and protein support. Mention the illustrative target of returning Multan and Peshawar toward their 2020 purchasing power over 24 months (a target, not a forecast). Emphasize the limits: five urban cities only, no causal claims, an unweighted food basket in the scatter plot, and PKR values only. Close with what the team learned about cleaning, merging, summarizing, visualizing, and documenting data.

## Likely questions
**Q: Is this real data?**  
A: Yes. It is official PBS monthly retail price data, standardized by WFP and published on HDX. It covers five urban cities only.

**Q: Can we say diesel prices cause food prices to rise?**  
A: No. Diesel and food prices strongly correlate, but policy, subsidies, weather, and exchange rates were not measured, so we cannot claim causation.

**Q: Why no prediction model?**  
A: Retail food prices in Pakistan are shaped by shocks we did not model, such as wheat support prices, subsidies, trade bans, floods, and PKR/USD changes. Diesel prices alone cannot forecast them, so we kept the analysis descriptive and diagnostic.

**Q: Can we say this is true for all of Pakistan?**  
A: No. The data cover five urban cities, not rural areas, smaller towns, or non-food costs like rent and healthcare.

**Q: Why focus on Multan and Peshawar?**  
A: Multan had the steepest purchasing-power drop (−32.2% milk, −24.1% wheat flour), and Peshawar had the lowest milk affordability in 2025 (4.88 L/day).
