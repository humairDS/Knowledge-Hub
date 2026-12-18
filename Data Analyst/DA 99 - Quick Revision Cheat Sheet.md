---
tags: [data-analyst, cheatsheet, revision]
---
# ⚡ Data Analyst Quick Revision Cheat Sheet

> [!tip] Read this anywhere: on your phone, before an interview, or as a daily refresher.

## Process
**Ask → Prepare → Process → Analyze → Share → Act**
Analytics types: Descriptive (what) · Diagnostic (why) · Predictive (what will) · Prescriptive (what to do)

## Excel Must-Knows
```excel
=XLOOKUP(val, lookup_col, return_col, "Not found")
=INDEX(ret, MATCH(val, look, 0))
=SUMIFS(sum, crit_range1, crit1, crit_range2, crit2)
=COUNTIFS(...)  =AVERAGEIFS(...)
=IF / IFS / IFERROR / AND / OR
=TRIM / PROPER / TEXT / LEFT / MID / TEXTSPLIT
=UNIQUE / FILTER / SORT
=EOMONTH / DATEDIF / NETWORKDAYS
```
Pivot tables · Slicers · Power Query (Unpivot, Merge, Append) · Ctrl+T tables · F4 = $

## SQL Must-Knows
- Execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
- WHERE = rows · HAVING = groups
- LEFT JOIN + `IS NULL` = missing records
- `SUM(CASE WHEN ... THEN x ELSE 0 END)` = pivot
- `ROW_NUMBER() OVER (PARTITION BY g ORDER BY x DESC)` = top N per group
- `LAG(x) OVER (ORDER BY month)` = MoM change
- `SUM(x) OVER (ORDER BY date)` = running total
- `COALESCE`, `NULLIF`, `CAST`, `DATE_TRUNC`
- ROW_NUMBER (1,2,3) · RANK (1,1,3) · DENSE_RANK (1,1,2)

## Power BI / DAX
- Power Query → Model (star schema, 1:*, single direction) → DAX → Visuals
- Measure > calculated column
```dax
Total Sales = SUM(Sales[Amount])
Margin % = DIVIDE([Profit], [Total Sales])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
YTD = TOTALYTD([Total Sales], 'Date'[Date])
```

## Pandas
```python
df.info(); df.describe(); df.isnull().sum()
df[(df.a > 5) & (df.b == 'x')]
df.groupby('g').agg(total=('amt', 'sum'), n=('id', 'nunique'))
pd.merge(a, b, on='id', how='left'); pd.pivot_table(...)
df['d'] = pd.to_datetime(df['d']); df.resample('ME', on='d')['amt'].sum()
```

## Statistics
- Median for skewed data · IQR outliers: Q1 − 1.5·IQR / Q3 + 1.5·IQR
- % change = (new − old)/old · percentage points ≠ percent
- p < 0.05 → significant · Correlation ≠ causation
- Tests: t-test (2 means) · ANOVA (3+) · Chi-square (categories) · z-test (proportions)

## Key KPIs
AOV = Revenue/Orders · Conversion = Conversions/Visitors · Churn = Lost/Start · CAC = Spend/New customers · CLV ≈ AOV × Frequency × Lifespan · Margin = Profit/Revenue · NPS = %Promoters − %Detractors · ROAS = Revenue/Ad spend

## Analyses
Trend (YoY) · Cohort (retention) · Funnel (drop-off) · RFM (customer value) · Pareto 80/20 · Root cause (decompose + segment) · Market basket (lift)

## Chart Picker
Compare → Bar · Trend → Line · Part-to-whole → Stacked bar/Donut (≤5) · Distribution → Histogram/Box · Relationship → Scatter · KPI → Card

## Storytelling
Answer first → evidence → recommendation → impact. The title states the insight. Ask "so what?"

🏠 Back to [[DA 00 - Data Analyst Roadmap (Start Here)]]

---
← [[DA 10.03 - Soft Skills & Stakeholder Management|Previous]] · 🏠 [[DA 00 - Data Analyst Roadmap (Start Here)|Roadmap]] · End
