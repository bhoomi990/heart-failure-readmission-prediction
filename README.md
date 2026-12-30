# heart-failure-readmission-prediction
Predicting 30-day heart failure readmission using Logistic Regression, KNN and Decision Tree (Python, scikit-learn)
# Heart Failure 30-Day Readmission Prediction

Predicts whether a heart failure patient will be readmitted within 30 days of discharge.

## Dataset
12,000 patient records, 36 columns. 30% of patients were readmitted.

## What I did
- Explored the data and checked for data leakage
- Encoded and scaled features using a scikit-learn pipeline
- Trained Logistic Regression, KNN and Decision Tree
- Tuned hyperparameters with 5-fold cross-validation
- Compared class weights and decision thresholds

## Results (test set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.895 | 0.852 | 0.786 | 0.818 | 0.956 |
| KNN | 0.839 | 0.909 | 0.515 | 0.658 | 0.934 |
| Decision Tree | 0.844 | 0.749 | 0.724 | 0.736 | 0.899 |

**Best model:** Logistic Regression.

## How to run
Open the notebook in Google Colab, upload the CSV, set its path in `read_csv`, and select Run all.

## Tools
Python, pandas, scikit-learn, Matplotlib
