# CodeAlpha Task 3: Car Price Prediction

Predict used-car selling prices using the CarDekho dataset.

## Dataset
CarDekho dataset: https://github.com/RimjimRazdan/cars_price_prediction/blob/master/car%20data.csv
The notebook loads the CSV automatically. If that fails, download the CSV, upload it to Colab, and change the loading line to `pd.read_csv('/content/car data.csv')`.

## Workflow
Data loading, cleaning, EDA, car-age feature engineering, train/test split, preprocessing, Linear Regression / Random Forest / Gradient Boosting, evaluation using MAE, RMSE and R², and sample prediction.

## Run
Open Google Colab, choose File → Upload notebook, upload `Car_Price_Prediction.ipynb`, then Runtime → Run all.

## Files
- `Car_Price_Prediction.ipynb`
- `README.md`
- `requirements.txt`

Do not report a fixed model score until you run the notebook; metrics are calculated from its test split.
