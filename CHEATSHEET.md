# Cheatsheet: Infrastructure Analytics

## Measures

| Measure | In this project | Meaning |
|---|---|---|
| Schedule ratio (labelled SPI) | Planned ÷ actual duration | Below 1.0 means the task ran late |
| Cost ratio (labelled CPI) | Planned ÷ actual cost | Below 1.0 means the task went over budget |
| MAE | Average size of the prediction errors | 8.0 days for the Random Forest with the correct columns |

In standard earned value, SPI = EV ÷ PV and CPI = EV ÷ AC, measured at a status date.

## Why did the SPI and CPI points once form a curve?

In the first version, the random seed was reset to 42 before simulating both time and cost, so both used the same sequence of random numbers. The curve comes from the code and says nothing about project performance. The corrected notebook uses separate seeds, which gives a cloud of points.

## Summary

The project uses 1,300 planned tasks with simulated outcomes. The original model used equipment units by mistake and did worse than guessing the average. With the correct columns, the error falls from 29.8 to 8.0 days, and a simple correction factor does just as well.
