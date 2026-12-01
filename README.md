# Carbon Footprint Calculator

A simple Python tool that calculates greenhouse gas emissions (tCO2e) by scope from CSV data.

Basit bir Python aracı: faaliyet verilerinden kapsama (Scope) göre sera gazı emisyonlarını (tCO2e) hesaplar.

## How it works

1. Create `factors.csv` and fill it with emission factors from an official source (national inventory, IPCC, DEFRA, etc.).
2. Create `activity_data.csv` with your activity data.
3. Create `calculator.py`.
4. Run:

```bash
python calculator.py activity_data.csv factors.csv
```

## Important

The factors in `factors.csv` below are placeholders (`REPLACE`). The tool stops with an error until you enter real values. Always record the source and year of every factor.

The amounts in `activity_data.csv` are made-up examples.

## calculator.py

```python
"""Simple GHG emissions calculator (Scope 1, 2, 3).

Reads activity data and emission factors from CSV files and
reports emissions in tonnes CO2e per scope.
"""
import csv
import sys
from collections import defaultdict


def load_factors(path):
    factors = {}
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            try:
                factors[row["source"]] = float(row["factor_kgco2e_per_unit"])
            except ValueError:
                raise SystemExit(
                    f"Emission factor for '{row['source']}' is not a number. "
                    "Fill factors.csv with factors from an official source."
                )
    return factors


def calculate(activity_path, factors):
    totals = defaultdict(float)
    with open(activity_path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            source = row["source"]
            if source not in factors:
                raise SystemExit(f"No emission factor found for '{source}'.")
            tonnes = float(row["amount"]) * factors[source] / 1000
            totals[row["scope"]] += tonnes
    return totals


def main():
    activity_fil