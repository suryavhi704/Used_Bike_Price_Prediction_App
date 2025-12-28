## 🚲 Used Bike Price Prediction using Machine Learning & Gradio

# 📌 Project Overview

This project is an end-to-end Machine Learning application that predicts the resale price of used bikes based on real-world features.
It includes data preprocessing, EDA, feature engineering, model comparison, evaluation, and a live prediction interface built using Gradio.

The trained model achieves ~80% accuracy and is deployed via an interactive UI running on Google Colab runtime.

# 🎯 Problem Statement

Estimating the resale value of used bikes manually is subjective and inconsistent.
This project solves the problem using data-driven regression models, enabling users to get instant price predictions by entering bike details.

# 🧠 Features Used

Model Year

Kilometers Driven (KM)

Owner Type

Location

Mileage (KMPL)

Power (BHP)

# 🛠 Tech Stack

Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn

Machine Learning: Scikit-learn

Deployment/UI: Gradio

Model Persistence: Joblib

# 🔍 Project Workflow

Data Preprocessing

Handling missing values & outliers

Encoding categorical variables

Scaling numerical features using RobustScaler

Exploratory Data Analysis (EDA)

Price distribution analysis

Feature correlation & trend analysis

Impact of usage, ownership, and specifications on price

Feature Engineering

Selection of impactful features

Consistent feature ordering for training and inference

Model Training & Comparison

Trained multiple regression models

Selected best-performing model based on evaluation metrics

Model Evaluation

Achieved ~80% accuracy

Metrics used: R² Score, MAE

Model Deployment

Saved trained model, scaler, and encoders

Built an interactive Gradio UI

Users can input bike details and receive instant price predictions

# 🚀 Live Demo (Gradio UI)

Interactive interface running on Colab runtime

Accepts real-time user inputs

Displays predicted resale price instantly

![Sample_Image](https://github.com/suryavhi704/Used_Bike_Price_Prediction_App/blob/main/Used_Bike_Price_Prediction.png?raw=true)

# 📈 Results

Accurate and stable predictions on unseen data

Robust inference using saved preprocessing objects

Production-style ML deployment workflow

# 🔮 Future Enhancements

Convert to Scikit-learn Pipeline

Deploy on Hugging Face Spaces

Add confidence intervals

Integrate Streamlit or Flask

Use real-time marketplace data

# 📌 Conclusion

This project demonstrates a complete ML lifecycle, from raw data to a deployed prediction system with a user-friendly interface—making it ideal for Data Science & ML internship/entry-level roles.
