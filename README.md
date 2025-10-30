# Sales Prediction — Machine Learning Project

## 📘 Objective
The objective of this project is to build and evaluate a **machine learning model** that can accurately predict **product sales** based on key marketing and advertising factors such as advertising spend, target audience segment, and advertising platform.  
This project helps businesses understand how various factors influence sales performance and assists in making **data-driven marketing and budgeting decisions**.

---

## 🧩 Steps Performed

### 1. *Data Loading*
- Imported the **Sales dataset** (from the provided source or CSV file).  
- Loaded the dataset into a pandas DataFrame for analysis.  
- Displayed dataset information, structure, and checked for missing or inconsistent data.

### 2. *Exploratory Data Analysis (EDA)*
- Explored relationships between **advertising budget**, **sales**, and **marketing channels**.  
- Visualized data using *scatter plots*, *correlation heatmaps*, and *pair plots* to identify patterns and dependencies.  
- Examined how different platforms (TV, Radio, Newspaper, etc.) affect overall sales performance.

### 3. *Data Preprocessing*
- Handled missing values and removed irrelevant or duplicate entries.  
- Scaled numerical features using *StandardScaler* for better model training.  
- Split the dataset into **training (80%)** and **testing (20%)** sets for model evaluation.

### 4. *Model Training*
- Implemented multiple regression algorithms to predict sales:
  - *Linear Regression*  
  - *Decision Tree Regressor*  
  - *Random Forest Regressor*  
- Used a *Pipeline* to automate preprocessing and training.  
- Tuned hyperparameters for optimal performance.

### 5. *Model Evaluation*
- Evaluated each model using performance metrics:
  - *R² Score*  
  - *Mean Absolute Error (MAE)*  
  - *Root Mean Squared Error (RMSE)*  
- Compared models to identify which algorithm best fits the dataset.  
- Visualized actual vs predicted sales to interpret model performance.

---

## ⚙ Tools & Libraries Used
| Category | Tools/Libraries |
|-----------|----------------|
| Data Handling | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Machine Learning | scikit-learn (LinearRegression, DecisionTreeRegressor, RandomForestRegressor, Pipeline) |
| Evaluation | r2_score, mean_absolute_error, mean_squared_error |

---

## 🏁 Outcome
- Developed a **predictive regression model** capable of estimating product sales based on advertising and marketing expenditure.  
- Found that **TV advertising** had the strongest impact on sales, followed by **radio**, while **newspaper** showed minimal influence (based on common datasets).  
- The *Random Forest Regressor* provided the best performance due to its robustness and ability to capture nonlinear relationships.  
- This project demonstrates the end-to-end data science workflow — from EDA and preprocessing to model evaluation and business insight generation.

---
