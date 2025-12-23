# Melbourne-Housing-Price-Prediction

## 1) Project Description
This project analyzes the **Melbourne Housing Market Dataset** and applies multiple **machine learning regression models** to predict house prices.  
It focuses on data preprocessing, feature engineering, model comparison, and performance evaluation.

This project was completed as part of the **Artificial Intelligence and Machine Learning course** at the **University of Jordan**.

## 2) Dataset
- **Name:** Melbourne Housing Market Dataset
- **Records:** 34,857
- **Target Variable:** `Price`
- **Type:** Real-world housing sales data from Melbourne, Australia

### Key Features
- Suburb
- Type of property
- Distance from CBD
- Number of rooms
- Car spaces
- Latitude & Longitude
- Region name
- Seller & Council area

## 3) Data Preprocessing
- Removed low-correlation and high-missing-value features
- Combined related attributes into a new feature (`TotalRooms`)
- Handled missing values using:
  - Median (numerical features)
  - Most frequent value (categorical features)
- Applied:
  - Feature scaling (StandardScaler)
  - One-hot encoding for categorical data
- Built a full preprocessing pipeline using `ColumnTransformer`

## 4) Machine Learning Models
The following regression models were implemented and compared using **cross-validation (MAE)**:

- Linear Regression
- Support Vector Regression (SVR)
- Random Forest Regressor
- K-Nearest Neighbors Regressor
- Decision Tree Regressor

### Best Model
- **Random Forest Regressor**
- Tuned using `RandomizedSearchCV`
- Achieved the lowest Mean Absolute Error (MAE)

## 5) Evaluation & Visualization
- Cross-validation with K-Fold
- Mean Absolute Error (MAE)
- Scatter plots for predicted vs actual prices
- Correlation heatmaps
- Geographical data visualization using latitude & longitude

## 6) Technologies Used
- **Python**
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 7) How to Run
1. Install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn

## 8)  Authors
Raghad Hayel Almadee – University of Jordan
Malak Mahmoud Wahbeh
