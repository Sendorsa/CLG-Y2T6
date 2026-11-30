# Session 2 — Nonlinear Embeddings: t-SNE and UMAP (Study Notes)

**Advanced ML (ML II) · Module 1: Dimensionality Reduction · Session 2 of 18**
Sources merged: lecture transcript, slides (+ speaker notes), Derivations PDF, Live Python notebook, Practice Questions (S1 + S2), revision summary, flashcards, MLE Coding Interview Guide.

> **The central question:** What can we *truthfully* read from a t-SNE / UMAP plot, and what is an artefact of the method?
>
> **Learning outcomes (one quiz question each):**
> 1. Produce t-SNE and UMAP maps with sensible settings.
> 2. Explain what the plots can and cannot show.
> 3. Decide when an embedding can be a model input.

**Session plan (2 h):** Part 1 (20 min): recap, why linear maps fail · Part 2 (60 min): how t-SNE and UMAP work and how to read them · Part 3 (25 min): live Python in Colab · Part 4 (15 min): quiz and wrap-up. Three polls and a three-question quiz.

---

## 0. One-page summary (read this the night before)

| Idea | Remember |
|---|---|
| Why not PCA? | One fixed matrix for every point. A curved manifold's tangent plane rotates, so a linear map can't unroll it (Swiss roll stays a spiral; PCA keeps 71.4% variance). |
| What t-SNE/UMAP do | Treat the output positions yᵢ as free parameters and move them until **local neighbourhoods** match the data. No matrix W. |
| t-SNE data side | Gaussian per point, σᵢ found by binary search so that **perplexity = 2^H ≈ effective number of neighbours** (default 30, range 5–50). Symmetrise: pᵢⱼ = (p_{j|i}+p_{i|j})/2n. |
| t-SNE map side | **Student-t (Cauchy) kernel** 1/(1+d²), heavy tail which fixes the **crowding problem**. |
| t-SNE cost | KL(P‖Q). Gradient = 4 Σⱼ (pᵢⱼ − qᵢⱼ) wᵢⱼ (yᵢ − yⱼ). p>q pulls together; p<q pushes apart. |
| UMAP data side | kNN graph; ρᵢ = distance to nearest neighbour (gets weight 1); w = exp(−max(0, d−ρ)/σ); σ set so Σw = log₂k; **fuzzy union** a+b−ab. |
| UMAP map side | v = 1/(1 + a·r^{2b}); a, b fitted from `min_dist`. Cross-entropy loss: attraction on edges, repulsion via **5 negative samples** per edge. Spectral init. |
| Safe to read | Who is near whom **inside** a cluster; which points group together (if it survives several settings and seeds). |
| **NOT** safe to read | Cluster **size/density**, **gaps / distances between clusters**, clumps in noise, KL across perplexities. |
| New points | t-SNE has **no `transform`**. UMAP has an approximate `transform`. |
| Speed | t-SNE faster at ~4,000 pts (3.7 s vs 6.2 s); UMAP faster at ~20,000 (13.2 s vs 19.8 s). |
| As model input | Only UMAP, and **only inside a Pipeline**. Leaky (fit on all rows) = 0.9894, honest = 0.9800, raw pixels = 0.9855. The embedding didn't help. |
| Three habits | Vary settings, vary seed, check against the data (trustworthiness, labels, original-space stats). |

---

## 1. Recap of Session 1 (PCA in practice)

### Why reduce dimensions at all?
- Simplify the dataset, cut compute cost, reduce noise, ease the **curse of dimensionality**.
- **Visualisation:** you can't plot 60 or 64 dimensions, so reduce to 2-D/3-D.
- **Feature selection vs dimensionality reduction:** selection keeps a *subset of the original features* (e.g. pick 20 of 60), which throws away the variance in the other 40. DR builds *new* features (weighted combinations), which keeps most of the variance in fewer components.
- **Why fewer components** (lecture): training gets faster, the model is less noisy, and it is less biased toward one dominant feature. Going from 16 features to 16 PCs defeats the purpose.
- **PCA geometry** (lecture): PC1 is the line that minimises the sum of squared perpendicular distances of the points to it, which is the same as maximising the variance captured. PC2 is ⟂ PC1 and captures the next-most variance. Each PC is a weighted combination c₁f₁ + c₂f₂ + c₃f₃ + ….
- **Residual plot** (residual = y_pred − y_test, plotted): a visible pattern (e.g. zig-zag) means the model **missed signal/variance** it could have captured.

### PCA essentials
- **PC1** is the direction along which projected data has the **largest variance**. Each later PC is **orthogonal** to the earlier ones and captures the next-largest variance. Scores along PCs are **uncorrelated**, which does not mean independent.
- SVD of the centred data, X_c = U Σ Vᵀ: the **columns of V are the principal directions**, and the variance along component j is **σⱼ² / (n − 1)**.
- **Explained variance ratio** = λⱼ / Σλ. Pick k from the cumulative ratio (e.g. 95%).
- Relative reconstruction error with k components = **1 − cumulative explained variance ratio**.
- **Limitations:** the signal may sit in a *low-variance* direction, or the structure may be **curved (nonlinear)**.

### The three rules from Session 1 (they carry over to embeddings)
1. **Scale first**, unless the features share a unit (as pixels do). PCA maximises variance, which depends on units, so a large-unit feature would dominate (e.g. weight in kg, variance 100, vs height in m, variance 0.04: PC1 ≈ the weight axis).
2. **Fit inside a Pipeline.** The scaler and PCA learn only from the training folds.
3. **Choose k with evidence:** a variance target, a scree plot or cross-validation.

### Leakage
- **Train–test (preprocessing) leakage:** you fit a transformation (scaler, PCA, UMAP) on *all* data before splitting, so test-set information leaks into training and the score comes out **optimistic**.
- **Target leakage:** a feature that directly reveals the target, e.g. a "loan paid" flag when predicting default.
- Workflow: **split first → fit on train only → transform both train and test with the fitted object → predict on test.**

### sklearn syntax (S1)
```python
PCA(n_components=0.95)               # keep enough PCs for 95% variance
pca.explained_variance_ratio_        # per-component share
pca.n_components_                    # number actually kept
pca.inverse_transform(Z)             # back to the original space
make_pipeline(StandardScaler(), PCA(n_components=10), LogisticRegression())
GridSearchCV(pipe, {"pca__n_components": [2, 5, 10]}, cv=5)   # step name is lowercase class + "__"
pca.fit(X_train); pca.transform(X_test)                       # never refit on test
```

---

## 2. Why linear maps fail: the manifold idea

- **Manifold hypothesis:** high-dimensional data often lie near a smooth, low-dimensional surface M (dimension d) inside ℝᵖ.
- **Swiss roll:** a 2-D sheet rolled up in 3-D (d = 2, p = 3).
  `x(t, h) = (t cos t, h, t sin t)`, t ∈ [1.5π, 4.5π], h ∈ [0, 21].
  - Nearest neighbours are about **0.57** apart. Neighbouring layers are **2π ≈ 6.3** apart. The sheet is about **89** units long.
  - Straight-line distance and along-the-sheet distance **disagree**, so only **nearby** distances can be trusted.
