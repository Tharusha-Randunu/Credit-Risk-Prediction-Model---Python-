A FinTech case study project developed at the University of Moratuwa (DA4641), focused on predicting loan defaults for 4,600 applicants. The end-to-end Python workflow covers data auditing, cleaning, model comparison and a cost-based decision threshold, producing an explainable and fairness-audited screening model that identifies roughly two thirds of defaulters (ROC-AUC 0.71).

⚪ Audited and cleaned a raw dataset with duplicates, invalid values, inconsistent labels and mixed date formats, rebuilding corrupted debt-to-income ratios from source fields

⚪ Compared Logistic Regression, Random Forest, SVM and XGBoost with 5-fold cross-validation inside leakage-safe pipelines, and selected Logistic Regression for its explainability and statistically equal performance

⚪ Set a cost-based decision threshold (0.27) from a 2.7:1 missed-defaulter to false-alarm cost ratio, with sensitivity analysis across alternative risk appetites

⚪ Validated on a held-out test set with bootstrap confidence intervals, calibration checks and a temporal test (train 2021-2023, test 2024)

⚪ Explained drivers of default through odds ratios (previous default and credit score as strongest signals) and assessed fairness across gender, marital status, region and age using adverse impact ratios
