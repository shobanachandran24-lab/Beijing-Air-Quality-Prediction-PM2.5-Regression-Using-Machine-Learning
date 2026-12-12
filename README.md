# Beijing Air Quality Prediction: PM2.5 Regression Using Machine Learning

Predicting hourly PM2.5 concentration from pollutant, weather, time and location data collected at 12 monitoring stations in Beijing.

## Dataset

Beijing Multi-Site Air Quality data (published in the UCI Machine Learning Repository), covering 1 March 2013 to 28 February 2017.

- 12 CSV files, one per station, with 35,064 hourly records each
- 420,768 rows and 18 columns after merging
- 412,029 rows after removing records with no PM2.5 value

**Stations:** Aotizhongxin, Changping, Dingling, Dongsi, Guanyuan, Gucheng, Huairou, Nongzhanguan, Shunyi, Tiantan, Wanliu, Wanshouxigong

| Feature group | Columns |
|---|---|
| Time | `year`, `month`, `day`, `hour` |
| Pollutants | `PM10`, `SO2`, `NO2`, `CO`, `O3` |
| Weather | `TEMP`, `PRES`, `DEWP`, `RAIN`, `wd`, `WSPM` |
| Location | `station` |
| Target | `PM2.5` (µg/m³) |

## Workflow

1. Merge the 12 station files.
2. Drop rows where `PM2.5` is missing.
3. Fill missing wind direction with the mode and missing numeric values with the median.
4. Ordinal-encode `wd` and `station`.
5. Drop `No` and split the data into 75% training and 25% testing (`random_state=42`).
6. Train and compare regression models.

## Results

| Model | R² on test set |
|---|---|
| **Random Forest** | **0.953** |
| K-Nearest Neighbors | 0.909 |
| Decision Tree | 0.902 |
| Linear Regression | 0.845 |

Random Forest performed best. Support Vector Regression is included in the notebook but commented out, so it has no result.

## How to Run

```bash
pip install numpy pandas scikit-learn category_encoders jupyter
jupyter notebook Beijing_Data_Set.ipynb
```

Place the 12 CSV files in the same folder as the notebook, then run all cells.

## Limitations

- The random split puts neighbouring hours in both training and test sets, so the scores are likely optimistic for predicting future periods.
- `PM10` from the same hour is used as an input. It includes PM2.5 particles, so it is a very strong predictor that may not be available when forecasting.
- Missing values are filled using medians from the full dataset, before the train/test split.
- Missing `WSPM` values are filled with the median of `RAIN`; this should be the median of `WSPM`.

- Add lag and rolling-average features.
- Use one-hot encoding for `wd` and `station`.
- Report MAE and RMSE, and tune model settings.
