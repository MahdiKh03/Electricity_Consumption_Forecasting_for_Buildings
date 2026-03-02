⚡ Energy Consumption Prediction

Predicting building energy consumption using Linear Regression and XGBoost.

📌 Project Overview

In this project, we analyze a building energy consumption dataset and build regression models to predict Energy Consumption based on:

Square Footage

Number of Occupants

Appliances Used

Building Type

Day of Week

We compare:

Linear Regression (with & without scaling)

XGBoost (base & tuned with GridSearch)

📂 Dataset

Dataset source:
Kaggle – Energy Consumption Dataset (Linear Regression)

Target Variable:

Energy Consumption

Features:

Square Footage

Number of Occupants

Appliances Used

Building Type

Day of Week

Dataset size:

100 samples

7 columns

🔎 Exploratory Data Analysis (EDA)

Key findings:

Square Footage has strong positive correlation with Energy Consumption (~0.72)

Number of Occupants has moderate correlation (~0.30)

Average Temperature showed very weak correlation (~-0.08) → dropped

Commercial & Industrial buildings consume more energy on average than Residential

Weekdays show slightly higher energy consumption than weekends

🛠 Preprocessing

Dropped Average Temperature

One-hot encoding for Building Type

Binary encoding for Day of Week

Train-test split (80/20)

Standard scaling applied only to numerical features (for scaled linear model)

🤖 Models
1️⃣ Linear Regression (No Scaling)

MAE: 35.73

R²: 0.9973

2️⃣ Linear Regression (With Scaling)

MAE: 35.73

R²: 0.9973

👉 As expected, scaling does not affect Linear Regression performance, only coefficient magnitudes.

3️⃣ XGBoost (Base Model)

MAE: 203.67

R²: 0.9081

4️⃣ XGBoost (Tuned with GridSearchCV)

MAE: 123.53

R²: 0.9685

Hyperparameters tuned:

n_estimators

max_depth

learning_rate

subsample

colsample_bytree

📊 Model Comparison
Model	R²	MAE
Linear (no scaling)	0.9973	35.73
Linear (scaled)	0.9973	35.73
XGBoost (base)	0.9081	203.67
XGBoost (tuned)	0.9685	123.53
📈 Visualization

Actual vs Predicted Scatter Plot

R² Comparison Bar Chart

Distribution before/after scaling

🧠 Key Insight

The dataset appears to follow a highly linear pattern.
Linear Regression significantly outperforms XGBoost, suggesting:

The underlying data generating process is strongly linear

Tree-based models may overfit on such a small dataset (100 samples)

🚀 Tech Stack

Python

Pandas

Matplotlib / Seaborn

Scikit-learn

XGBoost

⚠️ Limitations

Very small dataset (100 samples)

Synthetic or near-linear structure

Limited feature complexity

📌 Future Improvements

Cross-validation for linear model

Regularized regression (Ridge/Lasso)

Feature importance analysis

SHAP values for XGBoost

Larger real-world dataset
