# 🏎️ F1 Race Pace Predictor

My first Machine Learning project using **Multiple Linear Regression** to predict Formula 1 race pace.

## 📌 Project Question

Can a driver's qualifying performance and previous race pace be used to predict their race pace?

## 🎯 Objective

The main goal of this project is to understand how different qualifying and historical performance variables can be used to predict race pace using Multiple Linear Regression.

## 📊 Dataset

The project uses Formula 1 data from **2015–2023**.

The data includes information about:

- Races
- Drivers
- Constructors
- Qualifying
- Lap times

## 🔧 Features Used

The model uses four features:

- **Q1** – Q1 qualifying lap time
- **Q2** – Q2 qualifying lap time
- **Q3** – Q3 qualifying lap time
- **Previous Race Pace** – the driver's pace in their previous race

### Target Variable

**Race Pace** – calculated using the median lap time recorded by a driver during a race.

## 📈 Exploratory Data Analysis

I explored the data using:

- Q1, Q2 and Q3 KDE plots
- Race pace distribution
- Q1 vs Race Pace
- Q2 vs Race Pace
- Q3 vs Race Pace
- Previous Race Pace vs Current Race Pace
- Correlation heatmap

## 🤖 Machine Learning Model

For this project, I used:

### Multiple Linear Regression

The model predicts race pace using:


Q1
Q2
Q3
Previous Race Pace
        ↓
Multiple Linear Regression
        ↓
Predicted Race Pace
