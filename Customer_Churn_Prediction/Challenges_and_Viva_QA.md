# Challenges Faced & Job Interview Viva Guide — Customer Churn Prediction

A concise, interview-ready guide covering every problem encountered in `customer_churn_dirty.csv` and how it was solved in [customer_churn_prediction.ipynb](./customer_churn_prediction.ipynb).

---

## Project Summary (30-Second Pitch)

- **Goal:** Predict whether a telecom customer will churn (`Yes`/`No`) so the retention team can intervene early.
- **Dataset:** `6,025` raw rows × `14` columns → `6,000` cleaned rows (`15%` churn, `85%` stay).
- **Best Model:** `LogisticRegression(class_weight="balanced")` inside a scikit-learn `Pipeline`.
- **Key Results (Test Set):** `ROC-AUC = 0.8016` | `Recall = 0.7444` | `F1 = 0.4379` (tuned threshold `0.54` → `F1 = 0.4496`, `Recall = 0.6944`).

---

## Problems Found in the Raw Dataset

| Problem | What We Found | How We Fixed It |
| --- | --- | --- |
| Exact duplicates | `25` duplicate rows (`6025` → `6000`) | Dropped before splitting to prevent leakage |
| Hidden nulls (wrong dtype) | `TotalCharges` stored as `str` with `240` blank `" "` entries | Converted with `pd.to_numeric(..., errors="coerce")` |
| Explicit missing values | `MonthlyCharges`: `360` (`6.0%`), `InternetService`: `180` (`3.0%`), `TotalCharges`: `240` (`4.0%`) | Kept all `754` affected rows; imputed inside `Pipeline` (median + indicator / mode) |
| Dirty categorical text | `Contract` had `5` unique values (`' One year'`, `'month-to-month '`, etc.) | Normalized with `.str.strip().str.title()` → `3` clean values |
| Impossible outliers | `5` rows with `Tenure` in `{-5, -2, 0, 180, 240}` | Capped to valid range `[1, 72]` months |
| Data leakage column | `RetentionOfferStatus` (`86.51%` churn when `Offered-Declined` vs `2.85%` when `Accepted`) | Dropped because it is a post-outcome signal unavailable at prediction time |
| Non-predictive ID | `CustomerID` is unique per row | Dropped before modeling |
| Class imbalance | `85%` No vs `15%` Yes | Stratified split, `class_weight="balanced"`, evaluated with ROC-AUC / F1 / Recall |

---

## Model Comparison Results (5-Fold Stratified CV & Test Set)

| Model | CV ROC-AUC | CV F1 | Test ROC-AUC | Test F1 | Test Recall | Test Precision | Test Accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Dummy (Most Freq) | 0.5000 | 0.0000 | 0.5000 | 0.0000 | 0.0000 | 0.0000 | 0.8500 |
| **Logistic Reg (balanced)** | **0.8038** | **0.4423** | **0.8016** | **0.4379** | **0.7444** | **0.3102** | **0.7133** |
| Random Forest (balanced) | 0.7838 | 0.4375 | 0.7834 | 0.4238 | 0.6333 | 0.3184 | 0.7417 |
| Gradient Boosting | 0.7839 | 0.2425 | 0.7930 | 0.2735 | 0.1778 | 0.5926 | 0.8583 |

---

## Viva / Job Interview Questions & Strong Answers

### 1. Why didn't you use Accuracy as your main metric?
Because the dataset is **imbalanced (85% No vs 15% Yes)**. A `DummyClassifier` that always predicts `"No"` gets **85.0% accuracy** but catches **0% of churners**. Even unweighted `Gradient Boosting` got **85.8% accuracy** while missing **82% of churners** (`Recall = 0.1778`). I used **ROC-AUC, Recall, Precision, and F1** instead.

### 2. How did you handle missing values — did you drop those 754 rows?
No. Dropping `754 / 6,000` rows (`12.6%`) wastes labeled data and can bias the model. I first converted hidden blank strings `" "` in `TotalCharges` to `NaN`, split train/test **first**, then imputed inside a scikit-learn `Pipeline` (`SimpleImputer(strategy="median", add_indicator=True)` for numeric, `most_frequent` for categorical) fitted **only on `X_train`**.

