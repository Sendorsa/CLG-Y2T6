# Session 8 · Clustering I: Clustering in Practice & Gaussian Mixture Models (4 Dec)
**AML (ML II) · Module 4: Clustering · Case: segmenting 5,852 real customers (UCI Online Retail II)**

> Sources: class transcript, slides (`AML_Session8_Clustering_in_Practice_and_GMM.pptx`), `AML_Session8_Derivations.pdf`, practice questions + answer key, `AML_Session8_Live_Python.ipynb`, `revision.txt`, `flashcards.csv`.
> ⚠️ = something the transcript or flashcards get **wrong**; the correct version is given. See [§10](#10--watch-out-mistakes-in-the-transcript--flashcards).

**Learning outcomes (exam material):** (1) engineer and scale features for clustering, (2) fit a GMM and **trace one EM step by hand**, (3) profile and communicate segments.

---

## 0 · Big picture

| | Supervised | Unsupervised (clustering) |
|---|---|---|
| Data | features **+ labels** | features only |
| Goal | learn features → label | group similar points |

- **Hard clustering:** each point in exactly one cluster (K-means, hierarchical).
- **Soft clustering:** each point gets a probability per cluster, summing to 1 (GMM). E.g. P(A)=x, P(B)=y → x + y = 1.

**Pipeline used today:** invoices → RFM table → `log1p` → standardise → (PCA) → K-means / GMM → choose K → profile & name.

---

## 1 · K-means recap

**Objective (inertia):** J = Σᵢ ‖xᵢ − μ_cᵢ‖² (total squared distance to own centre). **Lower = better.**

**Lloyd's algorithm:** Initialise K centres → **Assign** each point to nearest centre → **Update** each centre to the mean of its points → repeat until no point changes.

**Why it always stops:**
- Assign step can't raise J (best label per point).
- Update step can't raise J: the mean minimises squared distance. Σ‖xᵢ − a‖² = Σ‖xᵢ − x̄‖² + m‖x̄ − a‖² → any other centre costs m‖x̄ − a‖² extra.
- Finitely many labellings (Kⁿ) → stops, but at a **local** minimum, not always the global one.

**Worked check (x = 1,2,3,6,9,11, K=2):** start centres 1 & 4 → J: 80 → 37.25 → 21.44 → 14.67 → stop (centres 2, 8.667). Start 1 & 12 → stops at J = 16 ({1,2,3,6},{9,11}) = a worse local minimum.

**Distances:** Euclidean = √((x₂−x₁)² + (y₂−y₁)²) (Pythagoras); Manhattan = Σ|differences|.

**Fixes for bad starts:**
- **K-means++**: first centre random, each next one picked with prob ∝ squared distance to chosen centres → spread-out starts. Changes **only the start** (doesn't choose K).
- **`n_init=10`**: run 10 starts, keep the lowest J. A converged bad run can't be fixed by more iterations, only a new start.

### Five weak spots of K-means
| Weak spot | Fix |
|---|---|
| **Shape**: only round clusters, straight borders (two moons → border cuts both moons, ARI 0.23) | GMM (Part 3), DBSCAN/HDBSCAN (Session 9) |
| **Size**: assumes similar-size clusters | GMM |
| **Outliers**: pull centres | Session 9 |
| **Units**: big-number column dominates distance | log + standardise (Part 2) |
| **Starting points**: local minima | `n_init`, K-means++ |

**ARI (adjusted Rand index):** compares two groupings. 1 = identical, ~0 = chance. Not an accuracy (no true labels needed).

---

## 2 · Hierarchical clustering (agglomerative)
- Every point starts alone → **merge the two closest groups** repeatedly → a tree (**dendrogram**). **Cut** the tree at a height → K groups.
- Divisive = top-down (one cluster split repeatedly).
- **Linkage** defines "closest":

| Linkage | Distance between groups |
|---|---|
| single | nearest pair |
| complete | farthest pair |
| average | mean of all pairs |
| Ward | merge that adds the least extra spread |

---

## 3 · Features decide the clusters

### 3.1 RFM: invoices → one row per customer
| Feature | Definition |
|---|---|
| **R**ecency | days from last order to a **snapshot date** (here 10 Dec 2011). Small = good. Always document the baseline date. |
| **F**requency | number of orders (distinct invoices, **not items**) |
| **M**onetary | total spend (£) |
Extra columns used later: `items`, `aov` (average order value), `tenure` (days since first order).

### 3.2 Skew → `log1p`
- **Skewness:** 0 = symmetric, >1 = long right tail. Raw R/F/M: **0.89 / 12.04 / 25.58** → after log: **−0.55 / 1.00 / 0.27**.
- Median spend £880, max £608,822 → mean is a poor "typical customer".
- `log1p(x) = ln(1+x)`: squeezes big values, keeps 0 at 0 (recency can be 0). Money multiplies, log turns ×10 into +2.303.
- Frequency stays at 1.00 because **27.6% (1,618) customers have exactly 1 order**: a spike no transform removes.
- **StandardScaler fixes scale, not shape.** Log fixes shape.

> **Rule:** before clustering → **1. log-transform skewed columns, 2. standardise.**

### 3.3 Scale matters
Raw SDs: recency 208.5 days, frequency 12.7, monetary £14,604 → **monetary carries 99.98% of distance**. K-means then just sorts by spend.

| Preprocessing (K=4) | Sizes | Silhouette |
|---|---|---|
| raw | 5,794 / 9 / 47 / 2 | **0.941** ← useless |
| standardised only | 3,830 / 36 / 1,982 / 4 | 0.589 |
| **log + standardised** | **1,107 / 2,054 / 1,471 / 1,220** | 0.365 ← usable |

> **Silhouette trap:** a high silhouette ≠ useful. 5,794 ordinary customers sit tight, giants are far away → s ≈ 1 − a/b ≈ 0.95 each. **Always check sizes and profiles.**

```python
def cluster(X, k=4):
    return KMeans(n_clusters=k, n_init=10, random_state=0).fit(X).labels_
X_log = StandardScaler().fit_transform(np.log1p(rfm))   # log, then scale
```

### 3.4 Correlated features double count → PCA (don't whiten blindly)
- Frequency & spend: r = 0.85 → "size" counted twice. A copied column gets 2× weight (copy changes clusters: ARI 0.726).
- PCA on 6 logged+standardised features: variance 0.546, 0.211, 0.155 → **3 PCs = 91.1%**.
  - PC1 = customer size (freq, monetary, items), PC2 = how long ago (tenure, recency), PC3 = basket size (aov).
- K-means on 3 PCs vs 6 features: **ARI 0.946** (almost same clusters).
- PCA keeps distances: a direction counts in proportion to its variance.
- **Whitening** (`whiten=True`) divides each PC by its SD → every direction gets an equal vote, including noise. ARI drops to **0.409**. Whitening all 6: PC6 (0.05% of variance) gets 16.7% of distance.

```python
X6 = StandardScaler().fit_transform(np.log1p(customers[SIX]))
Z3 = PCA(n_components=3).fit_transform(X6)
adjusted_rand_score(cluster(X6,5), cluster(Z3,5))      # 0.946
Zw = PCA(n_components=3, whiten=True).fit_transform(X6)  # the trap → 0.409
```

---

## 4 · Gaussian Mixture Models (GMM)

**Density:** p(x) = Σₖ πₖ · N(x | μₖ, Σₖ), with πₖ ≥ 0, Σπₖ = 1.
- πₖ = **mixing weight** (prior share), μₖ = centre, Σₖ/σₖ = spread, N = bell curve: N(x|μ,σ²) = 1/(σ√2π) · exp(−(x−μ)²/2σ²).
- **Generative story:** roll a loaded K-sided die (hidden label z) → draw x from that Gaussian. You see x, never z.
- **Log-likelihood:** ℓ = Σᵢ ln Σₖ πₖ N(xᵢ|μₖ,Σₖ). Sum inside the log → **no closed form** → use EM.
- A density can exceed 1 (ln p can be positive); it isn't a probability.

### 4.1 E-step: responsibilities
**rᵢₖ = πₖ N(xᵢ|μₖ,σₖ) / Σⱼ πⱼ N(xᵢ|μⱼ,σⱼ)** (Bayes' rule: prior × fit / total). Each **row sums to 1**; each column sums to Nₖ.

**Shortcut (2 components, equal π and σ):** rᵢ₁ = 1 / (1 + exp((d₁² − d₂²) / 2σ²)), where dₖ = |x − μₖ|. A sigmoid of the squared-distance difference.

### 4.2 M-step: update with responsibilities as weights
| Update | Formula |
|---|---|
| Effective size | **Nₖ = Σᵢ rᵢₖ** (Nₖ add to n) |
| Mean | **μₖ = Σᵢ rᵢₖ xᵢ / Nₖ** |
| Variance | **σₖ² = Σᵢ rᵢₖ (xᵢ − μₖ)² / Nₖ** (use **new** μₖ; divide by Nₖ, not n or Nₖ−1) |
| Covariance (d-dim) | Σₖ = Σᵢ rᵢₖ (xᵢ−μₖ)(xᵢ−μₖ)ᵀ / Nₖ |
| Weight | **πₖ = Nₖ / n** (from a Lagrange multiplier) |

Derived by maximising Q(θ) = Σᵢ Σₖ rᵢₖ [ln πₖ + ln N(xᵢ|μₖ,Σₖ)].

### 4.3 ⭐ One full EM step by hand (exam / Assignment 2 Task 4)
x = 1, 2, 3, 6, 9, 11. Start μ = (2, 8), σ = (2, 2), π = (0.5, 0.5).

**E-step**
| x | N(x\|2,2) | N(x\|8,2) | r₁ | r₂ |
|---|---|---|---|---|
| 1 | 0.17603 | 0.00044 | 0.9975 | 0.0025 |
| 2 | 0.19947 | 0.00222 | 0.9890 | 0.0110 |
| 3 | 0.17603 | 0.00876 | 0.9526 | 0.0474 |
| **6** | 0.02700 | 0.12099 | **0.1824** | **0.8176** |
| 9 | 0.00044 | 0.17603 | 0.0025 | 0.9975 |
| 11 | 0.00001 | 0.06476 | 0.0001 | 0.9999 |

At x=6: 0.0135 / (0.0135 + 0.0605) = **0.1824** (shortcut: d₁²=16, d₂²=4 → 1/(1+e^1.5)).

**M-step**
- N₁ = 3.1241, N₂ = 2.8759
- μ₁ = 6.9514/3.1241 = **2.2251**, μ₂ = 25.0486/2.8759 = **8.7099**
- σ₁ = √(4.8418/3.1241) = **1.2449**, σ₂ = √(13.5196/2.8759) = **2.1682**
- π₁ = 3.1241/6 = **0.5207**, π₂ = **0.4793**

**Log-likelihood over steps:** −15.5653 → −14.6320 → −14.2532 → −14.1999 → −14.1998 (flat after ~4 steps). After 8 steps: μ = 1.992, 8.610; σ = 0.815, 2.125; π = 0.495, 0.505.

**Exam recipe:** (1) densities N(xᵢ|μₖ,σₖ) → (2) × πₖ, divide by row total = rᵢₖ → (3) Nₖ → (4) μₖ → (5) σₖ² with new μₖ → (6) πₖ = Nₖ/n → check log-likelihood, repeat.
**Common mistakes:** old mean in step 5; dividing by n or Nₖ−1; forgetting πₖ when weights differ; not squaring distances; r₁ + r₂ ≠ 1.

```python
dens = pi * norm.pdf(x[:, None], mu, sd)              # pi_k * N(x | mu_k, sd_k)
resp = dens / dens.sum(axis=1, keepdims=True)         # E-step
Nk = resp.sum(axis=0); pi_new = Nk / len(x)           # M-step
mu_new = (resp * x[:, None]).sum(axis=0) / Nk
sd_new = np.sqrt((resp * (x[:, None] - mu_new)**2).sum(axis=0) / Nk)
```

### 4.4 Why EM never lowers the likelihood
- Jensen (ln is concave): ℓ(θ) ≥ F(q, θ) = **ELBO** (evidence lower bound). Gap = KL(q ‖ posterior) ≥ 0.
- **E-step** sets q = posterior → bound touches ℓ. **M-step** raises the bound. So ℓ(θ_new) ≥ F(q,θ_new) ≥ F(q,θ_old) = ℓ(θ_old).
- Converges to a **local** max → use `n_init ≥ 10`; sklearn starts from K-means by default.
- Identical starting components → r = 0.5 everywhere → stuck (stationary point). Starts must differ.

### 4.5 K-means = GMM with three restrictions
**Round** (Σ = σ²I, same spread everywhere), **Equal** (πₖ = 1/K), **Hard** (σ² → 0 makes responsibilities 0/1). Shrink σ to 0 → E-step = assign, M-step = update.

| | K-means | GMM |
|---|---|---|
| Assignment | hard (one label) | soft (probabilities) |
| Shapes | round, similar size | ellipses, any size/tilt |
| Weights | none | πₖ estimated |
| Optimises | inertia (min) | log-likelihood (max) |
| Steps | init → assign → update | init μ,σ,π → E → M → check log-lik |
| sklearn | `predict()` | `predict_proba()` (rows sum to 1); `predict()` = argmax |

---

## 5 · Covariance types & parameter counting

| Type | Shape | Covariance params |
|---|---|---|
| spherical | round, own size | K |
| diag | axis-aligned ellipse | K·d |
| tied | one shared tilted ellipse | d(d+1)/2 |
| **full** | own tilted ellipse each | K·d(d+1)/2 |

**Total (full) = K·d (means) + K·d(d+1)/2 (covariances) + (K−1) (weights)**. A symmetric d×d matrix has d(d+1)/2 free numbers; the last weight is fixed since Σπ = 1.
- **Poll:** K=3, d=2 full → 6 + 9 + 2 = **17**. (Spherical 11, diag 14, tied 11.)
- K=5, d=3: full 49, diag 34, tied 25, spherical 24.
- d = 10 → one covariance has 55 numbers. Full grows with d² → needs lots of data.
- On customers **full wins** (log F and log M correlated 0.85 → tilted ellipse).

---

## 6 · Choosing K: BIC, AIC & the reg_covar trap

**BIC = k·ln(n) − 2·ln(L̂)** · **AIC = 2k − 2·ln(L̂)** (k = #parameters, n = #points). **Lower = better.** BIC penalises harder (ln 5852 = 8.675 vs 2). Use **natural log**. ln L̂ is negative → −2 ln L̂ is positive.

| K | 1 | 2 | 3 | 4 | **5** | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| BIC | 40,134 | 37,155 | 36,666 | 36,249 | **34,270** | 34,168 | 34,159 | 34,098 |

- **Pick K = 5 (elbow, not minimum):** drop of ~1,980 at K=5, then ≤0.3% per step. Then check usability & stability.
- Worked: k=49, ln L̂ = −16,922.3 → BIC = 49×8.6745 + 33,844.7 = **34,270**.
- BIC difference > 10 = very strong evidence.
- **Inertia always falls** as K grows (0 at K = n) → lowest inertia is never the answer.

**reg_covar (singularity trap):** a component can collapse onto identical points (e.g. the 1,618 one-order customers) → variance → 0 → likelihood → ∞ → fake low BIC (**4,383 at K=8** with default 1e-6). `reg_covar` adds a floor to every variance. **Use `reg_covar=1e-2`** on standardised data; always inspect smallest variance and weights.

```python
gmm = GaussianMixture(n_components=5, covariance_type="full", n_init=10,
                      reg_covar=1e-2, random_state=1).fit(X_log)
resp = gmm.predict_proba(X_log)
(resp.max(axis=1) < 0.8).mean()      # 30.8% "unsure" customers
gmm.bic(X_log)
```

**Silhouette K-means 0.341 vs GMM 0.266**: silhouette rewards round compact groups (what K-means builds). Doesn't make K-means more useful: only GMM isolates the 118 Champions. K-means vs GMM ARI = 0.434.

---

## 7 · Silhouette (formula)
s(i) = (b − a) / max(a, b) ∈ [−1, 1]
- a = mean distance to own cluster (÷ |C|−1); b = mean distance to **nearest other** cluster.
- ≈1 well inside, ≈0 on border, <0 closer to another cluster.
- Example: points 0,2 | 5,11 → s = 0.75, 0.667, −0.333, 0.400 → mean 0.371.

---

## 8 · Profile & name the segments (GMM, K=5)

| Segment | Customers | Revenue share | Median recency / orders / spend | Action |
|---|---|---|---|---|
| **Champions** | 118 (2.0%) | **36.7%** | 9.5 d / 33.5 / £28,106 | account manager, early access, never lose |
| **Loyal regulars** | 2,160 (36.9%) | 49.9% | 26 d / 8 / £2,672 | protect & grow: cross-sell, perks |
| **Slipping repeaters** | 1,215 (20.8%) | 6.9% | 375 d / 3 / £779 | win-back offer |
| **Recent newcomers** | 1,173 (20.0%) | 4.3% | 46 d / 2 / £460 | nudge 2nd order in 30 days |
| **Lost one-timers** | 1,186 (20.3%) | 2.1% | 436 d / 1 / £224 | low-cost reactivation only |

- **30.8%** of customers have max responsibility < 0.8 (in-between). E.g. customer 14847: 0.35 slipping / 0.34 loyal / 0.31 newcomer → give the cautious action or flag.
- Recency: **low = good** (recent).

**A segmentation is useful only if:**
1. **Actionable**: different action per group (same action → merge).
2. **Stable**: refit with other seeds; GMM ARI 0.90–0.97 across 7 seeds.
3. **Explainable**: one line per group in R/F/M terms.

---

## 9 · Recap in five lines
1. Features decide clusters: **log, then standardise**. Check sizes, not only silhouette (0.941 hid groups of 9, 47, 2).
2. PCA before K-means keeps structure (ARI 0.946); **don't whiten blindly** (0.409).
3. GMM gives probabilities. **E-step** = responsibilities, **M-step** = new bumps. Log-likelihood never goes down.
4. Choose K with the **BIC elbow** (K=5), set `reg_covar` so nothing collapses, check stability.
5. A segment counts only if a team can act on it: size it, name it, one action.

**Exit pulse answers:** Q1: raw K-means gave 9/47/2 because pounds dwarf days and orders, so distance ≈ spend only. Q2: responsibilities 0.7/0.2/0.1 → the customer counts **0.7** toward group 1's Nₖ in the M-step.

### Quick formula sheet
| Topic | Formula |
|---|---|
| K-means objective | J = Σ‖xᵢ − μ_cᵢ‖² |
| Mixture | p(x) = Σ πₖ N(x\|μₖ,Σₖ) |
| E-step | rᵢₖ = πₖNₖ / Σⱼ πⱼNⱼ |
| 2 equal comps | r₁ = sigmoid((d₂² − d₁²)/2σ²) |
| M-step | Nₖ=Σr, πₖ=Nₖ/n, μₖ=Σr·x/Nₖ, σₖ²=Σr(x−μₖ)²/Nₖ |
| Params (full) | Kd + Kd(d+1)/2 + K−1 |
| BIC / AIC | k ln n − 2 ln L̂ / 2k − 2 ln L̂ |
| Silhouette | (b−a)/max(a,b) |

### Practice-question numericals (answers)
- r₁ at x=5, μ=(2,9), σ=2.5 → **0.636** · New mean with r = .95,.80,.25,.05 on x=2,4,9,13 → **3.90**
- Full GMM K=4, d=5 params → **83** · BIC with k=17, ln L = −10,597.6, n=5852 → **21,343**
- J after update on {1,4,5},{9,13} → **16.67** (before: 19)
- EM step on x=2,4,6,8,12, μ=(3,10), σ=2: r₁ = .9996,.9876,.7058,.0675,.0001 → N=2.761/2.239, π=.552/.448, μ=3.885/9.500, σ=1.688/2.348

---

## 10 · ⚠️ Watch out: mistakes in the transcript / flashcards
| Said | Correct |
|---|---|
| "k is the top k neighbours" | That's **KNN**. In K-means, K = **number of clusters**. |
| "High inertia = easier assignment / clearer boundaries" (also in flashcards) | Inertia = within-cluster spread; **lower is better**. K-means **minimises** it. |
| "Centroid is the median" | K-means centroid = **mean** (minimises squared distance). |
| "Whitening reduces each PC's variance so total variance drops" | Whitening rescales every PC to **unit variance**, giving weak/noisy directions an equal vote → clusters change (ARI 0.409). |
| "Silhouette fell 0.589 → 0.365 so clustering got better" | Clustering got better (usable sizes) **despite** the lower silhouette. Silhouette ≠ usefulness. |
| "Initialises with 10 data points" (`n_init=10`) | `n_init=10` = **10 separate runs** with different starts; keeps the best. |
| "Fit should be on train set" for clustering | No train/test split here; fit on all customers. (Fit-on-train applies to supervised pipelines.) |
| "Log-likelihood gets constant at −0.1419" | It settles at **−14.1998**. |
| "Revision sheet: hierarchical with dendrogram" in "Heikel" | = **Hierarchical** clustering (transcription error). |
