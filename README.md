# 💳 Credit Card Approval Prediction using Logistic Regression (From Scratch)

A machine learning project that implements **Logistic Regression from scratch** using Python and NumPy to predict whether a credit card applicant is a good or bad credit risk. This project demonstrates the complete machine learning workflow, including data preprocessing, feature engineering, model implementation, class balancing, and performance evaluation without using any pre-built Logistic Regression libraries.

---

## 📌 Project Overview

The objective of this project is to classify credit card applicants into **Good** or **Bad** credit categories based on demographic and financial information.

Instead of using Scikit-learn's Logistic Regression implementation, the algorithm was developed from scratch using:

- Linear Score Computation
- Sigmoid Function
- Binary Cross Entropy (Log Loss)
- Gradient Descent Optimization

This project provides a deeper understanding of how Logistic Regression works internally.

---

## 🎯 Objectives

- Understand the mathematics behind Logistic Regression.
- Implement Logistic Regression from scratch.
- Handle missing values and categorical variables.
- Address class imbalance using oversampling.
- Evaluate model performance using multiple classification metrics.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (Evaluation Metrics Only)
- KaggleHub

---

## 📂 Dataset

Dataset:
**Credit Card Approval Prediction**

The project uses two datasets:

- application_record.csv
- credit_record.csv

The datasets are merged using customer ID to generate the target variable for classification.

---

## ⚙️ Project Workflow

### 1. Data Loading

- Load application records
- Load credit records

---

### 2. Data Preprocessing

- Handle missing values
- Merge datasets
- Create target labels
- Feature engineering
- One-hot encoding
- Feature scaling

---

### 3. Feature Engineering

Created new features including:

- Age
- Employment Years
- Income Per Family Member

---

### 4. Logistic Regression (From Scratch)

Implemented manually:

- Linear Model
- Sigmoid Function
- Log Loss
- Gradient Descent
- Probability Prediction
- Binary Classification

No pre-built Logistic Regression model was used.

---

### 5. Handling Class Imbalance

Since the dataset is highly imbalanced, the minority class was balanced using oversampling before retraining the model.

---

### 6. Model Evaluation

Performance was evaluated using:

- Confusion Matrix
- Precision
- Recall
- F1 Score
- ROC Curve
- AUC Score

---

## 📊 Visualizations

The project includes:

- Loss vs Epoch Curve
- ROC Curve
- Sigmoid Function
- Data Distribution Plot

---

## 🚀 Skills Demonstrated

- Machine Learning
- Logistic Regression
- Gradient Descent
- Binary Classification
- Feature Engineering
- Data Preprocessing
- Handling Imbalanced Data
- Model Evaluation
- Data Visualization
- Python Programming

---


## 📈 Future Improvements

- Compare with Scikit-learn Logistic Regression
- Implement Decision Tree and Random Forest
- Hyperparameter Tuning
- SMOTE for handling imbalance
- Cross Validation
- Feature Selection

---


---

⭐ If you found this project useful, consider giving it a star!
