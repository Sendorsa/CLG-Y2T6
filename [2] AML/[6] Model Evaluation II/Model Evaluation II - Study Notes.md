# Session 6: Model Evaluation II (Calibration, Decisions and Comparing Models)

*Advanced ML (ML II) · Module 3 · Lecture of 23 Nov · Course outcome CO3: evaluate models honestly*

> **Sources combined:** slides (66, with speaker notes), the Derivations PDF, the Study Guide (HTML), the Live Python notebook/PDF, the lecture transcript, the revision notes and the flashcards.
> Where the spoken lecture and the slides disagree, these notes follow the slides and mark the difference with ⚠️. All of these points are collected in the [table near the end](#spoken-lecture-vs-slides-what-to-trust).

---

## 0. The big picture

**The question for this session:** *Can we trust a score, what do we do with it, and is it really better?*

Session 5 was about making an **accuracy** honest. In Session 6 the model outputs a **probability**, and a probability only matters once it becomes a **decision**.

### Recap from Session 5 (the lecture opened with this)
- **Train / validation / test:** train to learn; validation to tune hyperparameters (C, ε, γ for SVMs and so on); test sealed for the final number.
- **Cross-validation:** train and test on different subsets in turn to check that the model generalises.
- **Metrics:** accuracy, precision, recall, AUC for classification. For regression, **R²** (share of variance explained; higher is better) and **RMSE** (root mean squared error; lower is better).
- A high score can also come from a **lucky split** or **data leakage**. Use `stratify=y`, cross-validation, and preprocessing fitted only on the training rows.

### Session plan (120 min)
| Minutes | Block |
|---|---|
| 0–5 | Plan, today's question, the decision flow |
| 5–27 | **Part 1:** can we trust the probability? (reliability, Brier, Platt, isotonic) |
| 27–55 | **Part 2:** from probability to decision (cost matrix, threshold, profit curve) |
| 55–80 | **Part 3:** is B really better than A? (noise, McNemar, bootstrap, paired CV test, groups) |
| 80–100 | **Part 4:** live Python (5 steps in Colab) |
| 100–120 | **Part 5:** quiz (3 questions), competition, what's next |

### Three outcomes (all CO3)
| # | Outcome | Tool |
|---|---|---|
| 1 | **Calibrate and check** the probability | reliability diagram, Brier score, ECE, Platt and isotonic |
| 2 | **Choose a threshold from costs** | cost matrix, `loss / (gain + loss)`, profit curve |
| 3 | **Test whether a gap is real** | McNemar, bootstrap interval, corrected paired t-test |

### A score becomes a decision in four steps
```
1. Fit a model    →  2. Check the probability  →  3. Price the mistakes  →  4. Threshold from the costs
   (P(repay))        (is 80% really 80%?)         (cost matrix)             (loss/(gain+loss))
```
Comparing models (Part 3) asks whether a change to step 1 is a **real** improvement.

### The running example: made-up loan data
- **20,000 applicants** (the notebook makes 30,000: 10k train, 10k calibrate, 10k test). About **80% repay** (y = 1), 20% default.
- **11 columns:** income **plus four near-copies of it** (salary slip, bank balance, tax paid, card limit), loan amount, monthly payment, debt-to-income, credit history, missed payments, years employed. A 12th flag marks **group B (thin credit file)**, 35% of applicants.
- **The money:**

| | Applicant repays | Applicant defaults |
|---|---|---|
| **Approve** | **+₹1,000** | **−₹9,000** |
| **Reject** | ₹0 | ₹0 |

> The five income-like columns matter later: naive Bayes counts that one fact **five times**.

---

## PART 1: Can we trust the probability?

### The weather-forecast idea (what "calibrated" means)
A weather app says "70% rain" on 10 days. It is **honest** if it rains on about 7 of them. If it rains on only 2, the app may still *rank* rainy days well, but its **numbers are not honest**.

**The check:** group cases by what was *said*, count what *happened*, compare. That is calibration.

$$\text{Calibrated} \iff P(Y=1 \mid \hat p(X) = p) = p \quad \text{for every } p$$

> "If a model says 80% for 1,000 applicants, about 800 should repay. If only 600 do, the 80% was wrong, however good the ranking looks."

### Ranking ≠ honesty
- **AUC** measures only how well a model **orders** applicants. Any increasing transformation of the scores leaves AUC unchanged.
- **Brier score** and **ECE** measure whether the probabilities are **honest**.

| Model (10k test rows) | AUC | Accuracy @0.5 | Brier ↓ | ECE ↓ |
|---|---|---|---|---|
| Logistic regression | **0.793** | 0.825 | **0.127** | **0.013** |
| Naive Bayes | 0.775 | 0.600 | **0.311** | **0.337** |
| Random forest | 0.768 | 0.823 | 0.132 | 0.021 |
| Predict 0.80 for everyone | 0.500 | 0.800 | 0.160 | n/a |

**Key point:** naive Bayes ranks about as well as the others but its Brier score (0.311) is **worse than a constant guess** (0.160).

### Poll 1: naive Bayes says "under 10% chance of repaying" for 3 in 10 applicants. How many repay?
- **Answer: D, about 60%.** 3,080 applicants were called "under 10%" (average claim **4%**). **58.5% of them repaid.**
- At the other end, 3,526 were called "90% or more" (average claim 99%), and **93.6%** repaid.
- The model is **over-confident**: its probabilities are **too extreme**. (Over-confident does **not** mean accurate.)

### The reliability diagram
1. Put predictions into **10 equal-width bins** (0–0.1, 0.1–0.2, …).
2. For each bin, plot one dot: **x = mean predicted probability**, **y = share that actually repaid**.
3. Compare with the diagonal *y = x*.

| Reading | Meaning |
|---|---|
| Dot **on the diagonal** | honest (calibrated) |
| Curve **flatter** than the diagonal | too extreme / over-confident |
| Dot **below** the diagonal | said more than happened (over-confident in that bin) |
| **Big dot** | many cases, so trust it more |

Example (logistic regression, 10,000 test applicants). Each row is one dot:

| Bin (said) | Applicants | Mean said (x) | Really repaid (y) |
|---|---|---|---|
| 0.3–0.4 | 191 | 0.35 | 0.35 |
| 0.6–0.7 | 976 | 0.65 | 0.65 |
| 0.8–0.9 | 2,568 | 0.85 | 0.88 |
| 0.9–1.0 | 3,603 | 0.95 | 0.94 |

All four rows are close to the diagonal, so LR is honest.

- LR and the forest sit on the diagonal. **Naive Bayes is nearly flat**: whether it says 4% or 85%, the true repay rate stays between 59% and 94%.
- **Always draw the diagram on rows the model has not seen.**

### Scores for probability quality

| Score | Formula | Perfect | Baseline (say 0.80 always) |
|---|---|---|---|
| **Brier** | $\frac1n\sum_i (p_i - y_i)^2$ | 0 | $\bar y(1-\bar y)$ = **0.16** |
| **Log-loss** | $-\frac1n\sum_i [y_i\ln p_i + (1-y_i)\ln(1-p_i)]$ | 0 | 0.50 |
| **ECE** (10 bins) | $\sum_b \frac{n_b}{n}\,\lvert \bar p_b - \bar y_b \rvert$ | 0 | n/a |

All three: **lower is better**.

#### Brier by hand (do this on paper)
| Loan | Said P(repay) | Outcome | (said − outcome)² |
|---|---|---|---|
| A | 0.9 | repaid (1) | 0.01 |
| B | 0.9 | default (0) | **0.81** |
| C | 0.6 | repaid (1) | 0.16 |
| D | 0.2 | default (0) | 0.04 |
| | | **Brier = mean** | **0.255** |

A confident wrong answer (loan B) costs more than the other three together.

**Log-loss is harsher still:** saying 0.9 on a default costs −ln(0.1) = **2.30**, while saying 0.9 on a repaid loan costs −ln(0.9) = **0.105**.

#### Murphy (1973) decomposition: where a bad Brier comes from
$$\text{Brier} \approx \underbrace{\bar y(1-\bar y)}_{\text{uncertainty}} - \underbrace{\sum_b \tfrac{n_b}{n}(\bar y_b - \bar y)^2}_{\text{resolution (↑ good)}} + \underbrace{\sum_b \tfrac{n_b}{n}(\bar p_b - \bar y_b)^2}_{\text{reliability = miscalibration (↓ good)}}$$

| Model | Uncertainty | Resolution | Reliability | Brier |
|---|---|---|---|---|
| Logistic regression | 0.160 | 0.033 | 0.0003 | 0.127 |
| Naive Bayes | 0.160 | 0.022 | **0.176** | 0.311 |
| Random forest | 0.160 | 0.028 | 0.0005 | 0.132 |

Naive Bayes is bad mainly because of the **reliability term (0.176)**, not because it separates cases poorly. **A calibrator removes exactly that term.**

### Why models are over-confident (tendencies, not guarantees)
| Model | Tendency | Why |
|---|---|---|
| **Naive Bayes** | **too extreme** | It adds one log-likelihood ratio per column, assuming the columns are independent. If *r* columns repeat the same evidence, the log-odds are about **r times too large** (here r ≈ 5). |
| **Logistic regression** | usually **close to honest** | It is fitted by minimising **log-loss**, which is a probability-fitting objective. |
| **Random forest** | pulled to the middle | It averages trees. Check the diagram. |
| **SVM** | not probabilities | Its scores are **distances** to the margin. |
| **kNN (k = 1)** | only 0 or 1 | It votes. |

Naive Bayes log-odds: $\log\frac{P(Y=1|x)}{P(Y=0|x)} = \log\frac{\pi_1}{\pi_0} + \sum_j \ell_j(x_j)$. Five correlated columns means the same ℓ is counted 5 times, so the correction is about ×1/5.

> ⚠️ **Lecture said** logistic regression "predicts classes, not probabilities, so it can be very over-confident." **The slides say the opposite:** LR is fitted on log-loss and is usually close to honest (ECE 0.013 here, the best of the three).
>
> ⚠️ **Lecture** explained naive Bayes with $w_1f_1 + w_2f_2 = (w_1+w_2)f_1$ for correlated features. The idea (double counting) is right, but naive Bayes isn't a weighted sum you fit. The slide reason is that **it multiplies evidence from correlated columns as if they were independent.**

### The fixes: Platt scaling and isotonic regression
Calibration learns a **small monotone correction**, fitted on **rows the model has not seen**.

| | **Platt scaling** (`method='sigmoid'`) | **Isotonic regression** (`method='isotonic'`) |
|---|---|---|
| Form | $\hat p = \sigma(A\cdot s + B) = \frac{1}{1+e^{-(As+B)}}$, where *s* = the model's log-odds | a **non-decreasing staircase** |
| Parameters | **2 numbers** (A, B), fitted by minimising log-loss (a 1-feature logistic regression) | free-form, no shape assumption |
| Pros / cons | smooth, hard to overfit; can't bend into every shape | more flexible; **needs more rows** |
| Use when | **few calibration rows (< ~200)** | **many rows (≥ 500)** |
| On naive Bayes | **A = 0.20** (≈ 1/5, which undoes the five repeated columns), **B = 1.50** | |

- **Both are monotone**, so they **keep the ranking**: AUC stays the same (0.7752 → 0.7750 / 0.7743).
- Platt's two-number sigmoid can't bend into every shape, which is why its reliability curve is **bumpier** than isotonic's.
- The lecture's reliability simulation showed the same thing: as the calibration set grows, the calibrated curves move closer to the diagonal *y = x*.
- The sigmoid maps to **(0, 1)**, so the output is a probability.

> ⚠️ **Lecture said** the sigmoid "returns +1 if x > 0 and −1 if x < 0." **That's wrong** (that is the sign function). The sigmoid smoothly maps any real number into **(0, 1)**, and Platt scaling outputs a **probability**, not a class.

#### Isotonic: pool-adjacent-violators (PAV) algorithm
Minimise $\sum_i (y_i - g(\hat p_i))^2$ over non-decreasing *g*:
1. Sort the cases by score. Each case starts as its own block.
2. If a block's mean is **higher** than the next block's mean (a "violation", because the staircase would go down), **merge** them and use the weighted mean.
3. Repeat until the block means **never decrease**. The result is a staircase.

"Iso-tonic" = single direction: it only ever goes **up**.

#### Results on naive Bayes (calibrator fitted on 10k separate rows, tested on 10k)
| | Brier | Log-loss | ECE | AUC |
|---|---|---|---|---|
| Before | 0.311 | 1.15 | 0.337 | 0.775 |
| Platt | **0.136** | 0.43 | 0.052 | 0.775 |
| Isotonic | **0.131** | 0.42 | 0.014 | 0.774 |

Using `CalibratedClassifierCV` with cv=5: sigmoid 0.139, isotonic 0.131.

#### How many calibration rows? (naive Bayes, Brier on 10k test rows, 30 repeats)
| Calibration rows | 50 | 200 | 1,000 | 5,000 |
|---|---|---|---|---|
| Platt | **0.140** | 0.136 | 0.136 | 0.136 |
| Isotonic | 0.143 | 0.136 | **0.132** | **0.131** |

#### Never calibrate on training rows
A random forest has already fitted its own training rows, so its predictions there are **too sure**:

| Random forest, Brier on test | |
|---|---|
| No calibration | 0.132 |
| Isotonic fitted on **train** rows | **0.166 (worse!)** |
| Isotonic fitted on **separate** rows | 0.132 |

> ⚠️ **Lecture said** "calibration needs to be done on the training set." What actually happens: you call `.fit(X_train, y_train)`, but **`CalibratedClassifierCV(cv=5)` cross-fits internally.** In each fold the calibrator is fitted on the held-out part, never on rows the base model trained on. It then averages the 5 calibrators. If you calibrate by hand, use a **separate calibration set**.
>
> ⚠️ **Lecture** read the forest result as "isotonic is not a good strategy for random forest." **The slide's point** is that the forest was *already* calibrated (ECE 0.021), so a calibrator on separate rows changes nothing, and **a calibrator fitted on training rows makes it worse.**

```python
from sklearn.calibration import CalibratedClassifierCV
from sklearn.naive_bayes import GaussianNB

cal = CalibratedClassifierCV(GaussianNB(), method="isotonic", cv=5)  # or method="sigmoid"
cal.fit(X_train, y_train)            # cross-fits the calibrator on held-out folds
p = cal.predict_proba(X_test)[:, 1]
```

---

## PART 2: From probability to decision

### Accuracy is not the goal
Same logistic regression (AUC 0.79, accuracy 82.5%), 10,000 test applicants:

| Rule | Approved | Profit (₹ million) |
|---|---|---|
| Approve everyone | 100% | **−9.96** |
| Approve if P(repay) ≥ **0.5** | 93% | **−5.77** |
| Approve if P(repay) ≥ **0.90** | 36% | **+1.58** |
| Reject everyone | 0% | 0.00 |

**The threshold comes from the costs, not from the number 0.5.** A default costs 9× what a repaid loan earns, and 0.5 ignores that.

### The cost matrix
A table that prices each (decision × outcome) cell, like a confusion matrix with money in it:

| | Repays | Defaults |
|---|---|---|
| **Approve** | +₹1,000 | −₹9,000 |
| **Reject** | ₹0 | ₹0 |

Real costs include more things (staff time, collection costs), but the method is the same. "Reject" is counted as 0. The profit you missed by rejecting a good applicant is a **notional loss** (an opportunity cost), not booked as a loss here.

### Poll 2: at what P(repay) do we approve? → **Answer: C, 0.90**

### The threshold formula (derivation)
For an applicant with **true** repay probability *p*, gain *G*, loss *L*:

$$E[\text{profit of approving}] = pG - (1-p)L > 0 \iff p > \frac{L}{G+L}$$

$$\boxed{\text{threshold} = \frac{\text{loss}}{\text{gain} + \text{loss}}} = \frac{9000}{10000} = 0.90$$

| P(repay) | Expected gain | Expected loss | Net | Decision |
|---|---|---|---|---|
| 0.80 | 800 | 1,800 | −1,000 | reject |
| 0.90 | 900 | 900 | 0 | **break-even** |
| 0.95 | 950 | 450 | +500 | approve |

Intuition: out of 10 approved loans, **at least 9 must repay** just to break even (9 × 1,000 = 1 × 9,000).

**General four-cell form (Elkan 2001):** with $c_{FP}$ = cost of approving a bad one, $c_{FN}$ = cost of rejecting a good one, and correct decisions costing 0:
$$\text{act when } p > \frac{c_{FP}}{c_{FP} + c_{FN}}$$
(Gains are just negative costs.) **Equal costs give the familiar 0.5.**

### The profit curve confirms it
For each threshold from 0.01 to 0.99, approve everyone at or above it and add up the money.
- The shape is **loss → break-even → peak → falls back to 0** (at threshold 1 nobody is approved).
- **Best on the data: 0.91, +₹1.61 M**, approving 32.6%. **The formula's 0.90 gives +₹1.58 M** (within 2%).
- Over 30 fresh data sets the best threshold averaged **0.90** (sd 0.013, range 0.87–0.92).

#### Confusion matrix with money at 0.90
| | Repays | Defaults | Total |
|---|---|---|---|
| **Approved** | 3,401 → +₹3.40 M | 202 → −₹1.82 M | 3,603 |
| **Rejected** | 4,603 → ₹0 (missed) | 1,794 → ₹0 (avoided) | 6,397 |

Net = 3,401 × 1,000 − 202 × 9,000 = **₹1.583 M**. Rejecting 1,794 defaulters **avoided ₹16.1 M** of losses. Precision at 0.90 = 3,401 / 3,603 = **94.4%**.

### The threshold moves with the loss-to-gain ratio (gain fixed at ₹1,000)
| Loss of a default | Ratio | Formula | Best on data |
|---|---|---|---|
| ₹1,000 | 1:1 | 0.50 | 0.57 |
| ₹3,000 | 3:1 | 0.75 | 0.76 |
| ₹9,000 | 9:1 | 0.90 | 0.91 |
| ₹19,000 | 19:1 | 0.95 | 0.93 |

**The costlier the mistake, the more sure we must be: the threshold rises towards 1.** The formula is the starting point. The data value differs a little because samples are finite.

### The formula needs calibrated probabilities
| Probabilities from | Best threshold on data | Profit at best |
|---|---|---|
| Logistic regression | 0.91 (formula 0.90) | ₹1.58 M at 0.90 |
| **Raw** naive Bayes | **0.76** (not 0.90!) | ₹1.35 M |
| Naive Bayes + **isotonic** | **0.89** | ₹1.32 M |

The formula is a promise about **honest** probabilities, so **calibrate first, then apply the formula.** (Technically: if a monotone map *g* turns raw scores into honest probabilities, the best raw cut-off is $g^{-1}(t^*)$. Isotonic maps raw 0.76 to about 0.889.)

> ⚠️ **Lecture said** naive Bayes's profit "doesn't change with the threshold because naive Bayes doesn't depend on calibration." **The slide's point** is that raw NB's best cut-off is in the wrong place (0.76) because **its numbers aren't real probabilities**, and calibrating moves it back to about 0.89.

### Other ways to pick a threshold
| Approach | Rule | Loan data |
|---|---|---|
| **From the costs** (best: says *why*) | loss / (gain + loss) | 0.90 |
| **From capacity** | approve the **top k%** by P(repay) | top 33% gives about the same cut-off |
| **From a precision target** | smallest threshold that gives enough repayers among approvals | precision at 0.90 = 94.4% |

All three pick a point on the same curve.

> ⚠️ **Lecture** linked "capacity" to kNN and clustering. It just means **how many applicants the business can handle**: rank by P(repay) and take the top k%.

### The loan case in 5 steps (this is Assignment 1, Task 3)
1. **Fit** a model: logistic regression, AUC 0.79.
2. **Check** it: reliability diagram, ECE 0.013.
3. **Price** the mistakes: +₹1,000 / −₹9,000.
4. **Threshold** = 9,000 / 10,000 = **0.90**.
5. **Check the profit curve**: +₹1.58 M (against −₹5.77 M at 0.5).

### Quick check (slides 29–30)
| Case | Working | Threshold |
|---|---|---|
| Good customer +₹200, bad −₹800 | 800 / (200 + 800) | **0.80** |
| Hit +₹100, miss −₹100 | 100 / 200 | **0.50** |
| Spam: hiding a real email costs 20, missing a spam costs 1 | hide when p·1 > (1−p)·20, so p > 20/21 | **0.952** |

---

## PART 3: Is B really better than A?

### The teaser
On the **same 1,000 test rows**: **A (logistic) 83.0%**, **B (forest) 81.8%**, so A leads by +1.2 points. Lucky split, or real? **We need a test, not a feeling.**
(The honest answer: **this data cannot tell**, even though on 30,000 rows A really is 0.8 points better: 82.8% vs 82.0%.)

### How much can chance move a score?
A model with true accuracy *p* on *n* test rows:
$$SE(\hat a) = \sqrt{\frac{p(1-p)}{n}}$$
Two **equal** models, each on **its own** test rows: $SD(\text{gap}) = \sqrt{2p(1-p)/n}$.

**Poll 3:** two equal 85% models, 1,000 rows each. What gap does chance give 1 time in 20? **Answer: C, about 3 points.**
$$1.96\sqrt{\frac{2 \times 0.85 \times 0.15}{1000}} = 1.96 \times 0.016 = \pm 3.1 \text{ points}$$
(Simulated with 100,000 pairs: ±3.1.) **A 1-point gap on 1,000 rows says very little.** With 10,000 rows the band shrinks to about ±1 point.

> 1.96 is the z-value for the middle **95%** of a normal distribution ("1 time in 20" = 5%).

### Use the same rows for both models (paired comparison)
On the same rows, hard applicants are hard for both models. **Only rows where the models disagree carry information.**

|  | **B right** | **B wrong** |
|---|---|---|
| **A right** | 801 (both right) | **b = 29** (only A) |
| **A wrong** | **c = 17** (only B) | 153 (both wrong) |

Gap = (b − c)/n = 12/1000 = 1.2 points.

| Standard error of the gap | Formula | Value |
|---|---|---|
| **Unpaired** (different rows) | $\sqrt{p_A(1-p_A)/n + p_B(1-p_B)/n}$ | **1.70 points** |
| **Paired** (same rows) | $\dfrac{\sqrt{b + c - (b-c)^2/n}}{n}$ | **0.68 points** (2.5× smaller) |

**Always compare models on the same test rows (or the same CV folds).**

### McNemar's test
**Null hypothesis:** the models are equally good, so each of the **b + c** disagreements is a **fair coin flip**: $b \sim \text{Binomial}(b+c, \tfrac12)$.

| Form | Formula | Example (29 vs 17) |
|---|---|---|
| **Exact** (two-sided) | $2\,P(X \ge \max(b,c)),\ X\sim\text{Bin}(b+c, 0.5)$ | **p = 0.104** |
| Chi-square, with continuity correction | $\dfrac{(\lvert b-c\rvert - 1)^2}{b+c}$, 1 df | 2.63, p = 0.105 |

**29 against 17 is not unusual for a fair coin**, so the result is **not significant**. The 801 both-right and 153 both-wrong rows add nothing.

```python
from scipy import stats
n_a = int((okA & ~okB).sum()); n_b = int((~okA & okB).sum())
stats.binomtest(n_a, n_a + n_b, 0.5).pvalue      # 0.104
```

> ⚠️ **Lecture concluded** "A has 29 rights vs B's 17, so **A is the better model**." **That's exactly the mistake McNemar guards against.** You must ask whether 29 vs 17 could happen by chance. p = 0.10 > 0.05, so **we cannot say A is better.** (Quiz Q3 tests this.)

### Bootstrap interval for the gap
1. **Resample** the 1,000 test rows **with replacement**.
2. Recompute A − B.
3. Repeat **2,000×** and take the **2.5th and 97.5th percentiles**.

**Result: −0.1 to +2.6 points.** It **includes 0**, which agrees with McNemar (p = 0.10). The big advantage: it **works for any metric** (AUC, profit, recall) where there's no simple formula.

### Power: "not significant" ≠ "no difference"
The real gap is 0.8 points. How often does McNemar (p < 0.05) find it? (300 test sets per size)

| Test rows | A ahead in the draw | McNemar significant |
|---|---|---|
| 500 | 72% | **5%** |
| 1,000 | 85% | **15%** |
| 2,000 | 92% | 37% |
| 5,000 | 100% | 73% |
| 6,000 | 100% | 83% |
| 10,000 | 100% | 98% |

**About 5,500–5,800 rows are needed for 80% power.** Formula, with true gap δ = 0.0083 and disagreement share $p_d$ = 0.0506:
$$n \approx \frac{\left(z_{\alpha/2}\sqrt{p_d} + z_\beta\sqrt{p_d - \delta^2}\right)^2}{\delta^2} \approx 5{,}800$$

**Small differences need big test sets.** Work this out *before* collecting data.

> ⚠️ **Lecture read this table** as "accuracy increases as we add rows." **No.** The models are fixed. The columns are **how often A came out ahead** and **how often the test detected the real gap.** More test rows give **more power**, not higher accuracy.

### The CV trap: the naive paired t-test cries wolf
Repeated K-fold gives J fold differences $d_1, \dots, d_J$. A naive paired t-test treats them as **independent**. **They aren't**: any two training sets **share most of their rows**, so the $d_j$ are positively correlated ($\rho \approx n_{test}/(n_{test}+n_{train})$).

| Test | Variance of the mean difference | False alarms on truly equal models |
|---|---|---|
| Naive paired t-test | $\dfrac{\text{var}(d)}{J}$ | **44%** (ideal is 5%) |
| **Corrected resampled t-test** (Nadeau & Bengio 2003) | $\text{var}(d)\left(\dfrac1J + \dfrac{n_{test}}{n_{train}}\right)$ | **2%** |

$$t = \frac{\bar d}{\sqrt{\text{var}(d)\left(\frac1J + \frac{n_{test}}{n_{train}}\right)}}, \qquad df = J-1$$

For **5-fold × 10 repeats** (J = 50), $n_{test}/n_{train} = 1/4$, so the factor is 0.02 + 0.25 = **0.27 instead of 0.02**: the variance is **13.5× larger** and the SE **3.7× larger**. (For K-fold, $n_{test}/n_{train} = 1/(K-1)$.)

Setup used: 300 comparisons of LR vs a random forest on **fair-coin labels** (both truly 50%), 200 rows. Alternative: **Dietterich's 5×2 cv F-test.**

### Which test when (slide 40)
| How the models were scored | Test | Report |
|---|---|---|
| One fixed test set, **accuracy** | **McNemar (exact)** | b, c and p |
| One fixed test set, **any metric** | **Bootstrap interval** of the gap | gap and 95% interval |
| **Repeated K-fold CV** | **Corrected resampled t-test** | mean gap and p |
| **Many data sets** | Wilcoxon signed-rank (mention only, not in the syllabus) | ranks and p |

Refs: Dietterich (1998); Nadeau & Bengio (2003); Demšar (2006).

### Significant ≠ useful: three questions for any comparison
1. **How big?** 0.8 points of accuracy.
2. **What is it worth?** On 10,000 applicants that is about **80 more correct decisions**.
3. **How sure?** An interval or a p-value, **with the number of rows used**.

A tiny gap can be significant on a huge test set and still not be worth a more complex model.

### Metrics by group (fairness check; handle with care)
One threshold of 0.90 for everyone. Logistic regression, 30,000 made-up applicants:

| | Group A (thick file, 65%) | Group B (thin file, 35%) |
|---|---|---|
| Approved | **40.2%** | **33.0%** |
| Good applicants approved | 46.9% | 39.5% |
| Defaulters approved | 11.4% | 8.9% |

For group g with threshold $t_g$: approval rate = $P(\hat p \ge t_g \mid g)$; good approved = $P(\hat p \ge t_g \mid Y=1, g)$; defaulters approved = $P(\hat p \ge t_g \mid Y=0, g)$.

| Rule | A approved | B approved | Profit (₹ M) |
|---|---|---|---|
| One threshold, 0.90 | 40.2% | 33.0% | 5.14 |
| Group B at **0.875** (equal approval) | 40.2% | 40.2% | 5.29 |
| Group B at 0.878 (equal good-approved) | 40.2% | 39.4% | 5.26 |

- With equal approval (group B at 0.875): good applicants approved become **46.9% (A) vs 47.9% (B)**, and defaulters approved **11.4% vs 11.6%**.
- **Overall numbers can hide group differences, so always report rates by group.**
- **Impossibility result** (Chouldechova 2017; Kleinberg et al. 2016): when base rates differ, a calibrated score **cannot** equalise false-positive and false-negative rates in both groups (unless it is perfect). Here the base rates are close (81.1% vs 78.9%), so the rates move together.
- **Which rates to equalise is a policy choice. We measure; the organisation decides.**

---

## Extra from the spoken lecture (and the flashcards)

### p-values and the null hypothesis
- **Null hypothesis (H₀):** the default "no effect" assumption. Example: *age has no relationship with default*. For McNemar, H₀ is *the two models are equally good*.
- **p-value:** the probability of seeing a result at least this extreme **if H₀ were true**.
  - **p < 0.05:** significant, so reject H₀.
  - **p ≥ 0.05:** not enough evidence (this ≠ proof of no effect; see Power).
- **Confidence interval (95%):** a range built so that it contains the true value 95% of the time.

> ⚠️ **Lecture said** 0.05 is used "because we want at least 95% of predictions correct." **Not quite.** 0.05 is the **false-alarm rate** we accept: the chance of calling a difference significant when H₀ is true. It has nothing to do with the model's accuracy.

### Feature-significance tests (mentioned in the lecture)
| Test | Feature type | Idea |
|---|---|---|
| **ANOVA** | **numerical** feature vs class | Split by class (repay vs default) and test whether the group means of the feature differ. |
| **Chi-square** | **categorical** feature vs class | Test whether category counts depend on the class. |

### Z-score (side note from the lecture)
z = (x − mean) / sd = how many standard deviations a value is from the mean. For outlier detection on bell-shaped data, |z| > 3 is treated as an outlier. In Part 3, **1.96** is the z for a two-sided 95% interval.

### Other flashcard terms
- **Cost function:** the error a model minimises during training (e.g. log-loss for logistic regression).
- **Tree split threshold:** the cut-off on a feature at a decision-tree node that decides which branch a row follows.
- **Stratify:** a split that keeps the class proportions the same in train and test (Session 5).
- **Data leakage:** test information influences training and inflates the score (Session 5).

---

## PART 4: Live Python notebook (5 steps), with expected numbers

Needs only **NumPy, SciPy, scikit-learn** (`stats.binomtest` needs SciPy ≥ 1.7). Data: `make_loans(30000, seed=0)` → `train` 0–10k, `calib` 10k–20k, `test` 20k–30k. Setup prints **share that repay ≈ 0.802**, thin-file share ≈ 0.35. Every step ends with an `assert` check cell. Seeds are fixed; random-forest numbers can differ slightly between library versions.

**Helper functions:**
```python
def reliability(p, y, bins=10):   # one row per bin: (mean said, share happened, count)
    idx = np.minimum((p * bins).astype(int), bins - 1)
    return [(p[idx==b].mean(), y[idx==b].mean(), int((idx==b).sum()))
            for b in range(bins) if (idx==b).any()]

def ece(p, y, bins=10):           # gap weighted by bin size
    return sum(n/len(p) * abs(said - real) for said, real, n in reliability(p, y, bins))
```

| Step | What | Expected |
|---|---|---|
| **1** Trust? | Fit LR, GaussianNB and RF on train; score on test | AUC 0.793/0.775/0.768; Brier 0.127/0.311/0.132; ECE 0.013/0.337/0.021; baseline Brier 0.158. NB "<10%": 3,080 applicants, 58.5% repaid |
| **2** Fix | `CalibratedClassifierCV(GaussianNB(), method=…, cv=5)`; Platt by hand = `LogisticRegression(C=1e6)` on `logit(p_cal)`; `IsotonicRegression(out_of_bounds="clip")` | Brier 0.311 → 0.139 (sigmoid cv) / 0.131 (iso cv); by hand A = 0.20, B = 1.50, Brier 0.136 / 0.131, ECE 0.052 / 0.014; RF iso on train rows 0.166 vs separate 0.132 |
| **3** Decide | `profit(p, y, t)` over 99 thresholds | best 0.91, +1.61 M (32.6% approved); everyone −9.96; at 0.5 −5.77; at 0.9 +1.58; confusion 3401/202/4603/1794; raw NB best 0.76, calibrated 0.89 |
| **4** B > A? | LR vs RF on 1,000 rows; McNemar; bootstrap; SE; power | A 0.830, B 0.818; 801/29/17/153; p = 0.104; CI −0.1 to +2.6; SE 1.70 vs 0.68; equal models ±3.1; power 5/15/37/73/83/98% |
| **5** CV and groups | `compare_cv`: 5-fold × 10 on fair-coin labels, 60 comparisons; group rates at 0.90 | false alarms: naive ≈ 40–43%, corrected ≈ 2%; approved 40.2% vs 33.0%; group B needs 0.875 |

**Key code: profit curve**
```python
def profit(p, y, t, gain=1000, loss=9000):
    approve = p >= t
    return float(np.where(y[approve] == 1, gain, -loss).sum())
ts = np.linspace(0.01, 0.99, 99)
best = ts[np.argmax([profit(p_lr, yt, t) for t in ts])]   # 0.91
formula = 9000 / (1000 + 9000)                              # 0.90
```

**Key code: bootstrap and corrected t-test**
```python
gaps = [a[i].mean() - b[i].mean() for i in (rng.randint(0, 1000, 1000) for _ in range(2000))]
np.percentile(gaps, [2.5, 97.5])                             # ≈ [-0.001, 0.026]

d = np.array(fold_diffs); J = len(d); v = d.var(ddof=1)
t_naive = d.mean() / np.sqrt(v / J)
t_corr  = d.mean() / np.sqrt(v * (1/J + 1/(K-1)))           # n_test/n_train = 1/(K-1)
p = 2 * stats.t.sf(abs(t_corr), J - 1)
```

### Troubleshooting (Appendix F)
| Symptom | Likely cause | Try |
|---|---|---|
| Reliability diagram is jumpy | too few rows in some bins | fewer bins, or equal-count bins |
| Calibrated, but profit is poor | wrong costs, or the class mix changed | recheck the cost matrix and the data |
| Threshold moves between datasets | small sample | report the profit curve, not one number |
| McNemar "not significant" | too few rows (not "no difference") | more rows, or report the interval |
| CV test flags everything | folds treated as independent | use the corrected test |

---

## PART 5: End-of-class quiz

| Q | Question | Answer | Why |
|---|---|---|---|
| 1 | Said "about 80%" for 1,000 applicants; 600 repaid | **B: over-confident** | 80% said, 60% happened, so one dot **below** the diagonal. A calibrated model would have about 800 repay. |
| 2 | Good +₹200, bad −₹800; approve when P(good) ≥ ? | **C: 0.80** | 800/(200+800). At p = 0.8: expected gain 160 = expected loss 160. (0.20 = gain/total ✗, 0.25 = gain/loss ✗, 0.5 = habit ✗) |
| 3 | Only A right on 40 of 2,000 rows, only B right on 28 | **A: McNemar p ≈ 0.18, not significant** | Only the 68 disagreements matter; `binomtest(40, 68, 0.5)` = 0.182. "A is better" ✗; unpaired t-test ignores pairing ✗; "no test possible" ✗ (McNemar needs only one test set). |

---

## Admin and what's next

The instructor also shared a **simulations site** (on the notice board) with interactive demos for every session so far (PCA, the Session 6 reliability and profit explorers, and others). Use it for self-paced revision.

| From the slides | From the spoken lecture |
|---|---|
| **Session 7:** Lab 1 (SVMs and evaluation, hands-on) | Class on **Wed 25 Nov, 5:30–7:30** |
| **Assignment 1** due **Session 8**: **Task 3** = calibrate the best model and set a threshold from a given cost matrix (notebook Steps 2–3); **Task 4** = SVM vs random forest with a **paired test across folds** (Step 5, corrected test) | Assignment 1 released today as a Colab with TODOs and short answers; **data is customised by your roll number** (enter it first); about 1 week to complete |
| **Quiz 2** at the start of Session 9 | ⚠️ **A 15-min quiz (20–25 MCQs) on Sessions 1–4 (PCA, t-SNE, UMAP, SVM) in the next class (Wed 25th).** About 4 quizzes in total, best 3 count. Only students present in class can submit. Platform: Google Form or the Scaler tool. |
| **Course competition** (20%): Kaggle Community, tabular classification with a business framing; teams of 3; 5 submissions/day; no external data or pretrained NNs; the notebook must reproduce the predictions. Marks: 10% private leaderboard (bands) + 10% notebook and 2-page report (validation and leakage 4, model and tuning 3, explainability 2, clarity 1). Closes Session 17, showcase Session 18. | The instructor said to "ignore the competition" for now |

> ⚠️ The quiz timing differs between sources. **Go by what the instructor announced** (a quiz on Wed 25th covering Sessions 1–4) and confirm it on the class channel.

---

## Spoken lecture vs slides: what to trust

| Topic | Spoken lecture said | Correct (slides / derivations) |
|---|---|---|
| What "calibration" is | picking a threshold (e.g. 0.65) to classify; the speed-limit analogy | Calibration = making **probabilities honest** (80% means 80%). **Choosing the threshold is a separate step**, done from costs. |
| Threshold too low/high | "both make the model over-confident" | Over-confidence is about **probabilities being too extreme**. A bad threshold just gives a bad decision / less profit. |
| Sigmoid | outputs −1 or +1 | maps to **(0, 1)**: a probability |
| Logistic regression | predicts classes, so it's over-confident | fitted on log-loss, so **usually well calibrated** (ECE 0.013) |
| Where to fit the calibrator | "on the training set" | on **unseen rows** (cv=5 cross-fits internally); train-row isotonic on the RF gave 0.166 vs 0.132 |
| Naive Bayes profit curve | "doesn't depend on calibration" | raw NB's best cut-off is **misplaced (0.76)**; calibrated, it is 0.89 |
| McNemar 29 vs 17 | "A has more rights, so A is better" | **p = 0.104, not significant**: we can't tell |
| Power table | "accuracy increases with more rows" | it shows **detection rate (power)** rising with test-set size |
| p < 0.05 | "we want 95% of predictions correct" | 5% = accepted **false-alarm rate** under H₀ |
| Capacity threshold | about kNN / clustering | approve the **top k%** the business can handle |
| Bootstrap | "the model which has the bigger interval is better" | look at whether the interval for the **gap** contains **0** |

---

## Conclusions (one line each)
1. **Check a probability, don't assume it.** Use a reliability diagram plus Brier/ECE. Platt or isotonic, fitted on unseen rows, fixes it and **keeps the ranking**.
2. **The threshold comes from the costs:** `loss / (gain + loss)` on **calibrated** probabilities, confirmed by the profit curve (−₹5.77 M at 0.5 vs +₹1.58 M at 0.90).
3. **A gap is real only if it survives the noise.** Compare on the same rows; use McNemar, a bootstrap interval or the corrected CV t-test; report the **size and its interval**.

---

## Formula cheat sheet

| Idea | Formula | Value in class |
|---|---|---|
| Calibrated | $P(Y=1 \mid \hat p = p) = p$ | say 80%, 80% happen |
| Brier | $\frac1n\sum(p-y)^2$ | 0.255 (four loans); baseline $\bar y(1-\bar y)$ = 0.16 |
| Log-loss | $-\frac1n\sum[y\ln p + (1-y)\ln(1-p)]$ | NB 1.15 → 0.42 |
| ECE | $\sum_b \frac{n_b}{n}\lvert\bar p_b - \bar y_b\rvert$ | 0.013 / 0.337 / 0.021 |
| Platt | $p = 1/(1+e^{-(As+B)})$, s = log-odds | A = 0.20, B = 1.50 |
| Threshold | $L/(G+L)$ or $c_{FP}/(c_{FP}+c_{FN})$ | 0.90 |
| SE of accuracy | $\sqrt{p(1-p)/n}$ | |
| Gap between equal models (95%) | $1.96\sqrt{2p(1-p)/n}$ | ±3.1 points |
| Paired SE of a gap | $\sqrt{b+c-(b-c)^2/n}\,/\,n$ | 0.68 points |
| McNemar exact | $2P(X\ge\max(b,c))$, $X\sim\text{Bin}(b+c,\tfrac12)$ | 0.104 (29/17); 0.182 (40/28) |
| McNemar χ² | $(\lvert b-c\rvert-1)^2/(b+c)$ | 2.63 |
| Corrected CV variance | $\text{var}(d)(1/J + n_{test}/n_{train})$ | 0.27 vs 0.02 at J = 50, K = 5 |
| Power (rows needed) | $\big(z_{\alpha/2}\sqrt{p_d}+z_\beta\sqrt{p_d-\delta^2}\big)^2/\delta^2$ | ≈ 5,800 |

## Misconceptions and the reply
| Student says | Reply |
|---|---|
| "High AUC means good probabilities." | AUC depends only on order. NB had AUC 0.775 and a Brier worse than a constant guess. |
| "Over-confident means accurate." | It means the probabilities are too extreme. |
| "Calibrate on the training data." | Use unseen rows: train-row isotonic made the forest's Brier 0.166 vs 0.132. |
| "The threshold is 0.5." | Only when both mistakes cost the same. |
| "The formula works for any model." | Only for calibrated probabilities (raw NB wanted 0.76). |
| "Not significant means no difference." | It may mean too few rows (the real 0.8-point gap was found only 15% of the time at 1,000 rows). |
| "A paired t-test on CV folds is fine." | Folds share training rows: 44% false alarms vs 2% corrected. |
| "Significant means it matters." | Ask how big and what it's worth. |
| "Should we equalise rates across groups?" | That's a policy choice. Our job is to measure and explain what each choice changes. |

---

## Rapid-fire flashcards
| Term | Meaning |
|---|---|
| Calibration | adjusting predicted probabilities so they match observed frequencies |
| Threshold | cut-off probability above which a case is assigned to the positive class |
| Over-confidence | predicted probabilities more extreme than the true likelihood |
| Reliability diagram | observed share vs predicted probability, per bin; diagonal = calibrated |
| Brier score | mean squared gap between probability and the 0/1 outcome; lower is better |
| ECE | bin-size-weighted average gap between predicted and observed |
| Log-loss | cross-entropy; heavily punishes confident wrong predictions; lower is better |
| Platt scaling | sigmoid(A·s + B) on the model's log-odds; 2 parameters; small data |
| Isotonic regression | non-decreasing staircase (PAV); flexible; ≥ 500 rows |
| CalibratedClassifierCV | sklearn wrapper: fits the model + Platt/isotonic calibrator with internal CV |
| Sigmoid | S-shaped function mapping any real number into (0, 1) |
| Cost function | the error a model minimises during training |
| Cost matrix | profit/loss for each (approve/reject × repay/default) cell |
| Profit curve | total profit vs threshold; its peak is the best cut-off |
| Break-even | expected gains from approved loans exactly cover expected losses (p = 0.90 here) |
| Notional loss | profit forgone by rejecting applicants who would have repaid |
| Threshold formula | loss / (gain + loss), e.g. 9000/10000 = 0.9 |
| Precision target | set the cut-off so the approved group reaches the required precision |
| Top-k percentile | approve only the highest-scoring fraction (capacity) |
| Correlated features (NB) | double-counted evidence makes NB extreme and over-confident |
| Tree split threshold | cut-off on a feature at a tree node that picks the branch |
| McNemar test | compares two models using only the rows where they disagree |
| Confidence interval | range that contains the true metric with a given probability (95%) |
| Bootstrap interval | CI made by resampling the test rows with replacement |
| Standard error | estimated SD of a metric across samples |
| p-value | P(result at least this extreme \| H₀ true); < 0.05 = significant |
| Null hypothesis | default "no effect / no difference" assumption |
| Power | chance a test detects a difference that is really there |
| Corrected resampled t-test | Nadeau–Bengio: variance × (1/J + n_test/n_train) |
| ANOVA | tests whether a **numerical** feature is related to the target |
| Chi-square test | tests whether a **categorical** feature is related to the target |
| Z-score | SDs from the mean; \|z\| > 3 is an outlier; 1.96 gives 95% |
| Stratify | split keeping the class proportions in both sets |
| Data leakage | test information influences training and inflates the score |

## References
- Raschka (2018), *Model evaluation, model selection, and algorithm selection in ML*, arXiv:1811.12808, **§4 (pre-reading)**.
- scikit-learn user guide: *Probability calibration* (pre-reading).
- Platt (1999); Zadrozny & Elkan (2002); Niculescu-Mizil & Caruana (2005): calibration.
- Murphy (1973): Brier decomposition.
- Elkan (2001): cost-sensitive learning (threshold formula).
- McNemar (1947); Dietterich (1998): comparing classifiers, 5×2 cv.
- Nadeau & Bengio (2003): corrected resampled t-test.
- Efron & Tibshirani (1993): bootstrap.
- Demšar (2006): comparing over many datasets (Wilcoxon).
- Chouldechova (2017); Kleinberg, Mullainathan & Raghavan (2016): fairness trade-offs.
