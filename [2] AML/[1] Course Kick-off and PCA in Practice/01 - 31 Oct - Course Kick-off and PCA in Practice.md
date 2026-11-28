# Course Kick-off & PCA in Practice - Session 1 Notes
**Date:** October 31 | **Instructor:** Amule Vashne (ML Engineer at Intute)

---

## 1. Course Overview

### Structure
- **Total:** 18 sessions (36 hours), divided into 9 modules
- **Format:** 15 theoretical classes + 3 hands-on labs (sessions 7, 11, 17 — compulsory but not graded)
- **Labs:** Use Google Colab or Kaggle (sign up required)
- **Prerequisite course:** ML1 (K-means, regression, classification, trees, ensembles)
- **Follow-on course:** ML3 (neural networks, computer vision)

### Topics Covered
| Module | Topic | Sessions |
|---|---|---|
| 1 | Dimensionality Reduction (PCA + others) | 2 sessions (today + Monday) |
| 2 | Support Vector Machines | Session 3-4 |
| 3 | Model Evaluation | Session ? |
| 4+ | New Data Settings: Unsupervised, Semi-supervised, Reinforcement Learning | Ongoing |
| All | Feature selection, new evaluation metrics | Throughout |

### Key Learning Outcomes
- New models: **Support Vector Machines (SVMs)**
- New data settings:
  - **Unsupervised learning** — no labels
  - **Semi-supervised learning** — few labels
  - **Reinforcement learning** — reward-based predictions
- New/extended evaluation metrics beyond ML1

### Assessments & Rules
- **Competition:** Opens end of Session 6; submissions due by end of Session 7
- **Quizzes:** 3 ungraded quizzes (Session 1), check understanding
- **Attendance:** Minimum **75%** (university rule) — every class matters; recordings available for missed sessions
- **Plagiarism Policy:**
  - Code/content similarity checked
  - Significant similarity → 5-minute waiver per assignment
  - Confirmed cheating → **F grade** (explicit)
- **No late submissions** for quizzes, assignments, or competitions

### Theory vs. Coding Ratio
- Roughly **1 coding session per 3 theory classes**
- Each theory class includes **15–20 min hands-on practice**
- Practical application is the primary focus

---

## 2. Principal Component Analysis (PCA) — Intuition and Set-up

### Why PCA? Dimensionality Reduction Goals

When working with many features, problems include:
- **Slowness** — more features → slower training
- **Noise** — excess features add signal-to-noise ratio loss
- **Bias from redundancy** — correlated features get disproportionate weight

Two approaches to reduce dimensionality:

| Approach | Method | Example |
|---|---|---|
| **Feature Selection** | Select subset of original features | Filter, Wrapper, Embedded methods |
| **Dimensionality Reduction** | Combine/transform features into new components | PCA |

### Feature Selection Methods (Review)

1. **Filter Methods:** Calculate statistics (variance, correlation, mutual info), rank features, pick top-K via `SelectKBest`
2. **Wrapper Methods:** Train model, remove weakest feature iteratively → slow (full re-training each step)
3. **Embedded Methods:** Balanced — train once, shrink weakest feature's coefficient to zero during training (e.g., Lasso regularization)

### How PCA Works

**Principal Components** are linear combinations of original features:
```
PC1 = w₁·F₁ + w₂·F₂ + ... + wₙ·Fₙ
PC2 = v₁·F₁ + v₂·F₂ + ... + vₙ·Fₙ
...
```

Where `wᵢ, vᵢ` are learned weights (floating-point numbers).

#### PCA Mathematical Process

| Step | Description |
|---|---|
| **1. Center the Data** | Subtract the mean from each feature (zero centering) |
| **2. Covariance Matrix** | Calculate covariance matrix of centered data |
| **3. Eigen Decomposition** | Determine eigenvectors and eigenvalues of the covariance matrix |
| **4. Select Principal Components** | Eigenvectors corresponding to the largest eigenvalues |
| **5. Dimensionality Reduction** | Project original data onto lower-dimensional space formed by selected components |

#### Properties of Principal Components
- **PC1:** The axis/line along which data has the **most variance** (maximum spread)
- **PC2:** Perpendicular to PC1; captures the **second-most variance**
- **PC3, PC4, ...:** Each successive component is perpendicular to all previous ones and captures progressively less variance

> PCA uses SVD (Singular Value Decomposition) of the **centered** data matrix.

### Visual Intuition
- Plotting features F1 vs F2 as a scatter plot, PC1 is the line of maximum spread through the points
- Similar structure to linear regression coefficients but maximizes variance instead of minimizing error
- In 3D+: becomes planes/axes rather than lines

---

