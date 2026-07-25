# Credit Risk Prediction for Housing Loan Approval

An end-to-end Machine Learning project that predicts whether a loan applicant is at **Good** or **Bad** credit risk using the **German Credit Risk Dataset**. The project performs comprehensive data preprocessing, exploratory data analysis, feature engineering, model comparison, and hyperparameter tuning to identify the best-performing classifier for housing loan risk assessment.

---

## Project Overview

Financial institutions must evaluate an applicant's creditworthiness before approving a housing loan. This project develops a binary classification model that predicts the applicant's credit risk using demographic and financial attributes.

The workflow includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Outlier Detection & Removal
- Feature Encoding
- Hyperparameter Tuning
- Model Training
- Performance Evaluation
- Best Model Selection

---

## Dataset

**Dataset:** German Credit Risk Dataset

https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk

### Target Variable

- **Risk**
  - Good
  - Bad

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- Joblib
- Jupyter Notebook

---

## Exploratory Data Analysis

The dataset was analyzed using various visualization techniques including:

- Dataset information
- Missing value analysis
- Duplicate record detection
- Statistical summary
- Histograms
- Count plots
- Box plots
- Violin plots
- Scatter plots
- Correlation Heatmap
- Feature distribution analysis

The EDA helped identify important features influencing credit risk and understand relationships among customer attributes.

---

## Data Preprocessing

The preprocessing pipeline includes:

- Handling missing values
- Removing unnecessary columns
- Label Encoding categorical variables
- Saving encoders using Joblib
- Train-Test Split
- Outlier analysis
- Data cleaning

---

## Machine Learning Models

The following supervised learning models were trained and compared:

- Decision Tree Classifier
- Random Forest Classifier
- Extra Trees Classifier
- XGBoost Classifier

Each model was optimized using **GridSearchCV (5-Fold Cross Validation)**.

---

## Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

The best-performing model was selected based on evaluation metrics and prediction performance.

---

## Project Structure

```
Credit-Risk-Prediction/
│
├── Risk_modelling.ipynb
├── README.md
├── random_forest_model.pkl
├── target_encoder.joblib
└── german_credit_data.csv
```

---

## Workflow

1. Load Dataset
2. Explore Dataset
3. Data Cleaning
4. Feature Analysis
5. Correlation Analysis
6. Outlier Detection
7. Encode Categorical Features
8. Train/Test Split
9. Hyperparameter Tuning
10. Train Multiple Models
11. Evaluate Models
12. Select Best Model
13. Predict Credit Risk

---

## Evaluation Metrics

The project compares all models using:

- Confusion Matrix
- Precision
- Recall
- F1 Score
- Accuracy
- Classification Report

This enables objective comparison of different machine learning algorithms for credit risk prediction.

---

##  Project Outcome

Developed a complete machine learning pipeline capable of predicting whether a housing loan applicant belongs to the **Good Risk** or **Bad Risk** category.

The project demonstrates:

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Model Optimization
- Binary Classification
- Comparative Model Evaluation
