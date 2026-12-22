# Forecasting Weekly Retail Sales: Do External Factors Improve Accuracy?

A comparison of statistical and machine learning models for forecasting weekly sales of 45 Walmart stores.
Individual project for DS 207, Time Series Forecasting.

## Question

Do external variables (temperature, fuel price, CPI, unemployment, holiday weeks) improve forecasts compared with using past sales only?

## Data

[Walmart Dataset](https://www.kaggle.com/datasets/yasserh/walmart-dataset) from Kaggle: 6,435 rows, 45 stores, 143 weeks (February 2010 to October 2012). License: [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/).

## Methods

- Baselines: naive, seasonal naive
- Statistical: Holt-Winters, ARMA, SARIMA, SARIMAX, ARMAX, VAR
- Machine learning: Random Forest, Gradient Boosting, SVR
- Residual-based anomaly detection

The last 20 weeks are held out as the test set.

## Results

| Model | Test MAPE (%) |
|---|---|
| SARIMA(1,0,1)(0,1,1,52) | 1.68 |
| Gradient Boosting | 1.81 |
| Holt-Winters | 1.86 |
| Random Forest | 1.88 |
| Seasonal naive (benchmark) | 2.24 |
| Naive | 7.01 |

- Capturing the yearly pattern mattered more than the choice between statistical and machine learning methods.
- There was no consistent evidence that external variables improve the forecasts.

## Limitations

- One 20-week test window with no December peak.
- Under three yearly cycles of history.
- External variables use their actual test-week values, which is more favourable than real forecasting.

## Files

- [Notebook](Milena%20Sargsyan%20_%20Forecasting%20Weekly%20Retail%20Sales.ipynb): full analysis
- [Report](DS207%20Individual%20Project%20Report%20_Milena%20Sargsyan.pdf)
- [Presentation](Forecasting%20Weekly%20Walmart%20Sales.pdf)
- `Walmart.csv`: dataset
- `requirements.txt`: library versions

## How to run

Tested with Python 3.12; the notebook was originally run with Python 3.11.

```
pip install -r requirements.txt
jupyter notebook "Milena Sargsyan _ Forecasting Weekly Retail Sales.ipynb"
```