- **Why PCA can't unroll it:** the tangent vectors are ∂x/∂t = (cos t − t sin t, 0, sin t + t cos t), with length ‖∂x/∂t‖ = √(1 + t²), and ∂x/∂h = (0, 1, 0). ∂x/∂t **rotates** through the (x, z) plane as t grows. A linear map Wᵀx applies **one fixed projection to every point**, so it is faithful only where its plane happens to align with the local tangent plane. No single W works everywhere unless M is flat.
- **Poll 1 (answer B):** PCA on the Swiss roll shows that **the roll still looks like a spiral**. It projects along the width, so you see the spiral side-on. PCA keeps **71.4%** variance.
  - Analogy from the lecture: slicing a spiral with a knife in any direction never gives a clean, separable cut, and an elephant's shape can't be drawn as one line.
- **What nonlinear methods do instead:** the n output positions yᵢ are **free parameters**, moved until the map's neighbourhoods match the data's. Two consequences:
  1. You need a **cost on neighbourhoods** (KL for t-SNE, cross-entropy for UMAP).
  2. A **new point has no automatic position** (t-SNE has no `transform`).

**Swiss roll results (trustworthiness, k = 10):** PCA **0.9754**, t-SNE **0.9996**, UMAP **0.9989**.
Both nonlinear maps open the roll, though they **cut the sheet into pieces** to do it while keeping the colour (local) order. PCA still scores well because the layers are far apart relative to point spacing. That is why you should **always look at the picture as well as the number**.

> **Notebook "Think" question:** PCA still scores 0.975. Why is trustworthiness lenient here? *Because it checks only the k = 10 nearest neighbours, and the point spacing (0.57) is tiny compared with the layer gap (6.3), so projecting along the width keeps most nearest neighbours. The colour shows what the number hides: neighbouring layers overlap and their colours mix, so the sheet is not unrolled.*

---

## 3. Measuring an embedding: Trustworthiness (Venna & Kaski, 2001)

**Question it asks:** are a point's neighbours in the map *really* its neighbours in the data?

```
T(k) = 1 − [2 / (n·k·(2n − 3k − 1))] · Σᵢ Σ_{j ∈ Uᵢ(k)} (r(i, j) − k)        (k < n/2)
```
- **Uᵢ(k), the intruders:** points in i's k nearest neighbours **in the map** but **not in the data**.
- **r(i, j):** rank of j by distance from i **in the original data** (1 = nearest).
- Penalty = r − k. An intruder just outside the neighbourhood (rank k+1) costs 1; a truly far one costs up to n − 1 − k.
- The range is 0 to 1. **1 = no false neighbours.** The normaliser makes the worst possible map score 0.

**Hand example** (n = 6, k = 2): X = 0,1,2,3,4,5 mapped to E = 0,1,4,3,2,5 (points 2 and 4 swapped). Normaliser = 2/(6·2·5) = 1/30.

| i | true nbrs | map nbrs | intruder | rank r | r−k |
|---|---|---|---|---|---|
| 0 | 1,2 | 1,4 | 4 | 4 | 2 |
| 1 | 0,2 | 0,4 | 4 | 4 | 2 |
| 2 | 1,3 | 3,5 | 5 | 5 | 3 |
| 3 | 2,4 | 2,4 | — | — | 0 |
| 4 | 3,5 | 1,3 | 1 | 4 | 2 |
| 5 | 3,4 | 2,3 | 2 | 3 | 1 |

Sum = 10, so **T = 1 − 10/30 = 0.667**. This matches `trustworthiness(X, E, n_neighbors=2)`.

**What it does NOT tell you:**
- It counts only **false neighbours**. Tearing true neighbours apart is measured by **continuity**, which sklearn doesn't provide.
- It says nothing about **sizes, gaps or the arrangement of clusters**.
- A high score can coexist with a visibly wrong map (PCA on the Swiss roll scores 0.975).
- Compare methods only at the **same k**, with k < n/2. sklearn's default is k = 5.

---

## 4. t-SNE (van der Maaten & Hinton, 2008)

t-SNE stands for **t-distributed Stochastic Neighbour Embedding**. The predecessor, **SNE**, used a Gaussian in the map as well. Switching the map kernel to a **Student-t** gives t-SNE, hence the "t".

### 4.1 Step 1: neighbour probabilities in the data (high-D)
```
p_{j|i} = exp(−‖xᵢ − xⱼ‖² / 2σᵢ²) / Σ_{k≠i} exp(−‖xᵢ − x_k‖² / 2σᵢ²),     p_{i|i} = 0
```
- Each row i is a probability distribution: "the chance i picks j as its neighbour."
- **σᵢ is different for every point.**

### 4.2 Perplexity
```
H(Pᵢ) = − Σⱼ p_{j|i} log₂ p_{j|i}          Perp(Pᵢ) = 2^{H(Pᵢ)}
```
- If a row spreads evenly over m points, H = log₂ m, so **Perp = m**. Perplexity is a **smooth count of effective neighbours**.
- Limits: σ → 0 gives Perp → 1 (all mass on the nearest point); σ → ∞ gives Perp → n − 1.
- **Bandwidth search:** you set one perplexity and a **binary search on σᵢ** per point hits it. **Dense regions get small σ; sparse regions get large σ.** This is how t-SNE copes with uneven density.
- **Default 30, useful range 5–50.** It must be < n (sklearn raises `ValueError` if perplexity ≥ n_samples).
- Low perplexity (≈5) trusts only tiny neighbourhoods, so real clusters **fragment**. A very high one (≈ n) smooths everything toward one blob.

**Worked bandwidth example**, 3 points at x = 0, 1, 3, target perplexity 1.5:

| Point | Distances | σ for Perp 1.5 | Why |
|---|---|---|---|
| 0 (x=0) | 1 and 3 | **1.4854** | far 2nd neighbour, so σ grows |
| 1 (x=1) | 1 and 2 | **0.9096** | already above target at σ=1, so σ shrinks |
| 2 (x=3) | 3 and 2 | **1.1743** | |

### 4.3 Step 2: symmetrise
```
pᵢⱼ = (p_{j|i} + p_{i|j}) / 2n,      pᵢⱼ = pⱼᵢ,   Σ pᵢⱼ = 1
```
Every point keeps at least **1/(2n)** of the total mass, so **outliers are not ignored**.

### 4.4 Step 3: map similarities (low-D) with the Student-t kernel
```
wᵢⱼ = 1 / (1 + ‖yᵢ − yⱼ‖²)       qᵢⱼ = wᵢⱼ / Σ_{k≠l} w_kl
```
This is a Student-t with 1 degree of freedom (a Cauchy kernel).

**The crowding problem.** Volume grows like rᵖ. The share of a ball's volume beyond R/2 is 1 − 2^{−p}: **99.9% when p = 10, only 75% in 2-D**. A 2-D map has far less room at moderate distances. A Gaussian in the map would squeeze moderately distant points into a thin ring, and clusters would **merge**.

