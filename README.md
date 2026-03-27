# Regression-model-for-reactivity-prediction-in-Indian-Coal-Classification

This project focuses on building a machine learning regression model to predict the reactivity of Indian coal samples based on their physicochemical properties.
Reactivity is an important parameter in coal utilization processes such as combustion, gasification, and pyrolysis, and accurate prediction helps in efficient energy management and industrial optimization.
The dataset was converted from (30,6) to (110,6) via oversampling, while keeping in mind that the first 4 rows made a sum of 100, since it was basically in percentage format...combined with the surface area column, we had the target column as "Reactivity".
Gradient Boosting regressor was taken as the training regression model for this dataset with best parameters found via hyperparameter tuning using Optuna.


