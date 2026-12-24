# Data Analytics Learning Roadmap

## Goal

Build the skills to take a business question, obtain and validate data, analyse it, communicate evidence, and recommend an action. The plan assumes beginner-to-intermediate starting knowledge and allows approximately 24 weeks at 8–12 hours per week.

## Learning sequence

| Weeks | Focus | Expected output |
|---|---|---|
| 1–2 | Excel | Clean workbook, formulas, PivotTables and dashboard |
| 3–5 | SQL | Queries using filtering, joins, aggregation and window functions |
| 6–7 | Statistics | Statistical summary and interpretation |
| 8–10 | Python | Scripts, functions, data structures and notebooks |
| 11–12 | NumPy and Pandas | Reproducible data analysis notebook |
| 13–14 | Data Cleaning and EDA | Documented cleaning log and EDA report |
| 15–16 | Business Analytics | KPI tree, business questions and recommendations |
| 17–19 | Power BI and DAX | Interactive model and report |
| 20 | Data Visualization | Clear charts and a concise analytical story |
| 21–24 | Portfolio and Career Preparation | At least 3 polished case studies, CV and interview practice |

## Topic-by-topic outcomes

### Weeks 1–2: Excel
Learn workbook structure, data types, tables, sorting/filtering, formulas, lookups, conditional formatting, data validation, PivotTables, PivotCharts and dashboard design. Practise SUMIFS, COUNTIFS, IF, IFERROR, XLOOKUP (or INDEX/MATCH), date/text functions and percentage calculations.

**Milestone:** Build a retail sales dashboard with revenue, orders, units, average order value, discount and category/month analysis. Reconcile totals against the source data.

### Weeks 3–5: SQL
Learn relational tables, primary/foreign keys, SELECT, WHERE, ORDER BY, DISTINCT, NULL handling, CASE, GROUP BY, HAVING, joins, subqueries, CTEs, aggregate functions, date/string functions and window functions.

**Milestone:** Answer 20–30 business questions against a sales or banking-style relational dataset. Explain how joins affect row counts and avoid accidental double counting.

### Weeks 6–7: Statistics
Study populations and samples, variable types, mean/median/mode, variance/standard deviation, percentiles, distributions, outliers, sampling bias, confidence intervals, hypothesis tests, correlation and simple linear regression.

**Milestone:** Produce a one-page statistical profile and explain what the data can and cannot support. Correlation alone does not establish causation.

### Weeks 8–10: Python
Learn variables, types, operators, conditions, loops, lists, tuples, sets, dictionaries, functions, modules, exceptions, file handling and Jupyter notebooks. Practise readable code and basic debugging.

**Milestone:** Write a small analysis script that reads a file, checks fields, calculates summary metrics and exports a result.

### Weeks 11–12: NumPy and Pandas
Learn arrays, shapes, vectorized operations, indexing, broadcasting and basic descriptive statistics in NumPy. In Pandas, practise Series/DataFrames, read_csv/read_excel, selection, filtering, sorting, groupby, merge, concat, pivot_table, datetime handling and export.

**Milestone:** Complete a notebook that imports, transforms, analyses and exports a dataset with reproducible steps.

### Weeks 13–14: Data Cleaning and EDA
Check schema, missingness, duplicates, invalid categories, inconsistent units, impossible values, date ranges and outliers. Learn univariate, bivariate and multivariate exploration. Record every material cleaning decision and compare row counts before and after.

**Milestone:** Deliver a data quality report, cleaned dataset and EDA notebook with 5–8 evidence-based findings.

### Weeks 15–16: Business Analytics
Translate stakeholder needs into answerable questions. Learn KPI definitions, leading/lagging indicators, segmentation, funnels, cohort/retention concepts, trend and variance analysis, root-cause exploration and recommendation writing.

**Milestone:** Create a KPI dictionary and a short business memo that links findings to actions, owners and measurable outcomes.