**The heavy tail fixes it:** 1/(1+d²) decays like 1/d², much more slowly than a Gaussian.

| d | Gaussian e^{−d²/2} | Student-t 1/(1+d²) |
|---|---|---|
| 1 | 0.6065 | 0.5000 |
| 2 | 0.1353 | 0.2000 |
| 4 | 0.0003 | 0.0588 |
| 6 | 0.0000 | 0.0270 |

The same similarity 0.0588 sits at **distance 4 (Student-t)** but only **2.38 (Gaussian)**, so the Gaussian puts the pair **about 1.7× closer**. Moderately dissimilar points can sit far apart, which leaves **room between clusters**. The kernel also has no exponential, so it is cheaper to compute.

### 4.5 Step 4: cost and gradient
```
C = KL(P ‖ Q) = Σ_{i≠j} pᵢⱼ log(pᵢⱼ / qᵢⱼ)

∂C/∂yᵢ = 4 Σⱼ (pᵢⱼ − qᵢⱼ) · wᵢⱼ · (yᵢ − yⱼ)
```
**Derivation in 4 steps** (write dᵢⱼ = ‖yᵢ−yⱼ‖², wᵢⱼ = 1/(1+dᵢⱼ), Z = Σw, qᵢⱼ = wᵢⱼ/Z):
1. Expand using log q = log w − log Z: `C = Σ p log p − Σ pᵢⱼ log wᵢⱼ + log Z`. The first term is constant.
2. **Pull:** ∂/∂yᵢ of (−Σ p log w) = **4 Σⱼ pᵢⱼ wᵢⱼ (yᵢ − yⱼ)**. Use ∂d/∂yᵢ = 2(yᵢ−yⱼ); each pair appears twice.
3. **Push:** using ∂w/∂d = −w², ∂ log Z/∂yᵢ = **−4 Σⱼ qᵢⱼ wᵢⱼ (yᵢ − yⱼ)**.
4. Combine: **4 Σⱼ (pᵢⱼ − qᵢⱼ) wᵢⱼ (yᵢ − yⱼ)**.
   (Checked against finite differences on a random symmetric P for 7 points in 2-D: max error 1.6 × 10⁻¹⁰, while the largest gradient entry is 0.079.)

**Reading the gradient** (update yᵢ ← yᵢ − η ∂C/∂yᵢ):
- **p > q:** the pair is more similar in the data than in the map, so they are **pulled together**.
- **p < q:** they are closer in the map than the data justify, so they are **pushed apart**.
- **Far pairs:** w ≈ 1/d², so there is **almost no force**.
- The exact gradient costs **O(n²)** per step. sklearn uses **Barnes–Hut** (`method="barnes_hut"`, `angle=0.5`), which replaces distant groups with their centre of mass, giving about **O(n log n)**.

### 4.6 Optimisation details
- **Early exaggeration:** for the first **250 iterations**, sklearn multiplies every p by **α = 12**. Attraction dominates, so clusters form tightly and move as units through an empty map before repulsion matters. After that, α = 1.
- **Learning rate "auto"** = max(n / α / 4, 50), which is 50 for the 1,797 digits.
- About **1,000** gradient iterations in total.
- Default `init="pca"` removes most seed-to-seed variation. `random_state` makes a run repeatable, but **repeatable ≠ correct**.

### 4.7 Why t-SNE is random, and what the cost preserves
- **Non-convex cost**, so different starts land in different local minima.
- **Poll 2 (answer B): same clusters, but their arrangement can change.** Digits, perplexity 30, random init:

| Seed | KL | Trustworthiness |
|---|---|---|
| 0 | 0.749 | 0.9933 |
| 1 | 0.757 | 0.9922 |
| 2 | 0.751 | 0.9933 |

  Correlation of the 45 between-cluster (centroid) distances: **0.62 (0 vs 1), 0.88 (0 vs 2), 0.55 (1 vs 2)**. Local structure is stable; global layout is not.
- **KL is asymmetric:**
  - True neighbours placed far apart (p = 0.3, q = 0.01): 0.3·ln 30 ≈ **1.02**, which is **expensive**.
  - Unrelated points placed close (p = 0.001, q = 0.3): ≈ **−0.006**, which is **almost free**.
  - So the cost punishes *breaking* a neighbourhood and barely punishes *inventing* one. **Local structure is fitted; global structure is not.**
- **Why sizes mislead:** each σᵢ equalises the effective neighbour count, so **dense regions expand and sparse regions contract.**

### 4.8 Perplexity sweep on digits (PCA init)

| Perplexity | KL | Trustworthiness | Time (notebook run) | Look |
|---|---|---|---|---|
| 5 | 0.9436 | 0.9913 | 1.9 s | small fragments |
| 30 | 0.7539 | 0.9926 | 2.2 s | clean clusters |
| 100 | 0.5939 | 0.9905 | 2.6 s | smoother, rearranged |

Higher perplexity means more neighbours per point, so the run takes a bit longer.

⚠️ **Never compare KL across perplexities.** Each perplexity defines a *different* target P. Use trustworthiness (or another setting-independent score) instead. KL *falls* as perplexity rises, but that doesn't mean the map is better.

### 4.9 What to read and what not to read on a t-SNE plot

| In the plot | Safe? | Reason |
|---|---|---|
| Who is near whom inside a cluster | **Mostly yes** | Local neighbourhoods are what the cost fits |
| Which points form a cluster | **Usually**: confirm across settings | Perplexity 5 can split a real cluster; noise can look clumpy |
| Cluster size / area / density | **No** | σᵢ expands dense regions and contracts sparse ones |
| Gaps / distances between clusters | **No** | Not penalised by the cost; they change with the seed |
| KL across perplexities | **No** | Different P each time |
| Clumps in noise | **No** | Low perplexity creates fake structure |

(Wattenberg, Viégas & Johnson, 2016, "How to Use t-SNE Effectively", Distill.)

---

## 5. UMAP (McInnes, Healy & Melville, 2018)

UMAP stands for **Uniform Manifold Approximation and Projection**. It builds a **weighted kNN graph** in the data, builds a similar graph in the map, and moves map points until the two graphs agree. Weights are **fuzzy memberships in [0, 1]**, not probabilities summing to 1. In the lecture's framing, you compare the two graphs' **adjacency matrices**.

### 5.1 Building the data graph
1. **Neighbours:** find the k = `n_neighbors` (default **15**) nearest neighbours of each point, using an approximate search. Distances d_{i,1} ≤ … ≤ d_{i,k}.
2. **Local connectivity:** **ρᵢ = distance to the nearest neighbour.** Subtracting it guarantees each point has at least one neighbour with **weight 1**, so there are no isolated points even when high-D distances all look alike.
3. **Directed weights:**
   ```
   w_{j|i} = exp( −max(0, d(xᵢ, xⱼ) − ρᵢ) / σᵢ ),    σᵢ chosen so that Σⱼ w_{j|i} = log₂ k
   ```
   **log₂ k plays the role of perplexity**: it fixes the effective neighbour count, giving large σ in sparse regions and small σ in dense ones.
   *Example:* distances 1, 2, 4 with k = 3 give ρ = 1, target log₂3 = 1.585, σ = 1.3496, and **weights 1, 0.4767, 0.1083** (sum 1.585).
