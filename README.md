# Task 3: Linear Regression - House Price Prediction

## Objective
Implement and understand simple and multiple linear regression by predicting house prices.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook (VS Code)

## Dataset
`Housing.csv` - House Price Prediction dataset from Kaggle with 545 houses and 13 columns (price, area, bedrooms, bathrooms, stories, mainroad, guestroom, basement, hotwaterheating, airconditioning, parking, prefarea, furnishingstatus).

Target to predict: `price`

## What I Did
1. Loaded the dataset and checked its shape, data types, missing values and duplicates.
2. Converted the text columns (yes/no and furnishing status) into numbers using one-hot encoding.
3. Checked which features are most correlated with price.
4. Split the data into 80% training and 20% testing sets.
5. Built a **simple linear regression** model using only `area`.
6. Built a **multiple linear regression** model using all features.
7. Evaluated both models using MAE, MSE, RMSE and R2 score.
8. Plotted the regression line and actual vs predicted prices.
9. Interpreted the coefficients and checked the residuals.

## Key Findings
- Simple regression (area only) gave an R2 score of 0.27. Multiple regression (all features) gave 0.65, so using more features made the model much better.
- The multiple model's average error (MAE) is about 970,000, compared with about 1,474,000 for the simple model.
- Area has the strongest link with price. Bathrooms, air conditioning and number of stories also increase the price.
- Unfurnished houses are cheaper than furnished houses.
- The model is not perfect: it under-predicts some very expensive houses.

## Files
- `linear_regression.ipynb` - notebook with all the code
- `Housing.csv` - dataset

## How to Run
Install the libraries with:
```
python -m pip install pandas numpy matplotlib scikit-learn jupyter ipykernel
```
Open `linear_regression.ipynb` in VS Code and click **Run All**.
