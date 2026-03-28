# Titanic Survival Prediction

This project analyzes the Titanic dataset and builds a machine learning model to predict whether a passenger survived the disaster.

## Project Overview

The project is divided into two main parts:

1. **Exploratory Data Analysis (EDA)**  
   In the EDA notebook, I explored the Titanic dataset to understand the structure of the data, the distribution of key variables, and the relationship between features and survival.  
   The analysis included:
   - checking basic dataset information
   - exploring missing values
   - visualizing survival patterns
   - examining the effect of features such as sex, passenger class, age, fare, and embarkation point

2. **Modeling and Evaluation**  
   In the modeling notebook, I performed data preprocessing and built a baseline logistic regression model.  
   The workflow included:
   - selecting useful features
   - handling missing values
   - encoding categorical variables with one-hot encoding
   - splitting the dataset into training and test sets
   - training a logistic regression model
   - evaluating the model with accuracy, confusion matrix, and classification report
   - interpreting model coefficients

## Dataset

The project uses the Titanic dataset from Kaggle.

### Main target
- `Survived`: whether the passenger survived or not

### Features used in modeling
- `Pclass`
- `Age`
- `SibSp`
- `Parch`
- `Fare`
- `Sex`
- `Embarked`

### Features excluded from the baseline model
- `Cabin`
- `Name`
- `PassengerId`
- `Ticket`

These columns were excluded because they were either too complex, too sparse, or not useful for a simple baseline model.

## Data Preprocessing

The following preprocessing steps were applied:

- Missing values in `Age` were filled using the median
- Missing values in `Embarked` were filled using the mode
- Categorical features `Sex` and `Embarked` were encoded using one-hot encoding
- The dataset was then split into training and testing sets

## Model

A **logistic regression** model was used as the baseline classification model.

## Evaluation Results

The model achieved an **accuracy of 0.81** on the test set.

Additional evaluation included:
- confusion matrix
- classification report
- coefficient interpretation

The results showed that the model performed reasonably well for both classes, with slightly better performance on non-surviving passengers than surviving passengers.

## Key Findings

From the coefficient analysis, the most important predictors of survival were:

- **Sex**: male passengers had a much lower probability of survival
- **Pclass**: passengers in lower classes were less likely to survive
- **Fare**: higher fares were associated with a higher survival probability

Other variables such as age, SibSp, Parch, and embarkation point had weaker effects in this baseline model.

## Files

- `EDA.ipynb` — exploratory data analysis notebook
- `Titanic_Model.ipynb` — preprocessing, modeling, evaluation, and interpretation
- `project_summary.md` — Chinese project reflection and summary

## Conclusion

This project provides a complete beginner-friendly machine learning workflow on the Titanic dataset, from data exploration to model interpretation.  
The baseline logistic regression model achieved solid performance and helped identify the most important survival-related features.

## Limitations

This model used only a small set of features and simple preprocessing.  
It did not include potentially informative variables such as `Cabin`, `Name`, or family-related engineered features.  
More advanced preprocessing and model tuning could improve performance.

## Future Improvements

Possible next steps include:
- feature engineering, such as extracting titles from `Name`
- creating family size features
- trying more advanced models such as Random Forest or XGBoost
- tuning hyperparameters
- comparing multiple models for better performance