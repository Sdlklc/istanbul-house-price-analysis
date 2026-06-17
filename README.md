
# Istanbul House Price Analysis and Prediction Using Machine Learning

## Project Overview
This project aims to analyze and predict housing prices in Istanbul using machine learning techniques. Various housing characteristics such as area, number of rooms, building age, district, metro accessibility, and sea view were used as predictive features.

## Dataset
The dataset contains housing listings collected from the Istanbul housing market.

## Machine Learning Models
The following models were implemented and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Evaluation Metrics
Model performance was evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

## Results

| Model | R² Score |
|---------|---------:|
| Linear Regression | 0.408 |
| Decision Tree | 0.459 |
| Random Forest | 0.675 |

Random Forest achieved the best overall performance.

## Conclusion

The results indicate that housing prices in Istanbul exhibit complex and non-linear relationships. Tree-based ensemble methods, particularly Random Forest, outperformed traditional linear approaches and provided the most accurate predictions.

## Files

- `Home Sale Data.csv` → Dataset
- `istanbul_house_price_analysis.ipynb` → Jupyter Notebook
- `Istanbul_House_Price_Analysis_Report.pdf` → Final Report
