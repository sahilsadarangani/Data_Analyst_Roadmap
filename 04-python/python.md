# Python for Data Analytics

## Setup
Install a current Python 3 release and use Jupyter Notebook/JupyterLab or an IDE such as VS Code. Create a project environment and record package dependencies. Keep raw data separate from notebooks and outputs.

## Fundamentals
- Variables, strings, integers, floats, booleans and None.
- Operators, type conversion and formatted strings.
- if/elif/else; for and while loops.
- Lists, tuples, sets and dictionaries.
- Indexing, slicing and iteration.
- Functions, parameters, return values and scope.
- Imports, modules, packages and virtual environments.
- Exceptions with try/except; file paths and context managers.

## Example: reusable summary function
```python
def calculate_total(prices):
    total = 0
    for price in prices:
        total += price
    return total

values = [120, 250, 80]
print(calculate_total(values))
```

A function makes logic reusable. `return` sends a result back to the caller; `print` only displays text.

## Files and data
Practise reading/writing text and CSV files, handling file-not-found errors, and using pathlib for paths. For real analytics, use Pandas for tabular data rather than manually parsing complex CSVs.

## Good habits
- Use meaningful variable/function names.
- Break long scripts into small functions.
- Avoid repeating code.
- Add comments to explain why, not every obvious line.
- Test edge cases: empty lists, missing values, zero denominators and unexpected types.
- Keep secrets and private data out of notebooks and Git history.

## Practice exercises
1. Reverse an integer using arithmetic, not slicing.
2. Generate Fibonacci numbers up to n terms.
3. Identify Armstrong numbers in a range.
4. Count word frequency in a text file.
5. Read a CSV and report row count, column names and missing values.

## Milestone
Create a notebook or script that reads a dataset, validates expected columns, calculates at least five metrics and exports a summary CSV.
