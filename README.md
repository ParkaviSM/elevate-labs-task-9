Credit Card Fraud Detection using Machine Learning
📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using machine learning techniques. A Random Forest Classifier is trained on a highly imbalanced dataset to accurately identify fraud while minimizing false positives.

The goal is to build a reliable fraud detection system and save the trained model for future predictions.

📂 Project Structure
├── creditcard.csv
├── Task_9_Fraud_Detection.ipynb
├── random_forest_fraud_model.pkl
└── README.md

📊 Dataset

Name: Credit Card Transactions Dataset

Source: Kaggle (European cardholders dataset)

Records: 284,807 transactions

Fraud Cases: 492

Features:

V1 to V28 – PCA-transformed features

Time – Seconds elapsed between transactions

Amount – Transaction amount

Class – Target variable (0 = Normal, 1 = Fraud)

🧠 Machine Learning Approach

Algorithm Used: Random Forest Classifier

Problem Type: Binary Classification

Challenge: Highly imbalanced dataset

Techniques Applied:

Data preprocessing and exploration

Handling class imbalance

Train-test split

Model training and evaluation

Model persistence using pickle

📈 Model Evaluation

The model is evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

These metrics ensure that fraud cases are detected effectively without excessive false alarms.

💾 Saved Model

The trained model is saved as:

random_forest_fraud_model.pkl


This allows the model to be reused without retraining.

Load the Model:
import pickle

with open("random_forest_fraud_model.pkl", "rb") as file:
    model = pickle.load(file)

▶️ How to Run the Project

Clone the repository

Install required libraries:

pip install numpy pandas matplotlib seaborn scikit-learn


Open and run the notebook:

jupyter notebook Task_9_Fraud_Detection.ipynb

🚀 Future Improvements

Apply SMOTE or other resampling techniques

Try advanced models (XGBoost, LightGBM)

Build a real-time fraud detection API

Deploy using Flask or FastAPI
