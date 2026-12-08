# DS3000 Course Project — Group 06: Bank Customer Churn

## 1. Problem

A retail bank wants to know ahead of time which customers are likely to close their accounts, so it can target them with retention offers. From each customer's profile and account details, we predict whether they **left the bank** (`Exited = 1`) or stayed (`Exited = 0`).

- **Task:** binary classification, imbalanced (about 20% of customers left)
- **Primary metric:** F1 on the churn class; recall, precision, ROC-AUC and PR-AUC are also reported. Accuracy alone is misleading because predicting "stayed" for everyone already scores about 80%.

## 2. Dataset

| Item | Value |
|---|---|
| Name | Bank Customer Churn (course dataset pool #13) |
| Source | Kaggle: [Kaggle – Bank Customers](https://www.kaggle.com/datasets/santoshd3/bank-customers) |
| Size | 10,000 customers × 14 columns |
| Target | `Exited` (1 = left the bank, 0 = stayed) |
| Licence | Specific licensing terms not provided on Kaggle. |

The raw CSV is **not** committed to this repository (see `data/README.md` for download instructions).

## 3. Repository structure

```text
DS3000_Bank_Churn_Group6.ipynb  # Main project notebook
README.md                     # Project documentation
requirements.txt              # Python dependencies
.gitignore                    # Files excluded from Git tracking
data/
  README.md                   # Dataset download instructions
  split_assignment.csv        # Frozen train/validation/test split
models/                       # Saved models, configurations and results
figures/                      # Generated figures and analysis results
artifacts/                    # Saved XGBoost model and configuration
```

## 4. Setup

Tested with Python 3.14.2.

```bash
git clone https://github.com/isabelletrudeau/DS3000-group6.git
cd DS3000-group6
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Open the repository in VS Code or Jupyter Notebook and select the Python environment created above.

## 5. Data placement

1. Download the CSV from the Kaggle page above (a free Kaggle login is required).
2. Put it in the `data/` folder. The notebook accepts `Churn_Modelling.csv` or `Churn_Modeling.csv`.
3. Keep `data/split_assignment.csv` in place. The notebook loads this frozen split instead of re-randomising, so results match ours.

## 6. How to run

1. Open `DS3000_Bank_Churn_Group6.ipynb` in VS Code or Jupyter Notebook.
2. Ensure `LOCK_APPROVED`, `RUN_TEST_ONCE` and `RUN_TA_COMPARISON` are set to `False` to preserve the locked finalist and saved test results.
3. Select **Restart Kernel and Run All**.
4. Execute the notebook from top to bottom. No additional scripts are required.

The finalist model and decision threshold are selected using the validation split in Section 16. The final held-out test evaluation is conducted in Section 18, followed by the final model comparisons in Section 19.

## 7. Expected runtime

A complete notebook execution is estimated to take approximately 2–5 minutes on a modern Windows laptop or desktop CPU using Python 3.14.2, excluding dependency installation and dataset download.

The most computationally intensive steps are the hyperparameter searches for the MLP (Section 12), Decision Tree and Random Forest (Section 13), and XGBoost (Section 14).

Runtime varies with hardware, Python environment, and available CPU resources. Previously saved final test results can be displayed without repeating the held-out test evaluation.

## 8. Final results

The tuned Random Forest was selected as the final model based on its validation F1 score. Using a decision threshold of 0.38, the model achieved the following results on the held-out test set:

| Metric | Test result |
|---|---:|
| F1 | 0.5755 |
| Recall | 0.7494 |
| Precision | 0.4671 |
| PR-AUC | 0.6580 |

## 9. Final commit

Results in the submitted notebook were produced from commit: `424bce29fcb309d97f6aef2dc87a1a53b9dd15d1`

## 10. Group members and contributions

| Member | Stage 1 | Stage 2 | Stage 3 |
|---|---|---|---|
| Isabelle Trudeau | Project setup, data loading and auditing | MLP implementation and hyperparameter tuning | MLP class weighting, model interpretation, conclusions and limitations |
| Nora Rawson | Preprocessing, baseline models and comparison | Decision Tree and Random Forest implementation and hyperparameter tuning | Random Forest reproducibility and fairness analysis |
| Marin Seeley | Feature engineering, data splitting and exploratory data analysis | XGBoost implementation and hyperparameter tuning | XGBoost leakage correction, pipeline timing and final model error analysis |
| Lucas Sousa | Initial conclusions and smoke testing | Hyperparameter optimization framework and model comparison | Finalist selection, decision threshold optimization, final test evaluation and results comparison |

## 11. Acknowledgements

This project uses NumPy, pandas, Matplotlib, scikit-learn and XGBoost.

Generative AI was used as a supplementary tool to assist with code development, debugging, technical clarification and documentation. The group members were responsible for methodological decisions, model evaluation, verification and interpretation of results.
