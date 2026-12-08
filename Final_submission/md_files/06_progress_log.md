# Progress Log

## Meeting record
- **Team:** 101444-4
- **Week:** 3
- **Meeting date:** December 6, 2026
- **Attendees:** Sheeza, Nameera, Khizra, Sheraz
- **Duration:** 45 minutes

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
| Verify cleaning steps and merged dataset | Sheeza | Dec 2, 2026 | Completed |
| Produce purchasing-power and correlation charts | Nameera | Dec 4, 2026 | Completed |
| Draft report narrative and limitations section | Sheraz | Dec 4, 2026 | Completed |
| Draft recommendations and poster | Khizra | Dec 5, 2026 | Completed |
| Check milestone completeness | Nameera | Dec 7, 2026 | Completed |

### Blockers / help needed
No blockers. All deliverables have been cross-checked against the final CSVs and notebook.

### Next meeting
Final Submission & Presentation (8th December 2026)