### 3. Why did `TotalCharges` initially show 0 missing values in `df.isna().sum()`?
Because missing entries were saved as blank strings (`" "`), forcing pandas to store the column as text (`str`) instead of `float`. Calling `pd.to_numeric(df["TotalCharges"], errors="coerce")` exposed all **240** hidden missing values.

### 4. What is data leakage, and how did you prevent it in this project?
I prevented **three** types of leakage:
1. **Feature leakage:** Dropped `RetentionOfferStatus` (a post-decision field where `Offered-Declined` had an `86.51%` churn rate — unrealistically strong and unavailable at prediction time).
2. **Duplicate leakage:** Removed `25` exact duplicate rows before splitting so the same customer couldn't appear in both train and test.
3. **Preprocessing leakage:** Wrapped imputation, scaling, and one-hot encoding inside a `Pipeline` / `ColumnTransformer` fitted strictly on `X_train`.

### 5. Why did you use a Stratified train/test split and StratifiedKFold?
With only `15%` positive (`Churn = Yes`) cases, a random split could skew the class ratio across folds or test sets. `stratify=y` and `StratifiedKFold(n_splits=5)` guarantee every split keeps the exact `85/15` ratio.

### 6. Why did you drop `CustomerID`?
It is a unique identifier with no generalizable signal. Keeping it causes models (especially trees) to memorize IDs and overfit.

### 7. Why did you clean `Contract` casing and whitespace before encoding?
Without `.str.strip().str.title()`, `OneHotEncoder` would treat `"Month-to-month"` and `"month-to-month "` as two separate categories, splitting statistical power and creating noisy columns.

### 8. Why did you cap `Tenure` outliers (`-5, -2, 0, 180, 240`)?
Those values are impossible/corrupted for this dataset's `1–72` month window. Capping them with `.clip(lower=1, upper=72)` keeps the rows while protecting linear models (`LogisticRegression`) from extreme values distorting coefficients.

### 9. Why did `Logistic Regression` beat `Random Forest` and `Gradient Boosting` here?
Always benchmark a simple, properly scaled model first. With `class_weight="balanced"` and `StandardScaler`, Logistic Regression achieved the highest **CV ROC-AUC (`0.8038`)**, **Test ROC-AUC (`0.8016`)**, **F1 (`0.4379`)**, and **Recall (`0.7444`)**, while being faster, better calibrated, and far easier to explain to business stakeholders.

### 10. Why did you tune the probability threshold instead of keeping `0.50`?
`0.50` is only a default. By sweeping thresholds on the Precision-Recall curve, moving from `0.50` to `0.54` improved F1 from `0.4379` to `0.4496` (`Precision = 0.3324`, `Recall = 0.6944`). In a real business, you choose the threshold based on the cost of a **false negative** (losing a customer) vs a **false positive** (spending a retention discount unnecessarily).

### 11. What happens in production if a new customer has missing `MonthlyCharges` and `TotalCharges`?
Because preprocessing is inside the saved `Pipeline`, calling `best_model.predict_proba(new_customers)` automatically fills missing values using the **training medians**, sets the missing-indicator flags, scales features, and outputs a valid probability without crashing.

### 12. If you had more time, what would you improve next?
- Tune hyperparameters (`C`, `penalty`, tree depth) using `GridSearchCV` / `RandomizedSearchCV` on CV.
- Select the probability threshold using **out-of-fold validation predictions** (not the test set) to avoid any optimistic bias.
- Test **SMOTE** vs `class_weight="balanced"` vs **probability calibration**.
- Add **feature engineering** (e.g., `AvgMonthlySpend = TotalCharges / Tenure`, `ChargesPerContractMonth`).
- Monitor **data drift** and fairness across demographic groups (`Gender`, `SeniorCitizen`) after deployment.