4. **Fuzzy union** (the probability that at least one of two independent edges exists):
   ```
   wᵢⱼ = w_{j|i} + w_{i|j} − w_{j|i}·w_{i|j}
   ```
   *Example:* 0.6 and 0.3 give 0.6 + 0.3 − 0.18 = **0.72**. Unlike t-SNE, there is **no division by 2n and no global normalisation**. An edge exists if *either* point lists the other.

### 5.2 Map similarity and `min_dist`
```
vᵢⱼ = 1 / (1 + a · r^{2b}),     r = ‖yᵢ − yⱼ‖
```
- With a = b = 1 this is exactly t-SNE's Student-t kernel.
- a and b are fitted by least squares to a target that is **1 up to `min_dist`** and then decays like exp(−(r − min_dist)/spread).

| min_dist (spread 1) | a | b |
|---|---|---|
| 0.0 | 1.9328 | 0.7905 |
| **0.1 (default)** | **1.5769** | **0.8951** |
| 0.5 | 0.5830 | 1.3342 |

- For the default (a = 1.5769, b = 0.8951), the fitted curve vs the target ψ(r):

| r | 0.1 | 0.5 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| fitted v | 0.975 | 0.687 | 0.388 | 0.155 | 0.081 |
| target ψ | 1 | 0.67 | 0.41 | 0.15 | 0.055 |

- A larger `min_dist` flattens the top of the curve, so points closer than min_dist feel nearly the same similarity and the optimiser stops pulling them tighter. The result is **looser, more spread-out clumps**. A smaller value gives **tight clumps**.

### 5.3 Loss and gradients
```
C = Σ_{i<j} [ wᵢⱼ log(wᵢⱼ / vᵢⱼ) + (1 − wᵢⱼ) log((1 − wᵢⱼ)/(1 − vᵢⱼ)) ]      (fuzzy-set cross-entropy)

Per pair (map-dependent part):  Cᵢⱼ = −wᵢⱼ log vᵢⱼ  −  (1 − wᵢⱼ) log(1 − vᵢⱼ)
                                       attractive          repulsive
```
- **Attractive:** `2ab·wᵢⱼ·(r²)^{b−1} / (1 + a(r²)^b) · (yᵢ − yⱼ)`. It scales with **wᵢⱼ**, so it acts **only on graph edges** (neighbours).
- **Repulsive:** `−2b(1 − wᵢⱼ) / (r²(1 + a(r²)^b)) · (yᵢ − yⱼ)`. It scales with **1 − wᵢⱼ** and grows like 1/r² as points collide, so implementations add a small ε to r².
- w = 1 means no repulsion; w = 0 means no attraction.
- (Check: pair with w = 0.7, yᵢ = (0.3, −0.2), yⱼ = (1.1, 0.6), default a, b. Sum of the two formulas = (−0.406072, −0.406072), and finite differences agree to 3 × 10⁻¹¹.)

### 5.4 Why UMAP can be fast
- Attraction needs only the **sparse kNN edges** (≈ n × k).
- Repulsion does **not** sum over all n² pairs. For each edge update it samples **5 random points** (`negative_sample_rate = 5`) and treats them as non-neighbours, which is almost always right in a sparse graph.
- Edges are sampled with frequency ∝ wᵢⱼ. The **learning rate falls from 1.0 to 0** over `n_epochs`: **500** for ≤ 10,000 points, **200** above that.
- **Init = spectral layout** of the fuzzy graph, which already has a good large-scale layout. Runs therefore agree more than random-init t-SNE, but the **seed still changes the layout**.

### 5.5 Hyperparameters
- **`n_neighbors` (k)** sets the **scale**. Small k keeps fine local detail and may **fragment** groups. Large k gives a **broader/global** view and can blur small clusters. (Lecture observation: as k grows, chunks move closer together.)
- **`min_dist`** sets the **packing**. Small gives tight clumps; large gives spread-out clumps. It changes the *look*, not who the neighbours are.
- On the digits, trustworthiness barely moves across the 3×3 grid:

| n_neighbors \ min_dist | 0.0 | 0.1 | 0.5 |
|---|---|---|---|
| 5 | 0.9894 | **0.9899** | 0.9847 |
| 15 | 0.9891 | 0.9882 | 0.9848 |
| 50 | 0.9855 | 0.9855 | **0.9797** |

  Small k and small min_dist score slightly higher, which fits a metric that checks only local neighbours. **The settings change how the map looks far more than which points are neighbours.**

### 5.6 Transforming new points
- **t-SNE cannot:** the positions Y *are* the parameters, so a new point has no position. `hasattr(TSNE(), "transform")` is `False`; there is only `fit_transform`.
- **UMAP can (approximately):**
  1. Find the new point's k nearest **training** points (stored index).
  2. Compute fuzzy weights with the same ρ/σ recipe.
  3. Start it at the **weighted average** of those neighbours' map positions.
  4. Run a short optimisation **for that point only**, with training positions fixed.
- Digits: `train_test_split(X, y, test_size=0.25, stratify=y, random_state=0)`, so UMAP is fit on 1,347 images and transforms 450. 5-NN test accuracy: **raw 0.9800, PCA(29) 0.9778, UMAP 2-D 0.9756**.
- ⚠️ The transform is approximate. **An outlier is still placed next to some training points**, so its position is not evidence that it belongs there.

---

## 6. t-SNE vs UMAP

| Property | t-SNE | UMAP |
|---|---|---|
| Neighbourhood size | `perplexity` (5–50, default 30) | `n_neighbors` (default 15) |
| Packing control | none | `min_dist` (default 0.1) |
| Data similarity | Gaussian, normalised probabilities (sum to 1) | exp(−(d−ρ)/σ) fuzzy weights in [0,1], fuzzy union |
| Map similarity | Student-t 1/(1+d²) | 1/(1+a·r^{2b}) |
| Cost | KL divergence | fuzzy cross-entropy |
| Repulsion | all pairs (Barnes–Hut approx.) | 5 negative samples per edge |
| Init | PCA (sklearn default) or random | spectral |
| New points | **no transform** | **transform (approximate)** |
| Pipeline step? | **No** | **Yes** |
| Speed, 4,000 pts × 50 feat | **3.7 s** (faster) | 6.2 s |
| Speed, 20,000 pts × 50 feat | 19.8 s | **13.2 s** (faster) |
| Seed changes layout | yes | yes |
| Preserves global structure reliably? | **No** | **No.** Don't claim either does. |

- **Speed caveat:** "UMAP is faster" is true at **large n**, not at a few thousand points. UMAP's **first call** also pays a one-off **numba compile** cost. Time both on your own data. (The notebook run at n = 4,000 gave t-SNE 3.9 s and UMAP 5.8 s.)
- PCA is the fastest of the three, since it is just a linear projection.
- **Choose by the job:** use t-SNE for a careful local picture of a fixed dataset. Use UMAP when you need to place **new points** or have **large data**.
- Newer alternatives mentioned in the lecture (not examinable): e.g. TriMap.

