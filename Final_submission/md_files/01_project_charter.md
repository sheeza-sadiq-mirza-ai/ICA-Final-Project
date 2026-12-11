# Project Charter

## Team and project
- **Team ID:** 101444-4
- **Project title:** Wages, Diesel, and Food Prices: Real Food Purchasing Power Across Five Pakistani Cities (2020–2025)
- **Team members:** Sheeza Sadiq Mirza (36081, Group Lead & Data Lead); Nameera (36155, Analysis Lead); Khizra Ahmed (35982, Story Lead); Sheraz Ali Khan (36083, Story Lead)
- **Course:** Introduction to Computer Applications
- **Status:** Draft report completed; all data are real, official PBS monthly retail survey data standardized by WFP (via HDX).

## Problem and research question
Urban daily-wage workers in Pakistan buy almost all of their food from retail markets, so when food prices rise faster than cash wages their real living standards fall immediately. Nominal rupee prices hide this impact, so we express food costs as **real purchasing power**: the kilograms of wheat flour and liters of milk that one daily unskilled wage can buy. Because food supply chains depend on road transport, we also examine how closely diesel prices move alongside food prices. Our primary question is:

> How have retail food prices and real food purchasing power diverged across Karachi, Lahore, Multan, Peshawar, and Quetta from 2020 to 2025, and how strongly do diesel price surges correlate with retail food inflation?

**Sub-questions**
1. **Real purchasing power erosion:** How many kg of wheat flour and liters of milk could a daily unskilled wage buy in 2020 versus 2025 in each city?
2. **Staples vs. Proteins & Dairy:** Which group saw steeper retail price growth between 2020 and 2025: Staples (Wheat flour, Rice (basmati, broken), Rice (coarse)) or Proteins & Dairy (Poultry, Eggs, Milk)?
3. **Fuel pass-through association:** How strongly do monthly retail diesel prices correlate with retail food prices across the five cities from 2020 to 2025?

## Objectives
1. Load and inspect the raw WFP/PBS food-price CSV (14,430 rows) with pandas, checking data types, missing values, duplicates, and plausible ranges.
2. Filter to six complete years (2020–2025), then separate and merge daily unskilled wages and diesel prices with the 13 retail food items.
3. Engineer three standardized metrics: daily wage share (`%_food/wage`), real purchasing power (`purchasing_power_units`), and cumulative % change (2020 vs. 2025).
4. Summarize and compare purchasing power by city, and price growth by food category.
5. Quantify co-movement between diesel and seven key food items using Pearson correlation and a scatter plot with a linear trendline.
6. Create clear, labeled charts and explain what each one shows.
7. Translate the findings into prescriptive recommendations (What, Who, Where, How we will know) with an illustrative target.
8. State limitations and avoid causal claims or generalization beyond the five cities studied.

## Scope
**Included:** Five urban markets (Karachi, Lahore, Multan, Peshawar, Quetta); January 2020 – December 2025 (72 months); 13 retail food commodities; 4,678 cleaned observations; descriptive, diagnostic, and prescriptive analytics; a scatter plot with a linear trendline.  
**Excluded:** a formal train/test forecasting model or regression-based prediction (retail food prices are shaped by unmodeled shocks such as wheat support prices, subsidies, trade bans, floods, and PKR/USD volatility), causal claims, rural and small-town areas, non-food living costs (rent, utilities, healthcare), and USD-based analysis (all values kept in PKR).

## Deliverables
- Reproducible Jupyter notebook (`ICA_Team_project_Sheeza Sadiq Mirza, Nameera, Khizra Ahmed, Sheraz Ali Khan.ipynb`)
- Cleaned datasets (`Cleaned_data_pre_purchasing_power.csv`, `Purchasing_power.csv`)
- Filled project documentation (data dictionary, source notes, and quality log)
- Final report and poster
- Generative AI use and verification disclosure

## Team responsibilities
| Role | Responsibility | Owner |
|---|---|---|
| Group Lead | Project coordination, milestone tracking, and final verification | Sheeza Sadiq Mirza |
| Data Lead | Raw data ingestion, quality auditing, cleaning, and merging | Sheeza Sadiq Mirza |
| Analysis Lead | Feature engineering, statistical aggregation, correlation analysis, and visualization | Nameera |
| Story Lead (Documentation & Presentation) | Report narrative, poster design, prescriptive recommendations, and documentation | Khizra Ahmed & Sheraz Ali Khan |

All members review the final claims and code.

## Milestones
| Week | Milestone | Completion evidence |
|---|---|---|
| 1 | Question, scope, and data plan | Charter approved by team |
| 2 | Data loaded and checked | Data-quality log completed; `Cleaned_data_pre_purchasing_power.csv` produced |
| 3 | Descriptive analysis | `Purchasing_power.csv` built; city and category summary tables |
| 4 | Visualizations and interpretation | Labeled charts (purchasing power, price growth, diesel correlation, trendline) |
| 5 | Draft findings and limitations | Peer-reviewed report draft |
| 6 | Final report and poster | Submitted files and Q&A |

## Success criteria
- All displayed values can be traced to the supplied CSV files and the notebook analysis.
- Charts have titles, units, and readable labels, each with a one-line takeaway.
- Findings distinguish observations from interpretations, using non-causal language ("correlates with", "co-moves with").
- Limitations are explicit; no causal claims or claims beyond the five cities studied are made.
- Recommendations follow the What / Who / Where / How-we-will-know structure, and the illustrative target is clearly labeled as not a forecast.
- Each team member can explain at least one part of the work.
