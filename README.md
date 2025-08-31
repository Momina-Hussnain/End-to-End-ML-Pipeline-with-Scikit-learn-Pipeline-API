# End-to-End-ML-Pipeline-with-Scikit-learn-Pipeline-API
Built a production-ready ML pipeline using Scikit-learn to predict customer churn on the Telco dataset. The pipeline includes preprocessing (scaling &amp; encoding), model training (Logistic Regression &amp; Random Forest), hyperparameter tuning (GridSearchCV), and export with joblib for reuse.
# 📊 Customer Churn Prediction – End-to-End ML Pipeline

## 🚀 Project Overview
This project builds a **production-ready Machine Learning pipeline** to predict customer churn using the **Telco Customer Churn dataset**.  
The pipeline leverages **Scikit-learn's Pipeline API** for preprocessing, training, hyperparameter tuning, and exporting a reusable model.

---

## 📂 Dataset
Telco Customer Churn dataset  
- Features: Customer demographics, account info, and service usage  
- Target: `Churn` (Yes/No → 1/0)

---

## 🔧 Tech Stack
- Python 🐍  
- Scikit-learn  
- Pandas / NumPy  
- Joblib  

---

## 🛠️ Workflow
1. **Data Preprocessing**
   - Handle numeric & categorical features
   - Scaling (StandardScaler) + Encoding (OneHotEncoder)  
2. **Pipeline Construction**
   - Combine preprocessing + model in a single Scikit-learn `Pipeline`  
3. **Model Training**
   - Logistic Regression  
   - Random Forest  
4. **Hyperparameter Tuning**
   - GridSearchCV for model optimization  
5. **Evaluation**
   - Accuracy & F1 Score  
6. **Export**
   - Save trained pipeline with `joblib`  

---

## 📊 Results
- Best Model: `RandomForestClassifier` (usually performs best)  
- Accuracy: ~ **0.80 – 0.85**  
- F1 Score: ~ **0.70 – 0.75**  
