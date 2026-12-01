# Carbon Footprint Calculator

A simple Python tool that calculates greenhouse gas emissions (tCO2e) by scope from CSV files.

Basit bir Python aracı: faaliyet verilerinden kapsama (Scope) göre sera gazı emisyonlarını hesaplar.

## How it works

1. Fill `factors.csv` with emission factors from an official source (national inventory, IPCC, DEFRA, etc.).
2. Put your activity data into `activity_data.csv`.
3. Run:

```bash
python calculator.py activity_data.csv factors.csv
```

## Important

The factors in `factors.csv` are placeholders (`REPLACE`). The tool stops with an error until you enter real values. Always record the source and year of every factor.

The amounts in `activity_data.csv` are made-up examples.

## Files

- `calculator.py`: calculation script
- `activity_data.csv`: activity data (scope, source, amount)
- `factors.csv`: emission factors (kg CO2e per unit)

## Limitations

This is a learning and starter tool, not a verified inventory system.