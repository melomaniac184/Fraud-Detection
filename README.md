# Fraud Detection in Financial Transactions

This project applies the complete data science workflow — from **data cleaning, exploratory data analysis (EDA), and feature engineering** to **model training, evaluation, and business recommendations**.  

The dataset contains **6.3M+ financial transactions**, with the goal of detecting fraudulent activity.  
Using Logistic Regression and Random Forest, the project achieved strong results, with **Random Forest reaching a ROC-AUC of 0.98**.

---

## 📊 Project Workflow

1. **Data Cleaning**
   - Removed duplicates and unnecessary columns (`nameOrig`, `nameDest`).
   - Encoded the categorical column `type`.
   - Checked and handled class imbalance.

2. **Exploratory Data Analysis (EDA)**
   - Analyzed distribution of fraud vs non-fraud transactions.
   - Explored fraud by transaction type (`TRANSFER`, `CASH_OUT`).
   - Visualized fraud transaction amounts vs non-fraud.

3. **Feature Engineering**
   - One-hot encoded categorical features.
   - Removed redundant balance columns.
   - Scaled numerical features where required.

4. **Model Training**
   - Logistic Regression (with class weights).
   - Random Forest Classifier (balanced, 200 trees).
   - Compared performance on accuracy, precision, recall, F1-score, and ROC-AUC.

5. **Model Evaluation**
   - Classification reports and confusion matrices.
   - ROC Curves & AUC Scores.
   - Feature Importance plots.

6. **Insights & Recommendations**
   - Fraud is concentrated in **TRANSFER** and **CASH_OUT** transactions.
   - Fraudulent cases generally involve **larger amounts**.
   - Recommendations:
     - Real-time fraud detection for high-value transactions.
     - Enforce transaction limits and two-factor authentication (2FA).
     - Continuously retrain the model on new data.

---

## 🚀 Results

- **Logistic Regression ROC-AUC:** 0.92  
- **Random Forest ROC-AUC:** 0.98  
- Key predictors of fraud:
  - Transaction `amount`  
  - Transaction `type`  
  - Sender’s balance (`oldbalanceOrg`)  

---

## 🛠️ Tech Stack

- **Python** (Pandas, NumPy, Matplotlib, Seaborn)  
- **Scikit-learn** (Logistic Regression, Random Forest, metrics)  
- **Jupyter Notebook**  

---
## 📎 Dataset

⚠️ Note: The original dataset contains **6.3M+ financial transactions**, which is too large to be uploaded to GitHub.  

For demonstration purposes, this repository includes a smaller **sample dataset (10,000 rows)** saved as `fraud_sample.csv`.  
All analysis in the notebook runs on this sample so it can be executed quickly.

The full dataset was provided as part of the project task and is not hosted here due to size limitations.

---

## 📌 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/fraud-detection.git
