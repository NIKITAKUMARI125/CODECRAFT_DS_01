# CODECRAFT_DS_01
# Population Distribution Analysis (World Bank, 2022)

## Overview
This project explores how population is distributed across countries worldwide using official World Bank data. It includes two visualizations — a bar chart of the most populous countries and a histogram showing the overall shape of the global population distribution — along with the data cleaning process required to get there.

## Data Source
World Bank — Population, Total (Indicator: `SP.POP.TOTL`)
https://data.worldbank.org/indicator/SP.POP.TOTL

SOURCE CODE= "C:\Users\sunil\Downloads\JUPYTER SOURCE CODE.ipynb"

Raw file used: `API_SP.POP.TOTL_DS2_en_excel_v2_33073.csv`

## Process

1. **Loaded the raw CSV** — handled World Bank's metadata header rows (`skiprows=3`) and confirmed structure with `df.columns.tolist()`.
2. **Reshaped the data** — extracted a single year (2022) from the wide year-by-year column format.
3. **Cleaned the data** — removed non-country aggregates (e.g. *"World"*, *"Middle East, North Africa, Afghanistan & Pakistan"*, income-group classifications) that were mixed in with real countries. Filtering was done using official World Bank aggregate codes rather than country names, since name-matching missed several regional groupings.
4. **Built a bar chart** of the 15 most populous countries.
5. **Built a histogram** of population across all 217 countries.
6. **Diagnosed a skew problem** — an initial linear-scale histogram was dominated entirely by two outliers (China and India), crushing the rest of the distribution into a single bar. Switched to a **log scale** to reveal the actual underlying distribution shape.
7. **Polished both charts** — added value labels, formatted axis ticks (e.g. "10M", "100K"), and cited the data source directly on each chart.

## Key Findings

- Global population is **heavily right-skewed**: a small number of countries (China, India) hold a disproportionate share of the world's population, while most countries cluster far below them.
- The **median** country population (~10M) is far lower than the **mean** (~45M) — a clear signal of skew, since a few extremely large countries pull the average upward while most countries remain small to mid-sized.
- On a log scale, the distribution takes a roughly **log-normal shape**, peaking in the tens-of-millions range, with a long tail extending toward the two outliers at over a billion people each.
- A small cluster of very low-population entries (under 100K) represents tiny nations and territories (e.g. Pacific island states), visible only once the log transform is applied.

## Charts

### Top 15 Most Populous Countries
<img width="1976" height="1443" alt="my_bar_chart" src="https://github.com/user-attachments/assets/9af2a06d-cfef-48db-9fa9-66a67fa8308f" />

### Distribution of Country Population Sizes
<img width="1979" height="1239" alt="my_histogram" src="https://github.com/user-attachments/assets/7f7ea98e-db2f-4a05-bdb4-c5981c0fb583" />

## Tools
- Python
- pandas
- matplotlib
- numpy

## Project Structure
```
population-distribution-analysis/
│
├── README.md
├── notebook.ipynb
├── data/
│   └── API_SP.POP.TOTL_DS2_en_excel_v2_33073.csv
├── outputs/
│   ├── bar_chart_top15_population.png
│   └── histogram_population_distribution.png
└── population_2022_cleaned.csv
```

## How to Run
```bash
pip install pandas matplotlib numpy
jupyter notebook notebook.ipynb
```
