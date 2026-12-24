# Challenges That I Faced During This Problem Solving

A complete, merged guide covering every challenge, decision, and practical question encountered while working on `student_performance_dirty.csv` and building [Exam_marks_pred.ipynb](./Exam_marks_pred.ipynb).

---

## Quick Summary

- **Do not** drop all rows with missing values and **do not** use correlation as an imputation rule.
- **Remove exact duplicates first** (`44` rows removed: `(10005, 7)` → `(9961, 7)`) to avoid train/test leakage.
- **Check outliers** (`3` rows have `Sample Question Papers Practiced = 27`, outside the normal `0–9` range).
- **Split train/test first**, then impute inside a scikit-learn `Pipeline` using training-set medians + missingness indicators.
- **Exclude `Notes`** (`excellent` / `review`) because its creation process is undocumented and risks noise or leakage.
- **Compare simple and complex models**: on this dataset, `Linear Regression` and `Ridge` (`Test RMSE = 3.1016`, `R² = 0.9740`) outperform `Random Forest` (`Test RMSE = 3.4400`, `R² = 0.9681`).

---

## What the Dataset Shows

| Check | Raw Dataset | After Deduplication |
| --- | --- | --- |
| Shape | `(10005, 7)` | `(9961, 7)` |
| Exact duplicate rows | `44` | `0` |
| `Hours Studied` missing | `1,032` (`10.31%`) | `1,030` (`10.34%`) |
| `Sleep Hours` missing | `496` (`4.96%`) | `496` (`4.98%`) |
| Rows with ≥ 1 missing value | `1,470` (`14.69%`) | `1,468` (`14.74%`) |
| Rows missing both features | `58` | `58` |
| `Performance Index` (target) missing | `0` | `0` |

**Target average when features are present vs missing (after deduplication):**
- `Hours Studied`: `55.19` (present) vs `55.40` (missing)
- `Sleep Hours`: `55.19` (present) vs `55.66` (missing)

*(Similar averages are a reassuring initial check, but do not prove values are missing completely at random.)*

---

## Step-by-Step Workflow

1. **Confirm the target and task:** The notebook predicts `Performance Index` (10–100 score). Confirm with the dataset owner before calling it a raw exam mark.
2. **Audit the data:** Check shape, dtypes, summary stats, exact duplicates (`44`), outliers (`Sample Question Papers Practiced = 27`), and missingness by column.
3. **Investigate missingness:** Compare target distributions for observed vs missing groups, and ask how/why values became missing.
4. **Split before preprocessing:** Keep an untouched 20% test set (`7,968` train / `1,993` test) before fitting any imputer, scaler, or encoder.
5. **Preprocess inside a `Pipeline`:** Impute numeric features with training medians (+ missing indicators), scale for linear models, and one-hot encode `Extracurricular Activities`.
6. **Exclude `Notes`:** Leave out undocumented `excellent` / `review` labels until their provenance is confirmed.
7. **Compare strategies & models with CV:** Benchmark imputation methods and multiple models (`Dummy`, `Linear Regression`, `Ridge`, `Random Forest`) using 5-fold CV and held-out test metrics (`MAE`, `RMSE`, `R²`).
8. **Inspect errors & validate:** Check actual-vs-predicted and residual plots, and validate on new real-world data before relying on predictions.

---

## Current Results from `Exam_marks_pred.ipynb`

### Imputation Strategy Comparison (`Linear Regression`, 5-Fold CV)

| Strategy | CV MAE | CV RMSE | CV R² |
| --- | ---: | ---: | ---: |
| Mean | 2.1192 | 3.1066 | 0.9738 |
| Median | 2.1192 | 3.1067 | 0.9738 |
| Median + Indicator | 2.1209 | 3.1158 | 0.9736 |
| KNN (`k=5`) | 2.1699 | 3.2668 | 0.9710 |

### Model Comparison (5-Fold CV & Held-Out Test Set)

| Model | CV MAE | CV RMSE | CV R² | Test MAE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Dummy (Median) | 16.2254 | 19.2060 | -0.0008 | 16.1485 | 19.2493 | 0.0000 |
| **Linear Regression** | **2.1209** | **3.1158** | **0.9736** | **2.1508** | **3.1016** | **0.9740** |
| Ridge (`alpha=1.0`) | 2.1209 | 3.1158 | 0.9736 | 2.1508 | 3.1016 | 0.9740 |
| Random Forest | 2.3359 | 3.3897 | 0.9688 | 2.3921 | 3.4400 | 0.9681 |

- **Mean test residual (Linear Regression):** `-0.0796`

---

## Challenges & Questions I Faced (with Answers)

### 1. Missing Values: Drop, Correlation, or Something Else?
**Q:** My dataset has a shape of `(10005, 7)`, and it contains some null values—one column (`Hours Studied`) has **1,032** nulls (`10.31%`) and another (`Sleep Hours`) has **496** (`4.96%`). What is the best approach to handle them? Should I drop them all, check the correlation first, or look into other things?

