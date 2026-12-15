# 💜 Fraud Detection Prediction App

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Machine%20Learning-Logistic%20Regression-purple" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit" alt="Streamlit">
  <img src="https://img.shields.io/badge/Project-Completed-success" alt="Project">
</p>

## 🌟 Project Overview

The **Fraud Detection Prediction App** is a Machine Learning project that predicts whether a financial transaction may be fraudulent. It uses a trained Logistic Regression model and a Streamlit interface where users can enter transaction details and receive a prediction.

This project was developed for learning and demonstration purposes.

## 🎯 Objectives

- Explore transaction data for fraud detection.
- Apply a Machine Learning classification model.
- Process transaction features before prediction.
- Build a simple interactive web application.

## ✨ Features

- Select a transaction type.
- Enter the transaction amount.
- Provide sender and receiver balance details.
- Predict whether the transaction may be fraudulent.
- Display the prediction in the Streamlit app.

## 🧠 Machine Learning Workflow

1. Enter transaction details in the application.
2. Numeric features are scaled using `StandardScaler`.
3. Transaction type is encoded using `OneHotEncoder`.
4. A Logistic Regression model makes the prediction.
5. The app displays whether the transaction may be fraudulent.

The project README describes the model as using balanced class weights.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Preparing transaction input data |
| NumPy | Numerical computing |
| Scikit-learn | Preprocessing and Machine Learning |
| Logistic Regression | Classification model |
| Streamlit | Interactive web application |
| Joblib | Loading the saved model pipeline |
| Jupyter Notebook | Data analysis and model training |

## 📂 Project Structure

```text
fraud-detection_app/
├── analysis_model.ipynb
├── fraud_detection.py
├── fraud_detection_pipeline.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/areeshashabbirbhatti/fraud-detection_app.git
```

### 2. Open the project folder

```bash
cd fraud-detection_app
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run fraud_detection.py
```

## 🚀 How to Use

1. Run the application.
2. Select the transaction type: PAYMENT, TRANSFER, CASH_OUT, or DEPOSIT.
3. Enter the transaction amount.
4. Enter the sender's old and new balances.
5. Enter the receiver's old and new balances.
6. Click **Predict** to view the result.

## 📁 Repository Files

| File | Description |
|---|---|
| `analysis_model.ipynb` | Data analysis and model training notebook |
| `fraud_detection.py` | Streamlit application |
| `fraud_detection_pipeline.pkl` | Saved trained preprocessing and prediction pipeline |
| `requirements.txt` | Required Python libraries |

## ⚠️ Important Note

This application is an educational project. Its predictions are estimates and should not be used as the sole basis for real financial decisions.

## 🔮 Future Improvements

- Evaluate the model on additional transaction data.
- Improve the user interface and result explanations.
- Add more model evaluation visualizations.
- Explore additional classification approaches.

## 👩‍💻 Author

**Areesha Bhatti**

Machine Learning Project

[View Repository on GitHub](https://github.com/areeshashabbirbhatti/fraud-detection_app)

---

⭐ If you find this project interesting, consider giving the repository a star!
