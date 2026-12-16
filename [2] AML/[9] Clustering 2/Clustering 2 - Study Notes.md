# Session 9 · Clustering II: Density-Based Methods & Evaluating Clusters (5 Dec)
**AML (ML II) · Module 4: Clustering · Cases: California delivery hotspots (20,640 block groups) + Session 8 customers (5,852)**

> Sources: class transcript, slides (`AML_Session9_Density_Clustering_and_Evaluation.pptx`), `AML_Session9_Derivations.pdf`, practice questions + answer key, `revision.txt`, `flashcards.csv`. (The notebook in this folder is a copy of the Session 8 notebook, covered in Session 8 notes.)
> ⚠️ = something the transcript gets **wrong**; see [§7](#7--watch-out-mistakes-in-the-transcript).

**Learning goals:** DBSCAN & its parameters · HDBSCAN for varying density · silhouette, Davies-Bouldin, Calinski-Harabasz · stability with ARI · choosing a method.

---

## 0 · Why density-based?
- K-means **must** assign every point to a hub. California, K=10 hubs → ~54% of block groups are >25 km from their hub (deserts get a hub too).
- Density methods **don't need K**: they discover the number of clusters, find **any shape**, and label sparse points as **noise (−1)**.
- Real use: geo-hotspots (e.g. ride-hailing groups drivers by area, then finds the nearest one in your cluster).

---

## 1 · DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
*Ester, Kriegel, Sander & Xu (1996)*

### Two parameters
| Param | Meaning |
|---|---|
| **eps (ε)** | radius of the circle around a point |
| **min_samples (m)** | how many points the circle must hold, **the point itself counts**; boundary counts (≤) |

### Three point types
| Type | Rule |
|---|---|
| **Core** | ≥ min_samples points (incl. itself) within ε |
| **Border** | not core, but inside some **core** point's circle |
| **Noise** | neither → label **−1** |

**Cluster** = core points that touch (within ε, chain through cores) + their border points.
- A border point is **reached but reaches nothing**: it never extends a cluster.
- A border point near two clusters goes to whichever reaches it first → **row order can change border labels** (core points and noise never change).
- **Noise ≠ bad data**: it's just not dense enough (e.g. a student standing alone, far from the crowd).

### Algorithm
1. Find Nε(p) for every point. 2. Mark core if |Nε(p)| ≥ m. 3. Take next unlabelled core point → new cluster, queue its neighbours. 4. Pop q: label it; if q is core, add its neighbours. 5. Queue empty → step 3. Unlabelled points = noise.
- Cost: naive O(n²); with k-d tree / **ball tree** index ≈ O(n log n).

### ⭐ Worked example: 12 points, ε = 1.1, m = 3
A(1,1) B(2,1) C(1,2) D(2,2) E(3,2) F(6,1) G(7,1) H(8,1) I(4,5) J(9,5) K(5,3) L(1,6)

| Point | A | B | C | D | E | F | G | H | I | J | K | L |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| In circle | 3 | 3 | 3 | 4 | 2 | 2 | 3 | 2 | 1 | 1 | 1 | 1 |

- **Core:** A B C D G · **Border:** E (in D's circle), F H (in G's) · **Noise:** I J K L → **2 clusters**: {A–E}, {F G H}.
- Output: `labels: [0 0 0 0 0 1 1 1 -1 -1 -1 -1]`

| ε | m | Core | Border | Noise | Clusters |
|---|---|---|---|---|---|
| 1.1 | 3 | ABCDG | EFH | IJKL | 2 |
| 1.5 | 3 | ABCDEG | FH | IJKL | 2 |
| 2.0 | 3 | A–H | – | IJKL | 2 |
| **2.3** | 3 | A–H, K | I | JL | **1** (chaining: K is 2.24 from E, F, I → becomes core, bridges groups) |
| 1.1 | **4** | D | BCE | AFGHIJKL | 1 (A is noise: only touches border points) |

### Effect of parameters
| Change | Effect |
|---|---|
| ↑ eps | more core points, **less noise**, clusters can **merge** (chaining) |
| ↓ eps | more noise, more/smaller clusters |
| ↑ min_samples | fewer core points, **more noise** |
| ↓ min_samples | easier to be core, bigger clusters |

**Chaining:** DBSCAN has no limit on cluster size/shape → dense neighbourhoods link in a chain. California ε=5 km: largest cluster 8,530 block groups, ~215 km wide (LA + Inland Empire); ε=10 km: 10,451, ~306 km (swallows San Diego).

### Choosing eps: the k-distance plot
- **k-distance** = distance to the k-th nearest point (itself first), k = min_samples.
- **p is core ⟺ k-distance(p) ≤ ε** → sort k-distances; flat part = cluster points, steep rise = sparse/noise.
- Take eps **at/just below the knee** (Kneedle: biggest gap below the diagonal). 12 points: knee at K = 2.236.
- **The knee is a guide, not the answer**: moves with m, with outliers (drop top 1%: 10.05 → 3.86 km), knows nothing about the goal. California knee = 10.05 km but a hub serves **5 km** → let the business radius decide, then check.

```python
db = DBSCAN(eps=1.1, min_samples=3).fit(pts)
db.labels_                     # -1 = noise
db.core_sample_indices_        # core points (in cluster but not here = border)
```

### Geographic data: haversine
- Earth distance = great-circle arc (shorter arc), not a straight line.
- **Haversine:** a = sin²(Δφ/2) + cos φ₁ cos φ₂ sin²(Δλ/2); d = 2R·arcsin(√a), R = 6371.0088 km. (LA→SF = 559.17 km.)
- **Raw degrees distort:** 1° latitude = 111.2 km everywhere, 1° longitude = 111.2·cos(lat) km (93 km at 33°N) → a circle becomes an ellipse.
- sklearn `metric="haversine"` needs **[lat, lon] in radians**; **eps_rad = eps_km / 6371.0088**.
- Forget `np.radians` → distances 57.3× too big, no error raised, 99.3% noise.
- Small-angle approx: d ≈ R·√(Δφ² + (Δλ·cos φ_mean)²) (use each pair's mean latitude).

```python
X = np.radians(geo[["latitude", "longitude"]])
DBSCAN(eps=5/6371.0088, min_samples=10, metric="haversine", algorithm="ball_tree").fit_predict(X)
```
| eps | Clusters | Noise | Largest |
|---|---|---|---|
| 2 km | 97 | 25.1% | 6,634 |
| 5 km | 86 | 9.1% | 8,530 |
| 10 km | 40 | 3.9% | 10,451 |

---

## 2 · Why one eps fails: varying density
- Airport cabs (very dense) vs city centre (medium) vs countryside (sparse). Small eps → sparse area = noise. Large eps → dense areas merge.
- Toy: two dense groups + one sparse group → over 39 eps values, DBSCAN **never** finds all three. HDBSCAN does (ARI 1.0).
- 1-D math: mean m-distance ≈ (m−1)/(2ρ). The eps that suits a sparse group is ρ_dense/ρ_sparse times too big for a dense one.
- Village example: towns with 20 m spacing (gap 120 m), village with 200 m spacing → towns need eps < 120, village needs eps ≥ 200 → impossible.

> **Rule:** similar density everywhere → DBSCAN. Density varies → **HDBSCAN**.

---

## 3 · HDBSCAN (Hierarchical DBSCAN)
Runs DBSCAN at **every** eps at once and keeps the clusters that are **stable** (persist longest). No eps to pick.

### Steps
1. **Core distance** core(a) = distance to its min_samples-th nearest point (itself = 1st) = k-distance.
2. **Mutual reachability:** **d_mreach(a,b) = max{core(a), core(b), d(a,b)}** → pushes sparse points away; dense points keep true distances. Stray points can't bridge clusters.
3. Build a **minimum spanning tree** (MST) on mutual reachability (Prim's; Kruskal = add smallest edges that don't form a cycle).
4. MST edges sorted = **single-linkage hierarchy**. A cut at height ε = DBSCAN* (DBSCAN without border points).
5. **Condense** the tree with `min_cluster_size` (splits smaller than it = points "falling out").
6. **Select stable clusters**: stability S(C) = Σ (λ_p − λ_birth), λ = 1/distance. Keep parent only if S(parent) ≥ sum of children (EOM).
7. Label clusters; rest = **noise (−1)**.

**Worked pair (m=3):** core(F)=2.0, core(G)=1.0, d(F,G)=1.0 → d_mreach = max(2,1,1) = **2.0** (F sits in a thin spot).
**Stability example (slide):** parent 138 < children 154 + 150 → keep the children.

### Eight points on a line (7, 13, 20, 21, 31, 32, 34, 36; m = mcs = 3)
- Core distances: 13, 7, 7, 8, 3, 2, 2, 4. MST heights: 2, 3, 4, 7, 8, 10, 13.
- Clusters A = {13,20,21}, B = {31,32,34,36}; point 7 = noise. Probabilities (0, 1,1,1, 1,1,1, 0.75).

### Parameters
| Param | Effect |
|---|---|
| **min_cluster_size** | smallest group worth a name. Bigger → fewer, bigger clusters (California 30/100/300 → 61/23/6 clusters) |
| **min_samples** | sets core distance (density). **Default = min_cluster_size**. Bigger → more noise |
| **cluster_selection_method** | `"eom"` (excess of mass, **default**) = big persistent clusters; `"leaf"` = smallest stable pieces → more clusters & more noise |

- `probabilities_` = **one number per point**: strength of membership in its own cluster (0–1); noise = 0. Not a per-cluster probability like GMM.

```python
lab = HDBSCAN(min_cluster_size=300, metric="haversine").fit_predict(X)   # no eps
```
| mcs | Clusters | Noise | Largest |
|---|---|---|---|
| 30 | 61 | 17.1% | 6,667 |
| 100 | 23 | 32.8% | 6,427 |
| 300 | 6 | 22.9% | 8,465 |

---

## 4 · Evaluating clusters (no labels → internal scores)

| Score | Formula / idea | Better |
|---|---|---|
| **Silhouette** | s = (b − a)/max(a,b); a = mean dist to own cluster (**cohesion**), b = mean dist to nearest other cluster (**separation**). Range −1…1 | **higher** |
| **Davies-Bouldin** | for each cluster, worst partner R_ij = (S_i + S_j)/M_ij (spreads / centre distance); average | **lower** (0 best) |
| **Calinski-Harabasz** | [B/(K−1)] / [W/(n−K)]: between-cluster SS / within-cluster SS | **higher** |
| **ARI** | agreement of two labelings, chance-corrected. 1 = identical, ~0 = chance, can be negative | **higher** |

- Silhouette ≈ 1 well placed, ≈ 0 on border, **negative = closer to another cluster (probably wrong cluster)**.
- **All three internal scores reward compact, round, separated clusters** → on two moons they all prefer the wrong K-means split (sil 0.488 vs truth 0.327); DBSCAN gets the truth (ARI 1.0) with worse scores.
- CH has no penalty for K; high CH doesn't prove structure.

### Worked numbers
- **DB:** C₁={0,2,4}, C₂={10,11,15}, C₃={24,26,28,30}; S = (4/3, 2, 2); M₁₂=10, M₁₃=25, M₂₃=15 → R = .333, .133, .267 → DB = (0.333+0.333+0.267)/3 = **0.311**.
- **CH** (same data): B = 1110, W = 42 → CH = (1110/2)/(42/7) = **92.5**.
- **ARI:** Index = Σ C(nᵢⱼ,2); E = [Σ C(aᵢ,2)·Σ C(bⱼ,2)] / C(n,2); Max = ½[ΣC(aᵢ,2) + ΣC(bⱼ,2)]; **ARI = (Index − E)/(Max − E)**. 3×3 table example → 0.555 (plain Rand index 0.809 looks inflated).

### ⚠️ Noise fools the scores
- Scoring only non-noise points **rewards throwing points away**. HDBSCAN on customers, mcs 100 → 300: noise 28.4% → 77.0%, silhouette (non-noise) 0.344 → 0.533, silhouette (all) 0.160 → 0.028.
- Deleting K-means' worst 77% of points gives even better scores → no new idea needed.
- **Always report the noise share next to every score.**

### Stability (ARI on subsamples)
- Draw 20 random 80% subsamples → fit each → for every pair, ARI on shared rows (noise = its own label) → mean of 190 values.
- Cluster numbers are just names; ARI compares **which points are together**.
- K-means stability: >0.9 up to K=5, 0.78 at K=8. Ward K=5: only 0.506.
- **Stability 1.0 can be trivial:** HDBSCAN mcs=300 finds **no cluster** on every 80% subsample → "all noise" vs "all noise" = ARI 1.0. Empty answer. Report number of clusters + noise share too.

### Customer scorecard
| Method | Clusters | Noise | Sil (all) | Sil (non-noise) | DB ↓ | CH ↑ | Stability |
|---|---|---|---|---|---|---|---|
| K-means K=5 | 5 | 0% | **0.341** | 0.341 | 0.955 | **4,757** | 0.920 |
| GMM K=5 | 5 | 0% | 0.266 | 0.266 | 1.202 | 2,879 | 0.900 |
| Ward K=5 | 5 | 0% | 0.293 | 0.293 | 1.038 | 3,848 | 0.506 |
| HDBSCAN 100 | 2 | 28.4% | 0.160 | 0.344 | 0.905 | 2,994 | 0.952 |
| HDBSCAN 300 | 2 | **77.0%** | 0.028 | **0.533** | **0.704** | 2,159 | 1.000 (empty) |

> **No row wins alone.** For every result: print noise share → read segment profiles → check stability → ask what the business can act on.

```python
keep = lab >= 0
print("noise %.1f%%" % (100 * (~keep).mean()))        # print this first
silhouette_score(Z[keep], lab[keep]); davies_bouldin_score(Z[keep], lab[keep])
calinski_harabasz_score(Z[keep], lab[keep])
adjusted_rand_score(lab_a[ia], lab_b[ib])               # on shared rows
```

---

## 5 · Choosing a method (a method = a set of assumptions)

| Method | Shapes | Noise label | Varying density | Needs K | Soft labels | Large n | Explain |
|---|---|---|---|---|---|---|---|
| **K-means** | round (best) | no | no | yes | no | fast | centres |
| **GMM** | ellipses | no | partly | yes | **yes** (responsibilities) | good | means, spreads |
| **Hierarchical** | Ward = compact; single = chains | no | no | cut tree | no | slow (O(n²) memory) | the tree |
| **DBSCAN** | any | **yes** | no | no (eps) | no | good | radius, count |
| **HDBSCAN** | any | **yes** | **yes** | no (size) | partly (strength) | ok | harder |

**Quick guide:**
- Round, similar-size groups, K known, huge n → **K-means** (Ward on 10M rows ≈ 400 TB of distances).
- Ellipses or soft membership → **GMM** (choose K with BIC).
- Any shape, one density, noise → **DBSCAN** (two crescents + faulty readings: ARI 1.00 vs K-means 0.23).
- Varying density / no good eps → **HDBSCAN**.
- Always check sizes, noise share, stability.

---

## 6 · Recap in five lines
1. DBSCAN: core, border or noise. Choose eps from the k-distance plot **and** the business radius.
2. One eps chains dense areas: at 5 km, 8,530 block groups form one cluster ~215 km wide.
3. HDBSCAN runs DBSCAN at every eps and keeps stable clusters. You set `min_cluster_size`. −1 = noise.
4. Scores disagree. Report the noise share. Non-noise scores reward throwing points away.
5. A method is a set of assumptions: match them to your data and question.

### Formula sheet
| Topic | Formula |
|---|---|
| Core point | \|Nε(p)\| ≥ m ⟺ k-distance(p) ≤ ε |
| Mutual reachability | max{core(a), core(b), d(a,b)} |
| HDBSCAN stability | S(C) = Σ(λ_p − λ_birth), λ = 1/dist |
| Silhouette | (b − a)/max(a,b) |
| Davies-Bouldin | (1/K) Σᵢ maxⱼ (Sᵢ+Sⱼ)/Mᵢⱼ |
| Calinski-Harabasz | [B/(K−1)] / [W/(n−K)] |
| ARI | (Index − E)/(Max − E) |
| Haversine | a = sin²(Δφ/2)+cosφ₁cosφ₂sin²(Δλ/2); d = 2R arcsin√a |

### Practice-question numericals (answers)
- Noise share from 8-point distance table, ε=1.5 → **37.5%** (3/8; border points P5, P7 are not noise)
- d_mreach(4, 9) with core(4)=3, core(9)=6, d=5 → **6**
- Silhouette with a=3.2, b=min(2.0, 5.5)=2.0 → **−0.375**
- DB of two clusters, S=0.75, 1.15, M=2.5 → **0.76**
- ARI from table → **0.45** (Rand 0.73 is the trap)
- GPS small-angle distance → **5.14 km**

### Exam format (said in class)
Coding questions won't require memorised syntax: expect **choose-the-correct-syntax / fill the missing parameter** MCQs.

---

## 7 · ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Log-likelihood tells how similar a point is to its own cluster vs the nearest one" | That's the **silhouette**. Log-likelihood = how well the GMM's parameters explain the data. |
| "BIC keeps increasing until the elbow" | BIC **decreases** with K, then flattens; pick the elbow. |
| "Core points are the points within ε of P" | A **core point** is a point whose own ε-circle holds ≥ min_samples points (incl. itself). |
| "Noise = any point farther than ε" | Noise = not core **and** not within ε of any core point. |
| "Ball tree because the Earth is a ball" | Ball tree is a **spatial index** for fast neighbour search; haversine is what handles the sphere. |
| "Increasing min_samples gives more, denser clusters" | It gives fewer core points and **more noise**; cluster count can go either way (often down). |
| "ARI near 0 means noise in samples" | ARI ≈ 0 = agreement **no better than chance**. |
| "HDBSCAN 300 stability 1.0 → almost identical clusters" | It found **no clusters** on subsamples: stability of an empty answer. |
| "Lowest DB for HDBSCAN 300 means best clustering" | Computed on only 23% of customers; non-noise scores reward discarding points. |
| "Negative silhouette = cohesion increasing / unstable" | Negative = point is closer (on average) to **another** cluster than its own. |
