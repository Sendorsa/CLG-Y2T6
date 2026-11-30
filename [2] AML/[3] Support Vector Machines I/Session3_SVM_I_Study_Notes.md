# Session 3: Support Vector Machines I, Maximum-Margin Classifiers

**AML (ML II) · Module 2 · Lecture on 13 Nov**
Sources merged: slides (62 incl. appendix + speaker notes), Derivations PDF (11 sections), Live Python notebook (`s.txt` = same as `AML_Session3_Live_Python.pdf`), lecture transcript, flashcards.

**Learning outcomes (one quiz question tests each):**
1. Explain the maximum-margin idea and the role of support vectors.
2. Tune **C** and explain its effect.
3. Compare **hinge loss** with **logistic loss**.

**Session plan (120 min):** Part 1: threshold, margin and odd points (25 min, Poll 1) → Part 2: hyperplanes, margins, loss and scaling (55 min, Polls 2 and 3) → Part 3: live Python in Colab, 7 steps (25 min) → Part 4: quiz and wrap-up (15 min). The running example is loan default (repaid vs defaulted). In class the instructor framed it with features such as age, employment status, loan amount and salary; Assignment 1 uses the same setting with 28 features.

**The big story in one line:** *Put the boundary in the middle of the widest street. Only the points on or inside the street (the support vectors) decide where it goes. C sets the price of letting points into the street. Scale features first.*

---

## 0. Recap: three rules from Sessions 1–2 (all three apply to SVMs)

| # | Rule | Why it matters for SVM |
|---|---|---|
| 1 | **Scale first** (unless features share a unit, e.g. pixels) | The margin is a Euclidean distance and the penalty is ‖w‖². Neither is unit-free. |
| 2 | **Fit inside a Pipeline** | The scaler and model learn from the training folds only, so nothing leaks. |
| 3 | **Maps are for looking, evidence comes from CV** | C is chosen by cross-validation, never by training accuracy. |

Workflow reminder from class: train/test split first → `fit` only on train → `transform` train and test separately → `predict` on test.
**k-fold CV:** split the training data into k folds (e.g. 5 × 20 rows). Each fold takes one turn as the validation fold, and you average the k scores.

---

## 1. One feature: thresholds and margins

**Setup (credit utilisation %):** repaid = 12, 18, 22, 27, 33, **38** · defaulted = **58**, 64, 70, 77, 83, 90.
Every threshold between 38 and 58 gets all 12 training points right. **Which threshold should we pick?**

- **Margin** = the shortest distance from the threshold to any observation.
- **Maximal margin classifier (MMC)** = the threshold with the **largest** margin.

Let *a* be the largest negative value and *b* the smallest positive value:

$$\gamma(t)=\min(t-a,\;b-t),\qquad t^\star=\frac{a+b}{2},\qquad \gamma(t^\star)=\frac{b-a}{2}$$

**Why the midpoint wins:** as t increases, t−a grows and b−t shrinks. The smaller of the two is largest where they are equal.

| Threshold | 40 | 44 | **48** | 52 | 57 |
|---|---|---|---|---|---|
| Margin | 2 | 6 | **10** | 6 | 1 |

- **Poll 1 answer: B (48).** All the thresholds have zero training error, and **only the margin differs**.
- A threshold at 40 "hugs" the repaid class. A new applicant at 45 is 7 away from the repaid group and 13 away from the defaulters, yet the threshold at 40 calls them a **defaulter**. That is a bad prediction.
- **Street** = the band between the two margin edges, which is **2 × margin** wide (here 20 = b − a).
- In sklearn, `SVC(kernel="linear", C=1e6)` gives threshold 48, margin 10, **w = 0.1, b = −4.8**. A huge C behaves like a hard margin.

---

## 2. Outliers: hard margin vs soft margin

**Add one odd repaid applicant at 55**, sitting among the defaulters.

| | Hard margin (C = 10⁶) | Soft margin (C = 0.01) |
|---|---|---|
| Threshold | **56.5** (midpoint of 55 and 58) | **51** |
| Margin (half-width) | 1.5 | 13 (street edges at 38 and 64) |
| Support vectors | 55, 58 | **38, 55, 58, 64** |
| Training errors | 0 | 1 (55 is misclassified) |
| New applicant at 52 | "repaid" ✗ (it is 6 from 58 and 14 from 38) | "defaulted" ✓ |

- The MMC is **sensitive to outliers**: one odd point drags the boundary.
- **Soft margin** lets some points sit inside the street or on the wrong side.
- **Why 51 and not 48?** The SVM trades the width of the street against the slack it pays on 55 and 58. 51 is where that balance lands. It is **not** a simple midpoint.

**Working the C = 0.01 solution by hand** (‖w‖ = 1/13, threshold 51, street edges at 38 and 64):

| Point | y | f(x) | y f(x) | ξ | α | Role |
|---|---|---|---|---|---|---|
| 38 | −1 | −1.0000 | 1.0000 | 0 | 0.001805 | on the margin |
| 55 | −1 | 0.3077 | −0.3077 | 1.3077 | 0.01 = C | misclassified, at the cap |
| 58 | +1 | 0.5385 | 0.5385 | 0.4615 | 0.01 = C | inside the street, at the cap |
| 64 | +1 | 1.0000 | 1.0000 | 0 | 0.001805 | on the margin |

- Every other point is outside the street and has α = 0.
- **Dual check:** set α₃₈ = α₆₄ = a. Then Σαy = 0, because the two capped terms (+C and −C) cancel. Also w = Σαyx = 26a + 3C = 1/13, which gives a = 0.001805, below the cap.
- **Objective:** soft = ½‖w‖² + CΣξ = 0.00296 + 0.01 × 1.7692 = **0.02065**. Hard margin = ½(1/1.5)² = **0.2222**. At this C, the soft solution is much cheaper.

