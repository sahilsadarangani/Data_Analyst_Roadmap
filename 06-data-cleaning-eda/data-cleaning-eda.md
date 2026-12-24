# Data Cleaning and Exploratory Data Analysis (EDA)

## Start with the question and grain
Clarify what one row represents, the time period, units, data source and intended decision. Read the data dictionary before changing anything. Preserve a raw copy.

## Data quality checklist
- Completeness: missing values and blank strings.
- Uniqueness: duplicate records and duplicate business keys.
- Validity: allowed ranges, formats and categories.
- Consistency: spelling, units, currency, timezone and date formats.
- Accuracy: compare with trusted source totals where possible.
- Integrity: foreign keys and logical relationships.

## Cleaning workflow
1. Profile row/column counts, types, null percentages and distinct values.
2. Standardise column names and category labels with a documented mapping.
3. Parse dates/numbers explicitly; record failed conversions.
4. Investigate missing values; distinguish unknown, not applicable and true zero.
5. Remove duplicates only after defining the duplicate key and rule.
6. Validate ranges and business rules; flag suspicious values.
7. Check joins and aggregation grain.
8. Save a cleaned output separately and record each transformation.

Never silently replace missing values or delete outliers just to make a chart look better.

## EDA techniques
- Univariate: frequency tables, histograms, box plots and summary statistics.
- Bivariate: scatter plots, grouped summaries, cross-tabs and box plots by segment.
- Multivariate: correlation matrices and segment comparisons, with attention to confounding.
- Time series: trend, seasonality, missing periods and unusual changes.

## EDA questions
What changed over time? Which segments differ? Are results driven by a few records? Are there missing periods? Are denominators consistent? Does the data cover the population relevant to the question?

## Deliverables
A data-quality report, cleaning log, cleaned dataset, notebook/script, 5–8 findings and limitations. Include before/after row counts and explain any exclusions.