### Weeks 17–19: Power BI and DAX
Learn Power Query, data types, star schema, fact/dimension tables, relationships, cardinality, filter direction, date tables, measures vs calculated columns, CALCULATE, SUMX, DIVIDE, FILTER, DISTINCTCOUNT, time intelligence and report interactions.

**Milestone:** Build a multi-page report with a clean model, validated measures, slicers, drill-through or tooltips, and an executive summary page. Check totals against Excel/SQL.

### Week 20: Data Visualization
Choose chart types based on the question; use consistent scales, clear titles, readable labels, restrained color and accessible contrast. Avoid 3D charts and misleading axes. Build a narrative: context, finding, implication, action.

**Milestone:** Turn one analysis into a 5-slide insight presentation.

### Weeks 21–24: Portfolio and Career Preparation
Polish project documentation, add screenshots, explain decisions, publish only shareable data, write a concise CV, prepare a GitHub profile and practise SQL, Excel, Python, statistics, Power BI and business-case interviews.

**Milestone:** Publish at least three complete case studies and prepare a 60–90 second explanation of each.

## Practical projects

Complete at least five. The suggested order deliberately increases in complexity.

1. **Retail Sales Performance Dashboard (Excel):** Clean order-level data; calculate revenue, units, orders, average order value and discounts; analyse monthly and category trends; build PivotTables and a dashboard. Deliver workbook, data dictionary, findings and recommendations.
2. **SQL Sales and Customer Analysis:** Design or use related customers, orders, products and payments tables. Answer questions about revenue by month/category, repeat customers, top products, average basket and payment mix. Include joins, CTEs and window functions; explain query logic.
3. **Banking Customer Behaviour Analysis (Python/Pandas):** Use synthetic or properly anonymised data. Explore customer segments, balances, product holdings and service usage. Do not infer creditworthiness or make consequential decisions from simplistic correlations. Deliver notebook, data-quality notes and segment insights.
4. **HR Workforce Analytics (Power BI):** Analyse a permitted HR dataset for headcount, hiring, tenure, department mix and attrition patterns. Treat employee data as confidential; aggregate results and avoid exposing identifiable records. Explain that association is not proof of cause.
5. **End-to-End Business Analytics Case Study:** Start with a stakeholder question, profile and clean the data, analyse it with SQL/Python, model it in Power BI, and present 3–5 actionable recommendations with caveats.
6. **Marketing Campaign Effectiveness (Excel/Python/Power BI):** Analyse spend, impressions, clicks, conversions and revenue. Calculate CTR, CPC, conversion rate, CPA and ROAS with clearly stated denominators and attribution assumptions.

For every project include: business problem, dataset/source and permission, data dictionary, cleaning log, method, validation checks, findings, recommendations, limitations, screenshots and reproducible files.

## Suggested weekly study rhythm

- 3 sessions: learn and take notes (60–90 minutes).
- 2 sessions: hands-on exercises (60–90 minutes).
- 1 longer session: project work and review (2–3 hours).
- End each week by writing what you can now do without a tutorial.

## Completion checklist

- [ ] Can clean and analyse a spreadsheet and build a PivotTable dashboard.
- [ ] Can write SQL joins, aggregations, CTEs and window functions.
- [ ] Can explain descriptive statistics, sampling, correlation and uncertainty.
- [ ] Can write basic Python functions and work in notebooks.
- [ ] Can use NumPy and Pandas to transform and summarise data.
- [ ] Can document data quality issues and conduct EDA.
- [ ] Can translate a business problem into KPIs and recommendations.
- [ ] Can build a Power BI model and write reliable DAX measures.
- [ ] Can select appropriate visuals and communicate insights clearly.
- [ ] Have at least five practical projects and three polished portfolio case studies.

## Quality and ethics principles

Use data you are allowed to use. Remove or mask personal identifiers. Never publish confidential employer, customer, student or employee records. State assumptions, define metrics, validate calculations, disclose limitations and avoid presenting correlation as causation.
