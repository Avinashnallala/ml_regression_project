# 💰 Insurance Charges Prediction using Machine Learning

## 📌 Project Overview

This project predicts **medical insurance charges** based on demographic and health-related features such as age, BMI, smoking status, and region.
A **Linear Regression model** is used to estimate the charges.

---

## 🎯 Problem Statement

Medical insurance costs vary based on several factors.
The objective of this project is to build a machine learning model that can accurately predict insurance charges.

---

## 📊 Dataset Information

* Dataset: Insurance Dataset
* Total Records: 1338

### Features:

* Age
* Sex
* BMI
* Children
* Smoker
* Region

### Target:

* Charges (Insurance Cost)

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## ⚙️ Data Preprocessing

* Converted categorical features using **Label Encoding**
* Applied **One-Hot Encoding** for region column
* Performed **Feature Scaling (StandardScaler)**
* Split data into **Training (80%) and Testing (20%)**

---

## 🤖 Model Used

* Linear Regression

---

## 📈 Model Performance

* Evaluation Metric: **R² Score**

👉 **R² Score: 0.72**

The model explains approximately **72% of the variance** in insurance charges.

---

## 📊 Visualization

A scatter plot is used to compare:

* Actual values vs Predicted values

If predictions are accurate, points lie close to a straight line.

---

## 📷 Output Example

(Add your plot screenshot here)

---

## 📁 Project Structure

Insurance-Charges-Prediction/
│── insurance.csv
│── insurance_prediction.ipynb
│── README.md

---

## ▶️ How to Run

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
pip install pandas numpy scikit-learn matplotlib
jupyter notebook

---

## 🔍 Key Insights

* Smoking has a major impact on insurance charges
* BMI and age significantly influence cost
* Linear Regression performs well for this dataset

---

## 🚀 Future Improvements

* Use advanced models (Random Forest, XGBoost)
* Perform hyperparameter tuning
* Handle outliers for better accuracy
* Deploy using Streamlit

---

## 👨‍💻 Author

**Avinash**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
