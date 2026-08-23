# Customer Churn Prediction

## Project Overview

This project implements an end-to-end Machine Learning solution for predicting customer churn.

The objective is to demonstrate the complete Machine Learning lifecycle, including:

- Exploratory Data Analysis (EDA)
- Data cleaning
- Missing value handling
- Feature engineering
- Categorical feature encoding
- Feature scaling
- Outlier treatment
- Machine Learning model training
- Hyperparameter tuning
- Model evaluation
- Model selection
- Model deployment using Streamlit

## Dataset

The project uses the IBM Telco Customer Churn dataset.

The dataset contains customer information such as:

- Demographics
- Tenure
- Contract type
- Internet service
- Payment method
- Monthly charges
- Total charges
- Additional services
- Churn status

The target variable is `Churn`.

## Machine Learning Workflow

The project follows this workflow:

1. Load the dataset
2. Perform Exploratory Data Analysis
3. Handle missing values
4. Convert appropriate data types
5. Remove unnecessary identifiers
6. Perform feature engineering
7. Split the dataset into training and testing sets
8. Treat outliers
9. Encode categorical variables
10. Scale numerical variables
11. Train multiple Machine Learning models
12. Perform hyperparameter tuning
13. Compare model performance
14. Select the best model
15. Save the trained model
16. Deploy the model using Streamlit

## Models Used

Three Machine Learning algorithms were evaluated:

1. Logistic Regression
2. Random Forest
3. Gradient Boosting

Both baseline and tuned versions were evaluated.

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

## Model Results

The best-performing model based primarily on ROC-AUC was:

**Tuned Gradient Boosting**

Performance:

- Accuracy: 79.49%
- Precision: 65.34%
- Recall: 48.40%
- F1 Score: 55.61%
- ROC-AUC: 84.57%

The tuned Gradient Boosting model achieved the highest ROC-AUC among the evaluated models.

## Best Hyperparameters

The selected Gradient Boosting model used:

- Learning rate: 0.05
- Maximum depth: 3
- Minimum samples split: 5
- Number of estimators: 100

## Project Structure

```text
Customer-Churn-Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── models/
│   └── churn_model.pkl
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore