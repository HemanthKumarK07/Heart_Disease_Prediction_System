
# ❤️ Heart Disease Prediction System

A Machine Learning project that predicts whether a patient is at risk of heart disease using clinical parameters. The project compares multiple machine learning algorithms and uses **CatBoost** as the primary prediction model due to its superior performance.

---

## 📌 Project Overview

This project aims to assist in the early detection of heart disease by analyzing patient health data and predicting the likelihood of heart disease. The model is trained on a heart disease dataset and enhanced with feature engineering techniques to improve prediction accuracy.

---

## 🚀 Features

- Data preprocessing and scaling
- Feature engineering
- Comparison of multiple ML algorithms
- CatBoost as the primary prediction model
- Confusion Matrix visualization
- Feature Importance visualization
- User input prediction system
- Simple and beginner-friendly implementation

---

## 🧠 Machine Learning Models Used

- Decision Tree
- Random Forest
- XGBoost
- **CatBoost (Main Model)**

---

## 📊 Feature Engineering

The project creates additional features such as:

- Stress Index
- Blood Pressure Ratio
- Cholesterol Ratio
- Estimated Slope

These engineered features help improve the prediction performance of the model.

---

## 📂 Dataset Features

The dataset contains the following medical attributes:

- Age
- Sex
- Chest Pain Type (cp)
- Resting Blood Pressure (trestbps)
- Cholesterol (chol)
- Fasting Blood Sugar (fbs)
- Resting ECG (restecg)
- Maximum Heart Rate (thalach)
- Exercise Induced Angina (exang)
- Oldpeak
- Slope
- Number of Major Vessels (ca)
- Thal
- Target (Heart Disease)

---

## 📈 Visualizations

The project generates:

- Confusion Matrix
- Feature Importance Graph

These visualizations help evaluate model performance and identify the most influential features.

---

## ⚙️ Workflow

1. Load Dataset
2. Data Preprocessing
3. Feature Engineering
4. Feature Scaling
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Visualization
9. User Prediction

---

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- CatBoost

---

## ▶️ How to Run

1. Open the notebook in Google Colab.
2. Mount Google Drive.
3. Place the dataset (`heart.csv`) in the specified directory.
4. Run all cells sequentially.
5. Enter patient details when prompted.
6. View the prediction result.

---

## 📁 Project Structure

```
Heart_Disease_Prediction/
│── Heart_disease_prediction.ipynb
│── heart.csv
│── README.md
│── requirements.txt
```

---

## 📌 Future Improvements

- Web application deployment using Flask or Streamlit
- Real-time patient prediction
- Better UI for user interaction
- Hyperparameter tuning
- Model deployment on cloud platforms

---

## 👨‍💻 Author

**Hemanthkumar Kumaravel**

GitHub: https://github.com/HemanthKumar07
