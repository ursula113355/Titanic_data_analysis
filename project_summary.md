# Project Objective
- Build a model on the Titanic dataset to predict passenger survival rates.

# Data Overview
- The dataset size is (891, 12).
- The age and cabin columns have many missing values, and embarked has two missing values.

# Feature Selection
- All columns except Cabin, Name, PassengerId, and Ticket were selected.
- Cabin was excluded because its format is complex, containing both letters and numbers, and it has many missing values, making it unsuitable as input for a baseline model.
- Name and Ticket are also relatively complex, while PassengerId is just a random ID number, so they were not used.

# Missing Value Handling
- The median of age was used to fill missing values in that column.
- The mode of Embarked was used to fill missing values in that column.

# Encoding Method
- One-hot encoding was applied to Sex and Embarked.
- drop_first=True was used.
- The purpose was to avoid the dummy variable trap.
- After one-hot encoding, some of the newly generated columns were of boolean type (bool), which can be used directly in the model.

# Model Training
- The data was split into a training set (80%) and a test set (20%).
- A logistic regression model was imported.
- The model was trained on the training set.
- The model was evaluated on the test set.

# Model Evaluation
- Accuracy: 0.81
- The model predicted non-survivors more accurately than survivors.

# Feature Interpretation
- Sex had the greatest impact on survival, followed by passenger class.
- Male passengers and those in lower passenger classes had a lower chance of survival.
- Passengers who paid higher fares had a higher chance of survival.

# Project Conclusion
- Each selected feature had an impact on survival, with sex being the most influential factor.

# Limitations and Future Improvements
- This project did not use features such as Cabin, Name, and Ticket, so the model can still be improved further.
- In the future, more feature engineering and more complex models can be tried to improve prediction performance.

# Personal Takeaways
- Learned how to handle missing values.
- Gained an introduction to building and training models.
- Developed a basic understanding of logistic regression.
- Found that, compared with simply plotting charts, modeling can more quickly reveal which features are more important.
