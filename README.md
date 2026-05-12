# Abalone Age Prediction Using Machine Learning

## Project Overview
This project develops machine learning regression models to predict the age of abalone using physical measurements from the UCI Abalone dataset. Traditionally, abalone age is determined by counting shell rings, which is time-consuming and requires cutting the shell. This project explores whether age can be predicted more efficiently using data-driven methods.

## Dataset
The dataset is obtained from the UCI Machine Learning Repository: Abalone Dataset.

### Features Used
- Sex
- Length
- Diameter
- Height
- Whole weight
- Shucked weight
- Viscera weight
- Shell weight

### Target Variable
The original dataset provides the number of rings. Abalone age is estimated using:

Age = Rings + 1.5

## Machine Learning Task
This is a supervised machine learning regression problem because the model learns from labelled data and predicts a numerical value: abalone age.

## Models Used
The following regression models are trained and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. K-Nearest Neighbors Regressor

## Evaluation Metrics
The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The best model is selected based on the lowest RMSE value.

## Visualisations Included
This notebook includes:

- Model performance comparison chart
- R² score comparison chart
- Actual vs predicted age plot
- Residual plot
- Prediction error distribution
- Random Forest feature importance chart

## Expected Outcome
The notebook compares different regression models and identifies which model performs best for predicting abalone age based on physical measurements.
