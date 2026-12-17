# Liver Disease Prediction Using Machine Learning

## Project Overview
This project explores the application of Machine Learning in predicting liver disease using clinical and biochemical patient parameters. A Random Forest Classification algorithm is used to analyse patient data and classify individuals into liver disease and non-liver disease categories.

## Objectives
- Analyse clinical and biochemical parameters associated with liver disease.
- Apply machine learning techniques for disease classification.
- Explore the potential of data-driven approaches in healthcare diagnostics.

## Dataset
The project uses the Indian Liver Patient Dataset, containing 583 patient records:
- 416 liver disease patient records.
- 167 non-liver disease patient records.

**Features include:**
- Age and Gender
- Total Bilirubin and Direct Bilirubin
- Alkaline Phosphatase
- Alanine Aminotransferase (ALT)
- Aspartate Aminotransferase (AST)
- Total Proteins
- Albumin
- Albumin and Globulin Ratio

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Random Forest Classifier

## Methodology
1. Dataset loading and exploration.
2. Data preprocessing and missing-value handling.
3. Gender encoding and feature preparation.
4. Exploratory Data Analysis (EDA).
5. Correlation analysis and heatmap visualization.
6. Splitting the dataset into training and testing sets (75:25).
7. Training the Random Forest Classification model.
8. Evaluating the model using classification metrics.

## Model Performance

**Accuracy: 65.52%**

| Evaluation Metric | Class 1 | Class 2 |
|---|---:|---:|
| Precision | 0.67 | 0.56 |
| Recall | 0.91 | 0.19 |
| F1-score | 0.77 | 0.29 |

The model demonstrates better classification performance for Class 1 than Class 2, indicating scope for improvement in identifying the minority class.

<img width="1627" height="1003" alt="image" src="https://github.com/user-attachments/assets/2eedce4a-0930-49f0-8c01-f5884bf6af90" />


## Key Learnings
- Understanding the application of machine learning in healthcare.
- Working with clinical and biochemical datasets.
- Performing data preprocessing and exploratory analysis.
- Implementing classification algorithms using Python.
- Evaluating machine learning models using performance metrics.

## Future Improvements
- Explore other classification algorithms.
- Address class imbalance using suitable techniques.
- Improve recall and overall model performance.
- Investigate explainable AI techniques for understanding model predictions.

## Disclaimer
This project is an academic machine learning exercise and is not intended for clinical diagnosis or medical decision-making.
