# HEART-HEALTH-PREDICTION-USING-MACHINE-LEARNING
# HEART HEALTH PREDICTION USING MACHINE LEARNING

3c-11 (actually 5c-11 but studying this subject with 3c-11)

Pahulpreet Singh Reen
102203007

Heart Health Prediction Using Machine Learning
Python

Machine Learning (UML501)
DR RAMAN GOYAL SIR



1. INTRODUCTION

Heart disease is one of the major health concerns worldwide. Early identification of possible heart disease can help in taking timely medical advice and preventive measures.

This project uses machine learning techniques to analyse patient health-related data and predict the possibility of heart disease based on the available attributes.

2. OBJECTIVE

The main objectives of this project are:

- To analyse a heart disease dataset.
- To clean and preprocess the available data.
- To explore relationships between different health attributes.
- To apply machine learning classification algorithms.
- To compare model performance using accuracy and cross-validation.
- To identify a suitable machine learning model for heart disease prediction.

 3. DATASET DESCRIPTION

The project uses the `heart.csv` dataset.

The dataset contains:
- 303 records (rows).
- 14 columns (features and target).
- Both categorical and numerical attributes.
- A `Target` column representing the presence or absence of heart disease.

4. DATA PREPROCESSING

The following preprocessing operations are performed:

- Checking the dataset for missing values.
- Identifying null values in different columns.
- Removing rows containing missing values.
- Exploring data types and statistical information.
- Converting categorical attributes into dummy variables using Pandas.

5. EXPLORATORY DATA ANALYSIS AND VISUALIZATION

Data visualization is performed to understand the dataset and identify patterns.

The project includes:
- Heart disease distribution.
- Correlation analysis.
- Age-based disease probability visualization.
- Categorical data visualization.
- Continuous data visualization.
- Analysis of relationships between patient attributes and the target variable.

6. MACHINE LEARNING METHODOLOGY

The project applies the following machine learning algorithms:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Decision Tree
4. Random Forest

Recursive Feature Elimination (RFE) is also used for feature selection.

The dataset is divided into training and testing sets using a 75:25 ratio.

 7. MODEL EVALUATION

The models are evaluated using:

- Training accuracy.
- Testing accuracy.
- Confusion Matrix.
- Classification Report.
- 10-fold Cross-Validation.

These evaluation techniques help compare the performance of the implemented machine learning algorithms.

8. RESULTS AND CONCLUSION

The project compares multiple machine learning algorithms for predicting heart disease.

Cross-validation is also performed to evaluate model performance across different data splits.

Based on the original project analysis, Logistic Regression is reported as a suitable model for this dataset.

The project demonstrates how machine learning can be applied to healthcare-related data analysis and prediction.

**Important Note:** This project is for educational purposes and is not intended to replace professional medical diagnosis.

 9. TECHNOLOGIES AND LIBRARIES USED

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

10. PROJECT FILES

| File | Description |
| Heart Health.ipynb | Main Jupyter Notebook containing the implementation |
| heart.csv | Dataset used for analysis and model training |
| README.md 

11. HOW TO RUN THE PROJECT (GOOGLE COLAB)

1. Open [Google Colab](https://colab.research.google.com/).
2. Sign in using your Google account.
3. Click on File → Upload Notebook
4. Select and upload the `Heart Health.ipynb` file.
5. Once the notebook opens, upload the `heart.csv` dataset using the Files section on the left side of Google Colab.
6. Make sure the dataset is uploaded successfully.
7. If any required library is missing, install it using a code cell with the appropriate `pip install` command.
8. Execute the notebook cells sequentially by clicking the Run button or selecting Runtime → Run all.
9. Wait for all cells to execute successfully.
10. View the generated visualizations, model results, accuracy scores and evaluation outputs.

Note: Google Colab provides a cloud-based Python environment, so installing Python or Jupyter Notebook locally is not required.



Submitted By:Pahulpreet Singh Reen  
Roll Number:102203007
