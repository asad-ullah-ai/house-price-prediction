# House Price Prediction (California Housing)

Predicts median house prices using Python and Scikit-learn.

## What I did

I explored the dataset (20,640 rows, 9 columns) and checked for missing values. I split the data 80% train / 20% test, then trained and compared two models: Linear Regression and Random Forest.

## Results

| Model | MAE | R2 |
|---|---|---|
| Linear Regression | 0.533 | 0.576 |
| Random Forest | 0.328 | 0.805 |

Prices are in units of $100,000. Random Forest reduced the average error by about 38%.

## Tools

Python, Pandas, Scikit-learn, Matplotlib

## How to run

Open the notebook in Google Colab and run all cells.
