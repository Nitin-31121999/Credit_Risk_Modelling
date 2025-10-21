# Credit Risk Modelling

## Project Overview
This project aims to build machine learning models to predict the credit risk of loan applicants. Using various financial and demographic features, the models classify applicants into risk categories to assist lending institutions in minimizing default losses.

## Dataset
The dataset contains detailed loan and credit information, including total loans, open and closed loans, missed payments, credit inquiries, monthly income, employment duration, and categorical variables such as marital status, education, and gender.

## Methodology
- **Data Cleaning:** Handling missing and invalid data.
- **Feature Selection:** Applied statistical tests and Variance Inflation Factor (VIF) to select relevant and non-collinear features.
- **Feature Encoding:** Label encoding and one-hot encoding for categorical variables.
- **Scaling:** Standardization of numerical attributes.
- **Modeling:** Built multiple classifiers including Random Forest, XGBoost, and Decision Tree.
- **Hyperparameter Tuning:** Performed grid search on parameters like learning rate, depth, and estimators.
- **Evaluation Metrics:** Accuracy, precision, recall, and F1-score across multiple risk classes.

## Usage Instructions
1. Install all required dependencies.
2. Load the dataset files (Excel format).
3. Run the notebook cells sequentially to perform preprocessing, feature engineering, model training, and evaluation.
4. Adjust hyperparameters within the notebook to tune models as needed.


## Key Results
- Best performance achieved by the XGBoost model with approximately 81% accuracy.
- Class-wise precision, recall, and F1 scores are reported to show detailed model evaluation.
- The model demonstrates a good balance between training and test accuracy indicating effective generalization.


