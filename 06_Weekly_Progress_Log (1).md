# Weekly Progress Log

## Meeting record
- **Team:** [Insert Team ID]
- **Week:** [Insert week number]
- **Meeting date:** [Insert date]
- **Attendees:** Sheeza, Nameera, Khizra, Sheraz
- **Duration:** [Insert minutes]

### Completed since last meeting
- Confirmed the research question, three sub-questions, and scope (five cities, 2020–2025).
- Loaded `wfp_food_prices_pak.csv`, checked dimensions and data types, and found 0 missing values and 0 duplicates.
- Filtered to 2020–2025 and merged wages and diesel prices with the 13 food items into `Purchasing_power.csv` (4,678 rows, 0 nulls).
- Engineered `%_food/wage` and `purchasing_power_units` and produced the first city-level summary tables.

### Decisions
- Keep the project descriptive and diagnostic; do not build a forecasting model.
- Use purchasing power (wage / price) in kg and liters as the main measure instead of nominal prices alone.
- Use non-causal wording ("correlates with", "co-moves with") in all charts and report text.
- Keep all values in PKR and drop `petrol_price` and `usdprice`.

### Tasks
| Task | Owner | Due | Status |
|---|---|---|---|
| Verify cleaning steps and merged dataset | Sheeza | [Insert date] | [Status] |
| Produce purchasing-power and correlation charts | Nameera | [Insert date] | [Status] |
| Draft report narrative and limitations section | Khizra | [Insert date] | [Status] |
| Draft recommendations and poster | Sheraz | [Insert date] | [Status] |
| Check milestone completeness | Sheeza | [Insert date] | [Status] |

### Blockers / help needed
[Insert blockers, or "No blocker."]

### Next meeting
[Insert date]
