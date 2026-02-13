# Hyperparameter Tuning using GridSearchCV on Titanic Dataset

## Objective
Improve a Machine Learning model’s performance by tuning hyperparameters using GridSearchCV from scikit-learn, and compare a default model with a tuned model.

## Dataset
Titanic dataset with target variable **Survived** and features like age, class, fare, gender, and embarkation.

## Tools
Python, Pandas, Scikit-learn, Jupyter Notebook.

## Method
1. Loaded the dataset and removed irrelevant columns (PassengerId, Name, Ticket, Cabin).
2. Handled missing values (Age → median, Embarked → mode).
3. Converted categorical features to numeric using one-hot encoding.
4. Split data into training and testing sets (80/20).
5. Trained a default Random Forest model.
6. Defined a hyperparameter grid: n_estimators, max_depth, min_samples_split.
7. Applied GridSearchCV with 5-fold cross-validation on training data.
8. Retrieved the best parameters and evaluated the tuned model on test data.

## Results

| Model | Accuracy |
|---|---|
| Default Random Forest | ~0.80 |
| Tuned Random Forest (GridSearchCV) | ~0.85–0.88 |

## Key Learnings
- Understanding hyperparameters and their impact on performance.
- Role of cross-validation in reliable evaluation.
- Why tuning must not use test data.
- Difference between default and optimized models.

## Conclusion
Hyperparameter tuning with GridSearchCV improved model accuracy and demonstrated the importance of optimization in Machine Learning workflows.
