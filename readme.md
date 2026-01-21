# 🚢 Titanic Survival Prediction – With & Without ML Pipeline

- This project demonstrates machine learning model building on the Titanic dataset using two different approaches:
    - Without using Machine Learning Pipeline
    - Using Scikit-learn Pipeline
- The goal is to predict passenger survival and clearly understand why pipelines are important in real-world ML projects.
- Video Link : https://youtu.be/xOccYkgRV4Q

## 📌 Project Overview

- The Titanic dataset is a classic binary classification problem where we predict whether a passenger survived based on features like:
    - Passenger Class
    - Age
    - Sex
    - Fare
    - Embarked Port
    - Family Size
- This repository compares manual ML workflow vs automated pipeline-based workflow.

## 🧠 Key Learning Objectives

- Understand end-to-end ML workflow
- Feature engineering & preprocessing
- Handling missing values
- Encoding categorical features
- Model training & evaluation
- Importance of ML Pipelines
- Clean, reusable, and production-ready code

## 📊 Model Used

- Logistic Regression / Machine Learning Classifier
- (can be easily replaced inside pipeline)

# 🧪 Approach 1: Without Using Pipeline

- 📘 Notebook: titanic-without-using-pipeline.ipynb

### Steps:
- Load dataset
- Handle missing values manually
- Encode categorical variables separately
- Scale numerical features manually
- Train model
- Evaluate performance

### ❌ Drawbacks:
- Repetitive code
- Error-prone
- Hard to maintain
- Data leakage risk
- Not suitable for production

# ⚙️ Approach 2: Using ML Pipeline (Recommended)

- 📗 Notebook: titanic-using-pipeline.ipynb

### Steps:
- Column-wise preprocessing using ColumnTransformer
- Automated handling of:
- Missing values
- Encoding
- Scaling
- Model training inside pipeline
- Single-step .fit() and .predict()

### ✅ Advantages:
- Clean and readable code
- No data leakage
- Easy experimentation
- Production-ready
- Industry best practice
