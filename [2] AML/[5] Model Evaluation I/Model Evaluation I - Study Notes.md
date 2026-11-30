# Session 5: Model Evaluation I (Validation, Leakage and Tuning)

*Advanced ML (ML II) · Module 3 · Lecture of 16 Nov · Course outcome CO3: evaluate models honestly*

> **Sources combined:** slides (72, with speaker notes), the Derivations PDF, the Live Python notebook/PDF, the lecture transcript, the revision notes and the flashcards.
> Where the spoken lecture and the slides disagree, these notes follow the slides and point out the difference with a ⚠️.

---

## 0. The big picture

**The question for this session:** *How do we know a score is real, and what quietly spoils it?*

A single number such as "Model B has 97% accuracy and Model A has 95%" tells you nothing until you know:
- whether it is **training or test** accuracy,
- **which split** produced it,
- whether anything **leaked**, and
- whether it was **picked as the best of many tries**.

**Dog/cat example from the lecture:** the data has 97 dogs and 3 cats. A "model" that always predicts *dog* scores 97% accuracy and is useless. Accuracy alone can mislead, so also look at:

| Metric | Meaning |
|---|---|
| **Accuracy** | correct predictions / all predictions |
| **Precision** | of everything *predicted* positive, the fraction that really is positive |
| **Recall** | of everything *actually* positive, the fraction the model found |
| **F1** | harmonic mean of precision and recall: `2PR/(P+R)` |

### An honest score keeps three promises

| # | Promise | Meaning | Covered in |
|---|---|---|---|
| 1 | **Not a lucky draw** | another split of the same data gives nearly the same score | Part 1: K-fold |
| 2 | **No peeking** | nothing about the test rows reaches the model before it is scored | Part 2: folds and leakage |
| 3 | **Counts the tuning** | every choice made by looking at a score is part of the model | Part 3: nested CV |

### Train, validation and test sets

- **Training set:** only for learning patterns.
- **Validation set:** for evaluating and tuning during development. If you tune against it repeatedly, the model slowly **overfits to it too**.
- **Test set:** kept sealed and used **once** for the final, unbiased number.
- 80/20 is a convention, not a rule. The right split depends on dataset size and domain. With 100 rows a 95/5 split leaves only 5 test rows. With huge data, 95/5 is fine.

---

## PART 1: One number is a lottery ticket

### The split lottery (Poll 1)
- **Setup:** diabetes data turned into yes/no (is the progression above the median?), **100 rows**, logistic regression, **200 random 80/20 splits** (20 test rows each).
- **Result:** the average is 0.70, but single splits ranged from **0.40 to 0.90**. That is a 50-point gap from the split alone. **Answer: D.**

### Why: the standard error of a test score
Each test row is right with probability *p*, so the number correct follows Binomial(n, p):

$$E[\hat a]=p,\qquad SE(\hat a)=\sqrt{\frac{p(1-p)}{n}},\qquad \text{95\% CI} \approx \hat a \pm 1.96\,SE$$

| Test rows n | 20 | 50 | 88 | 100 | 400 | 1,000 |
|---|---|---|---|---|---|---|
| SE at p = 0.7 | **0.102** | 0.065 | 0.049 | 0.046 | 0.023 | 0.014 |

- With n = 20: SE = √(0.7·0.3/20) ≈ **0.10**, so roughly 95% of splits fall between 0.50 and 0.90. The observed SD was 0.101, the 5th–95th percentile range was **0.55 to 0.85**, and the extremes were 0.40 and 0.90.
- The ±1.96·SE interval is rough when p is near 0 or 1, or when n is small.
- With 88 test rows (20% of 442) the formula gives 0.049, but the observed SD was 0.043. The difference is because test rows are drawn **without replacement** from a finite set.
- **Rows needed for a target SE *s*:** `n = p(1−p)/s²`. For p = 0.7 and s = 0.02 that is **525 test rows**.
- **Telling 0.70 from 0.72** on separate test sets needs `0.02 = 2·√(2·0.21/n)`, which gives **n ≈ 4,200 rows**. Small differences between models need big test sets or paired tests (Session 6).

### K-fold cross-validation
1. Split the rows into **K folds**.
2. Hold one fold out, train on the rest, and score the held-out fold.
3. Repeat K times, so **every row is tested exactly once**.
4. Report the **mean and the standard deviation** of the K scores.

