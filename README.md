# 🩺 Disease Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

A **machine learning–based healthcare prediction system** that analyzes patient vital signs and predicts possible diseases using multiple ML algorithms. The project compares model performance and identifies the most accurate predictor.

---


## 📌 Project Overview

This system predicts diseases based on **patient health monitoring data**, including:

* ❤️ **Heart Rate (bpm)**
* 🫁 **SpO₂ Level (%)**
* 🩸 **Systolic Blood Pressure (mmHg)**
* 🩸 **Diastolic Blood Pressure (mmHg)**
* 🌡️ **Body Temperature (°C)**
* 🚨 **Fall Detection**
* ⚠️ **Health Alert Indicators**

The system preprocesses data, trains multiple machine learning models, evaluates performance, and predicts disease outcomes.

---

## 🎯 Objectives

✔ Predict disease using patient vital signs
✔ Compare multiple machine learning models
✔ Identify most influential health parameters
✔ Provide prediction for new patient data
✔ Evaluate model performance using standard metrics

---

## 🧠 Machine Learning Models

The following algorithms were implemented and compared:

* 📈 **Logistic Regression**
* 🌲 **Random Forest Classifier**
* ⚡ **XGBoost Classifier**
* 🔍 **Support Vector Machine (SVM)**
* 👥 **K-Nearest Neighbors (KNN)**

---

## ⚙️ Methodology

### 🔹 Data Preprocessing

* Missing value handling
* Column cleaning and renaming
* Feature selection
* Label encoding (categorical variables)
* Feature scaling using **StandardScaler**
* Outlier treatment using **IQR method**
* Train-test split (**80% training / 20% testing**)

---

### 🔹 Model Training & Evaluation

Each model evaluated using:

* **Accuracy**
* **Precision**
* **Recall**
* **F1 Score**
* **Confusion Matrix**

---

### 🔹 Feature Analysis

* Vital sign distribution visualization
* Feature importance comparison
* Prediction distribution analysis

---

## 📊 Results

📌 Model accuracy ranged between **91% – 96%**

🏆 **Best Model → Random Forest (~95.8% accuracy)**

### Key Insights

* SpO₂ and blood pressure are highly influential features
* Tree-based models perform best for nonlinear health data
* Dataset quality significantly impacts predictions

---

## 🔮 Prediction Function

Use this function to predict disease from new patient data:

```python
predict_new(
    hr, spo2, sys_bp, dia_bp, temp,
    fall, data_acc,
    hr_alert, spo2_alert, bp_alert, temp_alert
)
```

Returns the **predicted disease category**.

---

## 📂 Dataset

Healthcare Monitoring Dataset (Kaggle)

https://www.kaggle.com/datasets/gourangomandal/patient-data-healthcare-monitoring-system

---

## 🛠️ Technologies Used

| Category         | Tools               |
| ---------------- | ------------------- |
| Programming      | Python              |
| Data Processing  | Pandas, NumPy       |
| Visualization    | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn        |
| Boosting         | XGBoost             |
| Environment      | Jupyter Notebook    |

---

## ▶️ How to Run

### 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/disease-prediction.git
```

### 2️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### 3️⃣ Run Notebook

Open:

```
Disease_Prediction_model.ipynb
```

Run all cells.

---

## 📌 Future Improvements

🚀 Web app deployment (Streamlit / Flask)
🚀 Real-time IoT patient monitoring
🚀 Deep learning model integration
🚀 Larger clinical datasets
🚀 Doctor validation system

---

## 👩‍💻 Authors

**Deepanshi Goyal**
**Saanvi Vashist**

---

## 📚 References

* Scikit-learn Documentation → https://scikit-learn.org
* XGBoost Documentation → https://xgboost.readthedocs.io
* Kaggle Healthcare Monitoring Dataset

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
