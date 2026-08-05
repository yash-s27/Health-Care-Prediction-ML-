# 🏥 Health Insurance Cost Predictor

A machine learning-powered web application that predicts an individual's estimated health insurance premium based on demographic, lifestyle, and medical attributes.

The application is built with **Streamlit**, trained using **Scikit-learn**, and deployed on **Render**.

---

## 🚀 Live Demo

🔗 **Live Application:** *https://health-care-prediction-ml.onrender.com/*

🔗 **Source Code:** *https://github.com/yash-s27/Health-Care-Prediction-ML-.git*

---

## 📌 Project Overview

Health insurance premiums depend on several factors such as age, income, medical history, smoking habits, BMI, and more.

This project leverages Machine Learning to estimate insurance costs by learning patterns from historical insurance data.

The primary objective was to build an accurate, interpretable, and production-ready regression model.

---

## ✨ Features

- Predict health insurance premiums in real-time
- Clean and responsive Streamlit interface
- Automatic feature preprocessing
- Separate prediction pipeline for different age groups
- Production-ready deployment
- Lightweight and fast inference

---

## 🛠 Tech Stack

### Programming Language

- Python

### Machine Learning

- Scikit-learn
- Linear Regression
- Ridge Regression
- Lasso Regression
- XGBoost

### Data Processing

- Pandas
- NumPy

### Deployment

- Streamlit
- Render

### Version Control

- Git & GitHub

---

## 📊 Machine Learning Pipeline

The complete ML workflow includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Missing Value Handling
- Categorical Encoding
- Feature Selection using VIF
- Data Segmentation
- Model Training
- Hyperparameter Tuning
- Model Evaluation
- Model Serialization using Joblib
- Deployment

---

## 🤖 Models Evaluated

The following regression algorithms were evaluated:

- Linear Regression ✅
- Ridge Regression
- Lasso Regression
- XGBoost Regressor

### Final Selected Model

**Linear Regression**

### Why Linear Regression?

Although multiple models produced comparable performance, Linear Regression was selected because it provides:

- Excellent interpretability
- Fast inference
- Simplicity
- Strong generalization performance

---

## 📈 Model Evaluation

The model was evaluated using regression metrics including:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## 📂 Project Structure

```
Health-Insurance-Cost-Predictor/
│
├── app/
│   ├── main.py
│   └── prediction_helper.py
│
├── artifacts/
│   ├── *.joblib
│
├── notebooks/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone <repository-url>
```

Move into the project directory

```bash
cd Health-Insurance-Cost-Predictor
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app/main.py
```

---


## 👨‍💻 Developed By

**Yash Sharma**

Aspiring AI/ML & Generative AI Engineer

---

## ⭐ If you found this project useful, consider giving it a star!