# LATAM Airlines Data Science Challenge

predict the probability of delay for flights at santiago de chile airport (SCL). based on latam airlines' public data science challenge.

## data
`data/dataset_SCL.csv`: one row per flight departing from SCL in 2017 (68k flights). real, public data.

| column | description |
|---|---|
| `Fecha-I` | scheduled date + time |
| `Vlo-I` | scheduled flight number |
| `Ori-I` | scheduled origin city code |
| `Des-I` | scheduled destination city code |
| `Emp-I` | scheduled airline code |
| `Fecha-O` | operated date + time |
| `Vlo-O` | operated flight number |
| `Ori-O` | operated origin city code |
| `Des-O` | operated destination city code |
| `Emp-O` | operating airline code |
| `DIA` | day of month (operation) |
| `MES` | month (operation) |
| `AÑO` | year (operation) |
| `DIANOM` | weekday (operation) |
| `TIPOVUELO` | `I` = international, `N` = national |
| `OPERA` | operating airline name |
| `SIGLAORI` | origin city name |
| `SIGLADES` | destination city name |

suffix: `-I` = scheduled, `-O` = operated

## challenge
1. how is the data distributed? what stands out?
2. build these columns and export them to `data/synthetic_features.csv`:
   - `temporada_alta`: 1 if `Fecha-I` is in dec 15–mar 3, jul 15–31 or sep 11–30, else 0
   - `dif_min`: minutes between `Fecha-O` and `Fecha-I`
   - `atraso_15`: 1 if `dif_min` > 15, else 0
   - `periodo_dia`: from `Fecha-I`. `mañana` 5:00–11:59 · `tarde` 12:00–18:59 · `noche` 19:00–4:59
3. delay rate by destination, airline, month, weekday, season and flight type. which variables should matter most?
4. train one or more models to estimate the delay probability. extra or external features allowed
5. evaluate: performance, metrics + why, why that algorithm, most important variables, how to improve

## solution
`solution.ipynb` answers each question in order.

results:
- final model: catboost, test PR-AUC 0.384 (~2x the base rate of 0.185)
- at threshold 0.508, it catches 22% of delays, and half of its alerts are real delays
- month and airline are the main drivers of delay

![precision-recall curves on the test set](images/pr_curve.png)

## setup
python 3.11 + poetry
```
poetry install
```
