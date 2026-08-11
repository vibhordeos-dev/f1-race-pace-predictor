# 🏎️ F1 Race Pace Predictor

**My first machine learning project** — predicting a Formula 1 driver's race pace using their qualifying performance and their previous race pace.

## Question

> Can we predict a driver's race pace using Q1, Q2, Q3 and their previous race pace?

## Overview

This project walks through a complete, beginner-friendly machine learning workflow using real Formula 1 data from **2015–2023**. A **Multiple Linear Regression** model is trained to predict a driver's median race lap time (their "race pace") from four inputs:

- Q1 time
- Q2 time
- Q3 time
- The driver's race pace in their previous race

## Workflow

1. Load the data
2. Clean the data
3. Combine the required datasets
4. Create useful features (e.g. previous race pace)
5. Explore the data using graphs
6. Train a Multiple Linear Regression model
7. Evaluate the model
8. Look at the regression coefficients
9. Draw conclusions

## Data

The project combines five datasets (sourced from the [Ergast/F1 dataset on Kaggle](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)):

| File | Description |
|---|---|
| `races.csv` | Race metadata (year, round, circuit) |
| `qualifying.csv` | Q1, Q2, Q3 qualifying times |
| `drivers.csv` | Driver reference information |
| `constructors.csv` | Constructor (team) information |
| `lap_times.csv` | Lap-by-lap race times |

> Place these CSV files in the same folder as the notebook before running it.

## Feature Engineering

- **Time conversion:** Lap and qualifying times (e.g. `1:32.456`) are converted into total seconds for use in the model.
- **Race pace:** For each driver in each race, the **median** lap time is used as their race pace — median is used instead of mean to reduce the effect of outlier laps caused by pit stops, safety cars, or traffic.
- **Previous race pace:** A `driver_recent_pace` feature is created by shifting each driver's race pace forward by one race, so the model can learn from recent form.

## Exploratory Data Analysis

**Distribution of Qualifying Times (Q1, Q2, Q3)**

![Q1 Q2 Q3 KDE](images/kde'.png)

The three qualifying sessions have very similar, slightly bimodal distributions — reflecting the mix of shorter and longer circuits on the calendar.

**Distribution of Race Pace**

![Race Pace Distribution](images/racepace.png)

Race pace is also bimodal, clustering around 80s and 90–100s, with a long tail of races above 120 seconds — likely wet races, safety-car-heavy events, or street circuits.

**Correlation Heatmap**

![Correlation Heatmap](images/heatmap.png)

Q1, Q2, and Q3 are extremely highly correlated with each other (0.96–0.99) and each has a strong positive correlation with race pace (~0.82–0.83). Interestingly, `driver_recent_pace` has only a weak negative correlation with the target, suggesting it adds less predictive value than expected.

## Model

**Multiple Linear Regression:**
**Train/test split:** Because this is time-based data, races aren't split randomly. Instead:

- **Training set:** 2016–2022
- **Test set:** 2023

This tests whether the model can generalize to a *future* season rather than just interpolating within the same seasons.

## Results

**Actual vs Predicted Race Pace**

![Actual vs Predicted](images/actualVSpredicted.png)

Most predictions sit close to the diagonal line (perfect prediction), showing the model captures the overall relationship well, especially in the 70–110 second range where most races fall.

**Residual Plot**

![Residual Plot](images/residual.png)

Residuals are mostly clustered around zero, though a handful of races (likely wet or safety-car-affected) produce larger errors — a reminder that the model doesn't account for those conditions.

### Evaluation Metrics

- **MAE** — Mean Absolute Error
- **MSE** — Mean Squared Error
- **RMSE** — Root Mean Squared Error (in seconds, same unit as race pace)
- **R²** — proportion of variance explained
- **Adjusted R²** — R² adjusted for the number of predictors

*(Add your actual MAE / MSE / RMSE / R² / Adjusted R² values here after running the notebook.)*

## What I Learned

- How to combine multiple real-world datasets
- How to clean and convert time-based data
- How feature engineering works
- How Multiple Linear Regression works
- How to evaluate a regression model
- How to interpret regression coefficients
- Why a time-based train/test split matters

## Limitations

This is a first project, so the model is intentionally simple. Several real-world factors that affect race pace are **not** included, such as:

- Tyre compound and tyre age
- Weather
- Safety cars
- Pit stops
- Track characteristics
- Traffic
- Driver errors
- Car setup
- Constructor performance

Median lap time is also only a rough proxy for true race pace.

## Future Improvements

- Add tyre, weather, and safety car data
- Try non-linear models (e.g. Random Forest, Gradient Boosting)
- Account for constructor/car performance trends
- Use lap-by-lap pace instead of a single median value per race

## Tech Stack

- `pandas` / `numpy` — data loading and manipulation
- `matplotlib` / `seaborn` — visualization
- `scikit-learn` — Multiple Linear Regression and evaluation metrics

## Running the Project

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook F1_Race_Pace_Predictor_First_Project.ipynb
```

Make sure `races.csv`, `qualifying.csv`, `drivers.csv`, `constructors.csv`, and `lap_times.csv` are in the same directory as the notebook.

## Conclusion

This project uses Multiple Linear Regression to predict Formula 1 race pace from qualifying performance and previous race pace, covering the full workflow:

**Data → Cleaning → Feature Engineering → EDA → Modeling → Evaluation → Interpretation**

It's a first version, with plenty of room to grow in future iterations.
