# Buenos Aires Real Estate Price Prediction

## Project Overview

This project focuses on analysing and predicting residential property prices in Buenos Aires, Argentina, using Python and machine learning techniques.

The objective was to develop a regression model capable of estimating property prices based on relevant property characteristics and to compare different modelling approaches to identify the best-performing model.

The project uses a dataset containing more than 43,000 property records.

## Project Objective

To build and evaluate machine learning regression models for predicting residential property prices in Buenos Aires.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset contains more than 43,000 property records.

The analysis focused on apartments in Capital Federal with asking prices below $400,000.

The target variable was:

`price_aprox_usd`

## Methodology

### 1. Data Collection and Cleaning
- Combined multiple CSV files into one dataset.
- Filtered records based on property type, location and price.
- Identified and handled missing values.
- Removed extreme observations using quantile-based outlier filtering.
- Built reusable data-cleaning functions using Pandas.

### 2. Feature Engineering
- Extracted latitude and longitude from geographical coordinate data.
- Extracted neighbourhood information from location descriptions.
- Applied one-hot encoding to categorical neighbourhood data.
- Removed redundant and data-leakage columns to improve model reliability.

### 3. Model Development

Four regression approaches were evaluated:

1. Baseline Model
2. Linear Regression
3. Ridge Regression
4. Lasso Regression

### 4. Model Evaluation

Model performance was evaluated using:

- Test Root Mean Squared Error (RMSE)
- Cross-validation

The models were compared to determine which approach produced the lowest test prediction error.

## Model Results

**Best-performing model: Lasso Regression**

| Evaluation Metric | Result |
|---|---:|
| Best Model | Lasso Regression |
| Test RMSE | $33,069.18 |

The Lasso model achieved the lowest Test RMSE among the evaluated models.

This indicates that it produced the lowest root mean squared prediction error on the test dataset.

## Skills Demonstrated

- Python programming
- Data cleaning and preprocessing
- Exploratory data analysis
- Feature engineering
- Handling missing values and outliers
- Categorical encoding
- Linear Regression
- Ridge Regression
- Lasso Regression
- Cross-validation
- Model evaluation using RMSE

## Conclusion

This project demonstrates the application of Python and machine learning techniques to a real-world real estate price prediction problem.

By comparing baseline and regularized regression approaches, the project identified Lasso Regression as the best-performing model based on the final test RMSE comparison.

## Author

**ISABOR GIDEON**

GitHub: https://github.com/Gideongee4

LinkedIn: https://www.linkedin.com/in/gideon-isabor