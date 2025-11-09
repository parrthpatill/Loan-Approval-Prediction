# Loan Approval Prediction

---

## Member Information

Name of Student: Patil Parth Balaji 
Roll No: 2023BIT602 
Role / Work Done: Developed the complete project including data preprocessing, visualization, feature engineering, model training, resampling, and evaluation.

---

## Project Title
Loan Approval Prediction using Machine Learning

---

## Project Description

### Overview
This project predicts whether a loan application should be approved or rejected based on applicant information such as income, education, employment status, loan amount, and credit history. 
It applies machine learning algorithms to automate and improve decision-making processes used by financial institutions.

---

### Workflow Summary

Step 1: Data Cleaning 
- Filled missing values using median for numerical data and mode for categorical data. 
- Removed irrelevant features such as Loan_ID. 
- Visualized and analyzed outliers using boxplots.

Step 2: Data Visualization 
- Used Seaborn and Matplotlib to explore data distributions and relationships. 
- Visualized categorical features like Gender, Marital Status, Education, and Property Area. 
- Created a correlation heatmap to understand relationships between numerical variables.

Step 3: Feature Engineering 
- Added a new feature named Total_Applicant_Income. 
- Applied log transformations to normalize skewed numerical features. 
- Removed unnecessary columns to simplify the dataset.

Step 4: Data Encoding 
- Used Label Encoding to convert categorical data into numeric form. 
- Replaced values like "3+" in Dependents with numeric equivalents.

Step 5: Model Building 
- Trained multiple machine learning models:
  - Logistic Regression 
  - Decision Tree Classifier 
  - Random Forest Classifier 
  - K-Nearest Neighbors (KNN) 
- Evaluated models using accuracy score, cross-validation, and classification reports.

Step 6: Handling Class Imbalance 
- Identified imbalance in the target variable Loan_Status. 
- Applied RandomOverSampler from the imbalanced-learn library to balance the dataset. 
- Retrained all models with the balanced data for fairer performance comparison.

Step 7: Model Evaluation and Visualization 
- Compared model accuracies using bar charts. 
- Displayed confusion matrices for all models to analyze correct and incorrect predictions.

---

## Technologies and Libraries Used

Programming Language: Python 
Libraries Used: 
- pandas and numpy for data manipulation 
- matplotlib and seaborn for data visualization 
- scikit-learn for model training and evaluation 
- imbalanced-learn for handling class imbalance 

---

## Model Performance Summary

Model Accuracy (After Resampling):  
- Logistic Regression: ~81%  
- Decision Tree: ~78%  
- Random Forest: ~85%  
- K-Nearest Neighbors: ~77%

The Random Forest Classifier achieved the best accuracy and generalization after resampling.

---

## Purpose
The project demonstrates how proper data preprocessing, feature engineering, and handling class imbalance can significantly improve the accuracy of machine learning models. 
It showcases a practical application of machine learning in developing an automated loan approval system that can assist financial institutions in making unbiased and data-driven decisions.

---

## Final Outcome
- Cleaned and preprocessed dataset ready for modeling. 
- Successfully trained and compared multiple machine learning models. 
- Balanced target variable to eliminate bias. 
- Random Forest identified as the most accurate and stable model. 
- Visualization of model accuracy and confusion matrices for final evaluation.

---


