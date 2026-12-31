# Final Project Statistical Machine Learning B Kelompok 4 
A comparative study of four machine learning classifiers that predict whether a sepsis patient survives hospitalization, using only three features: age, sex, and septic episode number.

## Key Findings

- All four models perform almost identically, with a test ROC-AUC of about 0.71. The more complex models give no meaningful improvement over Logistic Regression.
- Age is by far the most important feature in every model. Sex and episode number contribute very little.
- At the selected thresholds, the models detect 75–78% of deaths, but only 11–12% of patients flagged as high risk actually died.

## Repository Structure

| Path | Contents |
|---|---|
| `SML_Kelompok_4_Preprocessing_&_EDA.ipynb` | Data checks, exploratory analysis, train/test split, and scaling |
| `SML_Kelompok_4_LR_XGB_MLP.ipynb` | Logistic Regression (baseline), XGBoost, and Multilayer Perceptron, with a comparison of the three |
| `SML_Kelompok_4_EBM.ipynb` | Explainable Boosting Machine (EBM) and its interpretation |
| `raw data/` | Original primary and validation cohort files |
| `clean data/` | Train and test sets, in original and scaled versions |

The notebooks are best read in the order listed.

## Data

| Variable | Description |
|---|---|
| `age_years` | Age in years (0–100) |
| `sex_0male_1female` | Sex (0 = male, 1 = female) |
| `episode_number` | Septic episode number (1–5) |
| `hospital_outcome_1alive_0dead` | Target (1 = alive, 0 = dead) |

The classes are highly imbalanced: 92.65% of admissions ended with the patient alive and 7.35% with the patient dead.

**Changes made to the data:** we used only the primary cohort (Norway, 110,204 admissions). The 137-row validation cohort (South Korea) was excluded. The files in `clean data/` contain a stratified 80/20 train/test split (88,163 / 22,041 rows) and a scaled version of each split, in which age and episode number are standardized and sex is left as 0/1.

## Methods

The same procedure was applied to all four models:

1. **Tuning:** grid search with stratified 5-fold cross-validation on the training set, using ROC-AUC. All models use the same folds.
2. **Threshold:** because deaths are rare, the default threshold of 0.5 is not suitable. Each model's threshold was chosen from out-of-fold training predictions by maximizing Youden's J (TPR − FPR).
3. **Evaluation:** metrics were computed on the held-out test set, with **death as the positive class**.
4. **Interpretation:** permutation feature importance and decision boundary plots, plus EBM's built-in effect plots.

| Model | Selected hyperparameters | Threshold P(dead) |
|---|---|---|
| Logistic Regression | `C=0.01` | 0.0691 |
| XGBoost | `n_estimators=200`, `max_depth=2`, `learning_rate=0.05` | 0.0777 |
| MLP | `hidden_layer_sizes=(4,)`, `activation="tanh"`, `alpha=0.1`, `learning_rate_init=0.01` | 0.0781 |
| EBM | `interactions=3`, `learning_rate=0.01` | 0.0701 |

## Results

Test set performance (positive class = dead). The best value in each row is in bold.

| Metric | Logistic Regression | XGBoost | MLP | EBM |
|---|---|---|---|---|
| PR-AUC | **0.1464** | 0.1425 | 0.1455 | 0.1440 |
| ROC-AUC | 0.7128 | 0.7138 | **0.7143** | 0.7130 |
| Sensitivity (TP rate) | 0.7680 | 0.7520 | 0.7705 | **0.7816** |
| Specificity (TN rate) | 0.5311 | **0.5518** | 0.5332 | 0.5197 |
| PPV | 0.1151 | **0.1175** | 0.1158 | 0.1144 |
| NPV | 0.9665 | 0.9655 | 0.9670 | **0.9677** |
| MCC | 0.1562 | **0.1589** | 0.1586 | 0.1573 |
| F1-score | 0.2002 | **0.2033** | 0.2014 | 0.1996 |
| Accuracy | 0.5486 | **0.5665** | 0.5506 | 0.5390 |

The PR-AUC baseline is 0.0735, the proportion of deaths in the test set. Cross-validated ROC-AUC ranges from 0.7040 to 0.7052 with a standard deviation of about 0.005, so the differences between models are small relative to the variation between folds.

EBM shows that the estimated risk of death is roughly flat until about age 37, then rises steadily until about age 90.

## How to Run

The modeling notebooks were run with Python 3.10 and these package versions:

```bash
pip install numpy==1.23.5 pandas==1.5.3 matplotlib==3.7.5 scikit-learn==1.3.2 xgboost==3.2.0 cvxpy==1.6.0 PiML==0.6.0.post2 ipykernel
```

- The modeling notebooks load the data directly from this repository, so an internet connection is required.
- In the EBM notebook, keep `import cvxpy` before the `piml` imports. Without it, importing PiML crashed in our Windows environment.
- The preprocessing notebook was run in Google Colab and also needs `seaborn` and `ucimlrepo`.

## Limitations

- Only three features are available, and many patients with identical features have different outcomes. This limits how well any model can separate the classes.
- The low PPV means most patients flagged as high risk survived.
- The models were not evaluated on an external cohort.

This project is for academic purposes only and is not intended for clinical use.

## Data Source

**Dataset:** Sepsis Survival Minimal Clinical Records, UCI Machine Learning Repository
https://archive.ics.uci.edu/dataset/827/sepsis+survival+minimal+clinical+records
License: CC BY 4.0

**Dataset citation:**
Chicco, D., & Jurman, G. (2020). *Sepsis Survival Minimal Clinical Records* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C53C8N

**Reference paper:**
Chicco, D., & Jurman, G. (2020). Survival prediction of patients with sepsis from age, sex, and septic episode number alone. *Scientific Reports, 10*, 17156. https://pmc.ncbi.nlm.nih.gov/articles/PMC7555553/

## Group Members
Group 4:
- Kayla Humaira (5003241050)
- Tazkira Shabrina Mahfudatya (5003241051)
- Rameyza Elya Mukhbita (5003241068)
- Faizahra Aliya (5003241184)
- Karina Atalya Tangdiongga Sarira (5003241188)
- Nayla Yumna Azzahra (5003241203)
