# edvyro-task3-model-comparison# EdVyro AI & ML Internship — Task 3: Model Comparison & Hyperparameter Tuning

## Overview
Trained and evaluated multiple classification models on the **PageLeaf Subscription Dataset** (`subscription-churn-sample.csv`) using a consistent stratified train/test split (`80/20`, `random_state=42`) and a unified preprocessing pipeline.

## Models & Methodology
- **Models Evaluated:** Logistic Regression, Decision Tree, and Random Forest.
- **Cross-Validation & Tuning:** Applied **5-fold cross-validation** (`GridSearchCV`, 18 parameter combinations across `n_estimators`, `max_depth`, and `min_samples_split`) on Random Forest, identifying `n_estimators=100`, `max_depth=8`, `min_samples_split=5` as the best CV setting (`mean F1 = 0.4106`).
- **Evaluation Metrics:** Precision, Recall, F1-Score, and ROC-AUC.

## Retention Team Recommendation
**Random Forest (5-Fold Tuned)** is recommended for the retention team because it captures non-linear engagement and support patterns while balancing Recall and Precision, helping minimize missed churners (False Negatives) and prioritize outreach effectively.
