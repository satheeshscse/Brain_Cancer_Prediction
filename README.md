# Brain Cancer Prediction using Logistic Regression

## Overview
This Python project predicts whether a patient may have brain cancer using a Logistic Regression model. It uses patient health-related data and machine learning techniques to classify patients as **Cancer Detected** or **Normal Condition**.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

## Required Libraries
Install the required libraries using:

```bash
pip install pandas matplotlib scikit-learn
```

## Dataset Used
The program reads data from:

`brain_cancer_data.csv`

The dataset should contain the following columns:
- Age
- Headache
- MRI_Score
- Tumor_Size
- Cancer (Target label)

## Features

### 1. Load Dataset
- Loads patient data using Pandas.

### 2. Data Preparation
- Selects input features:
  - Age
  - Headache
  - MRI Score
  - Tumor Size
- Sets target variable:
  - Cancer

### 3. Train-Test Split
- Splits dataset into:
  - 80% Training data
  - 20% Testing data

### 4. Machine Learning Model
- Uses **Logistic Regression** for prediction.
- Trains the model using training data.

### 5. Prediction
- Predicts whether a patient has cancer or not.
- Example patient input:
  - Age = 42
  - Headache = 5
  - MRI Score = 80
  - Tumor Size = 4

### 6. Accuracy Evaluation
- Measures model accuracy using `accuracy_score()`.

### 7. Data Visualization
Displays a bar chart for:
- Cancer Patients
- Normal Patients

## Output Example
The program displays:
- Dataset loaded successfully
- Model trained successfully
- Predictions on test data
- Accuracy score
- Brain cancer detection result
- Bar chart visualization

## How to Run
1. Install required libraries.
2. Place `brain_cancer_data.csv` in the same folder.
3. Save the code as `brain_cancer_prediction.py`.
4. Run the script.

```bash
python brain_cancer_prediction.py
```

## Sample Analysis
This project helps in:
- Medical data analysis
- Disease prediction
- Binary classification
- Visualizing patient condition distribution

## Conclusion
This project is useful for beginners to understand machine learning classification using Logistic Regression for healthcare prediction.
