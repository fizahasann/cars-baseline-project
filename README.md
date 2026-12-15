# Task 01: Data Preparation and Baseline (Cars Dataset)

## What I did
- Loaded the public `mpg` cars dataset using `seaborn`.
- Split the data into 80% training and 20% testing sets before modeling to prevent data leakage.
- Built a trivial baseline (`DummyRegressor`) that guesses the average mpg: **Mean Absolute Error = 5.88 mpg**.
- Trained a simple model (`LinearRegression`) using car specs (cylinders, displacement, horsepower, weight, acceleration, model year): **Mean Absolute Error = 2.50 mpg**.

## How to run
Open `cars_baseline.ipynb` in Google Colab and run all cells.
