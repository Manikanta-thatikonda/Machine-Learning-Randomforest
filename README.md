# Machine Learning-Randomforest

## Credit Card Fraud Detection Using Random Forest

## About the Project

This project focuses on detecting fraudulent credit card transactions using Machine Learning. It explores transaction patterns and uses the Random Forest algorithm to classify transactions as genuine or fraudulent.

The main goal of this project is to understand how machine learning can help identify suspicious transactions, especially when fraudulent transactions are much less common than genuine ones.

## Dataset

The original dataset contains 284,807 transactions across 31 columns. It includes 28 numerical features (`V1` to `V28`), transaction time, transaction amount and the target variable (`Class`).

- **Class 0:** Genuine transaction
- **Class 1:** Fraudulent transaction

| Transaction type | Records |
|---|---:|
| Genuine | 284,315 |
| Fraudulent | 492 |
| Total | 284,807 |

To make the analysis more manageable, I selected 500 genuine transactions and combined them with all 492 fraudulent transactions.

## Analysis

I used Python to explore the dataset and understand the distribution of genuine and fraudulent transactions. I checked for missing values, visualized numerical features using boxplots and applied the IQR method to cap outliers.

I separated the input features from the target variable and used Random Over Sampling to balance the classes. I then trained a Random Forest Classifier using an 80:20 train-test split.

To evaluate and improve the model, I performed 10-fold cross-validation and used RandomizedSearchCV to explore different hyperparameters, including the number of trees, maximum tree depth, splitting criterion and maximum features.

## Skills Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Data Cleaning, Exploratory Data Analysis (EDA), Outlier Detection, IQR Method, Class Imbalance Handling, Random Over Sampling, Random Forest Classification, Cross Validation and Hyperparameter Tuning.

## Outcome

This project gave me practical experience in working with an imbalanced dataset and building a classification model for a real-world financial problem.

I learned how to explore transaction data, handle class imbalance, train a Random Forest model and experiment with different hyperparameters. It also helped me understand why model evaluation is important when fraudulent transactions are rare.

**Tools:** Python | Jupyter Notebook | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Imbalanced-learn
