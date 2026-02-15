# 🏦 Loan Default Prediction using MLP

## 📌 Project Overview

This project builds an end-to-end Machine Learning pipeline to predict loan default using a Multi-Layer Perceptron (MLP) classifier.

The goal is to classify whether a loan applicant will default (1) or not (0) based on financial and demographic features.

---

## 📊 Dataset Features

The dataset contains the following features:

- Age
- Income
- LoanAmount
- CreditScore
- MonthsEmployed
- NumCreditLines
- InterestRate
- LoanTerm
- DTIRatio
- Education
- EmploymentType
- MaritalStatus
- HasMortgage
- HasDependents
- LoanPurpose
- HasCoSigner
- Default (Target Variable)

Target:
- `0` → No Default
- `1` → Default

---

## ⚙️ ML Pipeline

The project follows a complete ML lifecycle:

1. Data Cleaning
2. Feature Separation (Numerical & Categorical)
3. Encoding (OneHot / Ordinal Encoding)
4. Feature Scaling (StandardScaler)
5. Train-Test Split (Stratified)
6. Model Training (MLPClassifier)
7. Model Evaluation
8. Cross Validation

---

## 🧠 Model Used

Multi-Layer Perceptron (MLPClassifier)

Architecture Example:
- Hidden Layers: (64, 32)
- Activation: ReLU
- Solver: Adam
- Early Stopping Enabled

---

## 📈 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Cross Validation ROC-AUC

---

## 📊 Results

Performance metrics depend on dataset distribution, but typically:

- Strong ROC-AUC score
- Balanced precision-recall performance
- Good generalization via cross-validation

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 🚀 How to Run

1. Clone the repository

git clone https://github.com/yourusername/loan-default-prediction-mlp.git


2. Install dependencies



pip install -r requirements.txt


3. Run the notebook



Loan_default_MLP.ipynb


---

## 📌 Future Improvements

- Hyperparameter tuning with GridSearchCV
- SMOTE for class imbalance
- Feature selection
- SHAP model explainability
- Model deployment (Flask / Streamlit)

---

## 👨‍💻 Author

Devendra Kushwah  
Machine Learning & NLP Enthusiast
