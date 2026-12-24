# Excel for Data Analytics

## Why Excel matters
Excel is widely used for quick analysis, reporting, reconciliation and communicating results. A good analyst uses it to explore data while keeping calculations traceable.

## Core skills
- Workbook, worksheet, cell references and data types.
- Excel Tables, structured references, sorting, filtering and freeze panes.
- Formula references: relative (A1), absolute ($A$1) and mixed (A$1).
- Cleaning: TRIM, CLEAN, SUBSTITUTE, Text to Columns, Remove Duplicates and Flash Fill.
- Logic: IF, IFS, AND, OR, IFERROR.
- Aggregation: SUM, AVERAGE, COUNT, COUNTA, SUMIFS, COUNTIFS, AVERAGEIFS.
- Lookup: XLOOKUP; understand INDEX/MATCH as an alternative.
- Text/date: LEFT, RIGHT, MID, LEN, TEXT, DATE, YEAR, MONTH, EOMONTH.
- Analysis: PivotTables, PivotCharts, slicers, conditional formatting and data validation.

## Useful analytical measures
- Net sales = gross sales − discounts − returns (define the business convention first).
- Average order value (AOV) = net sales / distinct orders.
- Units per order = units sold / distinct orders.
- Discount rate = discount amount / eligible gross sales.
- Growth % = (current period − prior period) / prior period. Handle a zero prior period explicitly.

Do not confuse total cost, revenue and profit. Profit requires a defined cost basis; margin = profit / revenue.

## Practical workflow
1. Keep an untouched raw-data sheet or source file.
2. Convert the data range to an Excel Table.
3. Check blanks, duplicate keys, invalid dates, text-formatted numbers and inconsistent categories.
4. Add calculated columns only when the logic is clear and documented.
5. Reconcile row counts and totals after transformations.
6. Build PivotTables for time, product, customer, region and payment analysis.
7. Create a dashboard with a small set of meaningful KPIs, trend and category comparisons.
8. Add a short findings section; a chart without an interpretation is incomplete.

## Example formulas
Assume an Excel Table named Sales with columns Quantity, UnitPrice, Discount, OrderID and OrderDate.

- Line gross value: `=[@Quantity]*[@UnitPrice]`
- Line net value (if Discount is a currency amount): `=[@Quantity]*[@UnitPrice]-[@Discount]`
- Revenue by category: `=SUMIFS(Sales[NetSales],Sales[Category],A2)`
- Count orders: use a distinct-order method (PivotTable Distinct Count via Data Model, or a deduplicated order list); COUNTA(OrderID) counts rows, not necessarily unique orders.

## Common mistakes
- Counting transaction rows as orders when an order has multiple lines.
- Summing percentages or averaging ratios without considering denominators.
- Applying a discount twice or subtracting returns inconsistently.
- Using merged cells and decorative formatting that make analysis harder.
- Failing to reconcile dashboard totals to source data.

## Practice
Create a retail sales workbook with a data dictionary, cleaning log, KPI calculations, monthly/category PivotTables and one-page dashboard. Explain the three most important findings and one limitation.
