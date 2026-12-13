# Fraud Detection Prediction App

A class project that predicts whether a financial transaction may be fraudulent, using Logistic Regression and a simple Streamlit web app. Built with the help of a video tutorial.

## How it works

1. The user enters the transaction type, amount, and sender and receiver balances.
2. Numeric values are scaled (StandardScaler) and the transaction type is encoded (OneHotEncoder).
3. A Logistic Regression model (with balanced class weights) predicts 1 (possible fraud) or 0 (not fraud).

## Files

- `analysis_model.ipynb`: data analysis and model training
- `fraud_detection.py`: Streamlit app
- `fraud_detection_pipeline.pkl`: trained model
- `requirements.txt`: required libraries

## Run locally

```
pip install -r requirements.txt
streamlit run fraud_detection.py
```

## Dataset

The dataset (`AIML Dataset.csv`) is not included because of its size. To retrain the model, place it in the project folder.

## Limitation

The prediction is an estimate for learning purposes and should not be used for real financial decisions.
