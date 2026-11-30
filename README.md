# DS3000 Course Project — Group 06: Bank Customer Churn

<!-- TODO before submission: fill every [TODO] below and delete these comments -->

## 1. Problem

A retail bank wants to know ahead of time which customers are likely to close their accounts, so it can target them with retention offers. From each customer's profile and account details, we predict whether they **left the bank** (`Exited = 1`) or stayed (`Exited = 0`).

- **Task:** binary classification, imbalanced (about 20% of customers left)
- **Primary metric:** F1 on the churn class; recall, precision, ROC-AUC and PR-AUC are also reported. Accuracy alone is misleading because predicting "stayed" for everyone already scores about 80%.

## 2. Dataset

| Item | Value |
|---|---|
| Name | Bank Customer Churn (course dataset pool #13) |
| Source | Kaggle: `santoshd3/bank-customers` — [TODO: paste full URL] |
| Size | 10,000 customers × 14 columns |
| Target | `Exited` (1 = left the bank, 0 = stayed) |
| Licence | [TODO: copy the licence shown on the Kaggle page] |

The raw CSV is **not** committed to this repository (see `data/README.md`).

## 3. Repository structure

```
DS3000_Project_Group06.ipynb   # the single authoritative notebook (run top to bottom)
README.md                      # this file
requirements.txt               # pinned dependencies
data/
  README.md                    # how to download and place the dataset
  split_assignment.csv         # frozen train/validation/test split, keyed by CustomerId
models/                        # [TODO: list saved configs/checkpoints, or delete this line]
figures/                       # [TODO: confirm folder name used for saved figures]
```

## 4. Setup

Tested with Python [TODO: version, e.g. 3.11].

```bash
git clone [TODO: repo URL]
cd DS3000-group6
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

**Google Colab:** open the notebook from GitHub, then upload the CSV into a `data/` folder using the Files panel before running.

## 5. Data placement

1. Download the CSV from the Kaggle page above (a free Kaggle login is required).
2. Put it in the `data/` folder. The notebook accepts `Churn_Modelling.csv` or `Churn_Modeling.csv`.
3. Keep `data/split_assignment.csv` in place. The notebook loads this frozen split instead of re-randomising, so results match ours.

## 6. How to run

1. Open `DS3000_Project_Group06.ipynb` in Jupyter, VS Code or Colab.
2. Select **Restart Kernel and Run All** (Colab: **Runtime → Run all**).
3. Run the cells in order, top to bottom. No other scripts are needed.

The test split is used once, in Section [TODO: section number of the final test evaluation], after the finalist and its decision threshold were fixed on the validation split.

## 7. Expected runtime

About [TODO] minutes for a full run on [TODO: machine, e.g. "a standard Colab CPU runtime"]. The longest steps are the hyperparameter searches in Sections [TODO].

## 8. Final results

[TODO after the test run: one line naming the finalist model and its test F1 / recall / precision / PR-AUC, and the decision threshold used.]

## 9. Final commit

Results in the submitted notebook were produced from commit: `[TODO: paste hash]`

## 10. Group members and contributions

| Member | Contribution |
|---|---|
| Isabelle Trudeau | [TODO] |
| Nora Rawson | [TODO] |
| Marin Seeley | [TODO] |
| Lucas Sousa | [TODO] |

## 11. Acknowledgements

Libraries: NumPy, pandas, Matplotlib, scikit-learn, XGBoost. [TODO: disclose any generative-AI assistance, as required by the course policy.]

