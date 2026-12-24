# NumPy and Pandas

## NumPy
NumPy provides efficient n-dimensional arrays and vectorized numerical operations.

Learn:
- Creating arrays with array, zeros, ones, arange and linspace.
- Shape, ndim, dtype, reshape and indexing.
- Boolean masks and fancy indexing.
- Vectorized arithmetic and broadcasting.
- Aggregations such as sum, mean, median, std, min and max.
- Random number generation with a fixed seed for reproducible practice.

```python
import numpy as np

values = np.array([10, 20, 30, 40])
print(values.mean())
print(values[values >= 25])
```

## Pandas
Pandas provides Series and DataFrame structures for tabular analysis.

Learn:
- read_csv, read_excel, head, info, describe, shape and dtypes.
- loc, iloc, column selection and boolean filtering.
- sort_values, rename, astype and assign.
- isna, fillna, dropna, duplicated and drop_duplicates.
- groupby, agg, transform and value_counts.
- merge, concat, pivot_table and melt.
- to_datetime, dt accessors and resampling.
- to_csv and to_excel.

```python
import pandas as pd

df = pd.read_csv("sales.csv")
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")
summary = (
    df.groupby("category", dropna=False)
      .agg(revenue=("net_sales", "sum"),
           units=("quantity", "sum"))
      .reset_index()
)
print(summary)
```

## Join and aggregation checks
Before a merge, identify key uniqueness and expected relationship (one-to-one, one-to-many, many-to-one). Use Pandas merge validation where suitable, for example `validate="many_to_one"`. Compare row counts and totals before/after.

## Practice
Load a retail CSV, inspect schema, parse dates, create month and net-sales fields, group by category/month, make a pivot table and export a summary. Keep transformations in a logical, rerunnable order.
