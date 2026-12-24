# Power BI and DAX

## End-to-end workflow
1. Connect to permitted data sources.
2. Use Power Query to profile, clean, type and reshape data.
3. Build a star schema with fact and dimension tables.
4. Create relationships with deliberate cardinality and filter direction.
5. Add a proper date table for time analysis.
6. Write measures, build report pages and validate results.
7. Publish and manage access responsibly.

## Data modelling
A fact table records events at a defined grain (e.g. one order line). Dimension tables describe entities such as Date, Product, Customer and Region. Prefer one-to-many relationships from dimensions to facts. Avoid ambiguous many-to-many relationships unless you understand the design.

## DAX: measures vs calculated columns
Measures are evaluated in filter context and are generally preferred for aggregations. Calculated columns are computed row by row during model refresh and stored in the model.

```dax
Total Sales = SUM(Sales[NetSales])

Total Orders = DISTINCTCOUNT(Sales[OrderID])

Total Quantity = SUM(Sales[Quantity])

Average Order Value = DIVIDE([Total Sales], [Total Orders])

Total Customers = DISTINCTCOUNT(Sales[CustomerID])
```

Example time intelligence (requires a marked, continuous Date table related to the fact date):
```dax
Sales Previous Year =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Date'[Date])
)
```

Learn CALCULATE, FILTER, ALL/REMOVEFILTERS, SUMX, COUNTROWS, DISTINCTCOUNT, DIVIDE, SELECTEDVALUE, variables (VAR/RETURN), context transition and row vs filter context. Understand why a measure changes when slicers or visuals change.

## Report design
Use an executive overview, trend analysis and focused detail pages. Add meaningful slicers, drill-through, tooltips and accessible labels. Avoid excessive visuals and decorative gauges.

## Validation
Reconcile measures with a trusted Excel or SQL result for the same filters and grain. Test blank dates, duplicate keys, slicer interactions, totals and zero denominators. Document measure definitions.

## Practice
Build a report for retail sales or workforce analytics. Include 5–8 validated measures, date trends, category/department breakdowns, a data model diagram and a short insight summary.
