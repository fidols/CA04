# CA04 – Ensemble Models Assignment

## Project Overview

This project evaluates the performance of four ensemble machine learning models — **Random Forest, AdaBoost, Gradient Boosting, and XGBoost** — using a Census income dataset containing demographic predictors and a binary income target (>50K vs ≤50K). The goal is to analyze how model performance changes as the number of estimators increases and to determine optimal values within a specified range.

---

## Objectives

* Train and evaluate four ensemble classifiers
* Tune the **n_estimators** hyperparameter
* Compare model performance using:

  * Accuracy
  * AUC (Area Under ROC Curve)
* Identify optimal estimator values
* Analyze performance trends and diminishing returns

---

## Dataset

* Source: U.S. Census salary dataset
* Rows: 48,842
* Features: 7 predictor variables + target
* Target Classes:

  * `1` = Income >50K
  * `0` = Income ≤50K

The dataset includes a column indicating whether each row belongs to the training or testing set.

---

## Methodology

1. **Data Preparation**

   * Reused cleaning and preprocessing pipeline from CA03
   * One-hot encoding applied to categorical variables
   * Missing values handled
   * Train/test split based on dataset indicator column

2. **Model Training**
   Each model was trained across the following estimator values:

   ```
   [50, 100, 150, 200, 250, 300, 350, 400, 450, 500]
   ```

3. **Evaluation Metrics**

   * Accuracy → overall prediction correctness
   * AUC → classification discrimination ability

4. **Visualization**
   For each model:

   * Accuracy vs n_estimators plot
   * AUC vs n_estimators plot

---

## Results Summary

| Model             | Best Accuracy | Best n (Accuracy) | Best AUC   | Best n (AUC) |
| ----------------- | ------------- | ----------------- | ---------- | ------------ |
| Random Forest     | 0.8382        | 300               | 0.8817     | 500          |
| AdaBoost          | 0.8458        | 100               | 0.8974     | 100          |
| Gradient Boosting | **0.8472**    | 50                | **0.8990** | 200          |
| XGBoost           | 0.8442        | 50                | 0.8963     | 50           |

---

## Key Insights

* Boosting models consistently outperformed Random Forest
* Performance gains diminish after moderate estimator values
* More estimators ≠ better performance
* Gradient Boosting delivered the strongest overall results

---

## Conclusion

Gradient Boosting achieved the highest Accuracy and AUC among all tested models, indicating superior predictive performance for this dataset. AdaBoost also performed strongly, while Random Forest required more estimators to stabilize. XGBoost peaked early but did not exceed Gradient Boosting’s performance. Overall, boosting techniques proved more efficient and effective than bagging for this classification task.

---

## Files Included

* Notebook with full execution
* Dataset
* Plots for each model
* Results comparison table

---

## Tools & Libraries Used

* Python
* pandas
* scikit-learn
* xgboost
* matplotlib

---

## AI Assistance Disclosure

Portions of this project, including code structuring guidance, debugging assistance, and explanatory text, were completed with the support of AI tools. All modeling decisions, interpretations, and final outputs were reviewed, validated, and understood by the author before submission.

---

## Author

Fidel Araujo
MSBA Graduate Student
