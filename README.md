# Credit Card Fraud Detection

## Overview
This project builds a **machine learning model to detect fraudulent credit card transactions**. Since fraud cases are rare compared to legitimate transactions, the project focuses on handling **highly imbalanced datasets** and improving fraud detection performance.

---

## Dataset
The dataset contains anonymized credit card transaction data.

**Features**

- `V1–V28` – PCA transformed features  
- `Time` – Time elapsed between transactions  
- `Amount` – Transaction amount  
- `Class` – Target variable  
  - `0` → Legitimate transaction  
  - `1` → Fraudulent transaction  

---

## Project Workflow

1. Data Loading & Exploration  
2. Exploratory Data Analysis (EDA)  
3. Data Preprocessing & Feature Scaling  
4. Handling Class Imbalance using **SMOTE**  
5. Model Training  
6. Model Evaluation  

---

## Models Used

- Balanced Random Forest  
- LightGBM  

---

## Evaluation Metrics

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- ROC-AUC  

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Imbalanced-learn (SMOTE)  
- LightGBM  
- Matplotlib  
- Seaborn  

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/credit-card-fraud-detection.git