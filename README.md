# 📘 Credit Risk Prediction – Machine Learning Project

## 📌 Project Overview
This project implements a complete **Machine Learning pipeline** on a **Credit Risk dataset** to predict whether an applicant is likely to **default on a loan**.

The work was completed as part of a **Machine Learning Lab Final Examination**, focusing on applying multiple ML algorithms and comparing their performance.

---

## 📊 Dataset Description
The dataset contains applicant-level financial and demographic information, including:

- Age  
- Gender  
- Employment Type  
- Annual Income  
- Credit Score  
- Loan Amount & Duration  
- Monthly Expenses  
- Expected Repayment  
- **Default Risk (Target Variable)**  

---

## ⚙️ Technologies Used
- Python  
- Pandas & NumPy  
- Scikit-learn  
- TensorFlow / Keras  
- VS Code Notebook  

---

## 🔧 Data Preprocessing
The following preprocessing steps were performed:

- Removed identifier (ID) columns  
- Handled categorical variables using **One-Hot Encoding**  
- Scaled numerical features using **StandardScaler**  
- Split the dataset into **training and testing sets**

---

## 🤖 Machine Learning Models Implemented
The following models were trained and evaluated:

- Linear Regression (baseline & performance analysis)  
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest (Ensemble Learning)  
- Artificial Neural Network (ANN)

---

## 🧠 Artificial Neural Network (ANN)
The ANN model was designed with the following configuration:

- Fully connected neural network  
- **ReLU activation** in hidden layers  
- **Sigmoid activation** for binary classification  
- Optimizer: **Adam**  
- Loss Function: **Binary Crossentropy**

---

## 📈 Clustering
- **K-Means clustering** was applied to group applicants with similar financial behavior  
- Clustering was performed **prior to classification** to analyze hidden data patterns

---

## 📊 Model Evaluation
Models were evaluated using the following metrics:

- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  

This evaluation strategy ensures **fair comparison**, especially for **imbalanced datasets**.

---

## 🚀 Key Learnings
- Importance of proper data preprocessing  
- Limitations of Linear Regression for classification tasks  
- Benefits of ensemble learning methods  
- Power of ANN in capturing complex, non-linear patterns  

---

## 📁 Repository Structure
- ├── credit_risk_dataset.csv
- ├── credit_risk_ml_project.ipynb
- ├── README.md

---

## 📌 Author
**M Faseeh Qamar**  
BS Computer Science  
Machine Learning Enthusiast
