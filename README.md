# Customer churn prediction 

A machine learning project that classifies the predicts whether a customer is likely to leave a telecommunications company

## Project Overview

The main objective is to identify customers who may stop using the company's services so that businesses can better understand customer behaviour and develop customer retention strategies.

## Objectives

- Analyse customer information and service usage.
- Perform data cleaning and preprocessing.
- Explore relationships between customer features and churn.
- Build and compare multiple classification models.
- Optimize model performance using GridSearchCV.
- Evaluate the final model using classification metrics

## Dataset

Kaggle dataset link:

[IBA Telco Customer Churn ](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)


## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn



## Project Workflow

1. **Data loading and inspection** — load the CSV and inspect its shape, columns, data types, missing values, duplicates, and target distribution.
2. **Exploratory Data Analysis** — examine the dataset, distributions, missing values, and relationships.
3. **Data cleaning** — Handle missing values, convert `TotalCharges` into `numeric ` format and remove unnecessary columns
4. **Feature Engineering** — Create additional useful features such as `ServiceCount`
5. **Data Splitting** — Divide the dataset into training and testing sets.
6. **Preprocessing** — Apply numerical imputation, standardization, categorical imputation and one-hot encoding
7. **Model training** — train and compare:
   - Logistic Regression
   - Decision Tree
   - Random Forest
8. **Evaluation** — compare accuracy, precision, recall, F1-score, confusion matrices.
9. **Cross-Validation** — Evaluate model performance using 5-fold cross-validation
10. **Hyperparameter tuning** — use `GridSearchCV` to find suitable Random Forest hyperparameters.
11. **Prediction** — test the final pipeline on new.
12. **Final Evaluation** — Evaluate the tuned model on unseen test data.


## Suggested Repository Structure ([This is not my current project structure])

Customer Churn Prediction/
    data/
        Dataset.csv
    notebooks/
        notebook.ipynb
    models/
        model.pkl
    README.md
    requirements.txt


## Author

**Mehedi Hasan**

- GitHub: [mehedihasan-tech1](https://github.com/mehedihasan-tech1)
- LinkedIn: [Mehedi Hasan](https://www.linkedin.com/in/mehedi-hasan-918b54430/)


