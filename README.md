# Customer Churn Prediction

## Project Overview
This project uses Machine Learning to predict customer churn and identify customers who are likely to leave a service.

## Project Objectives
- Analyze customer data.
- Explore factors associated with customer churn.
- Compare multiple Machine Learning models.
- Evaluate model performance.
- Identify customers at risk of churning.

## Models Used
- Logistic Regression
- Random Forest
- Decision Tree
- Gradient Boosting

## Final Model
**Logistic Regression**

The classification threshold was selected using the validation dataset.

- Selected threshold: 0.58
- Accuracy: 76.37%
- Precision: 54.11%
- Recall: 72.19%
- F1-score: 61.86%
- ROC-AUC: 0.8428
- PR-AUC: 0.6331

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Notebook

[Open Customer Churn Prediction in Google Colab](https://colab.research.google.com/drive/1mYpg1E6FALj9CKlW0lgmrsZICd9nMVnP)

## Conclusion
The Logistic Regression model achieved a recall of 72.19%, identifying a substantial proportion of customers who churned in the test dataset.
