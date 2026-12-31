# Vibration and energy use in a chemical plant

Predicts equipment vibration and energy use from two years and nine months of daily plant data with 241 columns.

Course project for DS 203 Programming for Data Science at IIT Bombay (2023), by Aditya Parsekar, Kushal Jain and Tejas Wandile.

## Approach

1. Cleaned the data: dropped columns with too many gaps and replaced outliers using the interquartile range.
2. Removed columns that repeat each other, using the variance inflation factor.
3. Built three kinds of model, one for each question below.

## Results

| Question | Model | Result |
|---|---|---|
| How severe will the vibration be? | Logistic regression, four levels | Over 96% accuracy |
| Which settings affect vibration most? | Random forest on controllable settings | Ranked list in the report |
| What drives energy use? | Linear regression with backward elimination | R² of 0.92 |

## Files

| File | What it is |
|---|---|
| `docs/report.pdf` | Report, the best place to start |
| `plant_analysis.ipynb` | Main notebook |
| `docs/code_with_output.pdf` | Code with its output |
| `data/` | Plant data |

The notebook reads `first11removed.csv`, an intermediate file that is not in this repository, so it will not run from start to finish as it is.

The assignment handout is on the `archive` branch.
