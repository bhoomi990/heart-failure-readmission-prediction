# Heart Failure 30-Day Readmission Prediction

An end-to-end machine learning study exploring whether a patient is likely to be readmitted within 30 days after discharge for heart failure. The project compares three classical classification algorithms and evaluates performance with metrics suited to an imbalanced classification problem.

> **Important:** This is an educational machine-learning project, not a clinical decision-support system. The dataset and model must not be used to make medical decisions. Verify the dataset's provenance and suitability before interpreting its results as real-world clinical evidence.

## Project overview

- **Task:** Binary classification of 30-day readmission
- **Dataset:** 12,000 records and 36 columns, as documented in the project
- **Target prevalence:** Approximately 30% readmitted, as documented in the project
- **Models:** Logistic Regression, K-Nearest Neighbors (KNN), and Decision Tree
- **Workflow:** Exploratory analysis, preprocessing, leakage checks, cross-validation, hyperparameter tuning, and model comparison

## Results

The following values are the test-set results currently recorded for this project:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.895 | 0.852 | 0.786 | 0.818 | 0.956 |
| KNN | 0.839 | 0.909 | 0.515 | 0.658 | 0.934 |
| Decision Tree | 0.844 | 0.749 | 0.724 | 0.736 | 0.899 |

**Best overall model in the recorded comparison:** Logistic Regression.

Accuracy alone can be misleading when classes are imbalanced, so precision, recall, F1-score, and ROC-AUC are included to provide a broader view. These results should be interpreted in the context of the dataset, split strategy, and validation process.

## Repository contents

| File | Description |
|---|---|
| `Heart_Failure_Readmission_Project.ipynb` | Main notebook containing the analysis and model workflow |
| `dataset_12000_records.csv` | Dataset used by the notebook |

## Tech stack

- Python
- Jupyter Notebook / Google Colab
- pandas
- scikit-learn
- Matplotlib

## Run the project

1. Clone or download this repository.
2. Open `Heart_Failure_Readmission_Project.ipynb` in Jupyter Notebook or Google Colab.
3. Make the CSV file available in the notebook environment.
4. Update the notebook's data path if necessary.
5. Run the notebook cells from top to bottom.

For a local environment, install the main dependencies:

```bash
pip install pandas scikit-learn matplotlib jupyter
```

## Suggested next steps

- Add a reproducible environment file and fixed random seeds.
- Include a confusion matrix and class-wise evaluation.
- Document the exact train/test split and cross-validation setup.
- Add feature-importance or model-interpretability analysis.
- Document the dataset source, licensing, and any synthetic or anonymized nature of the records.

## Author

**Bhoomi Jain**  
GitHub: [@bhoomi990](https://github.com/bhoomi990)