---

## 7. Reading plots honestly

### 7.1 Poll 3: apparent size follows density, not true spread
Simulated customer segments in 10 features: **A** = 600 customers, tight; **B** = 100, **4× the spread** (truly widest); **C** = 100, tight.

| Mean distance to centre | A (600, tight) | B (100, wide) | C (100, tight) |
|---|---|---|---|
| True (10-D) | 1.53 | **6.07** | 1.58 |
| t-SNE map | **11.17** | 3.28 | 3.25 |
| UMAP map | **1.59** | 0.47 | 0.45 |

**Answer A:** the big, tight segment looks widest, and the truly widest segment (B) looks no wider than C. Both methods **equalise neighbourhood size**, which expands dense groups and contracts sparse ones. **Report spread from the original data.**
(60% of the class picked B in the live poll. This is the classic trap.)

### 7.2 Structure from nothing
1,000 Gaussian-noise points in 50-D contain no clusters. At **perplexity 2** the map shows **clumps and gaps**; at 30 and 100 it is a smooth cloud. **Never believe a pattern seen at one setting.**

### 7.3 What a cluster *can* tell you (lecture example)
On a loan-default dataset, a map coloured by outcome can show **which records group together**. For example, a 30–40 age group might cluster with mostly repaid loans and a 40–60 group with more defaults. That is a **who-is-near-whom** reading. You cannot read **how many points** a cluster holds (its density), the **gaps** between clusters, or anything from **tiny clumps** of a few points, which are treated as noise.

### 7.4 Three habits that protect you from misreading any embedding
1. **Vary the settings:** perplexity 5, 30, 100, or n_neighbors 5, 15, 50.
2. **Vary the seed:** do the clusters survive a new random start?
3. **Check against the data:** trustworthiness, class labels, and statistics computed in the original space.
A pattern that survives all three is worth reporting; one that doesn't is an artefact.

### 7.5 Case study: customer / product segmentation workflow
1. **Build features:** RFM or learned embedding vectors.
2. **Cluster** in the **scaled or PCA space**, where distances mean something (Sessions 8–9).
3. **Map and colour:** t-SNE or UMAP, coloured by segment.
4. **Report** sizes and gaps **from the data**, never from the picture.

> **"The map communicates; the original space measures."**

---

## 8. Embeddings as model input

5-fold stratified CV (shuffle, seed 0), 5-NN on digits:

| Input | CV accuracy |
|---|---|
| Raw 64 pixels | **0.9855** |
| PCA, 29 components (in Pipeline) | 0.9839 |
| UMAP, 10 components, **inside the Pipeline** | **0.9800** (honest) |
| UMAP, 10 components, **fitted on all rows** | 0.9894 (**leaky**) |

- The leaky score is the **highest and the least honest**, because the map has seen the validation rows.
- **t-SNE cannot be a Pipeline step at all** (no `transform`).
- Here the embedding **did not beat raw pixels**. Keep an embedding as a feature **only if CV shows it helps**.
- Fitting UMAP on the validation rows only is a *different* leak, and also wrong.

```python
pipe = make_pipeline(
    umap.UMAP(n_components=10, random_state=0),
    KNeighborsClassifier(n_neighbors=5))
scores = cross_val_score(pipe, X, y, cv=5)     # UMAP is refit on each training fold
T = trustworthiness(X, E, n_neighbors=10)      # scores any embedding E of X
```

---

## 9. Code cheat sheet (sklearn 1.9.1, umap-learn 0.5.12)

```python
from sklearn.manifold import TSNE, trustworthiness
import umap

# t-SNE
tsne = TSNE(n_components=2, perplexity=30, init="pca", random_state=0)
E = tsne.fit_transform(X)              # ONLY fit_transform: no .transform()
tsne.kl_divergence_                    # final KL
# TSNE(perplexity=50).fit_transform(X[:30])  -> ValueError (perplexity must be < n_samples)

# UMAP
um = umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=2, random_state=0)
E = um.fit_transform(X)
um = umap.UMAP().fit(X_train)
E_train, E_test = um.embedding_, um.transform(X_test)    # place new points
umap.UMAP(n_components=10)            # 10-D output (NOT n_neighbors=10)
# random_state makes UMAP reproducible but forces a single core (n_jobs warning)

# Quality
trustworthiness(X, E, n_neighbors=10)  # 0–1, 1 = no false neighbours

# Data used in class
make_swiss_roll(n_samples=1500, noise=0.05, random_state=0)
load_digits()                                # 1,797 images × 64 pixels, 10 classes
make_blobs(n_samples=[600,100,100], n_features=10, cluster_std=[0.5,2.0,0.5], ...)
```

Notebook helper functions (worth knowing):
```python
def centroid_distances(E, labels):            # used for the seed-correlation test
    C = np.array([E[labels == c].mean(axis=0) for c in np.unique(labels)])
    d = np.linalg.norm(C[:, None] - C[None], axis=2)
    return d[np.triu_indices(len(C), 1)]      # 45 pairwise distances for 10 digits
# np.corrcoef(centroid_distances(E_a, y), centroid_distances(E_b, y))[0, 1]

def mean_dist_to_centroid(E, labels):         # "spread" of each segment
    return [np.linalg.norm(E[labels==c] - E[labels==c].mean(0), axis=1).mean()
            for c in np.unique(labels)]

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=0)
Xc, yc = make_blobs(n_samples=[600, 100, 100], n_features=10, centers=None,
                    cluster_std=[0.5, 2.0, 0.5], center_box=(-12, 12), random_state=3)
Xn = np.random.RandomState(0).normal(size=(1000, 50))    # pure-noise example
Xb, _ = make_blobs(n_samples=4000, n_features=50, centers=10, random_state=0)  # timing
```

Notebook steps: **(1)** Swiss roll: PCA vs t-SNE vs UMAP plus trustworthiness. **(2)** t-SNE perplexities 5/30/100 and seeds 0/1/2. **(3)** UMAP 3×3 grid, transform of new points, timing. **(4)** Customer sizes, noise, UMAP in a CV Pipeline.

"Try it yourself" ideas: perplexity 2 and 200; run PCA(30) before t-SNE (faster? different trustworthiness?); UMAP in 3-D; Swiss roll with noise 0.5.

---

## 10. Worked example by hand: t-SNE on three points (x = 0, 1, 3)

Squared distances: (0,1) = 1, (0,2) = 9, (1,2) = 4.

**Step 1: p_{j|i} with σ = 1** (numerators e^{−d²/2}, each row normalised):

| Row | Numerators | p_{j\|i} |
|---|---|---|
| 0 | e^{−0.5}=0.6065, e^{−4.5}=0.0111 | 0.9820, 0.0180 |
| 1 | 0.6065, e^{−2}=0.1353 | 0.8176, 0.1824 |
| 2 | 0.0111, 0.1353 | 0.0759, 0.9241 |

