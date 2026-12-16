# Session 12 · Semi-Supervised Learning: Learning with Few Labels (14 Dec)
**AML (ML II) · Module 6 · Self-training, label spreading, active learning, weak labels**

> Sources: class transcript, slides (`AML_Session12_Semi_Supervised_Learning.pptx`), practice questions + answer key, `revision.txt`, `flashcards.csv`.
> ⚠️ = something the transcript gets **wrong**; see [§8](#8--watch-out-mistakes-in-the-transcript).

**Running data:** scikit-learn **digits** (1,797 images, 8×8 px, 10 classes) → pool 1,257 (only **50 labelled**, 1,207 unlabelled) + test 540 kept aside. Plus toy sets: two moons (300 pts, 2 labelled), blobs.

---

## 1 · The label bottleneck
- **A label is a person's time** (doctors, lawyers, support agents). Unlabelled data is cheap.
- Hospital: lab does 1,000 scans/day, doctor labels 50 → mostly unlabelled.
- **Imputation** (mean/median/mode) works if few labels are missing, not when 80%+ are missing.
- **Supervised** = every row labelled; **unsupervised** = no labels; **semi-supervised** = few labelled + many unlabelled, uses **both**. Unlabelled rows give no answers but show the **shape** of the data.
- With 2 labels a supervised model can only draw a straight line through the moons → **65.1%**.

**Budget arithmetic (practice):**
- 7,500 tickets, 6% labelled, 5 min each → 7,050 × 5 / 60 = **587.5 h**.
- 18 h at 90 s/label = 720 labels, keep 20% for test → 576 / 6 classes = **96 per class**.

---

## 2 · Three assumptions (unlabelled data only helps if one holds)
| Assumption | Meaning | Evidence |
|---|---|---|
| **Smoothness** | close points usually share a label | digits: nearest image has same digit **98.5%** (shuffled labels: 10.3%, chance 10.0%) |
| **Cluster** | points in the same cluster share a label; boundary lies in a **low-density gap** | moons: one label per cluster → **99.0%** on the 298 unlabelled |
| **Manifold** | data lies on a thin curved surface; measure distance **along the data** | A→C straight 0.85 but on the other moon; A→B along the moon 2.03. "Road distance, not flight distance." |
- Distance = Euclidean or Manhattan in feature space.
- **Overlapping classes** (no gap): best possible 74.75%; label spreading **loses 7.1 points**, wins only 7/100 draws. Unlabelled data can **hurt**.
- **Graph must be right:** moons gap = 0.258. eps < gap → two pieces, each with a label → 100%. eps 0.5 → 172 bridging edges → 79.2%; eps 0.6 → 68.8%.

---

## 3 · Self-training (pseudo-labels)
**Loop:** 1 train on labelled → 2 predict unlabelled → 3 keep guesses with top probability ≥ **threshold** → 4 add as **pseudo-labels**, retrain, repeat (stop when a round adds nothing or `max_iter`, default 10).
**Pseudo-label** = a label the model gives itself, not a person.

```python
base = LogisticRegression(C=10, max_iter=3000)
st = SelfTrainingClassifier(base, threshold=0.8)
st.fit(X_pool, y_part)                      # y_part: -1 = no label
st.score(X_test, y_test)                    # 0.907 vs supervised 0.857
new = st.labeled_iter_ > 0                  # 0 = original label, k = round k, -1 = never labelled
(st.transduction_[new] == y_pool[new]).mean()   # 92.0% of pseudo-labels right (88.9% of pool got one)
st.termination_condition_                   # "no_change" / "max_iter" / "all_labeled"
```

### Confirmation bias (it can teach itself its own mistakes)
- Default model (C = 1), threshold 0.8: digit **8 fell 72.8% → 31.5%**, digit 9 84.3% → 49.6%. Model was rarely confident on them → almost no pseudo-labels (1.1 and 19.3/run vs ~100 for others) → look-alikes claimed by other classes.
- One draw: 166 images pseudo-labelled "3" though only 123 unlabelled 3s exist → ≥43 wrong (70 wrong, 68 were 9s). **The overall 89.9% right hides the collapse.**
- 1 label per digit: base model 63.8% → pseudo-labels only 63.3% right → loses 4.1 points.

### Threshold is fragile (change vs supervised, digits, 5 labels/digit)
| Threshold | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 0.95 |
|---|---|---|---|---|---|---|
| C = 1 change (pts) | +3.2 | +2.6 | −2.0 | **−7.9** | −1.1 | 0.0 |
| C = 1 share pseudo-labelled | 93% | 89% | 82% | 63% | 2% | 0% |
| C = 10 change (pts) | +2.5 | +3.6 | +4.3 | **+4.8** | +3.8 | +2.0 |
| C = 10 share pseudo-labelled | 96% | 95% | 92% | 89% | 81% | 67% |
- Higher threshold → **fewer** pseudo-labels, each **more often right**, smaller gain (0.95: 67.2% of pool, 97.5% right, +2.0).
- Threshold is a cut on the model's **probability**, not a promise of accuracy.
- **Rules:** (1) count pseudo-labels **per class**; (2) pick threshold on **held-out labelled** data; (3) always beat the **supervised baseline**, or drop it.
- Honest report: give the range (2.0 to 4.8, mean 3.5), say settings were picked on test sweeps, and show the failing case (C = 1: −7.9).
- Fixes for a collapsing class: higher or per-class threshold, cap top-n per class per round, better-calibrated model; then re-check per-class accuracy / confusion matrix.

---

## 4 · Graph methods: label propagation & label spreading
**Idea:** 1 connect each point to close neighbours (graph) → 2 put known labels on their points → 3 repeat: each point takes the **weighted average** of its neighbours' scores.

### By hand (binary: +1 / −1, unknown start at 0)
Two groups a1–a3, b1–b3, links weight 1, one weak link a3–b1 of weight 0.2; a1 = +1, b3 = −1 fixed.
| Round | a1 | a2 | a3 | b1 | b2 | b3 |
|---|---|---|---|---|---|---|
| 0 | +1 | 0 | 0 | 0 | 0 | −1 |
| 1 | +1 | +0.50 | +0.45 | −0.45 | −0.50 | −1 |
| 2 | +1 | +0.73 | +0.64 | −0.64 | −0.73 | −1 |
| 200 | +1 | +0.89 | +0.79 | −0.79 | −0.89 | −1 |
- a2 round 1 = (1·a1 + 1·a3)/2 = (1 + 0)/2 = 0.50. Sign → class. The weak link lets a little leak (a3 stops at 0.79).
- **Divide by the total weight**, not the neighbour count: (1·1 + 1·1 + 3·(−1))/5 = **−0.2** (plain mean +0.33). A heavy edge can outvote two light ones.
- All nodes update together from the **previous round's** scores; a score moves one link per round.
- Practice: B = (2·0.25 + 1·(−0.333) + 1·(−0.667))/4 = **−0.125**.

### Propagation vs spreading
| | Label **propagation** | Label **spreading** |
|---|---|---|
| Known labels | **hard clamping**: never change | **soft clamping**: may change a little |
| Use when | labels trusted | some labels may be wrong (absorbs noise) |

### The dials
- **Graph** (`kernel="knn"` + `n_neighbors`, or `"rbf"` + `gamma`): who counts as a neighbour. Too many → bridges between groups. Too few → pieces with **no label** (n_neighbors = 2 → 271 pieces, 950 images unreachable → 21.1% whatever alpha). `n_neighbors` counts the point itself. Digits k 5–30: 92.0–94.2%.
- **alpha** (0–1): near 0 labels stay near labelled points (trust initial labels), near 1 they travel far along the graph. Moons: **71.1% at 0.2, 99.0% at 0.99**. Digits: alpha barely matters (93.5–93.9%). Small gamma (1) joins everything → 65.1%; gamma 20 → 99.0%. **Don't copy settings between data sets.**

```python
ls = LabelSpreading(kernel="knn", n_neighbors=7, alpha=0.2)
ls.fit(X_pool, y_part)                     # builds the graph, spreads labels
ls.score(X_test, y_test)                   # 0.933 vs supervised 0.857
unl = y_part == -1
(ls.transduction_[unl] == y_pool[unl]).mean()   # 90.5% of the 1,207 got right labels
```
- **Bug trap:** sklearn reads **−1** as "no label". Marking unlabelled as 0 → everything is "digit 0" → predicts 0 everywhere → 54/540 = **10.0%** (looks like chance; check predictions, not just score).

### Results and limits
- At 50 labels (30 draws): spreading **+8.0** points, self-training **+4.8**; gain **shrinks as labels grow**. Settings chosen after test sweeps → optimistic.
- **One wrong label** on the moons: 99.0% → **66.0%** (67% of a moon flipped). Propagation (hard clamp) 63.3%: neither repairs it. Graph methods trust their labels; check them.
- Weak baseline trap: on moons logistic regression is a straight line; vs an RBF-SVM the spreading gain at 40 labels is only +2.2 (vs +10.2 over logistic). Compare with a **fair** baseline.

### Self-training vs label spreading
| | Self-training | Label spreading |
|---|---|---|
| Uses | a classifier's own confident guesses | a similarity graph (kNN/RBF) |
| Retrains model? | yes, every round | no, labels flow on the graph |
| Fails when | model confidently wrong (confirmation bias) | graph bridges classes / wrong labels spread |

---

## 5 · Active learning (a human in the loop)
**Loop:** 1 train on labels so far → 2 score every unlabelled example → 3 ask a human (**oracle**) to label the most useful few → 4 add, retrain, repeat. **Pool-based**: all unlabelled examples available, we pick which to send.
Random labelling wastes labels on things the model already knows. (Student asks the teacher only about the sums she can't solve.)

### Uncertainty sampling rules
| Rule | Score | Pick |
|---|---|---|
| **Least confidence** | 1 − top probability | largest |
| **Margin** | top prob − 2nd prob | **smallest** (near tie) |
| **Entropy** | H = −Σ p ln p (natural log) | largest |

| Image | Probs | 1 − top | Margin |
|---|---|---|---|
| A | .90 .05 .05 | 0.10 | 0.85 |
| B | .40 .35 .25 | **0.60** | 0.05 |
| C | .50 .49 .01 | 0.50 | **0.01** |
→ Least confidence asks about **B**, margin about **C**, both skip A. Rules can disagree (entropy looks at all classes).
- Entropy of (0.50, 0.25, 0.15, 0.10) = 0.3466 + 0.3466 + 0.2846 + 0.2303 = **1.208** (base 2 would give 1.743 bits).

```python
clf = LogisticRegression(C=10, max_iter=3000); lab = list(start)   # 10 images, one per digit
for r in range(15):
    clf.fit(X_pool[lab], y_pool[lab])
    rest = np.setdiff1d(np.arange(len(y_pool)), lab)
    p = np.sort(clf.predict_proba(X_pool[rest]), axis=1)
    margin = p[:, -1] - p[:, -2]                 # small = torn
    lab += list(rest[np.argsort(margin)[:10]])   # human labels these 10
# 160 labels → test accuracy 0.937
```

| Labels needed to reach | 85% | 90% |
|---|---|---|
| random | 70 | 110 |
| least confidence | 60 | 100 |
| **margin** | **50** | **80** |
| entropy | 80 | 120 (worse than random) |
- Margin saves (110 − 80)/110 = **27%**. Practice: random 90 vs margin 60 → (90 − 60)/90 = **33.3%** saved (divide by random's count).
- **Don't cross-validate on actively chosen labels** (they're the hard ones, not a random sample): CV reads 65.1% while test is 94.6%. Keep a **random labelled test set**.

---

## 6 · Weak supervision and noisy labels
**Weak supervision:** cheap labels from **heuristic rules**, with some mistakes.
Rules: "refund/charged" → billing, "password/login/email" → account, "crash/slow" → bug.
- "Please do not refund me, I want my old plan back" → billing (**wrong**, truth other); "app crashes on the refund page" → billing + bug (**tie**); "Great app" → no label.
- 10 tickets: 8 labelled (**coverage 80%**), 7 right (**precision 87.5%**). Drop the refund rule: coverage 50%, precision 100%. Measure each rule on hand-labelled tickets.

**Noisy labels:** flip 20% → logistic regression 96.5% → 91.0%; random forest 98.7% → 97.8% (averaging trees is more robust). Even 40% noise (85.2%, 94.4%) ≈ or > 50 clean labels (85.9%).

---

## 7 · Should you use unlabelled data? (decision flow)
1. **Labels expensive, unlabelled cheap?** No → label more, use supervised. Yes ↓
2. **Smoothness / cluster / manifold plausibly hold?** (plot it) No → expect no gain, even a loss. Yes ↓
3. **Can a person label a few more on request?** No → self-training or label spreading, checked vs a supervised baseline. Yes → **active learning** (ask about unsure examples).

**Always** keep labelled data aside and compare with the supervised model **on the same labels**.

### Takeaways
1. Labels cost people time; unlabelled data is cheap.
2. Unlabelled data helps only if smoothness, cluster or manifold holds.
3. Self-training is simple but fragile; check pseudo-labels per class.
4. Label spreading follows the graph, and spreads wrong labels too.
5. Active learning asks a human about unsure examples: margin saved 30 labels.
6. Always compare with the supervised baseline.

**Practice-question answers:** MCQ 1–24: C A D B A C B D A C B D C A D B C A B D A C D B. Numericals: Q25 587.5 · Q26 96 · Q27 0.80 (4 right of 5 above threshold) · Q28 −0.125 · Q29 1.208 · Q30 33.3. Written: cluster with mixed labels (4 vs 5) breaks the cluster assumption → majority rule 26/30 = 86.7%, buy labels there; retinal photos: 6 h / 3 min = 120 photos (30 per grade), supervised baseline first, active learning, measure per-grade recall on random held-out photos.

**Admin:** Assignment 1 due 14 Dec 11:59 pm (check Colab naming checklist). Next session: reinforcement learning.

---

## 8 · ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Linear regression draws the line" on the moons | It's a **classifier** (logistic regression); regression doesn't classify. |
| "From 65.1% to 99.99%" | **99.0%** (label spreading on the moons). |
| "Smoothness: we count how many points lie on the path" | That's the **manifold** assumption: distance measured along dense data (graph path), not straight-line. |
| "C = 10 because digits has 10 classes" | `C` is logistic regression's **inverse regularisation strength**; C = 10 = weaker regularisation (more confident model). Unrelated to the number of classes. |
| "Keep guesses above 0.8%" | **0.8 probability** (80%). |
| "Rows below threshold get pseudo-labels / sent to a human" | In self-training, rows **above** the threshold get pseudo-labels; the rest stay unlabelled for the next round. Sending unsure rows to a human is **active learning**. |
| "Default model compares one digit only (3 vs not 3)" | Both rows are 10-class models; "default" = **C = 1** vs confident **C = 10**. |
| "At 0.95 accuracy is almost zero" | At 0.95 the *share pseudo-labelled* is 0% (change 0.0 points); accuracy itself isn't zero. |
| "Self-training is always better than supervised" | It can **lose** (C = 1, threshold 0.8: −7.9 points; 1 label/digit: −4.1). |
| "Self-training 90.7%, spreading 93.9%" | Single draw: 90.7% vs **93.3%**; the 30-draw mean gains are +4.8 and +8.0. |
| "alpha = how close points are / larger alpha always higher accuracy" | alpha = how far labels **travel** vs how much initial labels are kept. On digits alpha barely matters; graph closeness is set by k/gamma. |
| "Threshold 0.2 removes the weak link" | No threshold in the by-hand example; the 0.2 link stays and lets a little leak (a3 = 0.79). |
| "Entropy is similar to random" | Entropy = **−Σ p ln p**, an uncertainty score over all classes; it just happened to need more labels than random on digits. |
| "Weak supervision uses rules like random/margin/entropy" | Weak supervision = **hand-written heuristic rules** (keyword rules); margin/entropy are active-learning query rules. |
| "Labels expensive? If no → label with a supervised model" | If labels are **cheap**, just **label more** and train supervised. |
| "Manifold holds = we can draw a boundary" | Manifold = data lies on a lower-dimensional curved surface; distance along it counts. |