$$\hat e=\frac1K\sum_{k=1}^K \hat a_k=\frac{\#\{\text{rows predicted correctly when held out}\}}{n}$$

| Procedure | Rows tested | Avg | SD | Range |
|---|---|---|---|---|
| One 80/20 split, 100 rows | 20 | 0.70 | **0.101** | 0.40–0.90 |
| 5-fold CV, 100 rows | 100 | 0.69 | **0.026** | 0.61–0.75 |
| 5-fold repeated 10× | 100×10 | 0.69 | **0.007** | narrow |
| One 80/20 split, all 442 rows | 88 | 0.74 | 0.043 | 0.64–0.84 |

- Averaging 5 folds cuts the spread by **about 4×**. Repeating it cuts the spread by **about 14×**.
- More data helps, but a single split still wobbles.

Every row is tested once, so the estimate is built from n test outcomes instead of 0.2n. If the K models were identical, the SE would fall from √(p(1−p)/0.2n) to √(p(1−p)/n), a factor of **√5 ≈ 2.2**.

**Two sources of wobble (from the Derivations PDF):**
1. *Which rows you were given*, i.e. dataset sampling noise. Reshuffling cannot fix this. It is about √(0.21/100) ≈ 0.046 for 100 rows.
2. *How you cut them into folds.* Reshuffling only changes this source, and that is what the 0.026 and 0.007 measure.

> **K-fold steadies the number. It does not make it correct.** It does not remove bias such as leakage, and only more rows shrink the true error bar.

**More facts:**
- Fold scores are **correlated** because the K models share most of their training rows. Bengio and Grandvalet (2004) showed there is **no unbiased estimator of K-fold variance**.
- Each model trains on only (K−1)/K of the data, so the K-fold estimate is **slightly pessimistic**.

### Choosing K
- **K = 5 or 10** is the default.
- A bigger K means more training rows per fit, so the estimate is less pessimistic, but it costs K fits.
- **Leave-one-out** uses n fits, and its n scores are strongly correlated.
- **On small data, repeat the K-fold** with new shuffles. It is cheap insurance.

```python
from sklearn.model_selection import RepeatedStratifiedKFold, cross_val_score
cv = RepeatedStratifiedKFold(n_splits=5, n_repeats=10, random_state=0)
scores = cross_val_score(model, X, y, cv=cv)   # 50 fits
print(scores.mean(), scores.std())
```

---

## PART 2: The right folds, and leakage

### Rule: the test fold must look like the data the model will meet later

| Question about the data | Scheme | scikit-learn |
|---|---|---|
| Rows independent and classes balanced? | **K-fold (shuffled)** | `KFold(shuffle=True)` |
| Is one class rare? | **Stratified K-fold** | `StratifiedKFold` |
| Do several rows belong to one person, device or customer? | **Group K-fold** | `GroupKFold` + `groups=` |
| Will the model predict the future from the past? | **Time-series split** | `TimeSeriesSplit` |

Stratified is the default for classification. Group and time splits are about **how the model will be used**, not about statistics.

### 1. Stratified K-fold (rare classes)
- **Example:** 100 rows with 10 positives, plain 5-fold. One shuffle gave test folds holding **[3, 2, 4, 0, 1]** positives. Fold 4 cannot even compute recall.
- Over 500 shuffles, at least one fold had **no positive in 45%** of runs.
- Stratified K-fold gives **[2, 2, 2, 2, 2]**: it deals the positives out as ⌊P/K⌋ or ⌈P/K⌉ per fold.
- **Why (hypergeometric distribution):** a test fold of m rows drawn from n rows that contain P positives satisfies

$$P(X=x)=\frac{\binom{P}{x}\binom{n-P}{m-x}}{\binom{n}{m}},\quad P(X=0)=\frac{\binom{90}{20}}{\binom{100}{20}}=0.095$$

  By the union bound, P(some fold has no positive) ≤ 5 × 0.095 = 0.476, which matches the 0.448 measured.
- `cross_val_score(cv=5)` **already stratifies for classifiers**.

### 2. Group K-fold (several rows per owner)
- **Setup:** 80 customers × 12 rows each, with one label per customer, and a random forest.
- With random 5-fold, the same customer lands on **both sides**, and the model **recognises people** instead of learning patterns.

| Evaluation | Accuracy |
|---|---|
| Random 5-fold | **0.91** (fake) |
| Group 5-fold | **0.57** |
| 400 brand-new customers | **0.59** (truth; a coin flip is 0.50) |

- A 1-nearest-neighbour model shows the same pattern: **0.95, 0.59 and 0.54**.
- **Rule:** all rows of one user go to **either** train or test, never both. The **group is the unit you will meet later** (patient, customer, device).
- The lecture's whiteboard example: users A, B and C each have 3 rows. Stratifying by target alone still splits A's rows across train and test, which is leakage. Instead, put all of A and B in train and C in test.

### 3. Time-series split (data drifts over time)
- **Setup:** 2,400 rows over 24 months, where the labelling rule rotates slowly.

| Evaluation | Accuracy |
|---|---|
| Shuffled 5-fold | **0.885** (it interpolates between months on both sides) |
| `TimeSeriesSplit(5)` (forward chaining) | **0.824** |
| Train on months 1–18, test on 19–24 | **0.811** (truth) |

- The gap, about 7 points, is **the price of drift**. **Never shuffle time series.**
- **What time-series data looks like (lecture example):** a fitness tracker logs metrics every day for each user and alerts on a *rolling average* ("you usually do 10,000 steps, today only 2,000"). Many users, each with dated rows, make **grouped time-series** data.
- **Temporal leakage**, as the lecture explained it: using future data to predict the past. *"If I tell you I've graduated college, you know I finished 12th class."* The model just reads the answer from the future rows.
- **Grouped time series:** the test set must contain only values later than the training set (for example, Oct 1–30 for training and Oct 31 for testing). Also keep each user on one side.

### Quick check: which scheme? (slides 19–20)

| Case | Scheme | Why |
|---|---|---|
| A. Fraud: 0.5% of 200,000 transactions | **Stratified K-fold** | the rare class must appear in every fold |
| B. X-rays: 40 per patient, 300 patients, used on new patients | **Group K-fold by patient** | images of one patient look alike |
| C. Daily sales for 2 years, forecast next month | **Time-series split** | predict the future from the past |
| D. 5,000 independent survey responses, balanced | **Plain shuffled K-fold** | nothing special is needed |

> ⚠️ In the live lecture, the spoken answers for A ("k-fold") and C ("stratify k fold") were muddled. **Use the slide answers above.**

---

### Leakage

**Definition:** information from outside the training rows reaches the model, so **the score is too good**.

#### Two doors

| Door 1: a *learned step* saw every row | Door 2: a *column* carries the answer |
|---|---|
| scaler, imputer, PCA | created **after** the label (a refund, a closing status) |
| feature selection | computed **from** the label (an encoded outcome) |
| target or frequency encoding | an ID or date that proxies the label |
| resampling (SMOTE) | duplicates across train and test |
| hyperparameter tuning | |
| **Closed by a Pipeline** | **Closed only by asking about each column** |

**Leakage names used in the lecture and revision notes:**
- **Train-test leakage:** preprocessing such as scaling is fit on the full data before splitting, so test statistics leak into training.
- **Target leakage:** a feature reveals the target or is derived from it. Lecture examples: predicting *age* when *date of birth* is a feature, or predicting whether a transaction succeeded when *refund_issued* is a feature.
- **Temporal leakage:** future values are used to predict the past.
- **Group leakage:** the same entity appears in both train and test.

#### Poll 2: noise features plus feature selection
- **Setup:** 100 rows, **5,000 pure-noise features**, coin-flip labels. Pick the 20 best features (`SelectKBest`, F-statistic) **using all rows**, then run 5-fold CV with logistic regression.
- **Result:** the leaky procedure averaged **0.88** (range 0.83–0.94). The same steps done inside each fold gave **0.50**. **Answer: C.**
- The leak **grows with the number of columns**: 0.51, 0.69, 0.80, 0.86 and 0.88 for 20, 100, 500, 2,000 and 5,000 features. With 20 columns nothing is selected, so there is no leak.

**Why it happens (Derivations PDF):**
- For noise features over n rows, each correlation with y has variance ≈ 1/n. The largest one is roughly

$$\max_j |r_j| \approx \sqrt{\frac{2\ln(2p)}{n}}$$

- The formula slightly overstates the maximum. At n = 100:

| Features p | 20 | 100 | 500 | 2,000 | 5,000 |
|---|---|---|---|---|---|
| Formula | 0.27 | 0.33 | 0.37 | 0.41 | 0.43 |
| Simulated | 0.22 | 0.27 | 0.32 | 0.35 | 0.38 |

- At n = 100 and p = 5,000, the simulated maximum is about **0.38**. Such a column agrees in sign with y with probability ½ + arcsin(r)/π ≈ **0.62**, and combining the 20 best features pushes this much higher.
- The selector **already saw the test rows' labels**, so the chance correlations also hold on the "test" folds. CV cannot remove this.
- **The fix in one line:** the fitted procedure must depend on training rows only: f̂ₖ = T(D \ Iₖ). A pipeline guarantees this.

#### Rule: fit every learned step inside the training fold
Every step below **learns from data**, so it is part of the model. **Fit it on the training fold, then apply it to the test fold.**

| Step | What it learns | Uses y? |
|---|---|---|
| Scaler | mean and spread | no |
| Imputer | fill values | no |
| PCA | directions of maximum variance | no |
| Feature selector | best columns | **yes** |
| Target encoder | category → target stats | **yes** |
| Resampler (SMOTE) | creates new rows | yes (classes) |
| Tuner | best hyperparameters | **yes (scores)** |

#### The fix in code: pass the *pipeline*, not the transformed data
```python
# LEAKY: the selector saw every label
X_new = SelectKBest(k=20).fit_transform(X, y)
scores = cross_val_score(LogisticRegression(), X_new, y, cv=5)

# SAFE: the step is refitted inside each fold
pipe = make_pipeline(SelectKBest(k=20), LogisticRegression())
scores = cross_val_score(pipe, X, y, cv=5)
```
**Order of operations (lecture):**
1. Split first.
2. Fit the pipeline on the training part only.
3. Use that same fitted pipeline to `transform` or `predict` the test part. If you only want the preprocessing, use the pipeline without the model step.

`cross_val_score(pipe, X, y, cv=5)` does all of this automatically for each fold.

> 🚩 If you see `fit_transform` on the whole X before `cross_val_score` or `train_test_split`, **stop**.

#### How big is the leak? It depends on how much the step looks at the labels

| Step fitted on all rows | Honest | Leaky | Leak |
|---|---|---|---|
| StandardScaler before SVC (breast cancer, 200 rows) | 0.956 | 0.959 | **0.3 pts** |
| Target encoding of a 200-level category (random labels) | 0.51 | 0.75 | **25 pts** |
| Selecting 20 of 5,000 noise features | 0.50 | 0.88 | **38 pts** |

A small number is **not permission** to skip the pipeline. You only learn the size of the leak afterwards, so **always use the pipeline.**

---

### The churn case (target leakage), slides 7, 28 and 29

**Teaser:** a churn model scored **AUC 0.97 offline** but only **0.71 live**. At the 0.5 cut-off it caught **87% of leavers offline but 0.6% live** (it flagged 15 of 6,000 customers). The code had no bug.

**Ask of every column: would it exist at the moment I make the prediction?**

| Column | Known at prediction? | Why |
|---|---|---|
| tenure_months, monthly_charges | ✅ | fixed before the decision |
| support_calls, usage_drop | ✅ | counted over earlier months |
| month_to_month | ✅ | contract type |
| **cancellation_survey_sent** | ❌ | sent to customers who are leaving |
| **refund_issued** | ❌ | a result of cancelling |
| **days_since_last_login** | ❌ | measured after the customer stopped |

**Results** (trained on months 1–9):

| Model | AUC offline | AUC live | Top-10% precision offline | Top-10% precision live |
|---|---|---|---|---|
| All 8 columns (leaky) | 0.97 | **0.71** | 99% | **56%** |
| 5 honest columns | 0.74 | **0.75** | 70% | **67%** |

- At the 0.5 cut-off, the leaky model flagged **425** test customers offline (recall 87%, precision 94%), but only **15 of 6,000** live (recall 0.6%).
- **The honest model beats the leaky one where it matters (live).**
- `cancellation_survey_sent` **alone** has AUC 0.913. Its standardised weight is **2.37, against −0.65** for tenure.
- **Why it collapses:** live, the leaky columns take their *pre-event* values (survey = 0, refund = 0). That distribution is different from training, so the mean predicted churn probability is 0.047 live while the true rate is 0.294.
- **A time split also scored 0.97**, because the leaky relationship exists in every month. Only the *prediction-time question*, or scoring a live-like snapshot, catches target leakage.
- Formally: let A be the moment of prediction and F_A what is known at A. A column is admissible only if it is a function of F_A. A leaky column L = f(Y, ε) exists only after Y.

### Five checks that catch most leaks
1. Does **every column exist at prediction time**?
2. Is **one column alone far better** than the rest?
3. Does **one weight or importance dwarf** the others?
4. Does **every learned step sit inside the pipeline**?
5. Does **the score drop** on a group, time or live-like split?

> **Too good to be true? Assume leakage until shown otherwise.** This is also how to read the 0.99 AUCs on Kaggle forums.

**Why check 3 matters (lecture):** in a linear model w₁f₁ + w₂f₂ + …, if f₂ is collinear with f₁, the model effectively becomes (w₁ + w₂)f₁ + …. One feature quietly gets far more weight than it should. A single dominating weight is a red flag, for leakage or for redundant features.

> ⚠️ In the lecture, check 1 was explained as "no missing values". That is not what it means. It means *the column's value would actually be available when you predict*. The lecture also suggested comparing `df.describe()` / `df.info()` across splits as an extra check.

### Spot the leak (slides 31–32)

| Snippet | Verdict | Fix |
|---|---|---|
| A. `Xs = StandardScaler().fit_transform(X); cross_val_score(SVC(), Xs, y, cv=5)` | **Small leak** (train-test) | put the scaler inside `make_pipeline` |
| B. `cross_val_score(make_pipeline(StandardScaler(), SVC()), X, y, cv=5)` | **Safe** | nothing to fix |
| C. feature `days_since_last_payment`, computed when the churn label is recorded | **Target leakage** | drop it, or compute it only from data before the prediction date |
| D. `train_test_split(X, y, test_size=0.2)` with 12 monthly rows per customer | **Group leakage** | `GroupKFold` / `GroupShuffleSplit` |

### More leakage patterns (Appendix E)

| Pattern | Example | Guard |
|---|---|---|
| Duplicates across folds | the same row scraped twice | drop duplicates **before** splitting |
| Resampling before the split | SMOTE on all rows | resample inside the pipeline |
| Early stopping on the test set | stop when test loss rises | use a separate validation set |
| Global statistics | mean-imputing with all rows | imputer in the pipeline |
| Event-time features | days since last login at the snapshot | prediction-time rule |
| Tuning on a public leaderboard | probing the leaderboard | CV on train; ignore small gains |

---

## PART 3: Tuning without fooling yourself

### Parameters vs hyperparameters
- **Parameters** are learned by fitting: weights, support vectors.
- **Hyperparameters** are set by you before training: C, γ, depth, learning rate.
- Most hyperparameters are scale-like, so **search them on a log scale**. The values 0.1, 1, 10 and 100 are evenly spaced in effect.

| Model | Hyperparameter | Typical range |
|---|---|---|
| SVC (RBF) | C, γ | C 0.1–1,000; γ 1e-5–1e-1 (log) |
| Random forest | max_depth, min_samples_leaf, max_features | 3–30; 1–30; 0.1–1.0 |
| Gradient boosting | learning_rate, max_leaf_nodes | 0.01–0.5 (log); 4–64 |
| Logistic regression | C (inverse regularisation) | 1e-3–1e3 (log) |

### Grid search: the cost explodes with every knob
**Fits = (values per knob)^(knobs) × folds**, plus 1 final refit.

| Knobs | Values each | Combos | Fits (5-fold) |
|---|---|---|---|
| 2 | 3 | 9 | 45 |
| 3 | 5 | 125 | 625 |
| 4 | 5 | 625 | **3,125** |
| 5 | 5 | 3,125 | 15,625 |

A grid also fixes its lines in advance, so it **may step over the best region**.

### Grid vs random search (wine data, unscaled SVC, so the good region is narrow)
- **2 knobs, 9 trials:** the grid scored 0.866 and random search 0.864. **That is a tie.**
- A grid depends on where its lines fall, while random search improves steadily as the budget grows:

| Trials | 4 | 9 | 16 | 25 | 36 |
|---|---|---|---|---|---|
| Grid | 0.787 | 0.866 | 0.933 | 0.932 | 0.933 |
| Random (mean of 400) | 0.813 | 0.866 | 0.892 | 0.909 | 0.918 |

- **With an irrelevant 3rd knob:** a 3×3×3 grid uses 27 trials but visits only **9 distinct (C, γ) pairs**, scoring **0.866**. 27 random trials try 27 distinct pairs and average **0.911**, with a 10th percentile of 0.866. Even a bad random run matches the grid.
- In general, if one knob has no effect, a grid with g values per knob visits only g^k distinct settings of the k knobs that matter, however large the grid is.
- **Random search wins when some knobs don't matter**, and you rarely know in advance which ones (Bergstra and Bengio, 2012).

> ⚠️ The lecture framed this as "use a grid if the hyperparameter depends on a feature, use random search otherwise". The slides' actual point is the one above: **random search wins when some knobs are irrelevant**, because a grid wastes trials repeating the same values of the knobs that matter.

**Chance that random search hits the good region:** if a fraction *q* of the space is good, n random trials hit it with probability

$$P = 1-(1-q)^n$$

| q | n = 10 | n = 20 | n = 30 | n = 60 | n for 95% |
|---|---|---|---|---|---|
| 10% | 0.65 | 0.88 | 0.96 | 0.998 | 29 |
| **5%** | 0.40 | 0.64 | 0.79 | **0.95** | **59** |
| 1% | 0.10 | 0.18 | 0.26 | 0.45 | 299 |

### Optuna and TPE (tree-structured Parzen estimator)
Optuna's default sampler **learns from past trials**:
1. **Start random:** about 8–10 trials, each one a cross-validation.
2. **Split the history:** the best 10% of trials (at most 25) are "good" and the rest are "bad". Bergstra et al. originally used the best 15–25%; Optuna's default is 10%. Fit a density to each: l(x) = p(x | good) and g(x) = p(x | bad).
3. **Pick the next trial where l(x)/g(x) is highest**, meaning good trials were dense there and bad ones rare.

- Bergstra et al. showed that EI(x) ∝ (γ + (1−γ)·g(x)/l(x))⁻¹, so **maximising EI is the same as maximising l/g**.
- **Toy example:** candidates with (l, g) = (0.8, 0.2), (0.3, 0.3) and (0.1, 0.4) have ratios 4, 1 and 0.25, so TPE picks the first.
- TPE uses no Gaussian processes and is cheap to run. It is **a smarter use of the budget, not a different way of measuring the score.**

```python
import optuna
def objective(trial):
    C = trial.suggest_float("C", 0.1, 1e4, log=True)
    g = trial.suggest_float("gamma", 1e-8, 1.0, log=True)
    return cross_val_score(SVC(C=C, gamma=g), X, y, cv=5).mean()

study = optuna.create_study(direction="maximize",
                            sampler=optuna.samplers.TPESampler(seed=0))
study.optimize(objective, n_trials=40)
print(study.best_params, study.best_value)
```
Use `log=True` for log scales, **seed the sampler** so runs repeat, and **tune on training data only**.

**Results on the wine data** (mean best-so-far over 20 seeds):

| Trials | 10 | 20 | 40 |
|---|---|---|---|
| TPE | 0.873 | **0.936** | 0.942 |
| Random | 0.858 | 0.893 | 0.925 |

- The best possible score on this grid is 0.943.
- **On an easy landscape all strategies tie.** For example, the digits data with an SVC reaches the top in about 4 trials.
- With a scaler in the pipeline the wine landscape becomes easy: the best score is 0.994, and **8.6%** of cells are within 1 point of the best, against **1.1%** unscaled. Unscaled wine features have wildly different ranges (proline runs into the hundreds and thousands), which is what makes the good (C, γ) region narrow.

**Optuna settings worth knowing (Appendix D):**

| Item | Default | Note |
|---|---|---|
| Sampler | TPESampler | `n_startup_trials=10` random trials first |
| Seed | random | `TPESampler(seed=0)` for repeatable runs |
| Pruner | MedianPruner | stops weak trials in iterative learners |
| Storage | in memory | pass `storage=` to resume or share |
| Parallel | one at a time | `n_jobs` in `study.optimize` |

### Tuning recipe
1. Put the **scaler and model in one pipeline**, so every trial refits the scaler.
2. Use **log scales** for C, γ and the learning rate.
3. Run **random search or Optuna for 30–60 trials**.
4. **Read the top 5 trials**, not just the best. If they disagree widely, the score is noisy.
5. **Refit the winner on all training data.**

> **Never tune on the test set.**

---

### The winner's curse and nested CV

#### Poll 3
- **Setup:** 120 rows, an RBF SVM, **48 settings** of (C, γ). The best 5-fold score was **0.69**. What does nested CV say?
- **Answer: B (about 0.65).**

| What you read | Score (25 datasets) |
|---|---|
| Best CV score of the search (`best_score_`) | **0.688** (optimistic) |
| Nested CV estimate | **0.647** |
| Fresh data (the truth) | **0.652** |

- Nested CV lands **within half a point of the truth**. The search's own best score is **3.6 points too high**.
- **With coin-flip labels:** the best CV score climbs from 0.52 (1 setting) to 0.57 (48 settings), while the real accuracy stays at 0.50. **The more settings you try, the more luck you keep.**

#### Why the best score is biased upward
1. Each score is truth plus noise: Xᵢ = μᵢ + εᵢ.
2. Taking the maximum **keeps the noise**, because you pick the setting whose noise happened to be positive.
3. The fix is to score the winner on **new rows**. That is what the outer loop of nested CV does.

$$E[\max_i X_i] \ge \max_i E[X_i] = \max_i \mu_i$$

- If all μᵢ are equal and the errors are independent N(0, σ²), then E[max] ≈ μ + σ·√(2 ln m).
- For m = 48 the exact constant is 2.23. Real CV scores share rows, so they are correlated and the actual gain is smaller.

#### Nested CV
- **Outer loop** (e.g. 5 folds): seal one fold.
- **Inner loop** (e.g. 3 folds) on the remaining 4 folds: run the **whole search**, pick the winner, refit it on those 4 folds, and **score it on the sealed fold**.
- Average the outer scores.

$$\hat e_{\text{nested}}=\frac{1}{K_{out}}\sum_{k=1}^{K_{out}} \text{score}(S(D\setminus O_k),\,O_k)$$

It estimates the performance of **the whole procedure ("search, then refit")**, not of one fixed model.

```python
grid = {"svc__C": Cs, "svc__gamma": Gs}
gs = GridSearchCV(make_pipeline(StandardScaler(), SVC()), grid, cv=inner)
gs.fit(X, y);  best_cv = gs.best_score_                      # optimistic
nested = cross_val_score(gs, X, y, cv=outer).mean()          # honest
```

> ⚠️ The lecture described nested CV as "tuning on smaller chunks so it's smoother and faster". That is not the point. **Nested CV is slower.** Its purpose is to keep the rows that **score** the winner separate from the rows that **chose** it.

#### Cost: fits = K_out × (m × K_in + 1)

| Procedure | Fits | Gives |
|---|---|---|
| 5-fold CV of one setting | 5 | a score for that setting |
| GridSearchCV, 48 settings, 5-fold | 48·5 + 1 = **241** | the best setting, with an optimistic score |
| Nested CV: 5 outer, 3 inner, 48 settings | 5(48·3 + 1) = **725** | an honest score for the whole procedure |
| Nested CV with 12 random trials | 5(12·3 + 1) = **185** | an honest score, about 4× cheaper |

**Worked example:** 30 random trials with 5 outer and 3 inner folds gives 5(30·3 + 1) = **455 fits**. At 2 s per fit that is about 15 minutes. **Decide the inner loop before you press run.**

#### Which protocol?

| Situation | Protocol |
|---|---|
| Compare two modelling pipelines fairly | nested CV for each pipeline, **same outer folds** |
| Ship one model, plenty of data | tune with CV on train; **score the test set once** |
| Competition leaderboard | CV on train; **don't tune on the public board** (the private board decides) |
| Very small data | **repeated** nested CV; report the spread |

---

### Validation curves and learning curves

#### Validation curve: sweep one hyperparameter
Moons data (400 rows, noise 0.3), SVC with C = 1, sweeping γ:

| γ | Train | Validation | Diagnosis |
|---|---|---|---|
| 0.01 | 0.84 | 0.84 | too stiff (**underfit / bias**) |
| 1 | 0.91 | 0.91 | **just right** |
| 1000 | **1.00** | **0.67** | memorised (**overfit / variance**) |

**The gap between the curves is the signal, not the training score.**

#### Learning curve: "would more data help?"
Moons data (1,400 rows, noise 0.35):

| Model | Train @1100 | Val @160 | Val @1100 | Reading |
|---|---|---|---|---|
| Linear | 0.840 | 0.838 | 0.839 | flat and close → **high bias**; needs a richer model, not more rows |
| RBF γ = 1 | 0.885 | 0.864 | 0.883 | near the 0.887 ceiling → **about right** |
| RBF γ = 100 | 0.914 | 0.731 | 0.855 | gap closing, still rising → **more data helps** |

- **Bias–variance decomposition** for squared error:

$$E[(y-\hat f)^2]=\sigma^2_{noise}+\text{bias}^2+\text{Var}$$

- As n grows, the training score falls and the validation score rises, and both approach the same limit.
- For a high-variance model the gap shrinks roughly like √(d/n), where d is model complexity.

#### Diagnosis table

| What you see | Diagnosis | Try |
|---|---|---|
| Both scores low and close | **High bias (underfit)** | richer model, more features, less regularisation |
| Train high, validation much lower | **High variance (overfit)** | more data, stronger regularisation, simpler model, bagging |
| Both high and close | **About right** | stop tuning; check the test set once |
| Validation still rising with more rows | **Data-limited** | collect more labelled data |

---

## PART 4: Live Python notebook (5 steps), with expected numbers

| Step | What it does | Expected |
|---|---|---|
| 1 | 200 random 80/20 splits vs 5-fold vs repeated 5-fold (diabetes, 100 rows) | one split 0.40–0.90, SD 0.101; 5-fold SD 0.026; repeated SD 0.007 |
| 2a | Positives per fold: `KFold` vs `StratifiedKFold` | [3, 2, 4, 0, 1] vs [2, 2, 2, 2, 2]; no positive in ~45% of shuffles |
| 2b | Customers: random vs `GroupKFold` vs new customers | 0.91 / 0.57 / 0.59 |
| 2c | Drift: shuffled vs `TimeSeriesSplit` vs last 6 months | 0.885 / 0.824 / 0.811 |
| 3a | Noise selection: leaky vs pipeline | 0.88 vs 0.50 |
| 3b | Scaler leak (breast cancer) | 0.959 vs 0.956 |
| 3c | Churn: 8 vs 5 columns, offline vs live | AUC 0.970→0.711 vs 0.744→0.746 |
| 4 | Wine log grid (21×21), grid vs random vs TPE | 3×3 grid 0.866; 27 random 0.911; TPE ~0.94 at 40 trials |
| 5a | Nested CV over 12 datasets | ~0.68 / 0.64 / 0.65 (best / nested / fresh) |
| 5b | `validation_curve` over γ | 0.838 / 0.910 / 0.997 & 0.672 |
| 5c | `learning_curve` for 3 models | see the table above |

**Useful API:**
```python
from sklearn.model_selection import (KFold, StratifiedKFold, GroupKFold, TimeSeriesSplit,
    RepeatedStratifiedKFold, cross_val_score, GridSearchCV, validation_curve, learning_curve)

cross_val_score(rf, X, y, cv=GroupKFold(5), groups=g)
cross_val_score(rf, X, y, cv=TimeSeriesSplit(5))
validation_curve(SVC(C=1), X, y, param_name="gamma", param_range=np.logspace(-2, 3, 21), cv=5)
learning_curve(model, X, y, train_sizes=[20, 40, 80, 160, 320], cv=5, shuffle=True)
```

### scikit-learn splitters (Appendix C)

| Class | Use when | Key arguments |
|---|---|---|
| `KFold` | independent rows | `n_splits, shuffle, random_state` |
| `StratifiedKFold` | classification, rare classes | pass `y` to `split` |
| `GroupKFold` | rows share an owner | `groups=` |
| `StratifiedGroupKFold` | groups **and** class balance | `groups=, y` |
| `TimeSeriesSplit` | ordered in time | `n_splits, test_size, gap` |
| `RepeatedStratifiedKFold` | small data | `n_repeats` |
| `LeaveOneOut` | tiny data, cheap model | none |
| `GroupShuffleSplit` | a single group-aware train/test split | `groups=` |

### Troubleshooting (Appendix F)

| Symptom | Likely cause | Try |
|---|---|---|
| CV far above the real test score | leakage, groups or time | check the pipeline, groups and time order |
| CV score jumps between runs | small data, one shuffle | repeated K-fold; report the SD |
| Search takes too long | too many fits | random search, 3 inner folds |
| Best value at the edge of the range | range too narrow | widen it on a log scale |
| Test score lower than the nested estimate | distribution shift | use a time or group split |

---

## PART 5: End-of-class quiz

1. **25 X-rays per patient, 2,000 patients, model used on new patients. Which CV?** → **C: `GroupKFold` by patient ID.** Shuffled and stratified K-fold let the model recognise patients (0.91 vs 0.57). They differ only in class mix, not grouping. Leave-one-image-out is the leakiest option and needs 50,000 fits.
2. **Which evaluation is free of leakage?** → **C: `cross_val_score(make_pipeline(StandardScaler(), SelectKBest(k=10), SVC()), X, y)`.** A has a scaler on all rows (small leak). B has a selector fit with all labels (big leak, the 0.88-on-noise case). D fits a scaler on the test set itself.
3. **`best_score_` = 0.91 after a 40-setting grid. What is the honest estimate?** → **C: wrap the search in an outer CV (nested CV).** A and D reuse the rows that picked the winner, so the luck stays in. B (training accuracy) is the most optimistic number there is.

> **Golden rule:** fit on the training set, then transform/predict on the test set. Never fit anything on the test set.

---

## Conclusions (one line each)
1. **A score is a draw from a distribution.** The split sets the spread. Use stratified, group or time folds that match real use, and repeat or average to steady the number.
2. **Fit every learned step inside the training fold** (pipeline), and **ask of every column whether it exists at prediction time** (data knowledge).
3. **The winner of a search is optimistic.** Score it on rows that took no part in choosing it (nested CV), and read validation and learning curves to decide what to try next.

**Next:** Session 6 (Model Evaluation II) covers calibration, cost-based thresholds and comparing models. The course competition also opens then, in **teams of 3**.

**Assignment 1:** released in Session 3 and due in Session 8. Tasks 1 and 2 need a leakage-safe pipeline and nested CV tuning for linear and RBF SVMs. Notebook Steps 3 and 5 are the templates.

**Read before Session 6:** Raschka (2018) Section 4, and the scikit-learn calibration guide.

**Quizzes:**
- Quiz 1 was 15 minutes online at the start of this session and covered Sessions 1–4: PCA, t-SNE/UMAP, SVM maximum margin, kernels/SVR.
- Quiz 2 is in Session 9.
- There are 4 short auto-graded MCQ quizzes, done individually. The best 3 count, together worth 10% of the grade.
- The instructor said quizzes may be a surprise, at the start or end of a class.

**Session timeline:** Quiz 1 (0–15 min) → Part 1, the split lottery (15–30) → Part 2, folds and leakage (30–60) → Part 3, tuning (60–85) → Part 4, live Python (85–105) → Part 5, quiz and close (105–120).

**Study tips from the instructor:**
- Focus on fundamentals and the reasoning behind them. Syntax can always be looked up.
- Use the recordings, StatQuest on YouTube, and Claude/ChatGPT prompts such as "explain like I'm 10, include real examples, build a simulation".
- The instructor shared session-wise simulations.

---

## Rapid-fire flashcards (corrected where the deck was off)

| Term | Definition |
|---|---|
| Accuracy | fraction of all predictions that are correct |
| Precision | of predicted positives, the fraction actually positive |
| Recall | of actual positives, the fraction found |
| F1 | harmonic mean of precision and recall |
| Train/test split | separate rows so evaluation uses unseen data |
| Validation set | used to evaluate and tune during development |
| Test set | held out and used **once** for the final unbiased score |
| Overfitting | learns the training data too closely and fails on new data |
| Stratification | every fold keeps the full dataset's class proportions |
| K-fold CV | rotate which of K folds is the test set; average the scores |
| Repeated stratified K-fold | stratified K-fold run several times with new shuffles to reduce variance |
| Shuffle K-fold | shuffled K-fold **without** preserving class balance |
| Group K-fold | all rows of one group (user or patient) stay in the same fold |
| Time-series split | the test fold is always in the future relative to training |
| `cross_val_score` | runs CV and returns a score per fold |
| Std. dev. of CV scores | how much fold scores vary, i.e. stability |
| Data leakage | test or future information reaches training and inflates the score |
| Target leakage | a feature is derived from, or reveals, the target (not available at prediction time) |
| Temporal leakage | future values are used to predict the past |
| Train-test leakage | preprocessing (e.g. scaling) is fit on the full data before splitting |
| Pipeline | preprocessing and model steps fit on train and applied consistently to test |
| StandardScaler | scales to zero mean and unit SD using **learned** statistics |
| Imputer | **learns fill values** (mean, median, KNN) for missing data |
| PCA | finds directions of maximum variance |
| Feature selection | keeps relevant features; reduces training time, noise and redundancy |
| Target encoder | encodes categories using target statistics (uses y, so it leaks if fit on all rows) |
| Resampler | **changes the rows in training data, e.g. SMOTE oversampling for class balance**. ⚠️ The deck called it "smaller samples for prototypes"; the slides mean resampling for imbalance, which must go inside the pipeline. |
| Hyperparameter tuning | searching C, γ etc. using CV scores |
| Grid search | tries every combination of listed values; cost multiplies per knob |
| Random search | random combinations; wins when some knobs don't matter |
| Optuna (TPE) | samples where good trials were dense: maximise l(x)/g(x) |
| Nested CV | inner loop tunes, outer loop scores the tuned procedure on sealed folds |

## References
- Raschka (2018), *Model evaluation, model selection, and algorithm selection*, arXiv:1811.12808. **Pre-reading: Sections 1–3; Section 4 for Session 6.**
- Bergstra and Bengio (2012), *Random search for hyper-parameter optimization*, JMLR.
- Bergstra et al. (2011), *Algorithms for hyper-parameter optimization* (TPE), NeurIPS.
- Akiba et al. (2019), *Optuna*, KDD.
- Cawley and Talbot (2010); Varma and Simon (2006): selection bias and nested CV.
- Kaufman et al. (2012), *Leakage in data mining*, ACM TKDD.
- Bengio and Grandvalet (2004), *No unbiased estimator of the variance of K-fold CV*.
- Hastie, Tibshirani and Friedman, *ESL* 2nd ed., §7.10.2.
