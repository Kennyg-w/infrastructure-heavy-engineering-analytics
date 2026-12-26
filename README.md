# Infrastructure and Heavy Engineering Analytics

A Python practice project on 1,300 planned construction tasks. It looks at schedule and cost performance, and at how well task durations can be forecast.

> **Correction, December 2026:** earlier versions of this README reported a 60.1-day optimism bias and a forecast error of 29.79 days as findings. Both came from a column selection error, explained below. The notebook still contains the original code, and a corrected version is in progress.

## The data

The dataset has 1,300 tasks with planned durations, planned material costs, risk levels and constraint scores. It contains **no actual durations or costs**, so the notebook simulates them:

- Actual duration = planned duration × a random value between 0.9 and 1.6
- Actual cost = planned cost × a random value between 0.95 and 1.3

The results show how the method works. They are not evidence about real projects.

## What the notebook does

1. Loads the data and checks for missing values
2. Simulates actual durations and costs
3. Calculates planned ÷ actual ratios for time and cost, labelled SPI and CPI
4. Groups tasks into Critical, Stakeholder Alert and On Target
5. Trains a Random Forest to predict actual duration

## What went wrong

The model was meant to use planned duration and planned cost. The code picked columns by position (`iloc[:, [3, 4]]`), which returned **equipment units** and cost instead.

| Method | Average error (MAE) |
|---|---|
| Original model, wrong column | 29.8 days |
| Guessing the average duration | 28.0 days |
| Using the plan unchanged | 10.7 days |
| Random Forest, correct columns | 8.0 days |
| Planned duration × 1.24 correction factor | 7.8 days |

All five were tested on the same 260 held-back tasks. The original model did worse than guessing the average, and a simple correction factor does as well as the Random Forest.

The average gap between planned and simulated duration is **10.5 days**, or about 24% of the plan. That reflects the simulation settings.

## Limitations

- SPI and CPI here are simple ratios for finished tasks. True earned value needs planned value, earned value and actual cost at a status date.
- Time and cost use the same random seed, so they rise and fall together. The curve in the SPI and CPI chart is caused by that.
- The notebook replaces the dataset's original risk levels with its own categories.

## Running it

The dataset is not stored in this repository. Copy `construction_dataset.csv` from [construction-predictive-analytics](https://github.com/Kennyg-w/construction-predictive-analytics/tree/main/data/raw) into `data/raw/`, then:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook notebooks/analysis.ipynb
```

The PDF in `report/` is an example maintenance schedule built in ProjectLibre. It is separate from the notebook analysis.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib and Seaborn