## 3. PCA — Mathematical Derivations

### 3.1 Setup and Notation

PCA starts from a centred data matrix and its covariance matrix; every later result is a statement about that one matrix.

- **Data:** X has n rows (observations) and p columns (features). Row i is the feature vector x_i.
- **Centring:** subtract the column means. With μ the mean vector and 1 a vector of n ones:  
  X_c = X − 1μᵀ  (scikit-learn's PCA does this for you)
- **Sample covariance:** S = X_cᵀ X_c / (n − 1), a p × p matrix. Symmetric and positive semi-definite.

For any unit vector w (wᵀw = 1), the projected values z_i = wᵀ(x_i − μ) have mean zero, so their variance is:
```
Var(z) = ‖X_c w‖² / (n−1) = wᵀ S w
```

**Total variance** = tr(S) = Σⱼ S_jj — the quantity PCA redistributes among components.

### 3.2 First Component: Maximise the Projected Variance

The first principal component is the unit vector w that maximises wᵀSw. It is the eigenvector of S with the largest eigenvalue, and the maximum value equals that eigenvalue.

**Route A — Lagrange multiplier:** Add constraint wᵀw = 1 with multiplier λ:
```
L(w, λ) = wᵀSw − λ(wᵀw − 1),   ∇L = 2Sw − 2λw = 0  ⟹  Sw = λw
```
Every stationary w is an eigenvector; the maximiser has the largest λ.

**Route B — Direct bound, no calculus:** S is symmetric, so by the spectral theorem S = Σ λ_j v_j v_jᵀ with orthonormal v_j and λ₁ ≥ λ₂ ≥ … ≥ λ_p ≥ 0. Write w = Σ c_j v_j. Since w is unit, the c_j² sum to 1, so wᵀSw is a weighted average of the eigenvalues and cannot exceed λ₁:
```
wᵀSw = Σ c_j²λ_j ≤ λ₁ · (Σ c_j²) = λ₁
```

**Result:** PC1 = v₁, variance along PC1 is λ₁. Sign is arbitrary: v₁ and −v₁ give the same variance (scikit-learn may flip between versions). On simulated data of slide 13, λ₁ / (λ₁ + λ₂) = 97.3%.

### 3.3 All Components: Eigenvectors, Variance Shares, Uncorrelated Scores

**Second component:** Maximise wᵀSw subject to wᵀw = 1 and wᵀv₁ = 0. Orthogonality forces c₁ = 0, so the weighted average runs over λ₂ … λ_p only — at most λ₂, reached at w = v₂.

**Induction gives:** w_m = v_m, with variance λ_m.

The eigenvectors are orthonormal (for symmetric S). Collect them as columns of V and eigenvalues in Λ = diag(λ₁, …, λ_p):
```
S = VΛVᵀ,   VᵀV = I
```

**Scores are uncorrelated:** Z = X_c V. Their covariance is diagonal:
```
Z Zᵀ / (n−1) = Vᵀ S V = Λ
```

**Total variance is preserved:** tr(Λ) = tr(VᵀSV) = tr(SVᵀV) = tr(S).

**Explained variance ratio** (what scree plot shows):
```
cumulative_k = Σ_{j=1 to k} λ_j / Σ_{i=1 to p} λ_i
```

### 3.4 PCA as Best Reconstruction

Keeping the first k components gives the best k-dimensional linear reconstruction.

Let W_k = [v₁ … v_k] (p × k, orthonormal columns). Project each centred point onto span of W_k and map back:
```
x̂_i = μ + W_k W_kᵀ(x_i − μ)    — in scikit-learn: inverse_transform(transform(x))
```

The matrix P = W_k W_kᵀ is an orthogonal projector (Pᵀ = P, P² = P), so Pythagoras applies:
```
‖x − μ‖² = ‖P(x−μ)‖² + ‖(I−P)(x−μ)‖²
```

Sum over n points, divide by n−1. The captured variance is λ₁ + … + λ_k. The reconstruction error:
```
relative_error_k = 1 − cumulative_k = Σ_{j>k} λ_j / Σ_i λ_i
```

**Why these directions are best:** Minimising the error is equivalent to maximising tr(QᵀSQ) over p × k matrices Q with orthonormal columns. Ky Fan's principle: maximum = λ₁ + … + λ_k, reached at Q = W_k.

**Digits data (all 1,797 images):**

| k | Cumulative variance | Relative squared error |
|---|---|---|
| 2 | 0.2851 | 0.7149 |
| 5 | 0.5450 | 0.4550 |
| 10 | 0.7382 | 0.2618 |
| 29 | 0.9548 | 0.0452 |

### 3.5 PCA via the SVD

The thin SVD of X_c gives all components, variances and scores in one factorisation:
```
X_c = UΣVᵀ     (UᵀU = I, VᵀV = I)
```

Substitute into covariance matrix:
```
S = V(Σ²/(n−1))Vᵀ    →   each eigenvalue λ_j = σ_j²/(n−1)
```

| PCA Quantity | From SVD | scikit-learn Attribute |
|---|---|---|
| Principal directions | columns of V | components_ (as rows) |
| Variance of component j | λ_j = σ_j²/(n−1) | explained_variance_ |
| Explained variance ratio | σ_j² / Σ σ_i² | explained_variance_ratio_ |
| Scores Z = X_c V | UΣ | transform(X) |

**Best rank-k approximation:** Truncating SVD gives X̂_c = U_k Σ_k V_kᵀ. Eckart–Young–Mirsky theorem: no other rank-k matrix is closer in Frobenius norm. Error = Σ_{j>k} σ_j², and dividing by n−1 recovers Σ_{j>k} λ_j.

**Why SVD, not eigendecomposition of S?** Forming X_cᵀX_c squares the condition number:
```
κ(X_cᵀX_c) = κ(X_c)²
```
On wine data: κ(X_c) = 6.75, κ(X_cᵀX_c) = 45.5 = 6.75² — harmless here but matters for nearly collinear features.

### 3.6 Why Scaling Matters: Covariance vs Correlation PCA

**PCA is not scale-invariant.** Multiply feature j by c and its variance is multiplied by c², so its pull on PC1 grows. Tree models ignore units; PCA does not.

**Standardising gives the correlation matrix.** Let D = diag(√S_11, …, √S_pp) and X_s = X_c D⁻¹:
```
R = D⁻¹ S D⁻¹,   tr(R) = p
```
Every feature now contributes variance 1. scikit-learn's StandardScaler divides by n (not n−1), so PCA sees R × n/(n−1): every eigenvalue grows by that factor, while ratios and eigenvectors are unchanged.

**Wine data (178 samples, 13 features):**

| Quantity | Unscaled (covariance S) | Standardised (correlation R) |
|---|---|---|
| Total variance | 99,391.5 | 13 |
| λ₁ | 99,201.8 | 4.706 |
| PC1 largest loadings | proline 0.9998, magnesium 0.018 | flavanoids 0.423, total phenols 0.395, OD280/OD315 0.376 |
| **PC1 variance share** | **99.81%** | **36.20%** |
| **PC2 variance share** | **0.17%** | **19.21%** |
| **PC3 variance share** | **0.01%** | **11.12%** |

**When not to scale:** When features share a unit and differences in variance carry information — e.g., digits data (64 pixels). 95% needs k = 29 unscaled but k = 40 after standardising, because standardising gives border pixels the same weight as informative ones.

### 3.7 Choosing k: The Variance-Target Rule

Keep smallest k whose cumulative variance share reaches target τ:
```
k(τ) = min { k : Σ_{j≤k} λ_j / Σ_i λ_i ≥ τ }
```

**Digits data (n = 1,797, p = 64), total variance = 1,202.15:**

| Target τ | Smallest k | Cumulative share at k |
|---|---|---|
| 0.90 | 21 | 0.9032 |
| 0.95 | 29 | 0.9548 |
| 0.99 | 41 | 0.9901 |

**Tie rule in scikit-learn:** PCA(n_components=0.95) selects k so that explained variance is *greater* than the fraction, not *at least equal to*. In test with shares exactly 0.40, 0.25, 0.15, 0.10, 0.06, 0.04 (cumulative 0.90 at k = 4), PCA returned k = 5 on scikit-learn 1.9.1 where the rule above gives 4.

**Limits:** The target is a convention, not a theorem, and ignores the downstream task. Alternatives: scree plot (judgement call) or cross-validating k with the downstream model.

### 3.8 Why Truncation Denoises

With isotropic noise of variance σ², every eigenvalue rises by σ² but eigenvectors don't move.

**Model:** x = s + ε, signal s and independent noise ε with mean 0 and covariance σ²I:
```
Cov(x) = Cov(s) + σ²I = V(Λ_s + σ²I)Vᵀ
```

Each eigenvalue shifted up by σ². Directions where signal has almost no variance show eigenvalues near σ² — a **noise floor**.

**Error after truncation:** x − s = Pε − (I−P)s, and because (I−P)P = 0:
```
‖x − s‖² = ‖Pε‖² + ‖(I−P)s‖²
```

The first piece is noise that survives. If P were independent of ε, expected size = kσ², so only fraction k/p of original noise pσ² remains. The second piece is signal lost in dropped directions. **k balances the two.**

**Digits experiment (Gaussian noise σ = 4, σ² = 16, added to pixel values):**

| Quantity | Value |
|---|---|
| Noise before denoising | 15.92 (σ² = 16) |
| Noise surviving projection ‖Pε‖² | 3.02 |
| Prediction kσ²/p = 12×16/64 | 3.00 |
| Signal lost ‖(I−P)s‖² | 4.19 |
| **Total error after denoising** | **7.21 = 3.02 + 4.19** |

Tail of spectrum shows noise floor: ten smallest eigenvalues average 0.007 on clean digits but 13.7 on noisy ones, near σ² = 16 (gap is sampling error).

### 3.9 Worked Example by Hand: Five Points in Two Dimensions

Five points give a covariance matrix with eigenvalues 6 and 1 (n = 5, p = 2).

| Point | Feature 1 | Feature 2 |
|---|---|---|
| P1 | −3 | −2 |
| P2 | −1 | 0 |
| P3 | 0 | 0 |
| P4 | 1 | 2 |
| P5 | 3 | 0 |

Both columns sum to 0 → data already centred.

**Step 1 — Covariance:** Σ_a² = 20, Σ_b² = 8, Σ_ab = 8:
```
S = 4× [[5, 2], [2, 2]]
```

**Step 2 — Eigenvalues:** det(S − λI) = 0 → (λ−6)(λ−1) = 0  
λ₁ = 6, λ₂ = 1. Sum = tr(S) = 7. PC1 explains 85.7%, PC2 explains 14.3%.

**Step 3 — Eigenvectors:**
- λ = 6: v₁ = (2, 1)/√5
- λ = 1: v₂ = (1, −2)/√5

Orthogonal: (2×1 + 1×(−2))/5 = 0.

**Step 4 — Scores:** z₁ = (2a + b)/√5, z₂ = (a − 2b)/√5:

| Point | z₁ | z₂ |
|---|---|---|
| P1 | −3.578 | 0.447 |
| P2 | −0.894 | −0.447 |
| P3 | 0 | 0 |
| P4 | 1.789 | −1.342 |
| P5 | 2.683 | 1.342 |

Check: Σz₁² = 24 = 4×6, Σz₂² = 4 = 4×1, Σz₁z₂ = 0. Score variances = eigenvalues, scores uncorrelated.

**Step 5 — SVD:** σ_j² = (n−1)λ_j → σ₁ = √24 ≈ 4.899, σ₂ = √4 = 2.

**Step 6 — Reconstruction with k = 1:** x̂ = z₁ v₁:

| Point | Reconstruction | Residual | Squared Error |
|---|---|---|---|
| P1 | (−3.2, −1.6) | (0.2, −0.4) | 0.2 |
| P2 | (−0.8, −0.4) | (−0.2, 0.4) | 0.2 |
| P3 | (0, 0) | (0, 0) | 0 |
| P4 | (1.6, 0.8) | (−0.6, 1.2) | 1.8 |
| P5 | (2.4, 1.2) | (0.6, −1.2) | 1.8 |

Errors sum to 4.0 = (n−1)λ₂. Total squared length of points = 28. Relative error = 4/28 = 1/7 = 1 − 6/7 ✓.

**Exercise: scaling.** Multiply feature 1 by 10. Covariance becomes S = [[500, 20], [20, 2]], eigenvalues 500.80 and 1.198. PC₁ = (0.9992, 0.0401) explains 99.76% — although points only changed unit!

### 3.10 Numerical Checks Against the Slides and Notebook

| Claim | Value | Where it appears |
|---|---|---|
| Simulated 2-D data: PC1 share (n = 40) | 97.3% | Slide 13 |
| Wine unscaled: PC1 share, proline loading | 99.81%, 0.9998 | Slide 16, notebook Step 1 |
| Wine: proline variance, total variance | 99,166.7 and 99,391.5 | Section 6 |
| Wine standardised: PC1–PC5 shares | 36.2, 19.2, 11.1, 7.1, 6.6% | Slide 16 |
| Wine, 2 PCs + logistic regression, 5-fold CV | 0.697 unscaled, 0.955 standardised | Slide 16, notebook Step 1 |
| Digits: k for 90, 95, 99% of variance | 21, 29, 41 | Slides 19–20, notebook Step 2 |
| Digits: k for 95% after standardising | 40 | Notebook Step 2 |
| Digits: relative squared error at k = 2, 5, 10, 29 | 71.5, 45.5, 26.2, 4.5% | Slide 21, notebook Step 3 |
| Denoising: components kept, error before and after | 12; 15.92 to 7.21 | Slide 24, notebook Step 3 |
| Wine pipeline grid search best k = 10 | accuracy 0.9833 (k=13: 0.9832) | Slide 28, notebook Step 4 |
| Digits CV accuracy | 0.910 at k=29; 0.914 on all 64 | Slides 22–23, notebook Step 4 |
| SVD identity on standardised wine | σ²/(n−1) = 4.7324, 2.5111, 1.4542 | Section 3 |
| Quiz Q3 cumulative; k=4; 8% lost | 0.40, 0.65, 0.80, 0.92, 0.97 | Metrics table |
| Hand example eigenvalues 6 and 1; relative error 1/7 | | Section 3 |

All numbers recomputed from data with scikit-learn 1.9.1 and NumPy.

---

## 4. Real Use Cases of PCA

| Use Case | Description | Example |
|---|---|---|
| **Compression** | Store fewer components while preserving variance | 64 → 29 features (digits dataset, 95% variance) |
| **Denoising** | Drop low-variance directions to reduce noise | Remove σ=4 noise with only 12 PCs |
| **Decorrelating** | Combined features are uncorrelated | Instead of using raw correlated features |
| **Faster Models** | Fewer features = faster computation | 64 → 29 features halves computations |

---

## 5. PCA Pipeline (scikit-learn)

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression

pipeline = Pipeline([
    ('scaler', StandardScaler()),        # Step 1: Scale features
    ('pca', PCA(n_components=0.95)),     # Step 2: Dimensionality reduction
    ('clf', LogisticRegression())        # Step 3: Classifier
])
```

### Two Golden Rules of ML Pipelines
1. **Split train/test first** — before any data cleaning or transformation
2. **Fit on training, transform both, predict on test** — never leak data from test to training

> Use scikit-learn (`sklearn`) — it implements industry-standard PCA via SVD. No need to derive math manually for practical work.

---

## 6. When PCA Works Well (and When It Doesn't)

### ✅ PCA Works Well When
- Data has roughly **linear structure**
- Features are on a **comparable scale** (after scaling)
- Need a **fast, repeatable** dimensionality reduction step

### ❌ PCA Limitations
- **PCA is linear** — cannot capture curved/non-linear manifolds
  - For non-linear: use t-SNE, UMAP
- Scaling is mandatory for distance-based models

---

## 7. Key Takeaways

1. This course builds on ML1 foundations and introduces SVMs, new learning paradigms (unsupervised, semi-supervised, reinforcement), and advanced evaluation
2. **PCA = SVD of centered data** — creates orthogonal components maximizing variance
3. **First component** maximises wᵀSw = λ₁ (Lagrange multiplier or spectral bound)
4. **Scores are uncorrelated**, total variance preserved under rotation
5. **Truncated PCA is best k-dimensional reconstruction** (Ky Fan principle, Eckart–Young)
6. **Always scale first** unless units/variance differences carry information (e.g., digits pixels)
7. **Choose K using:** variance target, scree plot, or CV tuning — sweet spot ~95% cumulative variance
8. **Truncation denoises** because isotropic noise raises all eigenvalues uniformly; keeping top-k keeps signal and drops noise floor
9. PCA enables compression, denoising, decorrelation, and faster models
10. PCA is linear; use t-SNE/UMAP for non-linear dimensionality reduction

---

---

## Session 1 · Live Python: PCA in Practice

Rebuilds the session results from the slides, step by step (~25 min):

| Step | What we do | Time |
|---|---|---|
| 1 | Wine: PCA unscaled vs standardised | 8 min |
| 2 | Digits: variance curves and choosing k | 7 min |
| 3 | Reconstruct and denoise digits | 5 min |
| 4 | Pipeline and tuning k by cross-validation | 5 min |

**How to use it:** a CPU runtime is enough (Runtime → Change runtime type). Run cells top to bottom with Shift+Enter. Cells marked **Check** confirm that your numbers match the slides.

*Data: Wine (Aeberhard & Forina, 1992) and Optical Recognition of Handwritten Digits (Alpaydin & Kaynak, 1998), both loaded from scikit-learn.*

### Setup

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import sklearn

from sklearn.datasets import load_wine, load_digits
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score, GridSearchCV

BLUE, AMBER, NAVY = "#2E75B6", "#C55A11", "#1F4E79"
plt.rcParams.update({
    "figure.figsize": (6, 3.5), "font.size": 12,
    "axes.spines.top": False, "axes.spines.right": False,
})
np.set_printoptions(suppress=True)
print("scikit-learn", sklearn.__version__)
```

### Step 1 · Wine: PCA unscaled vs standardised (8 min)

Poll 2 recap: the wine data has 13 measurements in very different units. PCA maximises variance, and variance depends on units.

```python
wine = load_wine(as_frame=True)
X_wine, y_wine = wine.data, wine.target
print("Shape:", X_wine.shape)

# proline variance stands out (~99,167 vs alcohol's ~0.66)
X_wine[["alcohol", "flavanoids", "magnesium", "proline"]].agg(["min", "max", "var"]).round(2)
```

**Fit PCA on raw data:**

```python
pca_raw = PCA().fit(X_wine)
print("Unscaled, variance explained by PC1-PC5:", pca_raw.explained_variance_ratio_[:5].round(4))
# Expected: PC1 explains 0.9981; proline's loading is 0.9998

loadings = pd.Series(pca_raw.components_[0], index=X_wine.columns)
print("\nLargest PC1 loadings (absolute value):")
print(loadings.abs().sort_values(ascending=False).head(3).round(4))
```

**Standardise first, then fit PCA:**

```python
X_scaled = StandardScaler().fit_transform(X_wine)
pca_std = PCA().fit(X_scaled)
print("Standardised, variance explained by PC1-PC5:", pca_std.explained_variance_ratio_[:5].round(4))
# Expected: [0.362 0.1921 0.1112 0.0707 0.0656]
```

```python
fig, ax = plt.subplots()
idx = np.arange(5)
ax.bar(idx - 0.2, pca_raw.explained_variance_ratio_[:5] * 100, 0.4, label="Unscaled", color=AMBER)
ax.bar(idx + 0.2, pca_std.explained_variance_ratio_[:5] * 100, 0.4, label="Standardised", color=BLUE)
ax.set_xticks(idx, [f"PC{i + 1}" for i in idx])
ax.set_ylabel("Variance explained (%)")
ax.set_title("Wine: share of variance per component")
ax.legend()
plt.show()
```

**Does it matter downstream? Classify with 2 PCs:**

```python
raw_pipe = make_pipeline(PCA(n_components=2), LogisticRegression(max_iter=5000))
std_pipe = make_pipeline(StandardScaler(), PCA(n_components=2), LogisticRegression(max_iter=5000))

for name, pipe in [("Unscaled", raw_pipe), ("Standardised", std_pipe)]:
    acc = cross_val_score(pipe, X_wine, y_wine, cv=5).mean()
    print(f"{name:13s} CV accuracy with 2 PCs: {acc:.3f}")
# Expected: about 0.70 unscaled and 0.955 standardised
```

```python
# Check
assert pca_raw.explained_variance_ratio_[0] > 0.99
assert abs(pca_std.explained_variance_ratio_[0] - 0.362) < 0.005
print("Check passed: unscaled PC1 is dominated by one feature; standardised PC1 is ~36%.")
```

**Takeaway:** Standardise when features have different units. Skip it when they share a unit (like the pixels in Step 2).

### Step 2 · Digits: variance curves and choosing k (7 min)

Poll 3 recap: how many of the 64 pixel components keep 95% of the variance?

```python
digits = load_digits()
X_dig, y_dig = digits.data, digits.target
print("Shape:", X_dig.shape, "| pixel range:", X_dig.min(), "to", X_dig.max())
```

**Scree plot (variance per component):**

```python
pca_dig = PCA().fit(X_dig)            # all 64 components
evr = pca_dig.explained_variance_ratio_
cum = np.cumsum(evr)

print("First five ratios:", evr[:5].round(3))
for target in (0.90, 0.95, 0.99):
    k = int(np.searchsorted(cum, target) + 1)
    print(f"{target:.0%} of the variance needs k = {k} of 64 components")
# Expected: k = 21, 29 and 41
```

**Cumulative variance with the 95% target:**

```python
k95 = int(np.searchsorted(cum, 0.95) + 1)

fig, ax = plt.subplots()
ax.plot(range(1, 65), cum * 100, color=BLUE, lw=2)
ax.axhline(95, color=AMBER, ls="--", label="95% target")
ax.axvline(k95, color=AMBER, ls=":")
ax.annotate(f"k = {k95}", (k95, 95), xytext=(k95 + 4, 80), color=AMBER, weight="bold",
            arrowprops=dict(arrowstyle="->", color=AMBER))
ax.set_xlabel("Number of components k")
ax.set_ylabel("Cumulative variance (%)")
ax.legend(loc="lower right")
plt.show()
```

scikit-learn can pick *k* for you: pass a fraction between 0 and 1 as `n_components`.

```python
pca95 = PCA(n_components=0.95).fit(X_dig)
print("PCA(n_components=0.95) chose k =", pca95.n_components_)

assert k95 == 29 and pca95.n_components_ == 29
print("Check passed: 29 of 64 components keep 95% of the variance.")
```

**Discuss: should we standardise pixels?** All 64 pixels share one unit (grey level 0–16), so we did not. Standardising rescales every pixel to the same spread, including nearly constant border pixels that carry almost no signal.

```python
k_std = make_pipeline(StandardScaler(), PCA(n_components=0.95)).fit(X_dig)[-1].n_components_
print("With StandardScaler first, 95% needs k =", k_std, "(instead of 29)")
# Expected: 40
```

### Step 3 · Reconstruct and denoise digits (5 min)

Project a digit onto the first *k* components, then map it back with `inverse_transform`.

```python
ks = [2, 5, 10, 29, 64]
picks = [int(np.where(y_dig == 3)[0][4]), int(np.where(y_dig == 8)[0][2])]   # a 3 and an 8

fig, axes = plt.subplots(2, len(ks), figsize=(8, 3.4))
for j, k in enumerate(ks):
    p = PCA(n_components=k).fit(X_dig)
    for i, n in enumerate(picks):
        rec = p.inverse_transform(p.transform(X_dig[n:n + 1]))[0]
        axes[i, j].imshow(rec.reshape(8, 8), cmap="gray_r", vmin=0, vmax=16)
        axes[i, j].axis("off")
        if i == 0:
            axes[i, j].set_title(f"k = {k}")
plt.show()
```

**How much is lost?** The squared error left equals 1 − cumulative variance.

```python
total = ((X_dig - X_dig.mean(axis=0)) ** 2).sum()
rows = []
for k in [2, 5, 10, 29]:
    p = PCA(n_components=k).fit(X_dig)
    rec = p.inverse_transform(p.transform(X_dig))
    rows.append({
        "k": k,
        "relative squared error": round(float(((X_dig - rec) ** 2).sum() / total), 4),
        "1 - cumulative variance": round(float(1 - cum[k - 1]), 4),
    })
pd.DataFrame(rows)
# Expected: the two columns agree; at k = 29 about 0.045 is left
```

**Denoising.** Noise spreads over all 64 directions, while a digit's shape lives in the top few. Keep only the top components.

```python
rng = np.random.RandomState(0)
X_noisy = X_dig + rng.normal(0, 4, X_dig.shape)                  # Gaussian noise, sd = 4

pca_noisy = PCA(n_components=0.5, random_state=0).fit(X_noisy)   # keep 50% of the variance
X_denoised = pca_noisy.inverse_transform(pca_noisy.transform(X_noisy))
print("Components kept:", pca_noisy.n_components_)              # Expected: 12

mse_noisy = ((X_noisy - X_dig) ** 2).mean()
mse_denoised = ((X_denoised - X_dig) ** 2).mean()
print(f"Mean squared error vs the original: noisy {mse_noisy:.2f} -> denoised {mse_denoised:.2f}")

assert pca_noisy.n_components_ == 12 and mse_denoised < mse_noisy
print("Check passed: truncating to 12 components removes much of the noise.")
```

Caveat: the 50% variance target is a tuning choice. Try 0.3 and 0.8 and compare.

### Step 4 · Pipeline and tuning k by cross-validation (5 min)

Put the scaler, PCA and classifier in one `Pipeline`. Every step is then refitted on the training folds only, so the validation fold never influences scaling or the components.

```python
pipe = make_pipeline(StandardScaler(), PCA(), LogisticRegression(max_iter=2000))
print("Step names:", list(pipe.named_steps))

grid = {"pca__n_components": [2, 5, 10, 13]}
search = GridSearchCV(pipe, grid, cv=5).fit(X_wine, y_wine)
print("Best:", search.best_params_, "| CV accuracy:", round(search.best_score_, 4))

pd.DataFrame(search.cv_results_)[["param_pca__n_components", "mean_test_score", "std_test_score"]].round(4)
# Expected: best k = 10, accuracy 0.9833; k = 13 (no reduction) scores 0.9832
```

```python
res = pd.DataFrame(search.cv_results_)
fig, ax = plt.subplots()
ax.errorbar(res["param_pca__n_components"].astype(int), res["mean_test_score"],
            yerr=res["std_test_score"], marker="o", color=BLUE, capsize=4)
ax.set_xlabel("Number of components k")
ax.set_ylabel("5-fold CV accuracy")
ax.set_title("Wine: k as a hyperparameter")
plt.show()

assert search.best_params_["pca__n_components"] in (10, 13)
print("Check passed: about 10 components match the full 13 features.")
```

**Digits: how much accuracy do we give up with 29 components?** (No scaler: the pixels share a unit.)

```python
no_pca = cross_val_score(LogisticRegression(max_iter=3000), X_dig, y_dig, cv=5).mean()

pipe_dig = make_pipeline(PCA(), LogisticRegression(max_iter=3000))
grid_dig = {"pca__n_components": [5, 10, 20, 29, 40, 64]}
search_dig = GridSearchCV(pipe_dig, grid_dig, cv=5).fit(X_dig, X_dig)
res_dig = pd.DataFrame(search_dig.cv_results_)
print(res_dig[["param_pca__n_components", "mean_test_score"]].round(4).to_string(index=False))
print(f"\nAll 64 pixels, no PCA: {no_pca:.4f}")
# Expected: k = 29 gives 0.910, all 64 pixels give 0.914
```

### Optional: the leaky way

Scaling *before* cross-validation lets validation rows influence the mean and standard deviation. On a small, clean dataset like wine the gap is small, but notice which way it points. Session 5 shows where leakage really bites.

```python
leaky = cross_val_score(LogisticRegression(max_iter=2000), StandardScaler().fit_transform(X_wine), y_wine, cv=5).mean()
clean = cross_val_score(make_pipeline(StandardScaler(), LogisticRegression(max_iter=2000)), X_wine, y_wine, cv=5).mean()
print(f"Scaled before CV (leaky): {leaky:.4f} | scaler inside the Pipeline: {clean:.4f}")
# Expected: leaky about 0.989 vs Pipeline about 0.983 (the leaky estimate is slightly optimistic)
```

### Wrap-up

1. **Scale first** (unless features share a unit) and keep the scaler **inside the Pipeline**.
2. **Choose k** with a variance target (`PCA(n_components=0.95)`), the scree plot as a guide, or cross-validation on the real task.
3. PCA gives **compression** (29 of 64 numbers keep 95%), **denoising**, **uncorrelated features** and **faster models**.

#### Try it yourself

- Use `PCA(n_components=0.99)` on the digits. What is k, and how do the reconstructions change?
- Replace `StandardScaler` with `MinMaxScaler` in the wine pipeline. Does the best k move?
- Fit PCA on the noisy digits with targets 0.3 and 0.8. Which gives the lowest error against the original?

#### Next session

**Session 2: t-SNE and UMAP** for curved structure that PCA flattens. Pre-class reading: Géron (2022), Ch. 8, manifold learning sections.

---

## References

- Aeberhard, S., & Forina, M. (1992). Wine [Dataset]. UCI Machine Learning Repository.
- Alpaydin, E., & Kaynak, C. (1998). Optical Recognition of Handwritten Digits [Dataset]. UCI MLR.
- Eckart, C., & Young, G. (1936). The approximation of one matrix by another of lower rank. Psychometrika.
- Fan, K. (1949). On a theorem of Weyl concerning eigenvalues of linear transformations I. PNAS.
- Géron, A. (2022). Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd ed.), Ch. 8. O'Reilly.
- Golub, G. H., & Van Loan, C. F. (2013). Matrix Computations (4th ed.). Johns Hopkins University Press.
- James, G., et al. (2023). An Introduction to Statistical Learning with Applications in Python, Section 12.2. Springer.
- Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: a review and recent developments. Phil. Trans. R. Soc. A.
- Mirsky, L. (1960). Symmetric gauge functions and unitarily invariant norms. Quarterly Journal of Mathematics.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. JMLR.
- scikit-learn developers. sklearn.decomposition.PCA parameter n_components. https://scikit-learn.org/
- Session materials available on course portal (use Scalar email for access)
- Derivations shared separately — review for deeper understanding

## Glossary

| Term | Definition |
|---|---|
| Centering | Subtract the mean from each feature so data has zero center (zero mean per column) |
| Scree Plot | A bar or line chart showing explained variance by component, used to pick k |
| Manifold Hypothesis | Real high-dimensional data lies near a lower-dimensional curved structure that linear methods flatten |
| Curse of Dimensionality | Performance degrades exponentially as dimensions grow because data becomes sparse and distances lose meaning |
| Latent Variable | A hidden variable that PCA infers; each principal component is a linear combination of latent variables representing underlying structure |
| Whitening | Post-PCA transform scaling each component by 1/√λ so components have unit variance and are uncorrelated |
| Reconstruction Error | Average squared distance between original points and their low-dimensional reconstructions; equals sum of discarded eigenvalues |
| Voronoi Cell | Region containing all points closer to one data point than any other, used in clustering and density estimation |
| Centroid | The mean position of all points in a cluster or group; often the initial or running center for k-means-style methods |
| Dendrogram | A tree-like diagram showing hierarchical cluster merges/splits by distance, used to choose cluster count |
| Feature Extraction | Creating new composite features from original ones via linear or non-linear transformation (PCA is feature extraction) |

