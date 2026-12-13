# Feature Engineering & Preprocessing Pipeline

## Project Overview
This project implements a reusable and leak-free machine learning preprocessing pipeline using Python and Scikit-Learn.

The Titanic dataset is used to demonstrate preprocessing techniques for numerical and categorical features.

## Objectives
- Handle missing values using SimpleImputer.
- Scale numerical features using StandardScaler.
- Encode categorical features using OneHotEncoder.
- Combine transformations using ColumnTransformer.
- Prevent data leakage using train-test splitting.
- Train a Random Forest classifier.
- Perform feature importance analysis.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Google Colab

## Dataset
Titanic dataset retrieved from OpenML.

## Machine Learning Workflow
1. Load the dataset.
2. Analyze missing values.
3. Select features and target.
4. Split training and testing data.
5. Build numerical preprocessing pipeline.
6. Build categorical preprocessing pipeline.
7. Combine transformations using ColumnTransformer.
8. Train Random Forest classifier.
9. Evaluate model performance.
10. Perform feature importance analysis.
11. Save the trained pipeline.

## Data Leakage Prevention
All preprocessing transformations are fitted only on training data through Scikit-Learn Pipeline.

## Expected Outcome
A reusable machine learning pipeline that handles missing values, encoding, scaling, and model training.

## Author
Nivetha Venkatachalam
