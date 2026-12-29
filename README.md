# Online Shoppers Purchasing Intention Prediction

## Project Overview

Online shopping has become a major part of everyday life. With the growth of e-commerce, understanding customer behavior has become increasingly important for online businesses. Knowing what makes visitors more likely to buy something can help companies improve their websites, marketing strategies, and customer experience.

In this project, I use machine learning techniques to analyze online shopping behavior and predict whether a website visitor is likely to make a purchase during a session.

The dataset contains information about 12,330 sessions from an online shopping website. Each row represents one session, and the target variable is `Revenue`, which indicates whether a purchase was made or not.

This is a binary classification problem with two possible outcomes:

- `True`: The visitor made a purchase.
- `False`: The visitor did not make a purchase.

## Dataset Description

The dataset contains 18 input features and one target variable (`Revenue`). These features describe different aspects of visitors' behavior and website activity.

They can be divided into the following groups:

| **Feature Group** | **Description** |
| ------------------------------- | --------------------------------------------------------------- |
| Administrative | Number of administrative pages visited and time spent on them |
| Informational | Number of informational pages visited and time spent on them |
| Product Related | Number of product-related pages visited and time spent on them |
| Website Analytics | BounceRates, ExitRates, and PageValues |
| Time-related | Month, SpecialDay, and Weekend |
| Visitor and Traffic Information | Browser, Region, OperatingSystems, TrafficType, and VisitorType |

## Project Goals

The main goal is to build a classification model that can predict purchasing intention based on visitors' browsing behavior.

To achieve this, I:

- Explored the dataset and examined its features.
- Analyzed customer behavior using data visualization.
- Checked for missing values, duplicates, and possible outliers.
- Applied suitable preprocessing techniques.
- Investigated the class imbalance problem.
- Used feature selection to identify relevant features.
- Applied dimensionality reduction and examined whether it improved the results.
- Trained and compared different classification algorithms.
- Tuned model parameters to improve performance.
- Evaluated the models using several classification metrics.

## Machine Learning Models

The following classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)

Hyperparameter tuning was also performed for selected models using `RandomizedSearchCV` and `GridSearchCV`.

## Model Evaluation

Since the dataset contains considerably more sessions without purchases than sessions with purchases, accuracy alone may not be sufficient to evaluate the models.

For this reason, the following metrics were used:

- **Accuracy:** Measures the overall proportion of correctly classified observations.
- **Precision:** Measures how many predicted purchases were actual purchases.
- **Recall:** Measures how many actual purchases were correctly identified by the model.
- **F1 Score:** Represents the harmonic mean of Precision and Recall.

These metrics help compare the models and understand how well they identify visitors who actually make a purchase.

## Model Training and Evaluation

After completing the preprocessing and feature selection steps, several classification algorithms were trained and evaluated to predict whether an online shopping session would result in a purchase.

Four experimental scenarios were considered to investigate the effects of feature selection and SMOTE on model performance:

1. **Selected Features + SMOTE:** Models were trained using selected features after applying SMOTE to the training data.
2. **Selected Features without SMOTE:** Models were trained using selected features without oversampling.
3. **All Features + SMOTE:** Models were trained using all available features after applying SMOTE to the training data.
4. **All Features without SMOTE:** Models were trained using all available features without oversampling.

The purpose of these experiments was to compare the effects of feature selection and class balancing on classification performance.

### Results and Discussion

The dataset is imbalanced, with approximately 84.5% non-purchasing sessions and 15.5% purchasing sessions. Therefore, identifying the minority class (actual purchases) is an important part of the evaluation.

The results show a substantial difference between the experiments with and without SMOTE.

In the selected-features experiment with SMOTE, Logistic Regression achieved the highest F1 Score (**0.6769**) and a Recall of **0.7844**. This indicates a relatively good balance between identifying actual purchases and limiting incorrect purchase predictions.

In contrast, without SMOTE, several models struggled to identify purchasing sessions. For example, MLP and SVM achieved an F1 Score of zero in the selected-features experiment. Despite an Accuracy of approximately 84.47%, these models failed to identify any positive instances. This illustrates why Accuracy alone can be misleading when working with imbalanced datasets.

In the experiment using all features without SMOTE, SVM achieved the highest Accuracy (**89.74%**) and Precision (**72.89%**), while Logistic Regression achieved the highest F1 Score (**0.6269**). This suggests that the model with the highest Accuracy is not necessarily the best choice for identifying potential purchasing customers.

### Conclusion

Overall, the experiments highlight the importance of handling class imbalance when predicting online purchase intention.

The results from the selected-features experiment suggest that applying SMOTE can improve the models' ability to identify purchasing sessions. However, this improvement may come with a trade-off in Accuracy and Precision.

Among the evaluated models, Logistic Regression trained with selected features and SMOTE achieved the highest F1 Score (**0.6769**) and a Recall of **0.7844**. Therefore, it is a promising candidate when identifying potential purchasing customers is a priority.

On the other hand, SVM trained with all features without SMOTE achieved the highest Accuracy (**89.74%**) and Precision (**72.89%**), making it a possible choice when overall classification accuracy and the reliability of positive predictions are more important.

These findings suggest that model selection should depend on the business objective rather than relying on Accuracy alone.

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