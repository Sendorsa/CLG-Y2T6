# Session 7 · Practical 1: SVMs & Model Evaluation (25 Nov)
**AML (ML II) · Lab 1 "The Credit-Risk Detective": a recap of Sessions 1–6 on one real dataset**

> Sources: class transcript, Colab notebook `AML_Session7_Lab1`, `revision.txt`, `flashcards.csv`.
> ⚠️ = a place where the transcript or your notebook copy is **wrong**. The correct version is given each time. See [§11](#11--watch-out-mistakes-in-the-transcript--your-notebook).

---

## 0 · The Problem & Data

**Business question:** a bank in Taiwan wants to know *which credit-card customers will miss next month's payment?*
- **Data:** UCI "Default of Credit Card Clients" (Yeh & Lien, 2009). 30,000 customers, Apr–Sep 2005.
  - **24,000 rows = dev set** (for building and tuning). **6,000 rows are locked in a "vault"** (the test set, opened **once** at the end).
  - 23 features + 1 target, all integers, **no missing values** (`df.info()` → 24000 non-null for every column), categoricals already encoded.

| Column(s) | Meaning |
|---|---|
| `LIMIT_BAL` | credit limit |
| `SEX`, `EDUCATION`, `MARRIAGE`, `AGE` | demographics (who the customer is) |
| `PAY_1`…`PAY_6` | repayment status, newest first. `-1` = on time, `1` = 1 month late, `2` = 2 months late… (`-2`, `0` undocumented) |
| `BILL_AMT1`…`BILL_AMT6` | monthly bill |
| `PAY_AMT1`…`PAY_AMT6` | amount paid each month |
| **`default`** | **target**: 1 = will miss next payment, 0 = pays |

**Profiling tools:** `df.shape`, `df.head()`, `df.info()` (dtypes + null counts), `df.describe()` (count, mean, std, min, quartiles, max).

**Default rate** = `y.mean()` (the mean of a 0/1 column = the share of 1s) ≈ **22%**.
- **Baseline accuracy** = 1 − default rate ≈ **78%**: a "model" that approves everyone is right 78% of the time. **This is the number to beat.**
- So accuracy is a weak metric here (the classes are imbalanced). The lab uses **ROC-AUC** throughout (0.5 = coin flip, 1.0 = perfect ranking).

**Best single feature:** `PAY_1` (AUC ≈ 0.69), then `PAY_2`, `PAY_3`, then `LIMIT_BAL`.
→ **Behaviour (recent late payments) predicts default better than demographics.**

---

## 1 · PCA: do we need 23 columns? *(Session 1)*

**Idea:** new axes (principal components) = linear combinations of the original features, ordered by how much **variance** they capture.

### Three rules
1. **Scale first** (`StandardScaler` → mean 0, std 1). Otherwise the column with the biggest numbers dominates.
2. **Choose k by cumulative explained variance**, usually **95%**. Losing 5% is an acceptable risk.
3. Put scaler + PCA **inside a Pipeline** so they are learned from training rows only (no leakage).

### What happened in the lab
| | PC1 | PC2 | Dominated by |
|---|---|---|---|
| **Raw (no scaling)** | 61% | 29% | `LIMIT_BAL` (+0.49), then `BILL_AMT1–3` → the biggest-number columns win |
| **Scaled** | 28% | 18% | PC1 = the six `BILL_AMT` columns (≈ +0.35 each); PC2 = `PAY_2–5` |

- Why does PC1 merge the `BILL_AMT`s? They are **highly correlated** (six months of bills move together), so PCA treats them as one direction.
- **k for 95% = 15** (from 23). With scaling, ~15 components give almost the same CV AUC as all 23. Without scaling, AUC stays low until ~20+ components.
- **Downside of PCA:** interpretability. You cannot explain "PC3" to a customer or regulator.

```python
cum = np.cumsum(pca.explained_variance_ratio_)
k95 = int(np.argmax(cum >= 0.95)) + 1          # first index reaching 95%, +1 because indexing starts at 0

pipe = make_pipeline(StandardScaler(), PCA(n_components=k95), LogisticRegression(max_iter=1000))
```
- `fit` **learns** (means, directions); `transform` **applies** them. Fit on train, transform on train and test.
- **Scree plot** = explained variance per component; **cumulative plot** = running total vs k (look where it crosses 95%).

---

## 2 · t-SNE & UMAP: can we *see* the customers? *(Session 2)*

PCA = linear projection. **t-SNE / UMAP** = **non-linear** methods that squeeze data to 2D so that **neighbours stay neighbours**.

**Workflow:** Scaler → **PCA(15)** first (faster, less noise) → t-SNE/UMAP to 2D. They used 3,000 rows (easier to visualise) plus 200 "new" rows.

| | t-SNE | UMAP |
|---|---|---|
| Key params | `perplexity` ≈ number of neighbours attended to (typical **5–50, default 30**) | `n_neighbors` (typical **5–30**, used **15**), `min_dist` = how tightly points pack (typical **0.1**) |
| Place **new** points? | ❌ No `.transform()`; must refit | ✅ `reducer.transform(Z_new)` |
| Structure kept | local | local + more global; generally faster |

```python
emb_tsne = TSNE(n_components=2, perplexity=30, init="random", random_state=0).fit_transform(Z15)
reducer  = umap.UMAP(n_neighbors=15, min_dist=0.1, random_state=0)
emb_umap = reducer.fit_transform(Z15)
emb_new  = reducer.transform(Z_new)      # new customers land on the same map
```

### Rules for reading these maps
1. **Blob sizes and distances between blobs mean nothing.**
2. **Settings change the picture.** Changing **perplexity** changes the *shape* of the clusters; changing the **seed** mostly *moves* the clusters around. Try several settings before believing one.
3. They are for **looking**. Be careful using them as model inputs (and never tune on embeddings that were built using all the rows, because that leaks).

**Signal check (rough):** 15 PCA → LogReg AUC **0.724**; t-SNE 2D → kNN **0.698**; UMAP 2D → kNN **0.713**. Two numbers keep most of the signal.
Colouring by `PAY_1` shows that high `PAY_1` regions ≈ defaulters. The map is noisy because one feature alone cannot separate the classes.

---

## 3 · Linear SVM: "the widest street" *(Session 3)*

- A **Support Vector Machine (SVM)** is a classifier that picks the separating line (hyperplane) with the **widest margin** ("empty street") between the classes.
- **Margin** = the distance from the decision boundary to the nearest points (the support vectors) on each side.
- **Support vectors** = the points **on or inside** the street. **Only they** determine the boundary.
  - Remove a point **far** from the street → the boundary does **not** move (change = 0.0000).
  - Remove a **support vector** → the boundary **can** move.
- **C** = the penalty for a point inside the street or misclassified:
  - **Small C** → wide, forgiving street → **more support vectors** (toy: C=10⁻³ → 60/60 SVs). Underfits.
  - **Large C** → narrow, strict street → fewer SVs (C=1 → 20; C=10³ → 19). Can overfit.
  - Going from C=10⁻³ to 1 changes a lot; going from 1 to 10³ barely changes anything. **Tune C on a log scale.**
- Margins are **distances**, so you must **scale first**. If there are text categoricals, **encode** them too (in the pipeline).
- On the real data (3,000 rows, `c_sweep`), **both the CV AUC and the share of rows that are support vectors stay roughly flat across C**. In a large, noisy dataset C matters less than in the toy picture.
- **Linear kernel** = a plain dot product → a straight-line (hyperplane) boundary.

```python
svm_toy = SVC(kernel="linear", C=C).fit(Xt, yt)
n_sv = len(svm_toy.support_)                    # support_ = indices of the support vectors
lin_pipe = make_pipeline(StandardScaler(), SVC(kernel="linear", C=1))
```

### Hinge loss vs log loss
Margin = **y·f(x)**: positive = correct side, ≥ 1 = outside the street (safe).
```python
hinge   = np.maximum(0, 1 - margin)      # exactly 0 once margin ≥ 1
logloss = np.log1p(np.exp(-margin))      # never exactly 0
```
- **Hinge** ignores safe points completely. That is *why* only support vectors matter.
- **Log loss** (logistic regression) keeps pushing even correctly classified points, so every point influences the model.

---

## 4 · Kernels, RBF & SVR *(Session 4)*

- When no straight line separates the classes (e.g. `make_moons`), **lift** the data to more dimensions. A **kernel** does this implicitly (the kernel trick: a similarity score, no explicit features).
- **RBF kernel:** K(x, x′) = exp(−γ‖x − x′‖²) corresponds to **infinite** dimensions. Each support vector casts a vote that **fades with distance**.
  - **γ (gamma) = reach of each vote.** Large γ → short reach → wiggly "islands" → **memorises** training points (overfits). Small γ → smooth, nearly linear.
  - **C = how loud a vote can be** (how hard it tries to fit every training point). Large C → more complex boundary.
  - **Tune γ and C together** with a grid or Optuna, on a log scale.
- Moons demo: linear SVM test accuracy ~86% vs RBF (γ=1, C=1) ~98%.

### Real data
| Setting | CV AUC |
|---|---|
| RBF SVM **without** scaling | **0.585** (barely better than a coin) |
| RBF SVM **with** StandardScaler | **0.724** |
| Best grid cell → **γ = 0.03, C = 1** (5-fold CV) | **0.726** |

```python
svm = make_pipeline(StandardScaler(), SVC(C=1, gamma=0.03))       # default kernel = 'rbf'
# revision-sheet form: SVC(kernel='rbf', C=1.0, gamma='scale')  -> gamma='scale' (the default) = 1 / (n_features * X.var())
cross_val_score(svm, X, y, cv=5, scoring="roc_auc").mean()
```

### Cost / scale
- Kernel SVM training time grows **faster than linear** with n (roughly **O(n²)–O(n³)**). 12,000 rows took 18.5 s; 1M rows is infeasible.
- Rule of thumb: **small data → RBF SVM; medium → linear SVM / LogReg; large → linear models or trees (Random Forest)**.

### SVR (Support Vector Regression)
- The same idea applied to numeric targets: fit a function with an **ε-tube**. Points **inside** the tube cost nothing; only points **outside** are penalised and become support vectors.
- **Larger ε → wider tube → fewer support vectors** (ε 0.05→71, 0.1→56, 0.2→30, 0.4→4, 0.8→2 SVs out of 80).
```python
svr = SVR(kernel="rbf", C=10, epsilon=0.3).fit(Xr, yr)
```

---

## 5 · Honest Evaluation *(Session 5)*

Four ways a score lies, and the fix for each:

### 5.1 The split lottery
- The same model and the same 300 rows, with only the split seed changed: **single 80/20 split AUC ranges from 0.40 to 0.89**. The **5-fold CV average ranges from 0.65 to 0.73.**
- → Never trust one split. Use **(Stratified) K-Fold CV** and average. `stratify=y` keeps the class ratio the same in each split.

### 5.2 Leakage
- Demo: **300 pure-noise columns with random labels**, so the true AUC = 0.5.
  - **Leaky:** pick the 20 "best" columns using **all** labels, then cross-validate → **AUC 0.65** (fake signal).
  - **Honest:** put `SelectKBest` **inside** the pipeline so it is refit on each training fold → **AUC 0.50**.
- **Anything learned from data** (scaling, imputation, encoding, feature selection, PCA, oversampling) must go **inside the Pipeline**.
```python
honest_pipe = make_pipeline(SelectKBest(f_classif, k=20), LogisticRegression(max_iter=1000))
```
- `f_classif` = **ANOVA F-statistic** per feature (a filter method).
- Feature-selection families: **Filter** (SelectKBest, variance threshold), **Wrapper** (RFE: train, drop the weakest feature, repeat), **Embedded** (Lasso: shrinks weak coefficients to 0 during training).

### 5.3 Flat vs Nested CV
- The `best_score_` of a grid search is **optimistically biased**, because you picked the winner on the same folds.
- **Nested CV:** the inner loop (GridSearchCV) tunes C and γ; the outer loop (`cross_val_score` over the *whole search*) scores the procedure on unseen folds.
```python
search   = GridSearchCV(make_pipeline(StandardScaler(), SVC()), grid, cv=3, scoring="roc_auc")  # inner
outer_cv = StratifiedKFold(5, shuffle=True, random_state=1)                                       # outer
flat_score   = search.fit(X, y).best_score_
nested_score = cross_val_score(search, X, y, cv=outer_cv, scoring="roc_auc").mean()
```
- Result (600 rows): flat **0.779** vs nested **0.765**. Averaged over 5 samples vs 6,000 fresh rows: flat 0.738, nested 0.725, **truth 0.705**. Flat overstates by 0.034; nested is closer.
- Param names in a pipeline grid: `"svc__C"`, `"svc__gamma"` (`step__param`).

### 5.4 Model shoot-out (nested AUC, 3,000 rows)
| Model | Nested AUC | Time |
|---|---|---|
| Logistic regression | 0.702 ± 0.010 | 3 s |
| Linear SVM | 0.687 ± 0.025 | 40 s |
| RBF SVM | 0.723 ± 0.025 | 79 s |
| **Random Forest** (grid: `max_depth` [4, 8, None], `min_samples_leaf` [5, 20]) | **winner** | |

→ The fanciest model is not automatically best. **Weigh score vs training time and cost.**

- **Random Forest** = an ensemble of decision trees, each trained on a **bootstrapped sample** (and random feature subsets), with their predictions **aggregated** (voting or averaging). It scales well to large data.
  - `max_depth` = the maximum depth of each tree (limits overfitting). `min_samples_leaf` = the minimum number of samples in a leaf (larger → smoother, less overfitting).
```python
rf_search = GridSearchCV(RandomForestClassifier(n_estimators=100, random_state=0, n_jobs=-1),
                         rf_grid, cv=3, scoring="roc_auc")
```

### 5.5 Smarter search: Optuna
- Grid search tries every cell. **Optuna** learns from earlier trials where to look next (Bayesian/TPE). You only define the search space.
- Sample C and γ on a **log scale**. Tune on a **subsample** (2,000 rows) to save time; the optimum is similar.
```python
def objective(trial):
    C     = trial.suggest_float("C", 1e-2, 1e3, log=True)
    gamma = trial.suggest_float("gamma", 1e-4, 1, log=True)
    model = make_pipeline(StandardScaler(), SVC(C=C, gamma=gamma))
    return cross_val_score(model, X_opt, y_opt, cv=3, scoring="roc_auc").mean()
```
- Best after 25 trials: **AUC 0.731, C ≈ 1.31, γ ≈ 0.038** (close to the grid's answer).

### Learning curve
- A learning curve plots train and validation score against training-set size.
- **The lines are still converging** → more data will help. **A big gap that stays** → the model has too much freedom (variance), so regularise.
- In the lab, the random forest's **train score stays flat** as rows are added, and the **validation score rises from 500 to 1,000 rows and then plateaus**. Beyond that, more data adds little.

---

## 6 · Calibration: can we trust the probabilities? *(Session 6)*

- **AUC = ranking quality.** **Calibration = honesty of the probabilities**: if the model says 30%, about 30 in 100 such customers should default. Decisions need calibrated probabilities.
- **Reliability diagram:** predicted probability (x) vs observed frequency (y). Perfect calibration = the **y = x diagonal**.
- **Metrics:** **Brier score** = mean (p − y)² (lower is better). **ECE** (expected calibration error) = average gap from the diagonal (lower is better).

### Three-way split (the calibrator must see **new** rows)
```python
X_tr = X_dev[:8000]          # train models
X_ca = X_dev[8000:16000]     # fit CALIBRATORS (the models never saw these)
X_va = X_dev[16000:]         # judge everything
```

| Method | What it is | When |
|---|---|---|
| **Platt scaling** | logistic regression on the model's score (2 parameters, smooth sigmoid) | **small** datasets; SVMs (which output scores, not probabilities) |
| **Isotonic regression** | monotonic (non-decreasing) step function | **large** datasets (flexible, needs more rows) |

```python
platt = LogisticRegression().fit(s_ca.reshape(-1, 1), y_ca)          # s = svm.decision_function(...)
p_svm_cal = platt.predict_proba(s_va.reshape(-1, 1))[:, 1]

iso = IsotonicRegression(out_of_bounds="clip").fit(p_rf_ca, y_ca)
p_rf_cal = iso.predict(p_rf_va)
```
- `out_of_bounds="clip"`: inputs outside the fitted range are clamped to the end values (like an AQI meter that caps at 500).

### Results (validation rows)
| Model | Brier | ECE | AUC |
|---|---|---|---|
| Forest raw | 0.1338 | 0.0292 | 0.7739 |
| **Forest + isotonic** | **0.1330** | **0.0137** | 0.7734 |
| SVM, sigmoid by hand | 0.1501 | 0.1114 | 0.7275 |
| SVM + Platt | 0.1381 | 0.0346 | 0.7275 |
| Naive Bayes raw | 0.5186 | 0.5610 | 0.6770 |
| Naive Bayes + isotonic | 0.1530 | 0.0155 | 0.6764 |

- **Gaussian Naive Bayes** assumes features are **conditionally independent** given the class and **normally distributed** within each class. Because the independence assumption is false (e.g. the six `BILL_AMT`s are correlated), the same evidence is counted many times, so it is famously **over-confident**: probabilities pile up near 0 and 1.
- **Calibration barely changes AUC.** It is a monotonic remap, so the **ranking is preserved**. Only the probabilities change.
- Fitting isotonic on the forest's **own training rows**: ECE **0.135** (bad). On **fresh** calibration rows: ECE **0.014**. → **Always calibrate on unseen data.**

---

## 7 · From Probability to Decision: the cost-based threshold *(Session 6)*

- A model doesn't approve anyone. **A threshold does.** The default threshold of 0.5 assumes both errors cost the same.
- Costs: approve a repayer → **+GAIN = Rs 1,000**. Approve a defaulter → **−LOSS = Rs 9,000**.
- Approve if the expected profit is > 0:

$$(1-p)\cdot G - p\cdot L > 0 \;\Rightarrow\; p < \frac{G}{G+L} = \frac{1000}{10000} = \mathbf{0.10}$$

  → **Approve only if P(default) < 0.10**. Equivalently, P(repay) > 0.90, which is where the "0.9" in class comes from.

```python
threshold = GAIN / (GAIN + LOSS)                          # 0.1

def profit(p_default, y, thr):
    approve = p_default < thr
    return np.where(y[approve] == 0, GAIN, -LOSS).sum()
```

| Policy (validation rows) | Profit |
|---|---|
| Approve everybody | −Rs 9,320,000 |
| Threshold 0.5 (the usual) | −Rs 3,941,000 |
| **Threshold 0.10 (cost matrix)** | **+Rs 559,000** |
| 0.07 (best in hindsight) | +Rs 597,000 |

→ **A good model with the wrong threshold still loses money.** The bank pays for a wrong threshold.

- **Cost slider (`cost_explorer`):** the best threshold follows G/(G+L). **Raise LOSS → the threshold falls** (approve fewer, stricter). **Raise GAIN → the threshold rises** (approve more).

- **Why calibration matters for decisions:** each model approves its 2,000 "safest" customers. With calibrated probabilities, the **promised** profit ≈ the **actual** profit (forest + isotonic: promised +613k vs actual +540k). Raw Naive Bayes promised −3.9M vs actual −430k. Calibration doesn't change *who* gets approved, only how accurate the *promise* is.

---

## 8 · Is model A *really* better than B? *(Session 6)*

Test: RF vs RBF SVM on 8,000 validation rows. Accuracy: **forest 0.825, SVM 0.827**.

**Significance rule:** p-value **< 0.05** → the difference is significant (unlikely to be luck). **≥ 0.05** → could be chance, so you cannot claim a difference.

### 8.1 McNemar's test (for paired classifiers on the same test set)
- Only **disagreements** carry information: **b** = RF right & SVM wrong, **c** = RF wrong & SVM right.
- Under H₀ (no real difference), each disagreement is a fair coin flip → binomial test with p = 0.5.
```python
b = int(np.sum(rf_right & ~svm_right)); c = int(np.sum(~rf_right & svm_right))
p_value = stats.binomtest(b, b + c, 0.5).pvalue
```
|  | SVM right | SVM wrong |
|---|---|---|
| **RF right** | 6471 | **129 (b)** |
| **RF wrong** | **147 (c)** | 1253 |

- p = **0.31** > 0.05 → **cannot tell them apart on accuracy**. (A large p-value does *not* mean one model is better.)

### 8.2 Bootstrap confidence interval (AUC difference)
- Resample the validation rows **with replacement** 1,000 times and compute AUC(RF) − AUC(SVM) each time. The **95% CI** = 2.5th to 97.5th percentiles.
```python
lo, hi = np.percentile(diffs, [2.5, 97.5])
```
- CI ≈ **[0.035, 0.059]**, which **excludes 0** → **the forest's AUC lead is real**.
- Accuracy says "can't tell", AUC says "forest better". **Both are correct.** For the bank, decisions depend on **ranking/probabilities** (thresholding), so **AUC is the metric that matters**.

### 8.3 Corrected resampled t-test (Nadeau–Bengio)
- When comparing models over **J repeated random splits**, the training sets overlap, so the differences are **not independent**. The naive paired t-test is **over-confident**.
- Correction: the variance factor **1/J** becomes **1/J + n_test/n_train**.

$$t = \frac{\bar d}{\sqrt{\left(\frac{1}{J} + \frac{n_{test}}{n_{train}}\right) s_d^2}}$$

```python
t_corrected = d.mean() / np.sqrt((1/J + n_test/n_train) * d.var(ddof=1))
```
- RBF SVM vs LogReg, 20 splits of 5,000 rows: mean diff +0.29 points. **Naive: t = 2.65, p = 0.016 ("significant!")**. **Corrected: t = 1.08, p = 0.293 (not significant).**
- The naive test can become "significant" just by re-shuffling the **same** data more times. **Re-splitting is not new evidence.**
- Uses a **Student t distribution** (bell-shaped with heavier tails than the normal; used for small samples), with df = J − 1.

### 8.4 Fairness: metrics by group
| Group | Default rate | Approval rate | Default among approved | AUC |
|---|---|---|---|---|
| Men | 0.238 | 0.243 | 0.086 | 0.767 |
| Women | 0.202 | 0.294 | 0.068 | 0.777 |
| Age < 30 | 0.221 | 0.252 | 0.079 | 0.773 |
| 30–44 | 0.201 | 0.310 | 0.072 | 0.773 |
| 45+ | 0.254 | 0.208 | 0.076 | 0.768 |

- Would dropping `SEX` remove the gap? **Not necessarily.** Other columns can act as **proxies** for it. Measure outcomes by group; don't just delete the column.

---

## 9 · Finale: one look at the vault (6,000 test rows)

Calibrated RF (isotonic) + threshold 0.10:

| Metric | Value |
|---|---|
| Test AUC | **0.789** |
| Approved | 1,702 / 6,000 |
| Default rate among approved | **6.0%** (vs ~22% overall) |
| Profit | **Rs 682,000** (≈ Rs 114/customer; validation expected ≈ Rs 70) |

**Model card summary:** 15 PCA components keep 95% of the variance · RBF SVM C=1, γ=0.03 · **Winner: Random Forest** (runner-up: RBF SVM) · isotonic calibration on unseen rows · approve if P(default) < 0.10 · RF vs SVM: accuracy p = 0.31 (can't tell), AUC lead 0.035–0.059 (real).

---

## 10 · One-Page Revision Map

| Session | Rule to remember |
|---|---|
| **1 · PCA** | **Scale first**, choose k by cumulative variance (~95%), wrap it in a **Pipeline**. |
| **2 · t-SNE / UMAP** | For *looking*. Settings change the picture; blob sizes and gaps mean little; UMAP can `.transform` new rows, t-SNE cannot. PCA to ~15 first. |
| **3 · Linear SVM** | Widest street; only **support vectors** matter; **C** trades width for mistakes (small C = wide street, more SVs); scale first; hinge loss = 0 for safe points. |
| **4 · Kernels / SVR** | RBF = vote fading with distance. **γ = reach** (high → overfit), **C = loudness**; tune together on a log scale. Kernel SVMs get slow at scale; use linear models or trees. SVR: ε-tube, bigger ε = fewer SVs. |
| **5 · Honest eval** | One split is a lottery → CV. Learned steps go **inside** the pipeline. `best_score_` is optimistic → **nested CV**. Search C and γ on a **log scale**; Optuna on subsamples. |
| **6 · Decisions** | Calibrate on **unseen** rows (Platt = small data/SVM, Isotonic = big data). **Threshold = G/(G+L)** on calibrated P(default). Compare models with **McNemar**, a **bootstrap CI**, and the **corrected t-test**. Check groups. |

### Key formulas
| Thing | Formula |
|---|---|
| Default rate | `y.mean()` |
| Baseline accuracy | 1 − default rate |
| k for 95% variance | `argmax(cumsum(evr) >= 0.95) + 1` |
| Hinge loss | max(0, 1 − y·f(x)) |
| Log loss | log(1 + e^(−y·f(x))) |
| RBF kernel | exp(−γ‖x − x′‖²) |
| Brier score | mean((p − y)²) |
| Approval threshold on P(default) | G / (G + L) |
| McNemar | binomtest(b, b + c, 0.5) |
| Bootstrap 95% CI | percentiles 2.5 and 97.5 |
| Corrected t | d̄ / √((1/J + n_test/n_train)·s²) |

### Toolbox (sklearn imports used)
`StandardScaler`, `PCA`, `TSNE`, `umap.UMAP`, `SVC`, `SVR`, `RandomForestClassifier`, `LogisticRegression`, `GaussianNB`, `make_pipeline`, `cross_val_score`, `GridSearchCV`, `StratifiedKFold`, `train_test_split`, `SelectKBest`, `f_classif`, `IsotonicRegression`, `roc_auc_score`, `make_blobs`, `make_moons`, `scipy.stats`, `optuna`.

---

## 11 · ⚠️ Watch out: mistakes in the transcript & your notebook

### Things said in class that are wrong or muddled
| Said in class | Correct |
|---|---|
| Threshold "should be **0.9**" / `LOSS/(LOSS+GAIN)` | Threshold on **P(default)** = **G/(G+L) = 0.10**. 0.9 is the threshold on P(**repay**). The flashcard "loss divided by sum of loss and gain" is also wrong for P(default). |
| "Removing a support vector makes no change; removing a far point changes the boundary" | **Reversed.** Removing a far (non-SV) point → **no change**. Removing a support vector → the boundary **can** move. |
| Unscaled PC1 dominated by `BILL_AMT` | The notebook output shows **`LIMIT_BAL`** leads PC1 (+0.49), with `BILL_AMT`s right behind. |
| "C controls smoothness, gamma controls overfitting"; "C is the factor of randomness" | Both can overfit. **γ = reach of each point** (high γ → islands). **C = penalty for errors** (high C → fits training points harder). Neither is "randomness". |
| t-SNE/UMAP convert "lower → higher dimension" | They map **high → low** (2D). |
| Kernel SVM time grows "exponentially" | It is **polynomial**, roughly O(n²)–O(n³). That is fast-growing but not exponential. |
| McNemar: "SVM is better because it has fewer wrong" | p = 0.31 → **no significant difference**. Don't pick a winner from b vs c alone. |
| Flat vs nested: "always better to fine-tune instead of training multiple times" | The point is that the **flat best score is optimistically biased**; **nested CV gives the honest estimate**. |
| Bootstrap: points outside the CI are "outliers" | The CI shows the **uncertainty of the difference**. If it **excludes 0**, the difference is real. |

### Bugs in your copy of the notebook (the check cells loaded reference answers, so outputs look fine)
| Cell | Your code | Fix |
|---|---|---|
| 5.1 `one_split_auc` | `random_state=42` | `random_state=seed` (otherwise every "lottery" draw is the same split) |
| 5.3 nested | `cross_val_score(search, ..., cv=3)` | `cv=outer_cv` |
| 5.4 RF search | `GridSearchCV(RF(...), outer_cv, ...)` | `GridSearchCV(RF(...), rf_grid, cv=3, scoring="roc_auc")` |
| 7 threshold | `LOSS / (LOSS + GAIN)` → 0.9 | `GAIN / (GAIN + LOSS)` → 0.1 |
| 7 `profit` | `approve = p_default < 0.9` (hard-coded) | `approve = p_default < thr` |

---

## 12 · Pair-Talk Questions (likely quiz / viva material)

| Question | Answer |
|---|---|
| The best predictor is a *behaviour* (`PAY_1`), not a *person*. So what? | Watch recent payment behaviour. Who is late now matters more than demographics. |
| Why does PCA merge the six `BILL_AMT` columns? | They are highly correlated (bills move together month to month), so they share one direction of variance. |
| When would you *not* use PCA? | When you need interpretability (explaining "PC3" to a customer or regulator), or when the features are already few or independent. |
| What should you **not** read from a t-SNE/UMAP map? | Blob sizes, gaps between blobs, and absolute positions. Only local neighbourhoods are meaningful. |
| C = 10⁻³ vs 10³: which do you trust for new customers? | A moderate C. A very large C fits noise (narrow street); a very small C underfits. Pick it with CV. |
| Hinge vs log loss: which model cares about a point far on the correct side? | Logistic regression (log loss is never 0). The SVM ignores it (hinge = 0), which is why only support vectors matter. |
| Why does a large γ memorise? | Each point's influence is tiny in reach, so the boundary wraps around individual training points (islands). Train accuracy goes up, test accuracy goes down. |
| An analyst reports "AUC 0.82 on a held-out test set". Trust it? | Not much. One split can give anything from 0.40 to 0.89. Ask for the CV mean ± std. |
| Other steps that leak like feature selection? | Scaling, imputation, encoding (target encoding especially), PCA, oversampling (SMOTE), outlier removal. Fit them all inside the pipeline. |
| The RBF SVM isn't the winner. What do you tell a manager who says "use the fanciest model"? | Judge by nested-CV score **and** cost (training time, scalability, interpretability). The RF was better and faster at scale. |
| Naive Bayes says 2% for people who default 30% of the time. What happens? | The loan officer approves risky people and the promised profit is a fantasy. Calibrate first. |
| Calibration changed the probabilities. Did the AUC change? | Barely. Calibration is a monotonic remap, so the ranking is unchanged. |
| How can a good model lose money at threshold 0.5? | 0.5 assumes equal error costs. A default costs 9× a repayment's gain, so you need p < 0.10. |
| Accuracy says "can't tell", AUC says "forest better". Which matters for the bank? | AUC (ranking/probabilities), because decisions use a threshold on P(default), not 0.5 accuracy. |
| Should the bank drop `SEX` to be fair? | Dropping it may not help: proxies (e.g. `LIMIT_BAL`, `MARRIAGE`, `AGE`) can carry the same information. Measure outcomes by group instead. |

---

## 13 · Course Logistics (from class)
- **Quiz 1:** Monday, 15 min, **20 MCQs** on Google Form (~7:15 pm or at the start of class). Counts toward the final grade.
- **Assignment 1:** due **before 7 Dec** (an extension is possible if many students ask). It uses your **full roll number** to generate a custom dataset and is **auto-graded**, so enter the roll number correctly. Make your own copy of the Colab and upload the provided `.py` file. Today's chapters are the templates.
- **Assessment:** no midterm, only an end-term. 3 assignments, 4 quizzes (best 3 count), 1 **team competition** (teams of 2–4; start forming them).
- **Next (Session 8):** Module 4, **Clustering**.
- **Resources:** the instructor shared a **revision sheet with syntax for Sessions 1–6 plus simulations** on the notice board. The **solution notebook** is released after the lab.