**Step 2: perplexity.** Row 1: H = −(0.8176 log₂0.8176 + 0.1824 log₂0.1824) = 0.686 bits, so Perp = 2^0.686 = **1.61**. Rows 0, 1, 2 give 1.094, 1.608, 1.308.

**Step 3: bandwidth for target 1.5.** σ = 1.4854, 0.9096, 1.1743 (see §4.2).

**Step 4: symmetrise** (σ = 1, n = 3, so divide by 6):
p₀₁ = (0.9820+0.8176)/6 = **0.2999**, p₀₂ = (0.0180+0.0759)/6 = **0.0156**, p₁₂ = (0.1824+0.9241)/6 = **0.1844**. Check: 2 × (sum) = 1 ✓.

**Step 5: map at y = (0, 1, 2).** w₀₁ = w₁₂ = 0.5, w₀₂ = 0.2. Z = 2(0.5+0.5+0.2) = 2.4.
q₀₁ = q₁₂ = 0.5/2.4 = **0.2083**, q₀₂ = 0.2/2.4 = **0.0833**.

**Step 6: cost.** KL = **0.1213**.

**Step 7: gradient for point 0.**
(0.2999−0.2083)(0.5)(0−1) = −0.0458; (0.0156−0.0833)(0.2)(0−2) = +0.0271. Sum −0.0187, × 4 = **−0.0749**.
Full ∇C = **(−0.0749, 0.2310, −0.1561)**. The entries **sum to 0** (equal and opposite pair forces).

| Point | Gradient | Move | Why |
|---|---|---|---|
| 0 | −0.0749 | right, toward 1 | p₀₁ 0.2999 > q₀₁ 0.2083, so attraction |
| 1 | +0.2310 | left, toward 0 | same pair, other side |
| 2 | −0.1561 | right, away from 1 | p₁₂ 0.1844 < q₁₂ 0.2083, so repulsion |

---

## 11. Key numbers to memorise

| Fact | Value |
|---|---|
| Swiss roll PCA variance kept | 71.4% |
| Swiss roll trustworthiness PCA / t-SNE / UMAP | 0.9754 / 0.9996 / 0.9989 |
| t-SNE default perplexity, range | 30, 5–50 |
| UMAP defaults | n_neighbors 15, min_dist 0.1 (a = 1.5769, b = 0.8951), 5 negative samples, spectral init |
| Early exaggeration | α = 12 for 250 iterations |
| UMAP epochs | 500 (n ≤ 10k), 200 (n > 10k) |
| Crowding: volume beyond R/2 | 99.9% (p = 10) vs 75% (2-D) |
| Student-t vs Gaussian at similarity 0.0588 | d = 4 vs d = 2.38 |
| Seed correlations (digits) | 0.62, 0.88, 0.55 |
| Perplexity 5/30/100 KL; T | 0.94/0.75/0.59; 0.991/0.993/0.991 |
| UMAP grid trustworthiness | 0.980–0.990 |
| 5-NN test acc (raw / PCA29 / UMAP 2-D) | 0.9800 / 0.9778 / 0.9756 |
| 5-fold CV (raw / PCA29 / UMAP10 pipe / leaky) | 0.9855 / 0.9839 / 0.9800 / 0.9894 |
| Timings 4k pts (t-SNE/UMAP) | 3.7 s / 6.2 s |
| Timings 20k pts (t-SNE/UMAP) | 19.8 s / 13.2 s |
| Trustworthiness hand example | 0.667 |
| Fuzzy union 0.6 & 0.3 | 0.72 |

---

## 12. Polls and quiz (with answers)

| # | Question | Answer | Why |
|---|---|---|---|
| Poll 1 | PCA squeezes the Swiss roll to 2-D. What shows? | **B: still a spiral** | One linear projection can't follow a rotating tangent plane |
| Poll 2 | t-SNE twice, different seeds? | **B: same clusters, different arrangement** | Non-convex cost, random start |
| Poll 3 | Which segment looks widest on t-SNE? | **A: the 600-customer tight one** | Equalised neighbour counts expand dense regions |
| Quiz Q1 | Perplexity 5 splits one real cluster into pieces. Fix? | **A: raise perplexity** | Wider neighbourhood rejoins fragments. Lowering makes it worse; colour map is cosmetic; fewer iterations leaves it less converged. |
| Quiz Q2 | One UMAP cluster looks 2× as wide. Conclude? | **C: nothing reliable, check the original space** | Size reflects density/settings, not spread or point count; gaps are not meaningful |
| Quiz Q3 | How should a 2-D map feed a CV'd classifier? | **C: UMAP inside a Pipeline** | A: t-SNE has no transform and leaks. B leaks (0.9894 vs 0.9800). D uses only validation rows. |

---

## 13. Practice questions: answers with one-line reasons

**The 7-day plan from the practice document:** D1 S1 theory and reread PCA notes · D2 S1 syntax and run the S1 notebook · D3 S1 logic and redo the five-point PCA example · D4 S2 theory and read the Distill article · D5 S2 syntax and run Step 3 of the S2 notebook · D6 S2 logic and redo the three-point t-SNE example (§10) · D7 redo the misses, then explain 8 random answers aloud.
**How to use a set:** answer without notes, mark your confidence (guess / fairly sure / certain), and for every miss *and every lucky guess* write one sentence on why the right option is right.

*(These are my worked answers. The official key is a separate document, so cross-check if you get it.)*

### Session 1: Theory
| Q | Ans | Reason |
|---|---|---|
| T1 | B | PC1 = direction of maximum projected variance |
| T2 | D | Variance depends on units, so large-unit features dominate |
| T3 | A | Orthogonal directions with uncorrelated scores (not independent) |
| T4 | C | Columns of V are the directions; variance = σⱼ²/(n−1) |
| T5 | B | λⱼ / Σλ |
| T6 | A | Fitted on training folds only, no validation info |
| T7 | D | Relative error left = 1 − cumulative EVR |
| T8 | C | Signal in a low-variance direction, or curved structure |

### Session 1: Syntax
| Q | Ans | Reason |
|---|---|---|
| S1 | C | `PCA(n_components=0.95)` |
| S2 | A | `explained_variance_ratio_` |
| S3 | D | Scaler → PCA → model, all as instances |
| S4 | B | `pca__n_components` (double underscore, lowercase step name) |
| S5 | A | `inverse_transform` |
| S6 | C | Number of components kept |
| S7 | B | Scaler saw the validation rows, so the score is optimistic |
| S8 | D | `fit(X_train)` then `transform(X_test)` |

### Session 1: Logic
| Q | Ans | Working |
|---|---|---|
| L1 | D (4) | Cumulative 0.50, 0.70, 0.80, **0.88** ≥ 0.85 |
| L2 | B (20%) | 1 − (0.5+0.2+0.1) = 0.20 |
| L3 | C (80%) | 8 / (8+1.5+0.5) = 0.8 |
| L4 | A | Weight variance 100 ≫ 0.04 |
| L5 | D (10) | σ²/(n−1) = 100/10 |
| L6 | C | Validation rows never touch the scaler |
| L7 | A (66.7%) | Eigenvalues of [[3,1],[1,3]] are 4 and 2, so 4/6 |
| L8 | B | 0.9143 (raw) vs 0.9099 (29 PCs): almost the same accuracy with < half the features |

