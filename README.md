# Online Shoppers Purchasing Intention Prediction

## Project Overview

Online shopping has become a major part of everyday life. With the growth of e-commerce, understanding customer behavior has become increasingly important for online businesses. Knowing what makes visitors more likely to buy something can help companies improve their websites, marketing strategies, and customer experience.

In this project, I will use machine learning techniques to analyze online shopping behavior and predict whether a website visitor is likely to make a purchase during a session.

The dataset contains information about 12,330 sessions from an online shopping website. Each row represents one session, and the target variable is `Revenue`, which indicates whether a purchase was made or not.

This is a binary classification problem with two possible outcomes:

- `True`: The visitor made a purchase.
- `False`: The visitor did not make a purchase.

## Dataset Description

The dataset contains 18 input features and one target variable (`Revenue`). These features describe different aspects of visitors' behavior and website activity.

They can be divided into the following groups:

| Feature Group | Description |
|---|---|
| Administrative | Number of administrative pages visited and time spent on them |
| Informational | Number of informational pages visited and time spent on them |
| Product Related | Number of product-related pages visited and time spent on them |
| Website Analytics | BounceRates, ExitRates, and PageValues |
| Time-related | Month, SpecialDay, and Weekend |
| Visitor and Traffic Information | Browser, Region, OperatingSystems, TrafficType, and VisitorType |

## Project Goals

The main goal is to build a classification model that can predict purchasing intention based on visitors' browsing behavior.

To achieve this, I will:

- Explore the dataset and understand the features.
- Analyze customer behavior using data visualization.
- Check for missing values, duplicates, and possible outliers.
- Apply suitable preprocessing techniques.
- Investigate the class imbalance problem.
- Use feature selection to identify the most important features.
- Apply dimensionality reduction and examine whether it improves the results.
- Train and compare different classification algorithms.
- Tune model parameters to improve performance.
- Select the best-performing model based on evaluation metrics.

## Machine Learning Models

The following classification algorithms will be implemented and compared:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)

I will also experiment with additional models, such as Random Forest and XGBoost, to see whether they can achieve better results.

## Model Evaluation

Since the dataset contains more sessions without purchases than sessions with purchases, accuracy alone may not be enough to evaluate the models.

For this reason, I will use the following metrics:

- Accuracy
- Precision
- Recall
- F1-score

These metrics will help compare the models and understand how well they identify visitors who actually make a purchase.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- Jupyter Notebook

## Project Structure

The project is organized into separate notebooks so that each stage of the analysis can be followed more easily.

```text
online-shoppers-purchase-prediction/
│
├── data/
│   └── raw/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_preprocessing.ipynb
│   ├── 04_feature_selection.ipynb
│   ├── 05_model_training.ipynb
│   └── 06_model_evaluation.ipynb
│
├── src/
├── results/
├── requirements.txt
└── README.md
```
