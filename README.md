
# DataMedics – Diabetes Readmission Prediction

A machine learning project designed to predict hospital readmission among diabetic patients using patient information and medical history.

## Project Overview

DataMedics was developed as a university group project for the Learning from Data course.

The project analyzes a dataset of 10,000 patient records and compares seven machine learning algorithms to predict hospital readmission.

## Features

- Exploratory Data Analysis (EDA)
- Missing value handling
- Data preprocessing and feature engineering
- Feature selection and dimensionality reduction
- Data leakage prevention
- Hyperparameter tuning with GridSearchCV
- Stratified 5-fold cross-validation
- Model comparison and performance evaluation
- Data visualization and result interpretation

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting
- Bernoulli Naive Bayes

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Key Findings

- The dataset contains 10,000 patient records.
- 39.65% of patients were readmitted.
- Random Forest was selected as the final model based on cross-validation performance.
- Logistic Regression provided competitive results with lower computational cost and greater interpretability.
- Test ROC-AUC scores ranged approximately from 0.65 to 0.70.

## Project Structure

- `DataMedics_Full_Project.ipynb` – Complete machine learning workflow
- `10kDiabetes.csv` – Dataset
- `DataMedics_Final_Report.pdf` – Detailed project report
- `DataMedics_Presentation.pptx` – Project presentation

## Getting Started

Clone the repository:

```bash
git clone https://github.com/tarikemiryilmaz/DataMedics-Diabetes-Readmission-Prediction.git
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `DataMedics_Full_Project.ipynb` and run the cells.

## Contributors

- Tarık Emir Yılmaz
- Nazlı Agcabay
- Zehra Alatas

## Academic Purpose

Developed as part of the Learning from Data course in Software Engineering at Fatih Sultan Mehmet Vakif University.

This project is intended for educational and research purposes and is not designed for clinical use.