**A:** Do not drop all rows and do not use correlation to fill nulls. Dropping every row with either null removes **1,470 / 10,005 rows (14.69%)** (leaving `8,535`), discarding valuable labeled data and risking bias. Since the target (`Performance Index`) has **0** nulls, keep the rows, split train/test first, impute numeric predictors using **training-set medians** (with optional missingness indicators) inside a `Pipeline`, and compare against alternatives (e.g., `KNNImputer`, group-based or multiple imputation) via cross-validation.

### 2. Do Similar Target Averages Prove Missing Values Are Random?
**Q:** The target mean is nearly identical for observed vs missing rows (`55.19` vs `55.40` and `55.19` vs `55.66`). Does that prove values are missing at random?

**A:** No. Close averages are reassuring as an initial check, but missingness could still depend on other columns, student groups, or data-collection practices. Always check collection history and compare missingness across other available features too.

### 3. Why Keep a Missingness Indicator?
**Q:** If I already impute missing values with the median, why add a missing-value indicator?

**A:** The fact that a value is absent can itself carry signal. An indicator lets the model learn that pattern while the median supplies a numeric value required by the estimator. Validate with CV whether it improves performance (here, `Median` and `Median + Indicator` perform nearly identically).

### 4. What Should I Do If the Target Column Were Missing?
**Q:** Should I impute `Performance Index` if some rows had null targets?

**A:** Usually no. Do not invent supervised-learning labels for ordinary training or evaluation. Drop unlabeled rows from supervised training (or recover the true score from the source), and **never** evaluate predictions against imputed test labels.

### 5. Why Check Duplicate Rows Before Training?
**Q:** Why is the shape `(10005, 7)` and should I remove duplicates?

**A:** Yes. There are **44 exact duplicate rows** (leaving **`(9961, 7)`**). If duplicates stay in the dataset, the same row can land in both train and test splits, causing data leakage and overly optimistic test scores.

### 6. How Should I Handle Outliers?
**Q:** `Sample Question Papers Practiced` normally ranges from `0` to `9`, except for **3 rows** with `27`. Delete or cap?

**A:** Check whether they are data-entry typos or genuine extreme values. Here, capping to the valid range `0–9` with `.clip(upper=9)` retains the rows while preventing extreme typos from distorting linear models.

### 7. What Does Correlation Tell Me — and What Does It Not?
**Q:** Should I use `df.corr()` to decide how to impute missing values?

**A:** No. Correlation describes **linear numeric relationships** with the target:
- `Previous Scores`: `0.915` (very strong)
- `Hours Studied`: `0.373` (moderate)
- `Sleep Hours`: `0.049` (weak)
- `Sample Question Papers Practiced`: `0.042` (weak)

It does not explain why data is missing, cover categorical columns, establish causation, or tell you how to fill nulls. Never impute predictors using the target column — that leaks information.

### 8. Why Exclude the `Notes` Column?
**Q:** `Notes` (`excellent` / `review`) has zero missing values. Why not use it?

**A:** Its meaning and creation process are undocumented. In this dataset, `excellent` (`5,001` rows, mean `54.92`) and `review` (`4,960` rows, mean `55.51`) show almost no relationship with `Performance Index`. If a label like this were generated *after* grading from the target score, including it would cause **target leakage**. Confirm provenance before using it.

### 9. Why Split Train/Test Before Preprocessing?
**Q:** Why not impute and scale the full DataFrame before `train_test_split`?

**A:** Computing medians, means, or standard deviations on the full dataset leaks test-set information into training. Always split first and wrap preprocessing inside a scikit-learn `Pipeline` / `ColumnTransformer`.

### 10. Why Did `Linear Regression` / `Ridge` Beat `Random Forest`?
**Q:** Isn't `Random Forest` usually better than `Linear Regression`?

**A:** No — always benchmark simple models first. Because `Performance Index` has a strongly linear relationship with the features here, `Linear Regression` / `Ridge` achieved lower error (`Test RMSE = 3.1016`, `R² = 0.9740`) than `Random Forest` (`Test RMSE = 3.4400`, `R² = 0.9681`), while being faster and easier to interpret.

### 11. Which Metrics Should I Use?
**Q:** How should I evaluate a regression model?

**A:** Compare against a simple baseline (`DummyRegressor`) using:
- **MAE:** average absolute error in target points (easy to interpret).
- **RMSE:** penalizes larger errors more heavily.
- **R²:** proportion of variance explained.
- **Residuals plot:** checks for systematic error patterns.

### 12. What Happens If a New Student Has Missing Values at Prediction Time?
**Q:** Will `predict()` crash if `Hours Studied` is `NaN` for a new student?

**A:** No. Because imputation is inside the scikit-learn `Pipeline`, calling `best_model.predict(new_students)` automatically fills missing values using the **training median** and sets the missingness indicator flag.

### 13. Does the Model Predict Actual Exam Marks?
**Q:** Can I say this predicts a student's raw exam mark?

**A:** Not necessarily. The target column is `Performance Index` (10–100). Confirm its exact definition, scale, and intended use with the dataset owner before calling it an exam-mark prediction.

### 14. Can This Model Be Used for Real Student Decisions?
**Q:** Does `R² = 0.9740` mean it works reliably on any school or cohort?

**A:** No. High R² on one fixed split does not prove generalization to another school, cohort, or future term. Before using predictions to support real decisions about students, validate on new data and review fairness across groups, calibration, error patterns, consent, and consequences of errors.
