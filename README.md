# Bank Customer Churn Prediction using ANN

## Project Overview

This project focuses on predicting whether a bank customer will leave the bank or continue using its services using an **Artificial Neural Network (ANN)**.

It is a Binary Classification problem implemented using Python, TensorFlow, and Keras. The project includes data preprocessing, exploratory data analysis, feature engineering, model building, hyperparameter tuning, and performance evaluation.

## Problem Statement

Customer churn is a major challenge for banks. Identifying customers who are likely to leave helps financial institutions understand customer behavior and improve customer retention strategies.

The objective is to build a machine learning model that predicts whether a customer will exit the bank based on their demographic and banking-related information.

## Dataset Information

- Dataset: Bank Customer Churn Records
- Total Records: 10,000
- Total Original Features: 14
- Target Variable: `Exited`
- Problem Type: Binary Classification

### Features Used

- CreditScore
- Geography
- Gender
- Age
- Tenure
- Balance
- NumOfProducts
- HasCrCard
- IsActiveMember
- EstimatedSalary
- Satisfaction Score
- Card Type
- Point Earned

Target:
- Exited (0 = Customer stays, 1 = Customer leaves)

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Keras Tuner

## Project Workflow

### 1. Data Loading and Cleaning
- Imported the dataset using Pandas.
- Removed unnecessary columns such as RowNumber, CustomerId, Surname, and Complain.

### 2. Exploratory Data Analysis (EDA)
- Examined dataset structure using `df.info()`.
- Checked missing values and duplicate records.
- Analyzed the dataset before model training.

### 3. Feature Engineering and Preprocessing
- Applied Label Encoding to Gender and Card Type.
- Applied One-Hot Encoding to Geography.
- Separated independent and dependent variables.
- Applied Standard Scaling to numerical features.

### 4. Train-Test Split
- Training Data: 80%
- Testing Data: 20%
- Used stratified sampling to maintain target class distribution.

### 5. ANN Model Building
Built a baseline Artificial Neural Network using:
- Input Layer
- Hidden Layer with 64 neurons and ReLU activation
- Hidden Layer with 32 neurons and ReLU activation
- Output Layer with 1 neuron and Sigmoid activation

Optimizer: Adam

Loss Function: Binary Crossentropy

Evaluation Metric: Accuracy

### 6. Hyperparameter Tuning
Used Keras Tuner with Random Search to find suitable model hyperparameters.

Parameters explored:
- Number of hidden layers
- Number of neurons
- Activation functions
- Dropout rates
- Learning rate

Also implemented Early Stopping to help prevent unnecessary training and overfitting.

### 7. Model Evaluation
Evaluated the tuned ANN model using test data and compared its performance with the baseline model.

## Model Performance

| Metric | Baseline ANN | Tuned ANN |
|---|---:|---:|
| Training Accuracy | 86.59% | 86.16% |
| Validation Accuracy | 85.00% | 85.50% |
| Test Accuracy | 85.95% | 86.10% |
| Test Loss | 0.4750 | 0.3421 |

The tuned model achieved approximately **86.10% test accuracy**.

## Final Prediction

The tuned ANN model is used to predict customer churn.

- `0` → Customer will stay.
- `1` → Customer will leave.

## Project Structure

```text
bank-customer-churn-prediction/
│
├── Bank_Customer_Churn_Prediction.ipynb
├── Customer-Churn-Records.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/bank-customer-churn-prediction.git
```

2. Navigate to the project directory:

```bash
cd bank-customer-churn-prediction
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Bank_Customer_Churn_Prediction.ipynb` and run the cells.

## Future Improvements

- Experiment with additional ANN architectures.
- Improve model performance through further hyperparameter optimization.
- Perform detailed evaluation using Precision, Recall, F1-score, and ROC-AUC.
- Develop a web application for interactive customer churn prediction.

## Author

**Mansi Nakum**

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!
