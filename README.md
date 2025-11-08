# Employee Churn Prediction

Predict whether an employee will leave the company using machine learning.

---

## **Project Overview**

Employee attrition is a major concern for companies. This project uses machine learning to predict whether employees are likely to leave based on HR data, including demographics, job role, salary, and satisfaction levels.

**Dataset:** IBM HR Employee Attrition dataset (1470 records, 34 features)  
**Target Variable:** `Attrition` (Yes/No)

---

## **Technologies & Libraries**

- Python 3.x
- Pandas, Numpy
- Scikit-learn
- Seaborn, Matplotlib
- RandomForestClassifier, LogisticRegression

---

## **Steps in the Project**

1. **Data Loading & Exploration**  
   - Checked missing values, data types, distributions  

2. **Data Cleaning & Preprocessing**  
   - Dropped irrelevant columns (`EmployeeNumber`, `StandardHours`)  
   - Encoded categorical variables using `pd.get_dummies()`  
   - Scaled numeric features with `StandardScaler`  

3. **Train-Test Split**  
   - Split data into training (80%) and testing (20%) sets  

4. **Model Training**  
   - Trained Random Forest Classifier and Logistic Regression  
   - Evaluated models using Accuracy, Precision, Recall, F1-score, ROC-AUC  

5. **Feature Importance**  
   - Identified top features contributing to employee attrition  

6. **Prediction on New Employees**  
   - Built functionality to predict if a new employee will leave or stay  

---

## **How to Run**

```bash
# Clone the repository
git clone https://github.com/SethumR/employee-churn-prediction.git

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
