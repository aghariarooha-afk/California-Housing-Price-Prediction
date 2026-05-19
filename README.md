# California House Price Prediction 🏠

## 📌 Overview

The California Housing dataset contains information about 
different housing areas in California, including features 
such as median income, house age, population, location, 
and average occupancy.

The goal of this project is to predict **house prices** 
using Machine Learning models and compare their performance.

---

## 📊 Dataset

* Source: California Housing Dataset (Scikit-learn)
* Features include:
  * Median Income
  * House Age
  * Population
  * Average Occupancy
  * Latitude & Longitude
  * Median House Value (Target Variable)

---

## ⚙️ Approach

### * Data Preparation:
   * Removed unnecessary columns
   * Split features and target variable
   * Performed train-test split
   * Applied feature scaling using StandardScaler

### * Exploratory Data Analysis (EDA):
   * Scatter plots
   * Box plots
   * Correlation heatmap
   * Income group analysis

### * Models Used:
   * Linear Regression
   * Random Forest Regressor

---

## 📈 Results

### Linear Regression
* MAE: 0.53
* MSE: 0.56
* RMSE: 0.75
* R² Score: 58%

### Random Forest
* MAE: 0.33
* MSE: 0.26
* RMSE: 0.51
* R² Score: 81%

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 🔍 Key Insights

- Median income is strongly related to house prices
- House location affects price significantly
- Random Forest performed better than Linear Regression
- Random Forest achieved higher accuracy with lower error

---

## ⚠️ Limitations

- House prices in the dataset were capped at **500,000 USD**
- Some features had extreme values (outliers)
- High-value house predictions were less accurate

---

## 🚀 Future Improvements

* Hyperparameter tuning
* Feature engineering
* Try advanced ML models
* Deploy as a web application
