# 🏠 House Price Prediction

## 📌 Project Overview

This project predicts house prices using machine learning techniques.
A baseline model using Linear Regression was implemented first, followed by performance improvements using Random Forest and XGBoost.

---

## ⚙️ Workflow

1. Data Cleaning (handling missing values)
2. Train-Test Split
3. Log Transformation (to reduce skewness)
4. One-Hot Encoding (categorical feature handling)
5. Feature Engineering
6. Model Training
7. Model Evaluation

---

## 🧠 Models Used

### 🔹 Linear Regression (Baseline)

* Simple and interpretable
* Used as a starting point
* Limited performance on non-linear data

---

### 🔹 Random Forest Regressor

* Handles non-linear relationships
* More robust than linear models
* Improved prediction performance

---

### 🔹 XGBoost Regressor

* Advanced boosting algorithm
* High performance and efficiency
* Provided the best results among all models

---

## 📊 Feature Engineering

* `bedroom_ratio = total_bedrooms / total_rooms`
* `household_rooms = total_rooms / households`

---

## 🔄 Data Preprocessing

* Log transformation applied on:

  * `total_rooms`
  * `total_bedrooms`
  * `population`
  * `households`

* One-hot encoding applied on:

  * `ocean_proximity`

---

## 📈 Model Evaluation

Models were evaluated using:

* R² Score
* RMSE (Root Mean Squared Error)

---

## 📂 Project Structure

```id="s10h7x"
house-price-prediction/
│
├── data/
│   └── housing.csv
│
├── notebook/
│   └── house_price.ipynb
│
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:

```id="7dflaz"
pip install -r requirements.txt
```

3. Run the notebook:

```id="d40o2k"
jupyter notebook
```

---

## 📦 Requirements

* pandas
* numpy
* scikit-learn
* matplotlib
* seaborn
* xgboost

---

## 🚀 Key Learnings

* Importance of preprocessing and feature engineering
* Linear models may underperform on complex datasets
* Ensemble methods like Random Forest improve results
* Boosting methods like XGBoost provide high accuracy
* Maintaining consistent preprocessing is critical

---

## 🙌 Author

**Kumar Gaurav Patel**
