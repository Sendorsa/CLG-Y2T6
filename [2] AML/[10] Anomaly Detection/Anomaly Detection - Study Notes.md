# Session 10 · Anomaly Detection (7 Dec)
**AML (ML II) · Module 5 · Case: which 100 of 10,000 used-car listings should an analyst read today? (synthetic data)**

> Sources: class transcript, slides (`AML_Session10_Anomaly_Detection.pptx`), `AML_Session10_Derivations.pdf`, practice questions + answer key, `AML_Session10_Live_Python.ipynb`, `revision.txt`, `flashcards.csv`.
> ⚠️ = something the transcript gets **wrong**; see [§9](#9--watch-out-mistakes-in-the-transcript).

**The setup:** 10,000 listings/day, 150 (1.5%) suspicious, analysts read **100** (the *alert budget*). A random 100 finds only 1.5.
Four planted kinds: **bait price** (45, price 35–55% of fair), **odometer rollback** (40, km 4–12% of real), **price typo** (35, ×10 or ÷10), **km typo** (30, extra digit).

---

## 1 · What is an anomaly?

### Three words, three jobs (slides)
| Word | Meaning | You fit on | Example |
|---|---|---|---|
| **Outlier** | value far from the rest of your data | all data, no labels | listing at 960,800 km |
| **Anomaly** | breaks the normal pattern **and matters to the business** | mostly unlabelled data | 7-year-old car with 5,900 km |
| **Novelty** | new case unlike anything in your **clean** history | history you trust is clean | a new trick next month |

*Class framing:* outlier = far away but **feasible / explainable** (sale-day traffic spike); anomaly = deviation from regular behaviour, often **impossible / unexplained** (gender = "xyz", 100 °C in Bangalore); novelty = no past data at all (shop starts selling groceries). Anomalies can be in **categorical** columns too. **Missingness** (empty field) ≠ anomaly; a duplicate submission is an anomaly.

### Three types
| Type | Definition | Example |
|---|---|---|
| **Point** | one value extreme on its own | km typo; 100 °C reading |
| **Contextual** | ordinary overall, odd **for its context** | low km is normal, but not for a 7-year-old car; cold-storage sensor at room temp during cleaning |
| **Collective** | each case ordinary, the **group** is odd | burst of logins from a far region |

- **Loud** anomalies: extreme in one column (km typo, price ×10). **Quiet**: ordinary in every column, odd only in combination (bait, rollback, price ÷10).

### Why a plain classifier fails
1. **Rare (class imbalance):** "always genuine" model = **98.5% accuracy, 0 recall**.
2. **Few labels:** you only know what analysts opened and recognised.
3. **New tricks / concept drift:** next month's trick isn't in last month's labels (e.g. prices rise with tax → old rules go wrong).

### Treating outliers
1. **Remove** (only if few). 2. **Cap / clip** to the fences (fine when the exact value doesn't matter, e.g. Titanic siblings). 3. **Transform** (log) when the value matters (e.g. expenses): keeps relative order, reduces skew.

---

## 2 · Statistical baselines (one column at a time)

### z-score
**z = (x − mean)/sd**, flag |z| > 3. Assumes a **bell curve** (centred on mean). Flags 0.27% of normal data.

**⚠️ Masking:** outliers inflate the mean and sd, hiding themselves.
- Ten prices 4.0, 4.2, 4.1, 3.9, 4.3, 4.1, 4.0, 4.2, **41, 40** → mean 11.38, sd 14.56 → z(41) = **2.03** → missed.
- **Largest possible |z| = √(n−1)** (population sd). n = 10 → max 3.00 → **with ≤10 points |z| > 3 can never fire**. (Sample sd: (n−1)/√n.)
- Smallest n for |z| > 3.5: √(n−1) > 3.5 → **n = 14**.
- Masking depends on the **share** of outliers, not their distance (20% at one value → z = 2 always).

### Robust z (median + MAD)
**robust z = (x − median)/(1.4826 × MAD)**, MAD = median |x − median|. Flag |robust z| > 3.5.
- Why 1.4826: for normal data MAD = 0.6745σ → σ = MAD/0.6745 = 1.4826·MAD.
- Toy: median 4.15, MAD 0.15 → robust z(41) = (41 − 4.15)/(1.4826 × 0.15) = **165.7**.
- **Breakdown point:** mean & sd 0% (one bad value ruins them), IQR 25%, **median & MAD 50%**.
- If >50% of values are identical, MAD = 0 → undefined.

### IQR fences (box plot)
**IQR = Q3 − Q1**; fences **Q1 − 1.5·IQR** and **Q3 + 1.5·IQR**. Better for **skewed** data (centred on median).
- For normal data fences sit at **±2.698σ** → flag **0.70%**.
- Toy: Q1 4.025, Q3 4.275, IQR 0.25 → upper fence 4.65 → both flagged.
- Box plot parts: median line, Q1/Q3 box, whiskers to fences, dots = outliers (candlestick charts are inspired by box plots).

| Rule | Cut-off | Normal data flagged | Breakdown |
|---|---|---|---|
| \|z\| > 3 | 3σ | 0.27% | 0% |
| 1.5 IQR fences | 2.698σ | 0.70% | 25% |
| \|robust z\| > 3.5 | 3.5σ | 0.047% | 50% |

**Skewed columns:** robust ≠ right. On raw price (skew 4.44) robust z flags 608 vs z 220. **Fix: take logs** (log price skew 0.019).

### Score → rank → top k
Rules flag far more than 100 (IQR on price: 711). So give each listing its **biggest |score| over columns**, rank, take the top 100.

| Baseline | P@100 raw | P@100 logs |
|---|---|---|
| z-score | 0.26 | 0.52 |
| robust z | 0.22 | 0.51 |
| IQR | 0.23 | 0.51 |
Baselines catch **loud** kinds, find **0–3 of 45 bait**. A bait price is ordinary for *some* car.

---

## 3 · Context features (turn quiet → loud)
- **km per year** = km / age (rollbacks far left, km typos far right).
- **price share** = price / new (list) price (bait sits below the trend for its age).
- Median share by age: 1y 0.845, 3y 0.58, 5y 0.406, 8y 0.237, 12y 0.114 (depreciation).
- Use **age, log km/year, log price share**, each **standardised** → matrix `X` for the detectors.

---

## 4 · Local Outlier Factor (LOF)
**Idea:** is this point's neighbourhood emptier than its neighbours' neighbourhoods?
**LOF = mean density of neighbours / density at the point.** ≈ 1 = as crowded as neighbours; **≫ 1 = outlier**; < 1 = denser than neighbours. No upper limit.

### Definitions
| Term | Formula |
|---|---|
| k-distance(p) | distance to k-th nearest **other** point |
| reach-dist(p, o) | **max(k-distance(o), d(p, o))** (smooths density) |
| lrd(p) | 1 / mean reach-dist from p to its k neighbours |
| LOF(p) | mean lrd(neighbours) / lrd(p) |

### ⭐ By hand: A–H at 4, 5, 6, 7, 12, 20, 25, 30, k = 2
| Point | A | B | C | D | **E** | F | **G** | H |
|---|---|---|---|---|---|---|---|---|
| k-dist | 2 | 1 | 1 | 2 | 6 | 8 | 5 | 10 |
| lrd | .667 | .667 | .667 | .667 | .182 | .154 | .111 | .133 |
| LOF | 1.0 | 1.0 | 1.0 | 1.0 | **3.667** | 0.952 | **1.292** | 0.994 |
- E: reach to C = max(1, 6) = 6, to D = max(2, 5) = 5 → lrd = 2/11 = 0.182 → LOF = 0.667/0.182 = **3.667**.
- G: reach to F = max(8, 5) = 8, to H = max(10, 5) = 10 → lrd = 2/18 = 0.111 → LOF = 0.1436/0.111 = **1.292**.
- Both are 5 from a neighbour, but **E is next to a tight group** (spacing 1), G next to a sparse one. LOF is **local**: compares with neighbours' own spacing.
- LOF is scale-free but standardise columns first. Depends on k (k = 3: E drops to 2.357).

### Choosing k (no labels)
- k = 20 (sklearn default): P@100 0.62, 38 genuine in top 100. **k = 75: P@100 1.00**.
- **Label-free rule:** raise k until neighbouring k values share ≥90 of the top 100. k=75 vs 100 share 91 → pick 75.

```python
s_lof = -LocalOutlierFactor(n_neighbors=75).fit(X).negative_outlier_factor_  # minus: bigger = more anomalous
```

---

## 5 · Isolation Forest
**Idea:** anomalies are few and different → random cuts isolate them quickly.
- Pick a random column, cut uniformly between min and max, keep your point's side, repeat. **Path length** h(x) = number of cuts. Short path = suspicious.
- 1-D toy 1..7, 20: point 20 needs **1.37** cuts on average, point 4 needs 4.48.
- **c(n) = 2(ln(n−1) + 0.5772) − 2(n−1)/n** (average path for n points). c(256) = 10.245.
- **Score s = 2^(−E[h]/c(n))**: s ≈ 1 short path (odd), **0.5 typical**, < 0.5 crowded. (Point 20 → 0.75.)
- sklearn `score_samples` returns **−s** → flip the sign. 0.5 is a reference, not an alarm level.
- Each tree uses `max_samples` = 256 by default (speed choice): P@100 0.46 at 256 → 0.78 at 1,024 → 0.89 at all 10,000. More trees don't help. Results vary with seed (0.38–0.50).
- **Cuts use one column at a time** → misses bait (combination anomaly). On raw columns P@100 falls to **0.07** (77 of top 100 are rare Luxury cars). **Features decide.**

```python
iso = IsolationForest(n_estimators=200, random_state=0)
s_if = -iso.fit(X).score_samples(X)
```

---

## 6 · One-class SVM
**Idea:** learn a boundary around normal data; points outside = anomalies (decision < 0).
- **ν (nu)** ≈ share of points flagged. **ν property: flagged share ≤ ν ≤ support-vector share.** (ν = 0.02 → 2.01% flagged, 2.13% SVs.) Choose ν = expected outlier share.
- RBF kernel K = exp(−γ‖x − x′‖²); `gamma="scale"` = 1/(n_features × X.var()) → 1/3 for 3 standardised columns.
- **Scale features first** (kernel uses distances). Larger γ → boundary wraps each point.
- Global kernel scale → doesn't see density next to a dense group (unlike LOF).

```python
oc = OneClassSVM(nu=0.02, gamma="scale").fit(X)
s_oc = -oc.decision_function(X)          # higher = further outside
(oc.predict(X) == -1).mean()             # ≈ nu
```

---

## 7 · Evaluating under a budget
- **precision@k** = suspicious in top k / k. **recall@k** = suspicious in top k / all suspicious (150).
- **Ceiling:** recall@100 ≤ 100/150 = **0.667**. Random list precision = 0.015.
- Precision vs recall trade-off → **F1** combines them; threshold ↓ = recall ↑, threshold ↑ = precision ↑.

| Detector (k=100) | P@100 | Recall | ROC AUC |
|---|---|---|---|
| robust z (raw) | 0.22 | 0.147 | 0.705 |
| **LOF k=75** | **1.00** | **0.667** | 0.999 |
| Isolation Forest | 0.48 | 0.320 | **0.950** |
| One-class SVM | 0.86 | 0.573 | 0.950 |

**Kinds found (blind spots):**
| Detector | Bait (45) | Rollback (40) | Price typo (35) | Km typo (30) |
|---|---|---|---|---|
| Robust z raw | 0 | 0 | 11 | 11 |
| Price-residual model | 45 | 2 | 35 | 18 |
| LOF k=75 | 28 | 30 | 35 | 7 |
| Isolation Forest | 2 | 27 | 16 | 3 |
| One-class SVM | 9 | 25 | 35 | 17 |
| Rank average of 3 | 3 | 33 | 31 | 8 (P@100 0.75 < LOF alone) |

> **ROC AUC hides blind spots:** it averages over all 9,850 genuine listings; 52 false alarms in the top 100 are only 0.5% of negatives. Isolation Forest AUC 0.950 but P@100 0.48. Precision from ROC: tπ/(tπ + f(1−π)). Report **precision@k at the real budget** + kinds found.
- **Averaging ranks** lets weak detectors dilute a strong one.
- **Recall needs a random labelled sample** (alerts only give precision). 2,000 random listings → 26 suspicious, 20 in top 100 → recall ≈ 20/26 = 0.769 (95% CI 0.564–0.910).

---

## 8 · Few labels: supervised model + detector quota
- A supervised model learns **yesterday's tricks**. Rollbacks in history were never spotted → labelled genuine → forest finds **0 of 17** rollbacks (P@50 0.94).
- Labels are biased: P(labelled | x) = P(suspicious | x) × P(spotted | x).
- **Quota:** 40 forest + 10 LOF → P@50 **1.00**, 5 rollbacks caught. Rank blending fails (strong model out-votes). Track **kinds found**, not just precision.

### Choose the detector by the question
| Situation | Start with | Watch out |
|---|---|---|
| Extremes in one column | robust z / IQR (on logs if skewed) | misses combinations |
| Odd for its context | context features, then any detector | must know the context |
| Density varies | **LOF**; raise k until top-100 settles | k matters (0.62 → 1.00) |
| Many features / millions of rows | **Isolation Forest** | max_samples 256 is small |
| Learn the boundary of normal | **One-class SVM** (scale, set ν) | ν = your outlier-share guess |
| Past labels exist | supervised model + detector quota | blind to new tricks |

### Recap in five lines
1. One-column rules find loud anomalies; z can hide its own outliers → use median & MAD.
2. Context features turn quiet anomalies loud.
3. LOF compares local densities (needs good k); Isolation Forest isolates in few cuts; One-class SVM draws a boundary with ν.
4. Judge by precision@k / recall@k at the real budget; ROC AUC hides blind spots: read kinds found.
5. Labels teach yesterday's tricks: keep a quota for a detector.

### Practice-question numericals (answers)
- Robust z of 21.5 with median 5.0, MAD 0.4 → 16.5/0.593 = **27.8**
- Smallest n for |z| > 3.5 → **14**
- lrd(G), k = 3 (reach 10, 18, 13) → 1/13.667 = **0.073**
- IF score, E[h] = 3.4, n = 256 → 2^(−3.4/10.245) = **0.795**
- RBF with γ = 1/3, d² = 2.38 → e^(−0.793) = **0.452**
- Recall from random sample: 15 of 24 → **0.625**
- LOF by hand (P1–P8 at 0,5,10,14,18,19,20,21, k=2): LOF(P4) = **2.000**, LOF(P2) = 1.333

---

## 9 · ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Anomalies, outliers, everything is same" | Slides define three distinct jobs: outlier, anomaly, novelty (table above). |
| "Contextual = a deviation explained by context" | Slides: a value **ordinary overall but odd for its context** (e.g. age). The cleaning example is the class's version. |
| "IQR fencing flagged 70% of rows" | **0.70%**. Robust z flags **0.047%** (not 0.47%). |
| "Robust scaler is centred on median and divides by standard deviation" | Robust **scaler** divides by **IQR**; robust **z** divides by **1.4826 × MAD**. |
| "Printing only outlier factors that are negative" | sklearn stores **negative_outlier_factor_** (= −LOF); the minus sign flips it so higher = more anomalous. |
| "LOF is high for dense distributions, low for sparse" | LOF is high when a point is **sparser than its neighbours**. |
| "As neighbours increase, precision falls / recall rises" | That's the **alert budget k** growing (precision falls past 150), not LOF's neighbour count. |
| "ROC AUC measures variance spread" | AUC = P(random positive scores above random negative). It hides top-k blind spots. |
| "Labels → train linear/logistic regression to spot outliers" | Slides: supervised model **plus a detector quota**, because labels miss new tricks. |
| "Z-score of whitened PCA… no variance" | Standardised values have **unit** variance, not zero. |
| Isolation Forest "depth 5 for 6 and 7" | Path lengths are averages over random trees (point 4 ≈ 4.48 cuts); not a fixed tree. |
