# Comparing Classifiers for Bank Telemarketing

This project compares multiple classification models to predict whether a Portuguese bank client will subscribe to a term deposit after a telemarketing campaign.

---

## Business Objective

The goal is to improve campaign efficiency by identifying customers with a higher likelihood of subscribing **before** the call is made. This allows the bank to reduce unnecessary calls, lower operational costs, and improve conversion rates.

---

## Dataset

The dataset is the **Bank Marketing Dataset** from the UCI Machine Learning Repository.

* Source: `bank-additional-full.csv`
* Total observations: **41,188**
* Positive subscriptions: **5,289 (~11.7%)**
* Negative subscriptions: **39,922 (~88.3%)**

Citation:

Moro, S., Cortez, P., & Rita, P. (2014).
*A Data-Driven Approach to Predict the Success of Bank Telemarketing*.
Decision Support Systems. https://doi.org/10.1016/j.dss.2014.03.001

---

## Project Structure

```text
BerkleyDS-comparingclassifiers/
│── data/
│   └── bank-additional-full.csv
│── comparing_classifiers_bank_marketing_with_code.ipynb
│── README.md
│── .gitignore
│── LICENSE
```

---

## Methodology

This project follows the **CRISP-DM framework**:

1. Business understanding
2. Data understanding
3. Data preparation
4. Exploratory data analysis
5. Feature engineering
6. Model building
7. Hyperparameter tuning
8. Final evaluation

Models compared:

* Dummy Classifier (baseline)
* Logistic Regression
* Decision Tree
* K-Nearest Neighbors
* Support Vector Machine (SVM)

---

## Exploratory Data Analysis Highlights

* Strong class imbalance (~11.7% positive)
* Older customers (especially retirees) show higher subscription rates
* Students and retirees have highest conversion
* Previous campaign success strongly predicts future success
* Campaign timing (month) shows strong seasonality
* Most numerical features have weak linear correlation except call duration

---

## Important Modeling Decision

The feature `duration` was excluded from the primary model because it is only known **after** the phone call ends.

Including it would create **data leakage**.

A benchmark model with `duration` was separately tested for comparison.

---

## Model Evaluation Metrics

Evaluation metrics:

* Accuracy
* Balanced Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Average Precision (PR-AUC)

---

## Final Results

After tuning:

| Model               | Key Observation                |
| ------------------- | ------------------------------ |
| Logistic Regression | Strong baseline, interpretable |
| Decision Tree       | Captures nonlinearities        |
| KNN                 | Sensitive to scaling           |
| SVM                 | Best overall ROC-AUC           |
| Dummy               | Poor baseline                  |

### Best model:

✅ **Support Vector Machine (SVM)**

Why:

* Highest ROC-AUC
* Better class separation
* Better minority-class detection

---

## Business Recommendations

* Prioritize **students, retirees, and previously successful contacts**
* Run campaigns during high-conversion months
* Reduce repeated calls to low-response customers
* Use model scoring to rank leads before campaigns

---

## How to Run

Clone repository:

```bash
git clone https://github.com/indmitDS/BerkleyDS-comparingclassifiers.git
cd BerkleyDS-comparingclassifiers
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run notebook:

```bash
jupyter notebook
```

---

## License

Apache License 2.0