### Session 2: Theory
| Q | Ans | Reason |
|---|---|---|
| T1 | A | Same projection everywhere, but the tangent plane changes |
| T2 | C | Effective number of neighbours |
| T3 | D | Heavy tail relieves crowding |
| T4 | B | Local neighbourhoods similar, arrangement differs |
| T5 | C | Neighbours inside a cluster |
| T6 | A | Nearest-neighbour distance, so that neighbour gets weight 1 |
| T7 | D | How tightly points pack |
| T8 | B | t-SNE's parameters are the positions; UMAP places new points via neighbours |

### Session 2: Syntax
| Q | Ans | Reason |
|---|---|---|
| S1 | B | `TSNE(perplexity=30, init="pca", random_state=0).fit_transform(X)` |
| S2 | D | `fit(X_train)` then `transform(X_test)` |
| S3 | A | 0–1, near 1 = few false neighbours |
| S4 | C | `make_pipeline(umap.UMAP(n_components=10), KNeighborsClassifier())` |
| S5 | B | `kl_divergence_` |
| S6 | D | `random_state=0` |
| S7 | A | `ValueError`: perplexity must be < n_samples |
| S8 | C | `n_components=10` |

### Session 2: Logic
| Q | Ans | Working |
|---|---|---|
| L1 | C (16) | Uniform over m points gives Perp = m |
| L2 | A (0.48) | exp(−(2−1)/1.35) = e^{−0.741} ≈ 0.477 |
| L3 | D (0.70) | 0.5 + 0.4 − 0.2 |
| L4 | B | No false neighbours among the 5 nearest (says nothing about distances/sizes) |
| L5 | C | Compute spread in the original space |
| L6 | D | Dense regions expand under equal neighbour counts |
| L7 | A | Leaky estimate is optimistic |
| L8 | B | Either method for the slide; UMAP in a Pipeline (or PCA) for the model, only if CV shows it helps |

---

## 14. ⚠️ Lecture-transcript misstatements to avoid (trust the slides/derivations)

The live lecture audio contained a few loose statements. In an exam, use the versions on the right:

| Said in lecture (roughly) | Correct version |
|---|---|
| "Perplexity is randomness / brings randomness" | Perplexity = **effective neighbourhood size** (2^entropy). Randomness comes from the **random init / seed** and non-convex optimisation. |
| "KL divergence is maximum at perplexity 30" | KL **decreases** as perplexity rises (0.94 → 0.75 → 0.59), and it **can't be compared across perplexities** anyway. |
| "The more neighbours, the better the UMAP map" | Neither is better: small k gives local detail/fragmenting, large k gives a broad view/blurring. Trustworthiness is actually slightly *higher* at small k. |
| "In t-SNE we don't have to transform new points; in UMAP we do" | t-SNE **cannot** place new points at all (no `transform`); it must be refit. UMAP **can** transform new points. |
| "Poll 3: more tight points = better representation" | The real lesson: **apparent size ≠ true spread**. The tight 600-group *looks* widest; the truly widest group looks small. |
| "Sizes depend on n_neighbors, gaps on min_dist" | Both sizes and gaps depend on density *and* settings. Neither should be read from the map. |
| Revision summary: "UMAP is better at maintaining the global structure" | The slides say **don't claim either method preserves global structure reliably**. UMAP's spectral init helps runs agree more, but gaps and sizes still shouldn't be read. |
| Revision summary: "UMAP showed superior clustering on digits" | On digits, the two looked comparable in local quality (t-SNE 0.993 vs UMAP 0.980–0.990 trustworthiness). UMAP's real advantages are `transform` and speed at **large n**. |
| Revision summary: "UMAP is faster" (unconditionally) | Only at large n. t-SNE was faster at 4,000 points. |
| "Trustworthiness close to 1 means gaps are represented well" | It counts **only false neighbours**. It says nothing about gaps or sizes. |

---

## 15. Glossary (from the flashcards)

- **Dimensionality reduction:** fewer features, keeping as much variance/information as possible.
- **Feature selection:** choosing a subset of the original features.
- **PCA:** linear DR that projects onto directions of maximum variance.
- **Principal component:** a new orthogonal axis capturing the next-largest variance.
- **Explained variance:** share of total variance captured, assessed cumulatively.
- **Residual plot:** prediction − actual; a pattern means missed signal.
- **Feature scaling:** puts features on a common range so large-valued ones don't dominate PCs.
- **Train–test leakage:** test information entering training because transforms were fit before splitting.
- **Target leakage:** a feature that directly reveals the target.
- **Pipeline:** chained preprocessing + model, fitted only on training data.
- **Nonlinear relationship:** one that can't be represented by a linear combination, which PCA misses.
- **Swiss roll:** 3-D spiral dataset showing that linear projections mix nonlinear structure.
- **t-SNE:** matches neighbour-probability distributions between high-D and low-D.
- **UMAP:** builds a kNN graph and matches it in low-D.
- **Perplexity:** t-SNE effective neighbourhood size (5–50, default 30).
- **Gaussian distribution:** t-SNE's high-D kernel.
- **Student-t distribution:** t-SNE's heavy-tailed low-D kernel (the "t").
- **Entropy:** measure of randomness/spread of a distribution; perplexity = 2^H.
- **KL divergence:** the t-SNE loss between P and Q.
- **Trustworthiness:** neighbour-preservation score; closer to 1 is better.
- **kNN:** k closest points; used to build UMAP graphs and for classification.
- **n_neighbors:** UMAP neighbourhood scale (small = fine detail, large = global).
- **min_dist:** UMAP packing tightness (small = tight clumps).
- **Random seed:** controls the starting layout; different seeds give different arrangements.
- **Adjacency matrix:** graph edge-weight matrix; UMAP compares high-D and low-D graphs.
- **Cross-validation:** train/test across folds and average the scores.

---

## Appendix A: MLE Coding Interview Guide (condensed)

*A separate resource shared in this folder (from-scratch NumPy/PyTorch implementations). It is not part of Session 2's assessed content, but useful for interviews and ML1 revision.*

**Interviewers evaluate:** math rigour (deriving gradients), vectorisation (no nested loops, broadcasting), numerical stability (log-sum-exp, stable sigmoid, ε), and DL building blocks (`nn.Module`, init traps, tensor shapes).

### A.1 Linear regression
- ŷ = Xw + b. Loss L = (1/2N)‖Xw + b − y‖². **∂L/∂w = (1/N) Xᵀ(ŷ − y)**, **∂L/∂b = (1/N) Σ(ŷ − y)**.
- **Normal equation:** w̃ = (X̃ᵀX̃)⁻¹X̃ᵀy, with X̃ = [X, 1].
- Traps: collinearity or D > N makes X̃ᵀX̃ singular, so use `np.linalg.pinv` (min-norm via SVD). GD needs feature scaling; the normal equation doesn't. Cost: NE O(D³ + ND²) vs GD O(epochs·ND). Prefer GD for D > 10⁴.

