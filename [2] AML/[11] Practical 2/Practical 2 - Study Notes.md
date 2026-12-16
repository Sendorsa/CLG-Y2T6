# Session 11 · Practical 2: Customer Segmentation and Fraud Screening (12 Dec)
**AML (ML II) · Hands-on Lab 2 "Segments and Screens" · uses Sessions 8–10 · practice, not graded**

> Sources: class transcript, `AML_Session11_Lab2.ipynb`, `revision.txt`, `flashcards.csv`.
> In class only **Case A** was finished; **Case B** was left as homework (outputs not in the saved notebook, so no Case B numbers below).
> ⚠️ = something the transcript gets **wrong**; see [§4](#4--watch-out-mistakes-in-the-transcript).

**Two teams, one morning:**
| Case | Team | Question | Tool |
|---|---|---|---|
| **A** | Marketing at *Giftware* (UK online gift shop) | "Who are our customers, which group gets which email?" | **segments** (clustering) |
| **B** | Fraud Ops at a card company | "We can check **200 payments a day**. Which 200?" | **fraud screen** (anomaly detection) |
Both end with a **recommendation a non-technical manager can act on Monday**.

Lab format: 28 TODO cells → replace `None` → `check("tN")` (green/red) → `hint("tN")` for bigger hints → reference answer loads if you fail → `progress()` scoreboard. Assignment 2 asks the same questions on new data, where **you** write the functions.

---

## 1 · Case A: Giftware customer segments

### A1 · Data
Real data: first year (1 Dec 2009 – 30 Nov 2010) of UCI **Online Retail II**, guest checkouts / cancellations / postage removed.
Columns: `customer_id`, `day` (0 = 1 Dec 2009 … 364), `amount` (£, whole order), `units`, `lines` (distinct products).
**One row = one order** → 18,192 orders, **4,239 customers** (≈4.3 orders each). No target → **unsupervised**.

```python
n_customers = orders["customer_id"].nunique()
n_orders = len(orders)
```

### A2 · Build RFM (one row per customer)
| Feature | Meaning | Code |
|---|---|---|
| **Recency** | days since **last** order (small = recent) | `today - by_customer["day"].max()` |
| **Frequency** | number of orders | `by_customer.size()` |
| **Monetary** | total spend | `by_customer["amount"].sum()` |

```python
today = orders["day"].max() + 1          # 365, the day after the last order
by_customer = orders.groupby("customer_id")
rfm = pd.DataFrame({"recency": today - by_customer["day"].max(),
                    "frequency": by_customer.size(),
                    "monetary": by_customer["amount"].sum()})
```
Medians: recency 48, frequency 2, monetary £687; max spend £321,330 → all **right-skewed**.

**Trap: K-means on the raw table** (4 clusters): sizes [4113, 3, 13, 110] → biggest holds **97%**, yet silhouette **0.885** "looks excellent". Monetary (in pounds) dominates the distances; a high silhouette ≠ useful segments.

### A3 · Log + standardise
```python
logged = np.log1p(rfm.to_numpy(float))        # log(1+x), safe at 0, squashes the tail
Z = StandardScaler().fit_transform(logged)    # mean 0, sd 1 per column
```
Correlations (scaled): R–F −0.48, R–M −0.43, **F–M +0.81** (more orders → more spend).

### A3 · K-means: how many segments?
Business rule: **3 ≤ k ≤ 8** (2 too blunt, >8 too many campaigns).
```python
sil = {k: silhouette_score(Z, KMeans(k, n_init=10, random_state=0).fit(Z).labels_) for k in range(3, 9)}
k_best = max(sil, key=sil.get)        # key=sil.get → compares VALUES, returns the KEY
km = KMeans(k_best, n_init=10, random_state=0).fit(Z); lab_km = km.labels_
```
Silhouette: 3: 0.320, **4: 0.341**, 5: 0.330, 6: 0.309, 7: 0.301, 8: 0.296 → **k = 4**, sizes [1145, 757, 1434, 903].
- 0.34 = *some* structure, not islands; customers are a **continuum**.
- **Stability**: refit on 20 random 80% samples, compare with ARI (1 = identical, 0 = random). Pass a **function** that builds a fresh model: `stability(lambda: KMeans(k_best, n_init=10, random_state=0), Z)` → **0.961**.

### A4 · GMM: who is on the border?
Soft assignment: each customer gets a probability per segment (rows sum to 1).
```python
bic = {k: GaussianMixture(k, **GMM_ARGS).fit(Z).bic(Z) for k in range(2, 9)}   # lower = better
gmm = GaussianMixture(k_best, **GMM_ARGS).fit(Z)
lab_gmm = gmm.predict(Z)               # hard label
proba = gmm.predict_proba(Z)           # soft labels
n_border = int((proba.max(axis=1) < 0.7).sum())   # best probability < 0.7
```
- BIC keeps falling to k = 7 (24,428) then rises at 8; we still use k = 4 to compare with K-means.
- **783 customers (18%) borderline**; ARI(K-means, GMM) = **0.443** (different segmentations); GMM silhouette 0.185.

### A5 · HDBSCAN: who fits no group?
```python
hdb = HDBSCAN(min_cluster_size=40, min_samples=10).fit(Z)
lab_hdb = hdb.labels_                  # noise = -1
noise_share = (lab_hdb == -1).mean()
mask = lab_hdb >= 0
sil_hdb = silhouette_score(Z[mask], lab_hdb[mask])   # drop noise from BOTH X and labels
```
- 5 clusters, **793 noise (19%)**, silhouette (non-noise) 0.115.
- **Silhouette trap:** scoring only non-noise rows flatters the method → **always report the noise share next to it**.
- Who is the noise? Median recency 13 d, frequency 7, spend £3,008, and they hold **63% of all revenue** → mostly the **biggest spenders** (sparse "whales"), not random. Noise ≠ unimportant.

### A6 · UMAP map + decision
```python
E = umap.UMAP(n_neighbors=30, min_dist=0.1, random_state=0).fit_transform(Z)
```
UMAP is for **looking**, not clustering; distances between islands on a UMAP map aren't trustworthy. Labels come from the clustering, UMAP only places points.

| Method | Segments | Silhouette | Stability | Noise |
|---|---|---|---|---|
| **K-means** | 4 | **0.341** | **0.961** | 0 |
| GMM | 4 | 0.185 | 0.842 | 0 |
| HDBSCAN | 5 | 0.115 | 0.940 | 0.187 |
→ Class chose **K-means** (highest silhouette + stability, no one left out). No single right answer; defend it with the table.

### A7 · Profile and name (use **medians**: whales distort means)
```python
tmp = rfm.assign(segment=labels_final); g = tmp.groupby("segment")
profile = g.agg(customers=("monetary", "size"), recency=("recency", "median"),
                frequency=("frequency", "median"), monetary=("monetary", "median"))
profile["revenue_share"] = g["monetary"].sum() / tmp["monetary"].sum()   # SUM, not median
```
Naming rules (top to bottom, first match wins):
| # | Rule | Name |
|---|---|---|
| 1 | R ≤ 60 and F ≥ 6 and M ≥ 2000 | Champions |
| 2 | R > 90 and F ≤ 2 | Lost one-timers |
| 3 | R > 90 | Slipping regulars |
| 4 | F ≤ 3 | Recent newcomers |
| 5 | else | Steady regulars |

| Segment | Customers | Recency | Freq | Spend | Revenue share |
|---|---|---|---|---|---|
| **Champions** | 757 | 10 | 9 | £3,413 | **65%** |
| Steady regulars | 1,145 | 63 | 4 | £1,295 | 23% |
| Recent newcomers | 903 | 14 | 2 | £509 | 7% |
| Lost one-timers | 1,434 | 170.5 | 1 | £258 | 5% |
→ 18% of customers bring 65% of revenue.

### A8 · Recommendation (dictionary)
`headline` (one sentence **with a number**), `actions` (one per segment name: what + why), `caveat` (one honest uncertainty). Only this table/card goes to marketing; the analysis above means nothing to them.

---

## 2 · Case B: fraud screen (homework)

### B1 · Data and budget
Real ULB/Kaggle **Credit Card Fraud** (Sept 2013): 20,000 payments, `V1–V28` anonymised (PCA-scrambled), `Amount`, `Class` (1 = fraud). **100 frauds (0.5%)** kept (real data 0.17%).
- **Never train on `Class`**; it's only used afterwards to *grade* detectors.
- `Amount` → `np.log1p` (skewed). "Always not fraud" → 99.5% accuracy, 0 frauds caught.

```python
Zc = StandardScaler().fit_transform(X)        # distance-based detectors need this
fraud_rate = y.mean()                          # 0.005
budget = int(0.01 * len(y))                    # 200 alerts/day
baseline_precision = fraud_rate                # random picking

def precision_at_k(score, y, k):
    top = np.argsort(score)[-k:]               # argsort is LOW→HIGH, take the last k
    return y[top].mean()
def recall_at_k(score, y, k):
    top = np.argsort(score)[-k:]
    return y[top].sum() / y.sum()
```

### B2 · Robust z (per column), then squeeze 29 → 1
```python
def robust_z(M):
    M = np.asarray(M, float)
    med = np.median(M, axis=0)
    mad = np.median(np.abs(M - med), axis=0)
    return (M - med) / (1.4826 * mad)
R = np.abs(robust_z(X.to_numpy(float)))
rz_amount = R[:, -1]; rz_max = R.max(axis=1); rz_mean = R.mean(axis=1); rz_median = R.median(axis=1)
```
Compare the four squeezes by precision@200; keep the best combined one as `rz_score`.

### B3 · Three row-wise detectors (all on `Zc`, **higher = odder**: flip sklearn's signs)
```python
lof_score = -LocalOutlierFactor(n_neighbors=20).fit(Zc).negative_outlier_factor_
if_score  = -IsolationForest(n_estimators=200, random_state=0).fit(Zc).score_samples(Zc)
oc_score  = -OneClassSVM(nu=0.01, gamma="scale").fit(Zc).score_samples(Zc)
```

### B4 · One fair table
Same data, same scaling, **same budget**, same metric → precision@200, recall@200, lift = precision / baseline.

### B5 · Why LOF (k = 20) is near random: **masking**
For each fraud, look at its 30 nearest neighbours: `y[idx[:, 1:]].mean()` (column 0 is the point itself). Most neighbours are **other frauds** → frauds form a small crowded group → LOF compares a fraud with equally crowded fraud neighbours → LOF ≈ 1. **A group of anomalies hides itself.** Fix: k **larger than the biggest anomaly group**, but choosing k after seeing labels = tuning.

### B6 · The fair fight
1. **Randomness:** run Isolation Forest with seeds 0–4, report mean ± std (a 2-point gap may be noise).
2. **Settings:** tune on **half A** of the labelled payments, report on **half B** once (Session 5 rule: rows you report on must not choose your settings).
   - LOF k ∈ {20, 50, 100, 200}; OCSVM ν ∈ {0.01, 0.05, 0.1} × γ multiplier {0.3, 1.0}; robust z squeeze ∈ {max, mean, median}; IF nothing important to tune.
   - Budget inside each half = 100.

### B7 · Recommendation for the head of Fraud Ops
`headline` (with a number), `detector`, `why` (with a number from the tables), `caveat`: **an alert means unusual, not guilty**; a detector can lose because of its **settings**.

### ⭐ Bonus · PyOD
One interface for 40+ detectors: `IForest(n_estimators=200, random_state=0).fit(Zc).decision_scores_`; **higher already = more unusual** (no sign flip). Compare rankings with `spearmanr`.

---

## 3 · Quick recap
- RFM → `log1p` → `StandardScaler` before any distance-based clustering.
- Choose k with silhouette **inside business limits**, then check **stability** (ARI over 80% resamples).
- GMM gives soft labels → borderline = max prob < 0.7. BIC: lower is better.
- HDBSCAN: report silhouette **and** noise share; inspect who the noise is.
- Profile with **medians**, revenue share with **sums**, give segments names.
- Fraud: score → rank → top-budget; precision@k / recall@k; never train on the label you grade with; tune on half A, report half B; watch LOF masking.

**Admin (class):** Assignment 2 due **21 Dec, 11:59 pm** (no extension); Assignment 1 resubmission by 14 Dec. Kaggle course competition (groups of 3–4, **20%** of grade) over winter break (25 Dec – 3 Jan). Assignment 3 (individual) before the break. End-term may use a TODO/check-style notebook.

---

## 4 · ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Recency is left-skewed" | RFM columns are **right-skewed** (long tail of big values); that's why log1p helps. |
| "97% in one cluster means the clustering is done precisely" | The opposite: raw K-means is **useless** (Monetary dominates); the 0.885 silhouette is misleading. |
| "Use curly brackets because groupby is a function" | Function calls use **parentheses** `groupby("customer_id")`; columns use square brackets. |
| "Fit alone is not persistent, fit_transform is" | `fit` learns mean/sd; `fit_transform` also **returns** the scaled data. Nothing to do with persistence. |
| "K-nearest neighbour / k-nearest clustering" | It's **K-means**. |
| "More clusters → BIC lower → complexity reduces" | BIC **penalises** complexity; it fell here because fit improved faster than the penalty, and it rises again at k = 8. |
| "783 customers… 80% borderline" | **18%** (783 / 4,239). |
| "HDBSCAN… 90% noise" / "score 0.15" | **19%** noise; non-noise silhouette **0.115**. |
| "min_samples is the same parameter as in GMM" | `min_samples` is an HDBSCAN/DBSCAN density parameter; GMM has no such setting. |
| "ARI 0.443 → clusters more unrelated than similar" | ARI is chance-corrected; 0.443 = moderate agreement, clearly different but not unrelated. |
| "UMAP plots the clusters" | UMAP only **places** points in 2-D; colours come from the clustering labels. |
| "GMM and HDBSCAN look mostly similar" | Not shown by the numbers: HDBSCAN leaves 19% as noise, GMM assigns everyone. |
