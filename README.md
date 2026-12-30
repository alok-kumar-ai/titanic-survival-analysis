# Titanic Survival Analysis

Exploratory data analysis and a Logistic Regression model to predict passenger survival on the Titanic dataset.

## Objective

Understand which passenger characteristics were associated with survival and build a baseline classification model.

## Dataset

- 891 passengers, 12 columns
- Overall survival rate: 38.4%
- Source: [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic)

## Key findings

- Female passengers survived at 74.2%, compared with 18.9% for male passengers.
- Survival by ticket class: First class 63.0%, Second class 47.3%, Third class 24.2%.
- Predicting that nobody survived would already give about 61.6% accuracy, so the model must be judged against that baseline.

## Model

- Logistic Regression with one-hot encoding for categorical features
- Missing age values filled with the median; missing embarked values filled with the mode
- Train/test split: 80/20
- **Accuracy: 80.4%**
- Confusion matrix: `[[98, 12], [23, 46]]`
- Largest error type: 23 actual survivors predicted not to survive

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Next improvements

- Extract titles from passenger names
- Create family-size features
- Compare Random Forest and other models
- Use cross-validation for more reliable evaluation

## Notebook

The full analysis is in [`01-titanic-survival-analysis.ipynb`](01-titanic-survival-analysis.ipynb). It is also published on [Kaggle](https://www.kaggle.com/code/alokkumarsingh3050/titanic-survival-eda-logistic-regression-80-4).