### A.2 Logistic regression
- ŷ = σ(Xw + b). BCE loss = −(1/N) Σ[y log ŷ + (1−y) log(1−ŷ)].
- Using σ' = σ(1−σ) gives **∂L/∂z = ŷ − y**, so the gradients have the same form as linear regression.
- **Stable sigmoid:** 1/(1+e^{−z}) if z ≥ 0, else e^z/(1+e^z). **Clip** ŷ to [1e−15, 1−1e−15] before the log.

### A.3 K-Means
- Minimise Σₖ Σ_{x∈Cₖ} ‖x − μₖ‖².
- Init: `np.random.choice(N, K, replace=False)`. Assign: argmin distance. Update: mean of assigned points. Stop when the max centroid shift < tol.
- Vectorised distances: `np.linalg.norm(X[:, None, :] - C[None, :, :], axis=2)`. Update: `np.array([X[labels==k].mean(0) for k in range(K)])` (keep the old centroid if a cluster is empty).

### A.4 KNN
- Lazy learner (fit just stores the data). Prediction: majority vote (classification) or mean (regression) of the k nearest.
- Use **`np.argpartition`, O(N)**, not `argsort`, O(N log N).

### A.5 Two-layer MLP backprop (ReLU → sigmoid, BCE)
- Forward: Z₁ = XW₁ + b₁, A₁ = ReLU(Z₁), Z₂ = A₁W₂ + b₂, Ŷ = σ(Z₂).
- Backward: δ₂ = (Ŷ − Y)/N, dW₂ = A₁ᵀδ₂, db₂ = Σδ₂; δ₁ = (δ₂W₂ᵀ) ⊙ 1[Z₁ > 0], dW₁ = Xᵀδ₁, db₁ = Σδ₁.
- Shapes: X (N,D) → Z₁ (N,H) → Z₂ (N,1); dW₂ (H,1); dW₁ (D,H).
- **Zero init fails to break symmetry**: every hidden neuron gets the same output and gradient, so they stay identical. Use **He init** N(0, √(2/D_in)) for ReLU and Xavier for the sigmoid layer. Solves XOR.

### A.6 LayerNorm
- μ, σ² over the **last (feature) dimension D**. x̂ = (x − μ)/√(σ² + ε), y = γ ⊙ x̂ + β, with γ = 1 and β = 0 at init. Use biased variance (divide by D).

| | BatchNorm | LayerNorm |
|---|---|---|
| Normalises across | batch dim, per feature | feature dim, per sample |
| Depends on other samples | yes | no |
| Inference | needs running mean/var | identical to training |
| Transformers/NLP | poor | standard |

### A.7 Multi-head self-attention
- Q = XW_Q, K = XW_K, V = XW_V. Reshape (B,T,D) → (B,H,T,d_k) with d_k = D/H.
- **Attention = softmax(QKᵀ/√d_k + M)·V**, then concatenate heads and apply W_O.
- **Why √d_k:** the dot product's variance is d_k. Without scaling, softmax saturates and gradients vanish.
- Causal mask: `torch.tril(ones(T,T))` plus `masked_fill(~mask, -inf)`. Efficient projection: one `nn.Linear(D, 3D)` then `.chunk(3, -1)`.
- Cost O(T²D), or O(TD) per step at inference with a KV cache.

### A.8 LoRA
- h = W₀x + (α/r)·BAx. W₀ is frozen; A ∈ ℝ^{r×d_in}, B ∈ ℝ^{d_out×r}, r ≪ d.
- **Init trap:** A is random (Kaiming); **B = 0**, so ΔW = 0 at step 0 and the model starts identical to the base.
- **Merge for deployment:** W = W₀ + (α/r)BA gives zero extra latency/FLOPs. It trains < 1% of the parameters.

### A.9 BPE tokenizer
- Split words into characters plus `</w>`, count adjacent pairs, merge the most frequent, repeat K times.
- Example: on the corpus "low lower newest widest…", merges build l+o → lo, lo+w → low, then e+s+t → est. So "lowest" tokenises to `low` + `est` + `</w>`.
- At inference, **apply merges in the exact learned order**. `</w>` distinguishes word-final subwords. Unseen words fall back to characters (no `<UNK>`).

### A.10 Complexity cheat sheet
| Algorithm | Train | Inference | Space |
|---|---|---|---|
| Linear reg (GD) | O(iters·ND) | O(D) | O(D) |
| Linear reg (NE) | O(D³ + ND²) | O(D) | O(D²) |
| Logistic reg | O(iters·ND) | O(D) | O(D) |
| K-Means | O(iters·NKD) | O(KD) | O(ND + KD) |
| KNN | O(1) | O(ND + N) | O(ND) |
| MHA | O(T²D) | O(T²D) / O(TD) with KV cache | O(BTD + BHT²) |
| LayerNorm | O(ND) | O(ND) | O(D) |
| LoRA | O(r(d_in + d_out)) | O(1) extra after merge | O(r(d_in + d_out)) |

**Whiteboard traps:** pinv for collinearity · clip logs and use a stable sigmoid · broadcast, don't loop · argpartition over argsort · He init · LayerNorm over D, not batch · scale by 1/√d_k · LoRA B = 0 · keep BPE merge order.

---

## References
- Alpaydin & Kaynak (1998). Optical Recognition of Handwritten Digits. UCI ML Repository (the test-set copy ships with scikit-learn).
- Géron (2022). *Hands-On ML with Scikit-Learn, Keras & TensorFlow*, 3rd ed., Ch. 8 (manifold learning).
- McInnes, Healy & Melville (2018). UMAP. arXiv:1802.03426.
- Pedregosa et al. (2011). Scikit-learn. JMLR 12, 2825–2830.
- umap-learn docs, "How UMAP works". https://umap-learn.readthedocs.io
- van der Maaten (2014). Accelerating t-SNE using tree-based algorithms (Barnes–Hut). JMLR 15, 3221–3245.
- van der Maaten & Hinton (2008). Visualizing data using t-SNE. JMLR 9, 2579–2605.
- Venna & Kaski (2001). Neighborhood preservation in nonlinear projection methods. ICANN 2001, 485–491.
- Wattenberg, Viégas & Johnson (2016). How to use t-SNE effectively. Distill. https://distill.pub/2016/misread-tsne/

## What's next
- **Session 3: SVMs I** (maximum-margin classifiers). Read ISLP Ch. 9 (9.1–9.2) and Géron Ch. 5.
- Assignment 1 is released in Session 3 (due Session 8). **Quiz 1 (Sessions 1–4) is at the start of Session 5.**
- Pre-reading for this session: Géron Ch. 8 (manifold learning). Extra: Distill "How to Use t-SNE Effectively" and the UMAP docs "How UMAP works".