### Bias–variance view
| | Bias | Variance |
|---|---|---|
| **Hard margin** (no violations) | low (follows the training data) | **high** (swings with every odd point) |
| **Soft margin** | a little higher | **much lower** |

**Terminology:** *soft margin classifier = support vector classifier (SVC)*. **Support vectors** are the observations **on the edge of the street or inside it**.

### Board example from class (instructor's poll)
Red: 10, 15, 20, 30 · Green: 35, 40, 45, 50, 55.
- **Hard margin** uses 30 and 35: threshold 32.5, margin = (35−30)/2 = **2.5**.
- **Soft margin** treats 30 as an outlier and uses 20 and 35: margin = (35−20)/2 = **7.5**.
- ⚠️ The instructor swapped these two values at the end of the explanation. The correct pairing is **hard = 2.5, soft = 7.5**.

### C sweep on the 13 one-feature points ("C is a price, not a count")
| C | Threshold | Half-width | # SVs | Train errors | Applicant at 52 |
|---|---|---|---|---|---|
| 10⁻⁴ | 55.16 | 40.16 | 12 | 0 | repaid |
| 10⁻³ | 51.50 | 18.50 | 6 | 1 | defaulted |
| 10⁻² | 51.00 | 13.00 | 4 | 1 | defaulted |
| 3·10⁻² | 51.00 | 11.11 | 2 | 1 | defaulted |
| 5·10⁻² | 54.33 | 6.67 | 2 | 1 | repaid |
| 10⁻¹ → 10³ | 56.50 | 3.33 → 1.50 | 2 | 0 | repaid |

- As C grows, the threshold moves toward the odd point and the street narrows. From C ≈ 1 onward you get the hard-margin solution.
- At a **tiny C**, violations are so cheap that w → 0 and almost every point sits on or inside the street. Training errors fall back to 0, but at a different threshold.
- With **one feature**, the choice of C barely matters: CV accuracy stays between 0.835 and 0.840 for every C from 10⁻⁴ to 10³. With many features (text) it matters a lot. (That test used 80 applicants in two overlapping groups plus 4 odd points, with 5-fold CV repeated 10 times; sd ≈ 0.08.)

---

## 3. Many features: hyperplanes and geometry

- **The boundary has one dimension fewer than the data.** With p = 1 it is a point, with p = 2 a line, with p = 3 a plane, and with p > 3 a **hyperplane**. "Hyperplane" is also used for the low-dimensional cases.
- 2-D poll (40 points): lines A, B and C all separate the data, with distances to the nearest point of 0.13, **0.73** and 0.13. **B wins** because it leaves the widest street.

**Score and prediction:**
$$f(x)=w^\top x+b,\qquad \hat y=\operatorname{sign} f(x),\qquad H=\{x: f(x)=0\}$$

- Labels are y ∈ {−1, +1}.
- **w is perpendicular to H**: if u and v both lie on H, then w·(u−v) = 0. w points toward the side where f > 0.
- For comparison, logistic regression (ML I) applies the sigmoid to the same score and minimises log-loss.
- If the data are separable, **infinitely many** hyperplanes fit them. The SVM chooses the one with the maximum margin.

**Distance from a point to H.** Walk along −w/‖w‖ until f reaches 0:
$$\text{dist}(x,H)=\frac{|w^\top x+b|}{\|w\|}$$
Example: w = (0.5, 0.5), b = −2. The point (4, 3) has f = 1.5, so its distance is 1.5 / 0.707 = **2.12**.

- The **signed distance** y·f(x)/‖w‖ is positive exactly when the point is classified correctly.
- Replacing (w, b) by (cw, cb) with c > 0 gives the **same line and the same predictions** but multiplies f by c. So the raw size of f means nothing until you fix the scale.

### Functional vs geometric margin
| | Formula | Changes when (w, b) is rescaled? |
|---|---|---|
| Functional margin | $\hat\gamma_i = y_i f(x_i)$ | yes |
| Geometric margin | $\gamma_i = \hat\gamma_i/\|w\|$ | no |
| Margin of the classifier | $\gamma=\min_i \gamma_i$ | no |

**Canonical scaling:** choose the scale so the closest point has $y_i f(x_i)=1$. Then:
$$\gamma=\frac{1}{\|w\|},\qquad \text{street width}=\frac{2}{\|w\|}$$
The margin hyperplanes are f = +1 and f = −1. **Small ‖w‖ means a wide street**, which is why the SVM penalises ‖w‖.

---

## 4. Hard-margin SVM: the primal problem

Maximise 1/‖w‖, which is the same as minimising ‖w‖, which is the same as minimising ½‖w‖². The ½ only tidies the derivative.

$$\min_{w,b}\ \tfrac12\|w\|^2\quad\text{s.t.}\quad y_i(w^\top x_i+b)\ge 1\ \ \forall i$$

- This is a **convex quadratic program**: any local minimum is the global one, and w is unique.
- It has a solution **only if the data are linearly separable**.
- **Limits:** a single mislabelled point makes the problem infeasible. One extra point near the boundary halved the street from 1.46 to 0.74 and rotated the boundary by about 21° (from 3.2° to −17.6°). The data were still separable. With C = 1 the street stays 1.60 wide. This is the motivation for the soft margin.

