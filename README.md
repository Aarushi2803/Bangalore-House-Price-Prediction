# 🏠 Bangalore House Price Prediction

An end-to-end Machine Learning project that predicts house prices in Bangalore using Supervised Learning algorithms. This project covers the complete ML pipeline—from data preprocessing and feature engineering to model evaluation, hyperparameter tuning, and model deployment preparation.

---

## 📌 Project Overview

The goal of this project is to build a regression model that accurately predicts the selling price of houses in Bangalore based on various property features such as location, area, number of bedrooms, bathrooms, balconies, and more.

This project demonstrates the complete Machine Learning workflow used in real-world data science projects.

---

## 🎯 Business Problem

House prices vary significantly depending on factors like location, area, number of bedrooms, and amenities. Estimating the correct market price manually is difficult and time-consuming.

This project aims to develop a machine learning model that can estimate house prices accurately, helping buyers, sellers, and real estate businesses make data-driven decisions.

---

## 📂 Dataset

**Source:** Kaggle - Bangalore House Price Dataset

The dataset contains information such as:

- Area Type
- Availability
- Location
- Size
- Society
- Total Square Feet
- Number of Bathrooms
- Number of Balconies
- Price (Target Variable)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- JSON

---

## 📊 Project Workflow

### 1. Data Cleaning

- Removed duplicate records
- Handled missing values
- Converted data types
- Cleaned `total_sqft` values
- Created numerical BHK feature
- Removed unnecessary columns

---

### 2. Exploratory Data Analysis (EDA)

- Distribution Analysis
- Missing Value Analysis
- Correlation Heatmap
- Outlier Detection
- Feature Relationship Analysis

---

### 3. Feature Engineering

- Converted `size` into `bhk`
- Created `price_per_sqft`
- Grouped rare locations into `other`
- Removed unrealistic houses
- Removed outliers
- One-Hot Encoding for categorical variables

---

### 4. Model Building

The following regression algorithms were trained and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

---

### 5. Model Evaluation

Evaluation Metrics:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Additional Evaluation:

- Cross Validation
- Hyperparameter Tuning (GridSearchCV)
- Feature Importance Analysis
- Residual Analysis

---

## 📈 Model Performance

| Model | R² Score | MAE | RMSE |
|--------|---------:|----:|------:|
| Linear Regression | **0.9474** | **10.61** | **22.55** |
| Decision Tree | 0.8959 | 13.88 | 31.72 |
| Random Forest | 0.8656 | 14.19 | 36.05 |
| Gradient Boosting | 0.9068 | 14.87 | 30.01 |

### 🏆 Best Model

**Linear Regression**

Final Performance:

- **R² Score:** 0.9474
- **MAE:** 10.61 Lakhs
- **RMSE:** 22.55 Lakhs

---

## 📊 Feature Importance

Top features influencing house prices:

- Total Square Feet
- Location
- Number of Bedrooms (BHK)
- Number of Bathrooms
- Number of Balconies

---

## 📁 Project Structure

```
Bangalore-House-Price-Prediction/
│
├── Dataset/
│   └── Bengaluru_House_Data.csv
│
├── Notebook/
│   └── House_Price_Prediction.ipynb
│
├── Models/
│   ├── house_price_model.pkl
│   └── columns.json
│
├── README.md
```

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/yourusername/Bangalore-House-Price-Prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

Open:

```
House_Price_Prediction.ipynb
```

---

## 🔮 Future Improvements

- Deploy the model using Flask/FastAPI
- Build an interactive Streamlit Web App
- Integrate a real estate API
- Improve feature engineering
- Experiment with XGBoost and LightGBM
- Automate the prediction pipeline

---

## 📌 Key Learnings

Through this project, I gained hands-on experience in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Outlier Detection
- One-Hot Encoding
- Regression Algorithms
- Model Evaluation
- Cross Validation
- Hyperparameter Tuning
- Feature Importance
- Residual Analysis
- Model Serialization using Joblib

---

## 👩‍💻 Author

**Aarushi Mandloi**

- GitHub: https://github.com/Aarushi2803
---

## ⭐ If you found this project useful, consider giving it a star!
