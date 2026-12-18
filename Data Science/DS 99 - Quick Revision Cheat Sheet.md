---
tags: [data-science, cheatsheet, revision]
---
# ⚡ Data Science Quick Revision Cheat Sheet

> [!tip] Read this on the go: on your phone, before interviews, before exams.

## Statistics
- Mean (symmetric) · Median (skewed) · Mode (categorical)
- IQR outlier rule: < Q1 − 1.5·IQR or > Q3 + 1.5·IQR
- Z = (x − μ)/σ · 68-95-99.7 rule
- CLT: sample means → normal (n ≥ 30)
- p < 0.05 → reject H₀ · Type I = FP · Type II = FN · Power = 1 − β
- Tests: t-test (2 means) · ANOVA (3+ means) · Chi-square (categorical) · Mann-Whitney (non-normal)
- Bayes: P(A|B) = P(B|A)P(A)/P(B)

## Python / Pandas
```python
df.info(); df.describe(); df.isnull().sum(); df.value_counts()
df.loc[cond, cols]; df.groupby('c').agg(x=('col', 'mean'))
pd.merge(a, b, on='id', how='left'); df.pivot_table(...)
df['c'].fillna(df['c'].median()); df.drop_duplicates()
```

## SQL
Execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
Window functions: `ROW_NUMBER() OVER (PARTITION BY x ORDER BY y)`

## ML Algorithm Picker
| Problem | Go-to models |
|---|---|
| Regression | Linear → RF → XGBoost |
| Classification | Logistic → RF → XGBoost |
| Text | TF-IDF + LR → BERT/LLM |
| Images | Pretrained CNN/ViT (transfer learning) |
| Clustering | K-Means, DBSCAN |
| Time series | Naive → SARIMA/Prophet → XGBoost with lags |
| Anomalies | Isolation Forest |

## Needs Scaling?
✅ LR, Logistic, SVM, KNN, K-Means, PCA, Neural nets · ❌ Trees, RF, XGBoost

## Metrics
- Precision = TP/(TP+FP) · Recall = TP/(TP+FN) · F1 = 2PR/(P+R)
- Imbalanced → PR-AUC, F1, recall (not accuracy)
- Regression → MAE, RMSE, R²

## Overfitting Fixes
More data · Regularization (L1/L2) · Simpler model · Dropout · Early stopping · CV · Bagging

## Bagging vs Boosting
Bagging = parallel, ↓ variance (RF) · Boosting = sequential, ↓ bias (XGBoost)

## Deep Learning
- Hidden: ReLU · Binary output: Sigmoid · Multi-class: Softmax
- Default: Adam, He init, BatchNorm, Dropout, Early stopping
- CNN = images · RNN/LSTM = sequences · Transformer = attention (LLMs)

## Workflow
Problem → Data → Clean → EDA → Features → Split → Baseline → Model → Tune (CV) → Evaluate → Explain (SHAP) → Deploy (FastAPI/Docker) → Monitor (drift)

## Golden Rules
1. Split before any preprocessing (avoid leakage)
2. Always start with a baseline
3. Use pipelines
4. Metric = business cost
5. Communicate in business impact

🏠 Back to [[DS 00 - Data Science Roadmap (Start Here)]]

---
← [[DS 11.04 - Interview Questions|Previous]] · 🏠 [[DS 00 - Data Science Roadmap (Start Here)|Roadmap]] · End
