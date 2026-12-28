# PHQ-9 and GAD-7 Severity Classification in Bangladeshi Office Employees

Code for the paper "Hybrid Ensemble Learning for PHQ-9 and GAD-7 Severity Classification in Bangladeshi Office Employees: A Structured Survey Approach".

## Contents

- `workplace_phq9_gad7_experiments.ipynb`: preprocessing, repeated splits, tuning, ablation, cross-validation, TabNet and FT-Transformer, significance tests, and feature importance, with recorded outputs.

## How to run

1. Install the packages: `pip install pandas openpyxl scikit-learn xgboost catboost torch pytorch-tabnet matplotlib scipy`
2. Place the survey file beside the notebook as `survey_responses.xlsx`.
3. Run the notebook from top to bottom.

The recorded results used Python 3.13, scikit-learn 1.9.1, XGBoost 3.5.0, CatBoost 1.2.10, and PyTorch 2.10.0 on a CPU. Random seeds are 42 to 51.

## Data

The survey responses are not included, because combinations of demographic and workplace variables could allow respondents to be re-identified. Requests for access may be sent to the corresponding author, Nyme Ahmed (nyme.ahmed@aiub.edu).

## Note

The models are for research only. They are not suitable for diagnosis or employment decisions.