### Why should a wide street generalise? (bounds, not guarantees)
- **Vapnik capacity bound:** if all points lie in a ball of radius R, then VC-dim ≤ min(⌈R²/γ²⌉, p) + 1. A bigger margin means a less flexible classifier at the same training error.
- **Leave-one-out bound:** LOO error ≤ (# support vectors)/n. Deleting a non-SV changes nothing, and that point is still classified correctly. Example: 40 points with 3 SVs give a bound of 0.075, and the measured LOO error was 0.

---

## 5. The dual, KKT and support vectors

**Lagrangian** ($\alpha_i\ge 0$):
$$L=\tfrac12\|w\|^2-\sum_i\alpha_i\,[y_i(w^\top x_i+b)-1]$$

**Stationarity:**
$$\frac{\partial L}{\partial w}=0\Rightarrow w=\sum_i\alpha_i y_i x_i,\qquad \frac{\partial L}{\partial b}=0\Rightarrow \sum_i\alpha_i y_i=0$$

**Dual:**
$$\max_\alpha\ \sum_i\alpha_i-\tfrac12\sum_i\sum_j\alpha_i\alpha_j y_i y_j\, x_i^\top x_j\quad\text{s.t.}\ \alpha_i\ge0,\ \sum_i\alpha_i y_i=0$$

**Strong duality** holds (convex objective with linear constraints), so the dual maximum equals the primal minimum.

**Complementary slackness:** $\alpha_i\,[y_i f(x_i)-1]=0$, so for every point one of these is true:
- **α = 0**: the point is strictly outside the street (y f > 1) and does **not** appear in w.
- **α > 0**: the point lies **exactly on the margin** (y f = 1). It is a **support vector**.

**Consequences:**
- $w=\sum_{SV}\alpha_i y_i x_i$. **Delete any non-SV, refit, and you get the same classifier.** Example: 3 SVs out of 40 points give the same boundary (width 1.4588 vs 1.4582).
- $f(x)=\sum_{SV}\alpha_i y_i\,(x_i\cdot x)+b$. The data enter **only through inner products**, which is what lets kernels plug in (Session 4).
- $b = y_s-\sum_i\alpha_i y_i (x_i\cdot x_s)$ for any support vector s.
- **Identity:** $\sum_i\alpha_i=\|w\|^2$, so street width $=2/\sqrt{\sum\alpha_i}$.
- **Sparsity, first sense:** the solution depends on only a few **points**. Deleting one of the 79 non-SVs changed w by less than 4×10⁻⁹. Deleting one SV changed w by more than 10⁻⁴ in 37 of 41 cases (median change 0.017, largest 0.255). Refitting on the 41 SVs alone changed w by at most 1.5×10⁻⁹.

---

## 6. Worked example by hand (memorise this one)

### Part A: hard margin with 3 points
x₁ = (3, 3) and x₂ = (4, 3) with y = +1; x₃ = (1, 1) with y = −1.

1. **Guess the SVs:** the closest opposite pair is x₁ and x₃, so set α₂ = 0.
2. Σαy = 0 gives α₁ = α₃ = a.
3. w = a(3, 3) − a(1, 1) = (2a, 2a).
4. Put both SVs on the margin: f(x₁) = 12a + b = 1 and f(x₃) = 4a + b = −1. Then 8a = 2, so **a = ¼, b = −2, w = (½, ½)**.
5. **Check the guess:** f(x₂) = 2 + 1.5 − 2 = 1.5 > 1, so x₂ is outside the street and α₂ = 0 is consistent ✓.

| Quantity | Value |
|---|---|
| w, b | (0.5, 0.5), −2 |
| α | (¼, 0, ¼) |
| Street width 2/‖w‖ | 2√2 = 2.8284 (= distance x₁ to x₃) |
| Σα = ‖w‖² | 0.5 |
| Primal ½‖w‖² = Dual | **0.25** = 0.5 − ½·(1/16)·(18 + 2 − 12) |

`SVC(kernel="linear", C=1e10)` reproduces all of this. Note that `dual_coef_` stores **α·y**, so it shows −0.25 for x₃.

### Part B: add x₄ = (3.2, 3.2) with y = −1, solved with a soft margin at C = 1
x₃, x₁ and x₄ lie on one diagonal with x₁ between the two negatives, so **no line can separate the data** (the hard margin is infeasible). Even SVC with C = 10⁸ cannot get all four right.
- Guess: x₁ and x₄ are at the cap (α = C = 1), and x₂ and x₃ are on the margin (α = a).
- w = (−0.2 + 3a, −0.2 + 2a). Setting f(x₂) = 1 and f(x₃) = −1 gives **a = 3/13**, **w = (32/65, 17/65)** and **b = −114/65**.

| Point | α | f(x) | ξ | Role |
|---|---|---|---|---|
| x₁ (3, 3), + | 1 (cap) | 0.508 | 0.492 | inside the street, correct side |
| x₂ (4, 3), + | 3/13 | 1.000 | 0 | on the margin |
| x₃ (1, 1), − | 3/13 | −1.000 | 0 | on the margin |
| x₄ (3.2, 3.2), − | 1 (cap) | 0.659 | 1.659 | misclassified |

Width = 3.588. Objective = 0.1554 + 2.1508 = 2.3062.

| C | w | Street width | What happens |
|---|---|---|---|
| 0.1 | (0.28, 0.18) | 6.008 | all four points at the cap, with slacks 0.68, 0.40, 0.40, 1.41 |
| 1 | (0.4923, 0.2615) | 3.588 | x₁ and x₄ at the cap; x₂ and x₃ on the margin |
| 10 | (0.7692, −0.1538) | 2.550 | same pattern, with α = 10, 0.92, 0.92, 10 |
| 100 | (1.9994, −1.9994) | 0.707 | the street narrows and the boundary rotates |

---

## 7. Soft margin: slack variables and C

$$\min_{w,b,\xi}\ \tfrac12\|w\|^2+C\sum_i\xi_i\quad\text{s.t.}\quad y_i f(x_i)\ge1-\xi_i,\ \ \xi_i\ge0$$

| ξᵢ | Meaning |
|---|---|
| 0 | on or outside the street |
| 0 < ξ < 1 | inside the street, correct side |
| ≥ 1 | on the boundary or misclassified |

- This problem is **always feasible**, even when the classes overlap.
- ξ/‖w‖ is the distance a violating point would have to move to get back to its margin line.

**Dual change (Appendix B):** a multiplier μᵢ ≥ 0 on ξᵢ ≥ 0 gives ∂L/∂ξᵢ = C − αᵢ − μᵢ = 0. The ξ terms cancel, and the dual is the same as before except for the **box constraint 0 ≤ αᵢ ≤ C**.

### The three kinds of point
| α | Where the point is | ξ | Role |
|---|---|---|---|
| 0 | outside the street, y f ≥ 1 | 0 | no influence |
| 0 < α < C | exactly on the margin, y f = 1 | 0 | support vector |
| = C | inside the street or misclassified, y f ≤ 1 | ≥ 0 | support vector **at the cap** |

Example: 120 points at C = 1 gave **79 outside, 3 on the margin and 38 at the cap**, so 41 SVs. The on-margin points had |y f − 1| ≤ 2.2×10⁻⁴, and the capped points had y f between −2.50 and 0.91. Numerically the dual is 38.96499 and the primal 38.96510, so they agree.
**Each point can pull on the boundary with weight at most C**, which is why the soft margin tolerates outliers.

### What C does
| | Small C | Large C |
|---|---|---|
| Price of slack | cheap | expensive |
| Street | **wide** | **narrow** |
| ‖w‖ | small (w → 0 as C → 0) | large |
| # Support vectors | many | few |
| Model | simpler, more regularised (risk of underfitting) | fits the training data hard (risk of overfitting); tends to the hard margin if the data are separable |

**Poll 2 answer: C.** Raising C from 0.1 to 100 makes the street **narrower, with fewer points inside it**. It **never widens** the street.

**Overlapping blobs (120 train / 80 test):**
| C | 0.001 | 0.01 | 0.1 | 1 | 10 | 100 |
|---|---|---|---|---|---|---|
| Street width | 10.325 | 4.038 | 2.872 | 2.405 | 2.378 | 2.378 |
| # SVs | 118 | 70 | 46 | 41 | 41 | 41 |
| Train acc | 0.875 | 0.842 | 0.842 | 0.850 | – | 0.850 |
| Test acc | 0.850 | 0.863 | 0.863 | 0.863 | – | 0.863 |

- The table is **flat beyond C ≈ 1**: the groups overlap, so there is one best compromise and the data "run out of compromises".
- The street shrinks about 4× while test accuracy barely moves (0.0125 = 1 test point). On simple 2-D data C hardly matters; on text it does.
- ⚠️ In class, C was sometimes described as controlling "smoothness/curviness" of the boundary. For a **linear** SVM the boundary is always straight. C changes the **street width and how many violations are tolerated**, not the curvature. Curvature comes from kernels (Session 4), where C interacts with kernel flexibility.

---

## 8. Hinge loss: the soft margin without constraints

For fixed (w, b) the cheapest valid slack is $\xi_i=\max(0,\,1-y_if(x_i))$. Substituting it in gives:

$$\min_{w,b}\ \tfrac12\|w\|^2+C\sum_i\max\big(0,\;1-y_if(x_i)\big)$$

- **Margin of a point:** m = y f(x).
- **Hinge loss:** $\ell(m)=\max(0,1-m)$. It is 0 for m ≥ 1 and linear below that. It is convex and piecewise linear, with a kink at m = 1.
- **Regularised-risk form:** $\propto \frac{\lambda}{2}\|w\|^2+\frac1n\sum\ell_i$ with $\boxed{\lambda=\frac{1}{nC}}$. **C is the inverse of the regularisation strength**, scaled by n. For a fixed C, adding data weakens the penalty.
- **Subgradient:** the hinge has no derivative at m = 1. Any slope between −1 and 0 is a valid subgradient there; take 0:
$$\partial_w = w-C\!\!\sum_{i:\,m_i<1}\! y_ix_i,\qquad \partial_b=-C\!\!\sum_{i:\,m_i<1}\! y_i$$
  Only points with **m < 1** (inside or beyond the street) push on the boundary. At the optimum this matches w = Σαyx.
- **DIY SVM:** 12 lines of NumPy subgradient descent with step 1/(t + 10), keeping the best objective, reach objective 38.9650 vs SVC's 38.9651 (cosine 1.00000). See the code in §14.
- **Squared hinge** max(0, 1−m)² is smooth and punishes large violations harder. **`LinearSVC` uses it by default.** `SVC(kernel="linear")` uses the plain hinge.

---

## 9. Hinge loss vs log-loss (logistic regression)

$$\ell_{0\text{-}1}=\mathbb 1[m\le0],\qquad \ell_{\text{hinge}}=\max(0,1-m),\qquad \ell_{\log}=\ln(1+e^{-m})$$

Both hinge and log-loss are **convex upper bounds on the 0–1 loss**. The hinge lies on or above the 0–1 loss everywhere. The natural-log log-loss is 0.693 at m = 0, which is *below* the 0–1 loss there. Dividing it by ln 2 (base 2) makes it equal 1 at m = 0, so it bounds the 0–1 loss too. Both grow linearly for badly wrong points, so neither is dominated by outliers the way squared loss is.

| m | 0–1 | Hinge | Log-loss (ln) | Hinge slope | Log-loss slope |
|---|---|---|---|---|---|
| −2 | 1 | 3 | 2.1269 | −1 | −0.8808 |
| −1 | 1 | 2 | 1.3133 | −1 | −0.7311 |
| 0 | 1 | 1 | 0.6931 | −1 | −0.5000 |
| 0.5 | 0 | 0.5 | 0.4741 | −1 | −0.3775 |
| 1 | 0 | 0 | 0.3133 | 0 at the kink | −0.2689 |
| **2** | 0 | 0 | 0.1269 | **0** | **−0.1192** |
| 3 | 0 | 0 | 0.0486 | 0 | −0.0474 |

The log-loss slope is $-1/(1+e^{m})$, which is **never exactly 0**.

**Consequences:**
- **Influence:** the slope is what a point contributes to the gradient. Beyond m = 1 the hinge ignores a point completely, while logistic regression still pulls on it (tiny but non-zero). This is the **second sense of SVM sparsity**: the solution depends only on the SVs.
- **Probabilities:** the logistic minimiser is the log-odds, so σ(f) estimates P(y = 1 | x). The hinge minimiser is just sign(P − ½), i.e. the best label with **no probability attached** (Lin, 2002). **An SVM score of 2 does NOT mean 88%.** Fixes: `SVC(probability=True)` (Platt scaling with internal CV) or `CalibratedClassifierCV` (Session 6).
- **Separable data:** unpenalised logistic regression has no finite solution (‖w‖ → ∞). Its direction approaches the max-margin direction (Rosset et al. 2004; Soudry et al. 2018). On 40 separable points the cosine was 0.9955, 0.9995, 0.9978, 0.9979 and 0.9984 for C = 1, 10², 10⁴, 10⁶ and 10⁸. The approach is slow and **not monotone**. The hard-margin SVM has a unique finite solution.
- **Accuracy is usually close.** On newsgroups: LinearSVC 0.9108, hinge LinearSVC 0.9134, logistic regression (C = 10) 0.9146. The standard error is about 0.7 pts, so **no loss is "better"**.

---

## 10. Why scaling matters

**Poll 3 answer: D.** Income (≈10⁵ ₹) and age (≈40) fed unscaled into a linear SVM: **income dominates the distances and age is barely used**.

**Instructor's intuition:** take feature 1 in the range 10–20 and feature 2 in the range 1,000–10,000. Even with equal weights (w₁ = w₂), feature 2 drives the score, so the model effectively prefers it.

1. **Distances:** the margin is Euclidean, so big-number features dominate.
   - Wine: **proline** (sd 314, against 0.124 for the smallest feature) supplies **99.77%** of the centred squared distance across 13 features.
   - Breast cancer: two of 30 features (worst area and mean area) supply **99.14%**.
2. **Penalty:** rescaling a feature by s (x' = s·x) needs w' = w/s, so its penalty becomes (w/s)². Going from metres to centimetres (s = 100) makes using that feature **10,000× cheaper**. The optimiser leans on big-unit features. Unlike unpenalised regression, **the SVM's solution itself changes**, and so does the best C.

**5-fold CV accuracy, C = 1, `StandardScaler` inside a Pipeline:**
| Data | Model | Raw | Scaled |
|---|---|---|---|
| Wine (178×13) | LinearSVC | 0.9552 | **0.9832** |
| Wine | SVC linear | 0.9494 | 0.9606 |
| Breast cancer (569×30) | LinearSVC | 0.9561 | 0.9684 |
| Breast cancer | SVC linear | 0.9526 | 0.9754 |

- The gains are +1 to +3 points. They are **modest for a linear SVM** because it can partly compensate with large weights. The RBF kernel (Session 4) uses distance directly and cannot compensate.
- C depends on scale: on raw wine, C = 0.001 scores 0.9100 vs 0.9552 at C = 1.
- **Text:** TF-IDF rows are L2-normalised (length 1), so features are already comparable. **Don't centre sparse data**, because that makes it dense. Use `StandardScaler(with_mean=False)` or `MaxAbsScaler` instead.
- Always use `make_pipeline(StandardScaler(), LinearSVC())`, so the scaler's mean and sd come from the training rows only.

---

## 11. Linear SVM on text (20 Newsgroups, 4 classes)

Classes: sci.space, rec.sport.hockey, talk.politics.mideast, comp.graphics. Headers, footers and quotes are removed.
`TfidfVectorizer(stop_words="english", min_df=3, sublinear_tf=True)` gives 2,341 train / 1,558 test documents and **10,776 features with 0.6% non-zero**.

| Features + model | Test acc |
|---|---|
| TF-IDF, LinearSVC, C = 1 | **0.9108** |
| TF-IDF, logistic regression, C = 10 | 0.9146 |
| Raw counts, LinearSVC, C = 1 | 0.8427 (long documents get large values) |
| Raw counts, LinearSVC, C = 0.05 | 0.8838 |

- The most common errors are comp.graphics ↔ sci.space.
- Top 8 words by weight per class:
  | Class | Top words |
  |---|---|
  | comp.graphics | graphics, computer, image, file, 3d, hi, 68070, ftp |
  | rec.sport.hockey | hockey, game, team, season, mask, nhl, games, puck |
  | sci.space | space, orbit, nasa, launch, moon, spacecraft, shuttle, solar |
  | talk.politics.mideast | israel, israeli, loser, jews, jewish, turkish, mr, arab |

  Some are **artefacts**: "68070" is a processor number from a few posts, and "loser" also slipped in. **Weights show what the model uses, not what is true.**
- **42,180 of 43,104 weights are non-zero.** The SVM is sparse in its **support vectors (points), not in its weights (features)**.
- Lesson: **good features on one scale matter more than the choice of loss.**

---

## 12. Tuning C by cross-validation

Put the `TfidfVectorizer` **inside** the pipeline, so the IDF is learned per training fold. Then run `GridSearchCV` over C ∈ {0.01, 0.03, 0.1, 0.3, 1, 3, 10, 100} with `StratifiedKFold(5)`.

- CV accuracy is 0.8983 at C = 0.01, **peaks at 0.9158 at C = 0.3**, and falls to 0.897 at C = 100.
- C = 0.1 (0.9146) is the **same within noise** (fold sd ≈ 0.012). The curve is flat near its top.
- Training accuracy keeps rising with C (0.979 from C = 1 on), so it is the **wrong guide**.
- The refitted best model is evaluated on the test set **once**: 0.9159.
- If the best C lands in the middle of the grid, the grid was wide enough.

---

## 13. scikit-learn cheat sheet and gotchas

| Class | Default loss | Kernels? | Use when |
|---|---|---|---|
| `LinearSVC` (LIBLINEAR) | **squared hinge** | no | many samples or features; text; fast |
| `SVC` (LIBSVM) | hinge | yes, **default = rbf (not linear!)** | small to medium data; kernels; exposes `support_`, `dual_coef_` |
| `SGDClassifier(loss="hinge")` | hinge | no | very large or streaming data; `alpha = 1/(nC)` |

**None of them gives probabilities without calibration.** With untuned settings on the blobs, SGDClassifier's direction had cosine 0.997 with SVC's, but its test accuracy was a little lower (0.8375 vs 0.8625).

**Gotchas:**
1. `LinearSVC` and `SVC(kernel="linear")` solve **different problems** by default. On the blobs, the default LinearSVC gives w = (0.4493, −0.0415), while SVC gives (0.8316, 0.0089). `LinearSVC(loss="hinge")` gives (0.8315, 0.0090), which matches. LinearSVC also regularises its intercept (`intercept_scaling`).
2. `SVC()` with no arguments uses an **RBF kernel**.
3. `SVC().predict_proba` raises **AttributeError**, and `LinearSVC` has no `predict_proba` at all. Use `CalibratedClassifierCV(LinearSVC(), cv=5)` or `SVC(probability=True)`.
4. **Speed:** on the text data LinearSVC took ~0.02 s vs SVC(linear) ~1 s. SVC's cost grows faster than linearly in n.
5. A **huge C** (1e6–1e10) is how you get a hard margin in sklearn.

**Useful attributes:** `coef_` (w), `intercept_` (b), `support_` (SV row indices), `support_vectors_`, `dual_coef_` (**α·y**), `n_iter_`.
For 1-D data the threshold is `-intercept_/coef_`. Street width is `2/np.linalg.norm(coef_)`.

**Troubleshooting (Appendix D):**
| Symptom | Fix |
|---|---|
| ConvergenceWarning from LinearSVC | scale the features; raise `max_iter` or lower C |
| SVC is very slow | use LinearSVC or SGDClassifier |
| Poor accuracy on raw features | scale inside a Pipeline |
| AttributeError on `predict_proba` | CalibratedClassifierCV or `probability=True` |
| LinearSVC ≠ SVC(linear) | set `loss="hinge"` |

---

## 14. Key code (from the notebook)

```python
# 1-D threshold & margin
hard = SVC(kernel="linear", C=1e6).fit(x, y)          # huge C ≈ hard margin
t = -hard.intercept_[0] / hard.coef_[0, 0]            # threshold
margin = 1 / abs(hard.coef_[0, 0])

# 2-D: street width, SVs, dual
w, b = m.coef_[0], m.intercept_[0]
width = 2 / np.linalg.norm(w)
m.support_, m.dual_coef_                              # dual_coef_ = alpha * y
np.abs(m.dual_coef_).sum() == w @ w                   # sum(alpha) = ||w||^2

# Hinge-loss SVM by subgradient descent
def fit_svm_subgradient(X, y, C=1.0, steps=20000):
    w, b = np.zeros(X.shape[1]), 0.0
    best = (np.inf, w, b)
    for t in range(1, steps + 1):
        violate = y * (X @ w + b) < 1                 # only these points push
        grad_w = w - C * (y[violate, None] * X[violate]).sum(axis=0)
        grad_b = -C * y[violate].sum()
        eta = 1.0 / (t + 10)
        w, b = w - eta * grad_w, b - eta * grad_b
        obj = 0.5 * w @ w + C * np.maximum(0, 1 - y * (X @ w + b)).sum()
        if obj < best[0]: best = (obj, w.copy(), b)
    return best

# Scaling in a pipeline + CV
pipe = make_pipeline(StandardScaler(), LinearSVC(C=1))
cross_val_score(pipe, X, y, cv=StratifiedKFold(5, shuffle=True, random_state=0)).mean()

# Tune C (vectoriser inside the pipeline!)
pipe = make_pipeline(TfidfVectorizer(stop_words="english", min_df=3, sublinear_tf=True),
                     LinearSVC(random_state=0, max_iter=10000))
grid = GridSearchCV(pipe, {"linearsvc__C": [0.01, 0.03, 0.1, 0.3, 1, 3, 10, 100]},
                    cv=StratifiedKFold(5, shuffle=True, random_state=0)).fit(train.data, train.target)
grid.score(test.data, test.target)                    # touch the test set ONCE

# Lift 1-D -> 2-D
Xl = np.c_[z, z**2]; SVC(kernel="linear", C=1e6).fit(Xl, y)
```

---

## 15. Bridge to Session 4: lifting one feature to two (the kernel idea)

**Sensor data (standardised):** healthy readings sit near 0 (−0.55 … 0.5), while failing readings sit at **both ends** (−2.0, −1.55, −1.25, 1.2, 1.6, 2.05).
- No threshold works. The best one gets **9 of 12 (0.75)**.
- **Lift** with φ(z) = (z, z²). Healthy points have z² ≤ 0.3025 and failing points have z² ≥ 1.44, so a line separates them. Any horizontal line z² = c with c between 0.3025 and 1.44 works; the best is c = 0.871, with a gap of 0.569 on each side. The max-margin line is slightly tilted and does better.
- The max-margin line has w = (0.0816, 1.6321), b = −1.4484, **margin 0.612**, accuracy 1.0. Its 4 SVs are z = −0.55, 0.5, −1.25 and 1.2.
- **A line in the lifted space is a curve in the original space.** Here 0.0816z + 1.6321z² − 1.4484 = 0 is a parabola with roots at z = −0.967 and z = 0.917. Readings between the roots are called healthy, and readings outside are called failing.
- **Why this leads to kernels:** φ(z)·φ(z') = zz' + z²z'². The **polynomial kernel** (1 + zz')² = 1 + 2zz' + z²z'² is the inner product of (1, √2z, z²). The dual needs only inner products, so replacing xᵢ·xⱼ with K(xᵢ, xⱼ) gives a classifier in the lifted space **without ever building the new coordinates**.
- The recipe: start in low dimension → move to higher dimension → find a soft-margin classifier there.
- PCA goes from high dimensions to low; the SVM kernel trick goes from **low dimensions to high**.
- Kernels mentioned in class: **linear, polynomial, RBF (Gaussian), sigmoid**. In practice you pick the kernel and its parameters by CV (more in Session 4).
- Terminology from class: the linear soft-margin classifier is the **SVC**. Once a kernel is added it is called a **support vector machine**.

---

### "Think" and "Try it yourself" exercises (from the notebook)
- **Think:** sweep C on the 13 one-feature points. What happens when C is tiny? *Every point becomes a SV and the street covers everything.*
- **Think:** with 3 SVs out of 40 points, what is the bound on the LOO error? *3/40 = 0.075 (the measured LOO error is 0).*
- **Think:** which points have a non-zero term in `grad_w`? *Those with y f(x) < 1, i.e. the points inside or beyond the street. These are the support vectors (excluding the few exactly on the margin).*
- **Try:** move the odd applicant to 60, then to 45. Where does the hard-margin threshold go?
- **Try:** move one point in `X_sep` across the street and refit. Which points are SVs now?
- **Try:** run `LinearSVC(C=1)` on raw breast-cancer data and check `n_iter_`. Is it slower than on scaled data?
- **Try:** which words separate `sci.space` from `comp.graphics` most?
- **Try:** add `class_weight="balanced"` to the text model. What changes?

---

## 16. Polls and quiz (with reasoning)

| Q | Question | Answer | Why |
|---|---|---|---|
| Poll 1 | Which threshold among 40/48/57? | **48** | Largest margin (10 vs 2 and 1) |
| Poll 2 | Raise C from 0.1 to 100 on overlapping data | **Narrower street, fewer points inside** | Slack becomes expensive; it stops changing once C is large enough |
| Poll 3 | Unscaled income (10⁵) + age (40) | **Income dominates; age is barely used** | Euclidean margin + ‖w‖² penalty are not unit-free |
| Quiz 1 | 120 points, 41 SVs: deleting which points can change the boundary? | **Only the 41 SVs** | Non-SVs have α = 0 and don't appear in w. "Only misclassified" is incomplete because on-margin points are SVs too. Far points have no influence. |
| Quiz 2 | A point has m = y f(x) = 2. Gradient contribution? | **Hinge: 0; log-loss: −0.12** | The hinge slope is 0 for m > 1. The log slope is −1/(1+e²) = −0.1192. |
| Quiz 3 | 99% train vs 88% validation (scaled, leak-safe). First fix? | **Lower C** | That gap is overfitting. A lower C widens the street and shrinks w, giving a simpler model. Raising C makes it worse. Choosing C by test accuracy leaks. Removing scaling doesn't regularise. |

---

## 17. Common traps and corrections

- **"C = number of allowed violations."** ✗ C is the **price** per unit of slack.
- **"Bigger C = stronger/better model."** ✗ A bigger C means less regularisation and more risk of overfitting.
- **"Lower C narrows the street."** ✗ It's the opposite: **lower C widens the street** and gives **more** support vectors. (This was mis-spoken once in class.)
- **"SVM uses a sigmoid to map scores to ±1."** ✗ (This appears in the flashcards and was said in class.) The SVM predicts **sign(f(x))**. The sigmoid maps to (0, 1) and belongs to logistic regression. SVM scores are **not probabilities**.
- **"Train accuracy falls as C rises."** Not in general. Training accuracy tends to **rise** with C (text: rising to 0.979). On the 2-D blobs it barely moved (0.875 → 0.85, noise).
- **"Margin = max of the distances to the two sides."** ✗ The margin is the **minimum** distance to any point. The SVM **maximises that minimum**.
- **"Support vectors = only the misclassified points."** ✗ SVs are points **on or inside** the street, including misclassified ones.
- **"The weights are sparse."** ✗ The **support vectors** are sparse; the weights are not.
- **"Choose C by training or test accuracy."** ✗ Use **CV** and touch the test set once.
- **"SVC() is a linear SVM."** ✗ Its default kernel is RBF.

---

## 18. Formula sheet

| Concept | Formula |
|---|---|
| Score / prediction | $f(x)=w^\top x+b$, $\hat y=\text{sign}f(x)$ |
| Distance to hyperplane | $\lvert w^\top x+b\rvert/\|w\|$ |
| Functional / geometric margin | $y_if(x_i)$, $\;y_if(x_i)/\|w\|$ |
| Margin (canonical) | $1/\|w\|$ |
| Street width | $2/\|w\| = 2/\sqrt{\sum\alpha_i}$ |
| 1-D MMC | $t^\star=(a+b)/2$, margin $(b-a)/2$ |
| Hard-margin primal | $\min\frac12\|w\|^2$ s.t. $y_if(x_i)\ge1$ |
| Soft-margin primal | $\min\frac12\|w\|^2+C\sum\xi_i$ s.t. $y_if(x_i)\ge1-\xi_i,\ \xi_i\ge0$ |
| Dual | $\max\sum\alpha_i-\frac12\sum\sum\alpha_i\alpha_jy_iy_jx_i^\top x_j$, $0\le\alpha_i\le C$, $\sum\alpha_iy_i=0$ |
| w from the dual | $w=\sum\alpha_iy_ix_i$ |
| Score from the dual | $f(x)=\sum_{SV}\alpha_iy_i\,x_i^\top x+b$ |
| KKT | $\alpha_i[y_if(x_i)-1+\xi_i]=0$ |
| Hinge loss | $\max(0,1-m)$, $m=yf(x)$ |
| Unconstrained form | $\frac12\|w\|^2+C\sum\max(0,1-y_if(x_i))$ |
| Regularisation link | $\lambda=1/(nC)$ |
| Log-loss and slope | $\ln(1+e^{-m})$, slope $-1/(1+e^{m})$ |
| LOO bound | LOO error ≤ #SV / n |
| VC bound | ≤ min(⌈R²/γ²⌉, p) + 1 |
| Poly kernel (deg 2, 1-D) | $(1+zz')^2=\phi(z)\cdot\phi(z')$, $\phi=(1,\sqrt2z,z^2)$ |

---

## 19. Glossary (from the flashcards, corrected)

- **SVM:** a supervised classifier that finds the maximum-margin boundary; kernels let it separate non-linear data.
- **Support Vector Classifier:** the linear (soft-margin) hyperplane placed in the middle of the widest street.
- **Hyperplane:** a flat boundary one dimension below the data (a point, line, plane, …).
- **Margin:** the distance from the hyperplane to its closest point (= 1/‖w‖). The SVM maximises it.
- **Street width:** 2/‖w‖.
- **Support vectors:** the points on or inside the street. They alone define the boundary.
- **Maximal margin classifier:** the hard-margin boundary that maximises the margin.
- **Hard margin:** no violations allowed, so it is outlier-sensitive and infeasible if the data are not separable.
- **Soft margin:** tolerates violations (slack) to get a more generalisable boundary.
- **C:** the price per unit of violation, i.e. the inverse regularisation strength. Higher C means fewer violations, a narrower street and fewer SVs.
- **Slack ξ:** how far a point falls short of its margin (0, between 0 and 1, or ≥ 1).
- **Outlier:** a point far from its class cluster. Under a hard margin it drags the boundary; a soft margin can let it sit inside the street.
- **C Parameter:** see **C** above.
- **Hinge loss:** max(0, 1 − y f(x)). It is zero beyond the margin.
- **Logistic loss:** ln(1 + e^{−m}). It is smooth and never exactly 0, and it gives probabilities.
- **Kernel Function:** a similarity function equal to an inner product in a higher-dimensional space. It makes non-linearly separable data linearly separable there, without computing the new coordinates.
- **Linear Kernel:** K = x·x'. No mapping; gives a straight hyperplane in the original space.
- **Polynomial Kernel:** K = (1 + x·x')ᵈ. Equivalent to adding polynomial terms (e.g. z²) up to degree d; gives curved boundaries.
- **RBF (Gaussian) Kernel:** a similarity that decays with the distance between points (Session 4).
- **Feature Scaling:** stops large-range features dominating the distances and the ‖w‖ penalty.
- **Cross Validation:** rotate the validation fold to estimate performance and tune C.
- **Sigmoid Function:** σ(z) = 1/(1 + e^{−z}) maps to **(0, 1)**. It is used by logistic regression, **not** by the SVM (corrected from the flashcard).

---

## 20. Logistics

- **Pre-class (done):** ISLP §9.1–9.2; StatQuest SVM Part 1 (up to 12:23).
- **Assignment 1:** released this session, **due Session 8**, individual, worth 10%. Graded 50% on an autograded notebook and 50% on written answers.
  1. Leakage-safe pipeline: scaling → PCA → SVM (Sessions 1, 3)
  2. Linear and RBF SVM tuned with nested CV (Sessions 4, 5)
  3. Calibration, plus a threshold from a cost matrix (Session 6)
  4. SVM vs random forest with a paired test (Session 6)
  5. Written questions: margins, kernels, leakage (Sessions 1–7)
- **Quiz 1:** at the start of Session 5. It covers Sessions 1–4.
- **Next session, SVM II (kernels and regression):** ISLP §9.3, Géron Ch. 5, StatQuest SVM Parts 2 and 3 (polynomial and radial kernels).

**References:** Cortes & Vapnik (1995); Burges (1998); Lin (2002); Rosset, Zhu & Hastie (2004); Soudry et al. (2018); Shalev-Shwartz et al. (2011, Pegasos); Fan et al. (2008, LIBLINEAR); ISLP Ch. 9; Géron Ch. 5; CS229 SVM notes.
