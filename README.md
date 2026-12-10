# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project focuses on identifying fraudulent credit card transactions using machine learning techniques. The objective is to distinguish between genuine and fraudulent transactions by analyzing transaction details, customer information, merchant risk factors, and security-related indicators.

The project was developed as part of the Kaggle Playground Series 2026 competition.

## Problem Statement

Credit card fraud is a major challenge in digital payment systems. Detecting suspicious transactions accurately is important for reducing financial losses and improving transaction security.

This project uses historical transaction data to build a binary classification model that predicts the probability of a transaction being fraudulent.

## Dataset

The dataset was provided through the Kaggle Playground Series competition.

- Training records: 699,960
- Testing records: 299,984
- Input features: 24
- Target variable: `is_fraud`

The target variable represents:
- `0` – Genuine transaction
- `1` – Fraudulent transaction

*Note: Dataset CSV files are not included in this repository. Download them from the Kaggle competition page.*

## Tools and Technologies

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn, CatBoost
- **Platform:** Kaggle

## Project Workflow

1. Data Loading and Initial Inspection
2. Data Cleaning and Understanding
3. Exploratory Data Analysis (EDA)
4. Fraud Distribution Analysis
5. Feature Analysis and Comparison
6. Training and Validation Split
7. CatBoost Classification Model
8. Model Evaluation using ROC-AUC
9. Test Data Prediction
10. Kaggle Submission File Generation

## Exploratory Data Analysis

The exploratory analysis examined transaction patterns, fraud distribution, numerical variables, categorical variables, and security-related indicators.

Some key observations:

- Fraudulent transactions represented approximately 1.67% of the training dataset.
- Gift Card and Crypto Exchange transactions showed relatively higher fraud rates among merchant categories.
- Transactions with IP-country mismatches showed a higher observed fraud rate.
- CVV retry count, merchant risk score, and velocity score showed noticeable differences between genuine and fraudulent transactions.
- Transactions involving billing-shipping mismatches and foreign transactions also showed higher observed fraud rates.

These observations helped identify potentially useful features for model development.

## Machine Learning Model

**Algorithm: CatBoost Classifier**

CatBoost was selected because it works effectively with structured datasets and supports categorical features directly.

Model configuration:
- Iterations: 500
- Learning Rate: 0.05
- Depth: 7
- Evaluation Metric: ROC-AUC
- Random State: 42

## Model Performance

| Evaluation Metric | Score |
|---|---:|
| Validation ROC-AUC | **0.943365** |

The model was evaluated using an 80:20 training-validation split with stratification to maintain the fraud class distribution.

The final model was trained on the complete training dataset and used to generate fraud probabilities for the test dataset.

## How to Run the Project

1. Clone this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Download the competition datasets from Kaggle.
4. Place the CSV files in the project directory.
5. Open the Jupyter Notebook:

```bash
jupyter notebook
```

6. Run the notebook cells sequentially.

## Kaggle Competition

**Competition:** Playground Series - Season 6, Episode 11: Predicting Credit Card Fraud

[View Kaggle Competition](https://www.kaggle.com/competitions/playground-series-s6e11)

## Future Improvements

- Experiment with additional machine learning algorithms.
- Perform hyperparameter tuning.
- Explore feature importance and model interpretability.
- Compare model performance using different validation strategies.
- Improve predictive performance through feature engineering.

## Author

**Durgeshwari Patil**

