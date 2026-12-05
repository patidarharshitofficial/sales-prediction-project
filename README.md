# Sales Prediction - Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

## Overview

A machine learning project that predicts sales based on
advertising expenditure across TV, Radio and Newspaper.

The project compares four regression algorithms to identify
the best-performing model.

## Features

- Data preprocessing and feature selection
- Exploratory data analysis and visualization
- Regression model comparison
- Hyperparameter tuning using GridSearchCV
- Actual versus predicted sales visualization
- Feature importance analysis
- Automated model selection and export

## Model Performance

| Model | MAE | RMSE | R2 |
| --- | --- | --- | --- |
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest | 0.6289 | 0.7577 | 0.9818 |
| Ridge | 1.4643 | 1.7872 | 0.8988 |
| Lasso | 1.4613 | 1.7913 | 0.8983 |

Best model: Random Forest Regressor

R2 Score: 0.9818

Results are based on an 80:20 train-test split.
The same test split was used for model selection, so
independent validation is recommended.

## Sample Prediction

| Advertising Channel | Input |
| --- | --- |
| TV | 163.3 |
| Radio | 31.6 |
| Newspaper | 52.9 |

Predicted sales: 17.765

## Technology Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

## Getting Started

Place the Advertising.csv dataset in the project directory.

Install dependencies:

    pip install -r requirements.txt

Train and evaluate the models:

    python sales_prediction.py

The trained model is generated locally as
sales_predictor.joblib.

## Author

Harshit Patidar

- GitHub: https://github.com/patidarharshitofficial
- Portfolio: https://harshitpatidar.netlify.app/

## Disclaimer

This project is intended for educational and research purposes.

## Dataset Source

Advertising dataset from An Introduction to Statistical
Learning by James, Witten, Hastie and Tibshirani.

Download Advertising.csv from:
https://www.statlearning.com/resources-first-edition

Place the downloaded CSV in the project root directory.
The dataset is not redistributed in this repository.
