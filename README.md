# Functional vs. Imperative Data Processing Pipeline

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Paradigm](https://img.shields.io/badge/Paradigm-Functional%20%2F%20Imperative-purple)
![Data](https://img.shields.io/badge/Data-Retail%20Sales%20CSV-lightgrey)

The same data-cleaning and analysis task implemented twice, once in a **pure functional style** (pure functions, immutability, `map` / `filter` / `reduce`, recursion) and once in an **imperative style** (loops and in-place updates), so the two paradigms can be compared directly.

Built for a Concepts of Programming Languages course.

## Dataset

A retail store sales dataset (`data/retail_store_sales.csv`, 12,575 transactions) with fields such as item, category, price per unit, quantity, total spent, payment method and transaction date. It contains missing values and inconsistent formats, which makes it a good cleaning exercise.

## What the pipeline does

| Stage | Functional version | Imperative version |
|---|---|---|
| Load / save CSV | loader and saver functions | `pandas` read/write |
| Missing data | `remove_missing`, `fill_missing` (mean fill) return new datasets | explicit row loops, in-place fills (drop missing items, mean-fill numeric columns) |
| Standardise | `standardize_dates`, `normalize_numbers`, `clean_strings` | loops that rewrite dates, 2-decimal prices and integer quantities |
| Transform | `filter_records`, `map_records`, `add_column`, `drop_column` | filter `Total Spent > 200`, derived `Weekday` column |
| Aggregate | `group_by` and `aggregate` (via `itertools.groupby` and `reduce`) | total sales per year with `pandas` `groupby`, plus a bar chart |
| Analyse | `mean`, `median`, `variance`, `correlation`, `compute_trend` | mean, median, variance and a correlation matrix |

Higher-order helpers such as `create_condition(field, operator, value)` build filter predicates as closures. The imperative script also uses small higher-order helpers (`filter_rows`, `aggregate`, `compute_stat`) once the data is clean.

## Repository structure

```
notebooks/functional_pipeline.ipynb   # functional implementation with a test cell per function
src/imperative_pipeline.py            # imperative implementation
data/retail_store_sales.csv
docs/Functional_Documentation.docx    # design write-up of the functional pipeline
docs/images/total_sales_per_year.png
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
cd data
python ../src/imperative_pipeline.py     # writes cleaned/filtered CSVs and a plot into data/
jupyter notebook ../notebooks/functional_pipeline.ipynb
```

Both versions read `retail_store_sales.csv` from the working directory, which is why they are run from `data/`. Generated files are git-ignored.

<p align="center">
  <img src="docs/images/total_sales_per_year.png" width="60%" alt="Total sales per year">
</p>

## Takeaways

- **Functional**: every step is a pure function that returns a new dataset, so each one is easy to test and reason about, and stages compose cleanly. The cost is recursion depth (Python's limit of 1000 had to be raised for 12k+ records) and extra copying.
- **Imperative**: shorter and more direct, but state is mutated in place, so ordering matters and bugs are harder to isolate.
- In practice, vectorised `pandas` often beats both for speed. The exercise is about understanding the paradigms, not about performance.
