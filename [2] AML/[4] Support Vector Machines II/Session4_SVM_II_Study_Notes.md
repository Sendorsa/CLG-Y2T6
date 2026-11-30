# Session 4: Support Vector Machines II, Kernels and Regression

**AML (ML II) · Module 2 · Lecture on 14 Nov · Session 4 of 18**
Sources merged: slides (57 incl. appendix + speaker notes), Derivations PDF (11 sections), Live Python notebook (`some file.txt` = `AML_Session4_Live_Python.pdf`), lecture transcript, HTML explainer, `revision.txt`, flashcards.

**Learning outcomes (one quiz question tests each):**
1. Explain the **kernel trick** in plain terms.
2. Tune an **RBF SVM** with **C** and **γ**.
3. **Choose** between SVMs, trees and linear models for a dataset.

**Session plan (120 min):** Part 1: from a lift to a kernel (20 min, Poll 1) → Part 2: RBF, C and γ, SVR, cost, choosing a model (60 min, Polls 2 and 3) → Part 3: live Python, 7 steps (25 min) → Part 4: quiz and wrap-up (15 min).
**Pre-class:** ISLP §9.3–9.5; StatQuest SVM Part 1 (from 12:23), Part 2 (polynomial kernel), Part 3 (RBF kernel; Taylor part from 9:14 optional); Géron Ch. 5.

**The big story in one line:** *If no line separates the classes, lift the data into more coordinates where a flat boundary works. The SVM only needs dot products, so a kernel K(x, z) gives the lifted dot product straight from the raw inputs, and the lift is never built. RBF = weighted vote of nearby support vectors: γ sets how many vote, C how loud. The price is an n × n Gram matrix, so cost ≈ n².*

---

## 0. Recap: three facts from Session 3 (today swaps the third)

| # | Fact | Today |
|---|---|---|
| 1 | **Support vectors decide**: points with α > 0, on or inside the margin | Still true; with RBF they become the "voters" |
| 2 | **C caps each weight**: 0 ≤ αᵢ ≤ C, trades width for violations | Now C = bump *height*, γ = bump *width* |
| 3 | **Data enter only as x·z**: the dual and the score use inner products only | Replace x·z by **K(x, z)** → the kernel trick |

---

## 1. When a line is not enough: feature maps (lifts)

**Idea:** map each point with φ into more coordinates, fit a *linear* SVM there, read the flat boundary back as a *curved* boundary in the original space.

### 1a. One feature: the 12 sensor readings (Session 3 example)
- Healthy (y = −1): z = −0.55, −0.35, −0.15, 0.05, 0.25, 0.5
- Failing (y = +1): z = −2.0, −1.55, −1.25, 1.2, 1.6, 2.05
- Failing sit at **both ends** → best single threshold = **0.75 (9 of 12)**.
- Lift **φ(z) = (z, z²)**: healthy have z² ≤ 0.3025, failing z² ≥ 1.44 → a straight line separates all 12.
- Three margin readings give three equations (y f = 1):
  −1.25w₁ + 1.5625w₂ + b = 1 · 0.55w₁ − 0.3025w₂ − b = 1 · 1.2w₁ + 1.44w₂ + b = 1
- Exact solution: w = (4/49, 80/49), b = −71/49, so **f(z) = (80z² + 4z − 71)/49**.
  - On the margin (y f = 1): z = −1.25, 1.2 (failing) and −0.55, 0.5 (healthy). Three of them fix the line; 0.5 also lands on the margin.
  - **Margin = 1/‖w‖ = 49/√6416 = 0.6117.**
  - A line in the (z, z²) plane = a **parabola** on the z axis; 80z² + 4z − 71 = 0 → z = (−4 ± √22736)/160 → zero crossings **z = −0.967 and 0.917** (readings between → healthy, outside → failing).
  - (Default sklearn tolerance prints w₂ = 1.6321, b = −1.4484; tight tolerance gives exact 1.6327, −1.4490.)

### 1b. Concentric rings (2-D)
- Add the squared distance: **φ(x₁, x₂) = (x₁, x₂, x₁² + x₂²)**. With w₁ = w₂ = 0, f = w₃(x₁² + x₂²) + b = 0 is a **circle**. Inner ring sits low, outer ring high; a flat plane splits them.
- make_circles(300, noise 0.1, factor 0.4), 90 test points:

| Model | Test acc |
|---|---|
| Linear on (x₁, x₂) | 0.5222 (chance) |
| Linear + x₁² + x₂² | 1.0000 |
| RBF, γ = 1 | 1.0000 |
| Degree-2 poly | 1.0000 |

### 1c. XOR (the smallest case no line solves)
- Positives (1, 1), (−1, −1); negatives (1, −1), (−1, 1).
- **Why no line:** the midpoint of the positives, (0, 0), is also the midpoint of the negatives.
- Add the **product x₁x₂** → f(x) = x₁x₂ is +1 on positives, −1 on negatives. Boundary = the two **axes**; margin edges = hyperbolas **x₁x₂ = ±1**. Linear SVM accuracy = **0.5**.
- (In class the instructor framed this with XOR truth values: "same sign → one class, different sign → other". The product x₁x₂ is exactly that feature in ±1 coding.)

---

## 2. The kernel trick

**The SVM dual and score use the data only through inner products**, so replace xᵢ·xⱼ by **K(xᵢ, xⱼ) = φ(xᵢ)·φ(xⱼ)** and never compute φ.

Kernelised dual (same as Session 3, with K instead of x·z):

  max_α Σ αᵢ − ½ Σᵢ Σⱼ αᵢ αⱼ yᵢ yⱼ **K(xᵢ, xⱼ)**  s.t. 0 ≤ αᵢ ≤ C, Σ αᵢ yᵢ = 0

Score: **f(x) = Σ αᵢ yᵢ K(xᵢ, x) + b**
Offset from a margin SV s: **b = y_s − Σ αᵢ yᵢ K(xᵢ, x_s)**
‖w‖² = Σᵢ Σⱼ αᵢ αⱼ yᵢ yⱼ K(xᵢ, xⱼ); street width 2/‖w‖ is measured in feature space.

**Appendix A in 4 steps:** (1) write the linear dual on φ(xᵢ) → (2) define K = φ·φ, so the dual has only K → (3) score f(x) = Σ αᵢyᵢK(xᵢ, x) + b → (4) b from a margin SV.

**Why it's a "trick":**
- Boundary is **flat in feature space, curved in input space**.
- Evaluating K costs ≈ one inner product in the original p features, even if φ has millions (or infinitely many) coordinates.
- **Price:** the n × n **Gram matrix** of all K(xᵢ, xⱼ): it is *all the SVM ever sees* of the data → n² memory, super-linear training time.

**Reading the score:** f(x) = weighted sum of similarities between x and the support vectors, weight αᵢyᵢ. Positive weight votes +, negative votes −. Points with α = 0 don't vote (sparsity).

**Small Gram matrix**, K(a, b) = (1 + ab)², four readings:

| z | −1.25 | −0.35 | 0.5 | 1.2 |
|---|---|---|---|---|
| −1.25 | 6.566 | 2.066 | 0.141 | 0.250 |
| −0.35 | 2.066 | 1.260 | 0.681 | 0.336 |
| 0.5 | 0.141 | 0.681 | 1.562 | 2.560 |
| 1.2 | 0.250 | 0.336 | 2.560 | 5.954 |

Diagonal K(z, z) = (1 + z²)² = squared length of the lifted point, so extreme readings have big rows.

> Transcript Q&A: "Can a and b be non-support vectors?" Yes. A kernel is just a similarity between *any* two points; support vectors only appear once the classifier is fitted.

---

## 3. The polynomial kernel

**K(x, z) = (γ x·z + r)^d**  (sklearn: `gamma` = γ, `coef0` = r, `degree` = d)

| Knob | Meaning |
|---|---|
| **d** (degree) | Highest interaction order (d = 2 → parabolas/ellipses; large d → wiggly, can overfit) |
| **r** (coef0) | Weights lower-order terms against degree-d terms. **r = 0 keeps only degree-d terms** |
| **γ** | Rescales the inner product (instructor: scales every coordinate by √γ) |

### 3a. One input, d = 2: which lifted point? (Poll 1)
- **r = 1:** (1 + ab)² = 1 + 2ab + a²b² = (√2·a, a², 1)·(√2·b, b², 1) → **φ(z) = (√2·z, z²)** ← **Poll 1 answer: B**
- **r = ½:** (½ + ab)² = ¼ + ab + a²b² = (a, a², ½)·(b, b², ½) → **φ(z) = (z, z²)** (option A is the r = ½ answer)
- **General r > 0:** φ(z) = (√(2r)·z, z², r). The constant last coordinate never moves a point (it adds r² to every K, and drops out because Σαy = 0), so ignore it. r only **stretches the first axis by √(2r)**.

**Check with a = 2, b = 3:**

| r | Kernel (ab + r)² | Lifted dot product |
|---|---|---|
| 1 | 7² = **49** | (2√2)(3√2) + 4·9 + 1 = 12 + 36 + 1 = **49** |
| ½ | 6.5² = **42.25** | 6 + 36 + ¼ = **42.25** |

On the 12 readings, both lifts give the **same boundary** (margin 0.612, crossings −0.967 and 0.917) because the same three readings fix the line. Kernel SVC on raw z and linear SVC on lifted points agree to ~1e-7 (5.4e-8 for r = ½, 7.8e-8 for r = 1). **On other data r does change the answer.**

> Instructor's board example: a = 9, b = 14, r = ½: (9·14 + ½)² = 126.5² ≈ 16,002: the higher-dimensional dot product from one formula.

### 3b. Two inputs, γ = 1, r = 1, d = 2 (explicit map)
(1 + x·z)² = 1 + 2x₁z₁ + 2x₂z₂ + x₁²z₁² + x₂²z₂² + 2x₁x₂z₁z₂
**φ(x) = (1, √2x₁, √2x₂, x₁², x₂², √2x₁x₂)**: 6 features. Kernel vs explicit agree to 1.4e-14 on 1,000 pairs.

### 3c. Why bother with a kernel: feature count explodes
Number of monomials of degree ≤ d in p variables = **C(p + d, d)**:

| p | d | Features in φ |
|---|---|---|
| 2 | 2 | 6 |
| 30 | 2 | 496 |
| 64 | 2 | 2,145 |
| **64** | **3** | **47,905** |
| 1,000 | 3 | 167,668,501 |

The kernel needs ~**64 multiplications**, not 47,905 features.

### 3d. r and d on real data (moons, γ = 1, C = 1, test acc; one test point = 0.011)

| d | r = 0 | r = 0.1 | r = 1 | r = 10 |
|---|---|---|---|---|
| 2 | 0.678 | 0.800 | 0.789 | 0.789 |
| 3 | 0.811 | 0.867 | 0.944 | 0.956 |
| 5 | 0.822 | 0.856 | 0.956 | 0.933 |

- **r = 0 is clearly worse** (only top-degree terms). Differences of a few hundredths among r = 0.1/1/10 are noise.
- By degree (r = 1): linear 0.7667, d=2 0.7889, d=3 0.9444, d=5 0.9556, d=10 0.9222 (starting to bend around noise).
- **r and d are chosen by cross-validation** (γ and C held fixed while tuning them, since γ and C trade off).

---

## 4. The RBF (Gaussian) kernel

**K(x, z) = exp(−γ‖x − z‖²) = exp(−‖x − z‖²/(2σ²)),  σ = 1/√(2γ)**

- K(x, x) = 1, 0 < K ≤ 1; falls from 1 to 0 with **squared distance**; γ sets how fast.
- Also called the **Gaussian kernel** / radial kernel. (The transcript once says "polynomial kernel is also called Gaussian". That's a slip: it's the **RBF** kernel.)
- **Depends only on distance → scale first** (see §8).

**How fast it falls:**

| γ | σ | K at d = 0.5 | K at d = 1 | K at d = 2 |
|---|---|---|---|---|
| 0.1 | 2.236 | 0.9753 | 0.9048 | 0.6703 |
| 1 | 0.707 | 0.7788 | 0.3679 | 0.0183 |
| 10 | 0.224 | 0.0821 | 0.0000 | 0.0000 |

At γ = 10, two points 1 apart are effectively unrelated.

**Influence on a number line:**

| Distance | K at γ = 1 | K at γ = 2 |
|---|---|---|
| 0.7 | 0.613 | 0.375 |
| 1.5 | 0.1054 | 0.0111 |
| 2.75 | 0.0005 | 0.0000003 |

> Class example: γ = 1, a = 2.5, b = 4 → e^(−2.25) ≈ 0.11. Far apart (b = 16) → e^(−182) ≈ 0. Raising γ = "pushing points apart" → influence dies.

### 4a. Why RBF has infinitely many coordinates
Stack polynomial kernels with r = 0: (ab)ⁿ = aⁿbⁿ has the single coordinate aⁿ. Degree 1 → a, degree 2 → a², adding them gives (a, a²): the original lift. Keep adding every degree, weighted by 1/n!:

With γ = ½:  e^(−(a−b)²/2) = e^(−a²/2) · e^(−b²/2) · **e^(ab)**, and by **Taylor series** e^x = Σ xⁿ/n! (expand around 0):

  e^(ab) = 1 + ab/1! + a²b²/2! + a³b³/3! + …

So **φₙ(z) = e^(−z²/2) · zⁿ / √(n!)**, n = 0, 1, 2, … → infinite-dimensional dot product. (Instructor wrote it as s·(1, a/√1!, a²/√2!, …) with constant s = e^(−a²/2).)

General γ: e^(−γ‖x−z‖²) = e^(−γ‖x‖²) e^(−γ‖z‖²) Σₖ (2γ)ᵏ (xᵀz)ᵏ / k!; for one input φₖ(x) = e^(−γx²) √((2γ)ᵏ/k!) xᵏ.

**Term by term** (a = 1, b = −0.4, γ = ½; term = e^(−a²/2) e^(−b²/2) (ab)ⁿ/n!):

| n | Term | Running total |
|---|---|---|
| 0 | 0.559898 | 0.559898 |
| 1 | −0.223959 | 0.335939 |
| 2 | 0.044792 | 0.380731 |
| 3 | −0.005972 | 0.374759 |
| 4 | 0.000597 | 0.375356 |
| 5 | −0.000048 | 0.375308 (six coordinates already ≈ exact 0.375311) |

**Weights fall factorially, so a few terms carry almost everything.** Truncation error, exact 0.375311:

| Terms | Approx | Error |
|---|---|---|
| 1 | 0.559898 | 0.18459 |
| 2 | 0.335939 | 0.03937 |
| 3 | 0.380731 | 0.00542 |
| 5 | 0.375356 | 0.00004 |
| 10 | 0.375311 | 1.6e-11 |

### 4b. RBF score = weighted vote of support vectors
f(x) = Σ αᵢyᵢ e^(−γ‖x − xᵢ‖²) + b → a **sum of bumps**, one per SV: height αᵢ ≤ **C**, width **σ**, sign = class. Boundary is where bumps cancel.

**Worked vote** (12 readings, γ = 1, C = 10; 4 SVs, αy = ±1.969, b = 0.3245), new reading z* = 1.0:

| SV z | αy | K(z*, z) | Vote |
|---|---|---|---|
| 1.2 | +1.969 | 0.9608 | +1.8918 |
| 0.5 | −1.969 | 0.7788 | −1.5335 |
| −0.55 | −1.969 | 0.0905 | −0.1782 |
| −1.25 | +1.969 | 0.0063 | +0.0125 |
| Sum + b | | | 0.1926 + 0.3245 = **+0.5171 → failing** |

**The key correction to "RBF = weighted kNN":** kNN **normalises** its weights (they sum to 1). The SVM does **not**. When x is far from every SV, all votes ≈ 0 and **the offset b decides**. This is exactly how a huge γ fails (§6).

---

## 5. Which functions are valid kernels (Appendix E)

- **Valid kernel ⇔ every Gram matrix is symmetric positive semi-definite (PSD).**
- **Necessary:** if K = φ·φ, then G = ΦΦᵀ, so cᵀGc = ‖Φᵀc‖² ≥ 0 → all eigenvalues ≥ 0. **Mercer's theorem** (1909) gives the converse.
- **Why it matters:** the dual is concave only if G is PSD; otherwise the solver wanders and the result isn't a max-margin classifier in any space.
- **Building kernels:** sums, positive multiples and products of kernels are kernels. Polynomial is valid for γ > 0, r ≥ 0.
- Numerical check, 200 random points in 5-D, smallest eigenvalue:

| Kernel | Smallest eigenvalue |
|---|---|
| RBF, γ = 0.5 | 0.0031 ✔ |
| Poly, γ = 0.5, r = 1, d = 3 | −4.3e-13 (= 0, rounding) ✔ |
| **Sigmoid** tanh(γx·z + r), γ = 1, r = −1 | **−78.7 ✘** |
| Sigmoid other settings | −149.1, −14.8, −16.3 ✘ |

→ sklearn still offers `kernel="sigmoid"`, but it's **not valid in general: prefer RBF**. A custom `kernel="precomputed"` matrix must be PSD.

---

## 6. What C and γ do together

**γ = bump width (σ = 1/√(2γ)); C = cap on bump height.**

- **γ small → back to a line.** For small γ, K ≈ 1 − γ‖x‖² − γ‖z‖² + 2γx·z; the only pair term is the linear kernel ×2γ. RBF with C = C_lin/(2γ) → linear SVM as γ → 0 (Keerthi & Lin 2003). Check (200 overlapping points, C_lin = 1):

| γ | C used | Same predictions as linear SVM | Score correlation |
|---|---|---|---|
| 10⁻² | 50 | 0.965 | 0.9713 |
| 10⁻³ | 500 | 0.975 | 0.9954 |
| 10⁻⁴ | 5,000 | 0.995 | 0.9998 |

**Bias end.**
- **γ large → memorise.** σ ≪ spacing → K(xᵢ, xⱼ) ≈ 0 for i ≠ j → **Gram matrix ≈ identity** → every point its own bump and SV, train acc = 1. **Variance end.**

### 6a. γ sweep on moons (make_moons(300, noise 0.25), 210 train / 90 test, C = 1)

| γ | Train | Test | SVs (of 210) | Mean K between points | Effective voters | b outweighs vote |
|---|---|---|---|---|---|---|
| 0.01 | 0.848 | 0.744 | 140 | 0.9772 | 209.9 | 11.1% |
| 0.1 | 0.862 | 0.789 | 88 | 0.8098 | 203.5 | 14.4% |
| **1** | 0.957 | **0.956** | 58 | 0.3033 | 110.0 | 0% |
| 10 | 0.981 | **0.956** | 97 | 0.0477 | 20.5 | 0% |
| 100 | 0.990 | 0.922 | 191 | 0.0055 | 2.8 | 7.8% |
| **1000** | **1.000** | **0.756** | **210** | 0.0006 | **1.1** | **48.9%** |

- **Poll 2 (C fixed, raise γ 1 → 1000): answer B.** Train reaches 1.00, test falls (0.956 → 0.756), all 210 points become SVs.
- **Effective number of voters** (participation number) = **(ΣK)² / ΣK²**: = n if all K equal, 1 if one point carries all weight.
- More columns from the Derivations (same γ order 0.01 → 1000): **weight on the nearest point** 0.005, 0.006, 0.016, 0.101, 0.557, 0.958; **plain normalised kernel vote** sign(Σ yᵢK(x, xᵢ)), no b, test acc 0.733, 0.733, 0.778, 0.967, 0.956, 0.933. kNN on the same test points: k = 1, 3, 5, 15 → 0.933, 0.967, 0.956, 0.967.
- **Why γ = 1000 fails:** ~1 voter, and its vote is tiny (median vote 0.0020 ≈ b = 0.0019), so **b decides 49% of test points** → 72% called class 1. It is **not** that it becomes 1-NN (1-NN scores 0.933 against the SVM's 0.756, and they agree on only 77.8% of test points). It's that **votes vanish and the offset takes over**.

### 6b. C × γ grid on moons (train / test)

| | γ = 0.1 | γ = 1 | γ = 100 |
|---|---|---|---|
| C = 0.1 | 0.848 / 0.744 (too smooth) | 0.900 / 0.889 | 0.981 / 0.800 (small bumps can't reach margin) |
| C = 1 | 0.862 / 0.789 | **0.957 / 0.956** | 0.990 / 0.922 |
| C = 100 | 0.933 / 0.911 | 0.976 / 0.956 | 1.000 / 0.911 (memorises) |

**Neither knob should be maximised; tune both together.** One test point = 0.011, so don't over-read single cells.
- C vs γ intuition (from class simulator): changing **C** changes *which points are SVs / misclassifications*; changing **γ** changes *how the boundary bends* (the relationships the model sees).

### 6c. Digits grid (1,347 train images, 5-fold StratifiedKFold, log grid C ∈ {0.1…1000}, γ ∈ {1e-5…0.1})
- **Best: C = 1, γ = 0.001 → CV 0.9889, test 0.9911** (450 images).
- **Diagonal band:** for γ = 1e-5, 1e-4, 1e-3 the best C is 100, 10, 1 → **smaller γ needs larger C**.
- **γ = 0.1: every C scores 0.10–0.11 = chance** (10 classes): memorised. Raw pixels 0–16, median squared NN distance ≈ 260 → K ≈ 5e-12 even for the nearest image → Gram ≈ identity.
- γ = 1e-5, C = 0.1 → 0.2286: too smooth *and* too cheap.
- Only 8 of 25 cells reach 0.98.

### 6d. Default γ and the tuning recipe
- **`gamma="scale"` = 1/(p · Var(X))** (Var of *all* entries of training matrix). **`gamma="auto"` = 1/p.**

| Data | scale | auto |
|---|---|---|
| Digits, raw pixels (p = 64) | 0.000432 | 0.015625 |
| Breast cancer, standardised (p = 30) | 0.0333 | 0.0333 (Var = 1 → scale = 1/p) |

- Default SVC (C = 1, γ = scale) on digits: test **0.9867**, two images behind tuned 0.9911 → within noise. **"scale" lands inside the good band.**
- **Recipe (Hsu, Chang & Lin 2003):** 1. Scale features → 2. Grid C and γ on **log scales** (e.g. C 10⁻²…10³, γ from γ_scale/100 to γ_scale×100) → 3. Cross-validate → 4. Refine around the best cell; **test once**.

---

## 7. Support vector regression (SVR) and the ε-tube

**ε-insensitive loss:** **L_ε(r) = max(0, |r| − ε)**, r = y − f(x). Zero inside the tube, linear outside: "two hinge losses back to back" (Session 3's hinge is zero beyond the margin on *one* side).

**Primal:** min ½‖w‖² + C Σ(ξᵢ + ξᵢ*)  s.t. yᵢ − f(xᵢ) ≤ ε + ξᵢ, f(xᵢ) − yᵢ ≤ ε + ξᵢ*, ξ, ξ* ≥ 0
(ξ = slack above the tube, ξ* = below). Eliminating slacks: **½‖w‖² + C Σ L_ε(yᵢ − f(xᵢ))**: same regularised-loss form as Session 3.

**Dual (Appendix B):** two multipliers per point, αᵢ (above), αᵢ* (below), both in [0, C]; at optimum αᵢαᵢ* = 0. Let **βᵢ = αᵢ − αᵢ***:
  max −½ ΣΣ βᵢβⱼKᵢⱼ − ε Σ|βᵢ| + Σ yᵢβᵢ  s.t. **Σβᵢ = 0**, −C ≤ βᵢ ≤ C
  **f(x) = Σ βᵢ K(xᵢ, x) + b**. sklearn stores β as **`dual_coef_`**.

**Three kinds of point:**

| Where | β | Role |
|---|---|---|
| Strictly inside tube | 0 | Ignored, not in f |
| On the tube edge | 0 < \|β\| < C | SV |
| Outside | \|β\| = C | SV |

→ **Larger ε → fewer SVs, flatter fit.** ε is in the **units of y**.

### 7a. Sine data: 100 pts, sin(x) + N(0, 0.2²), RBF, C = 10, γ = 1

| ε | SVs | Train RMSE | RMSE vs true sine |
|---|---|---|---|
| 0 | 100 | 0.193 | 0.0976 |
| 0.05 | 83 | 0.194 | 0.1046 |
| 0.1 | 67 | 0.192 | 0.0856 |
| **0.2** | **37** | 0.193 | **0.0693 (best, = noise SD)** |
| 0.4 | 8 | 0.227 | 0.0895 |
| 0.8 | 4 | 0.448 | 0.3831 (tube wider than signal → flat blur) |

- **Poll 3 (raise ε 0.05 → 0.4, C and γ fixed): answer A**: SV count falls (83 → 8) because more points sit inside the tube.
- Checks: every non-SV has |residual| < ε (largest 0.0405 at ε = 0.05, 0.0989 at ε = 0.1); every SV ≥ ε; Σβ = 0 (to 1e-14); max |β| = C = 10 when ε ≤ 0.2.
- Rule of thumb from this: best ε ≈ noise level.

### 7b. Units matter: diabetes (442 × 10, SD of y = 77.0), 5-fold R²

| Model | R² |
|---|---|
| Ridge (scaled features) | 0.4896 |
| Random forest, 300 trees | 0.4274 |
| SVR defaults (C = 1, ε = 0.1), **y raw** | **0.1572** |
| SVR defaults, **y standardised** | **0.4560** |
| SVR tuned (C, γ, ε), y standardised, nested CV | 0.4907 |

- With y in the tens/hundreds, ε = 0.1 ≈ 0 and C = 1 is far too small → underfits.
- **Fix: `TransformedTargetRegressor(SVR(), transformer=StandardScaler())`.** Tuned SVR only *ties* ridge on this nearly linear problem.

**SVC vs SVR (from revision notes):**

| | SVC | SVR |
|---|---|---|
| Goal | Classify | Predict a number |
| Margin/tube | Maximise street between classes | Fit a tube of half-width ε; ignore points inside |
| SVs | On/inside margin | On/outside tube |
| Kernels | Curved boundaries | Curved fits |

---

## 8. Scaling matters even more for RBF

Breast cancer (569 × 30), 5-fold CV:

| | Raw | Scaled | Gap |
|---|---|---|---|
| Linear SVC | 0.9526 | 0.9754 | 2.3 pts |
| **RBF SVC (defaults)** | **0.9210** | **0.9771** | **5.6 pts** |

Why: RBF is a function of distance; on raw features distance is dominated by a couple of large-scale columns, and the kernel can't compensate with big weights the way a linear model can. Use `make_pipeline(StandardScaler(), SVC(kernel="rbf"))`.

**Rule of thumb (instructor):** *distance/gradient-based models* (SVM, linear/logistic regression with penalties, kNN) → **always scale**; *tree-based* (decision tree, random forest) → split on thresholds, scaling not needed. **Scaling is never harmful, so if unsure, scale.**
(Careful: in class the instructor said breast cancer "doesn't need scaling" while looking at the γ table. That only means γ_scale = γ_auto *after* standardising. The accuracy table above shows scaling clearly matters for RBF on breast cancer.)

---

## 9. Cost: kernel SVMs scale ≈ n²

make_classification (20 features, 8% label noise, class_sep 0.8), default RBF SVC:

| n | Fit (s) | SVs | Predict 5,000 rows (s) | Test acc |
|---|---|---|---|---|
| 1,000 | 0.01 | 684 | 0.09 | 0.8316 |
| 2,000 | 0.03 | 1,188 | 0.17 | 0.8600 |
| 4,000 | 0.11 | 2,057 | 0.29 | 0.8730 |
| 8,000 | 0.38 | 3,596 | 0.51 | 0.8876 |
| 16,000 | 1.35 | 6,541 | 0.73 | 0.8934 |
| 32,000 | 4.73 | 11,688 | 1.65 | 0.8992 |
| 64,000 | 19.27 | 21,385 | 3.02 | 0.9072 |

- Each doubling ×**3.0–4.1** time; fitted **exponent 1.84** (1.88 from 8,000 up) (sklearn guide: "more than quadratic"; worst case between n² and n³). Trouble beyond a few tens of thousands of rows.
- **Prediction cost ≈ (#SVs) × p per point**. SV share falls from 68% of n (1,000 rows) to 41% (16,000) to 33% (64,000).
- Notebook version (n = 16,000, same 5,000 test rows): SVC 0.8934, Random forest 0.8900, Nystroem(500) + LinearSVC 0.8830, LinearSVC 0.7062. Data: `make_classification(85000, n_features=20, n_informative=10, n_redundant=4, flip_y=0.08, class_sep=0.8)`, standardised.
- **Memory:** Gram at n = 64,000 = 4.1×10⁹ numbers = **32.8 GB** (float64) → libsvm keeps only a cache (`cache_size`, 200 MB default).
- Illustration from the HTML explainer (relative cost at 1M rows vs 1k rows): linear ≈ n (×1,000), tree ≈ n log n (×1,700), kernel SVM ≈ n² (×1,000,000).

**Alternatives at n = 64,000** (5,000 test rows, 1 SE ≈ 0.4 pts):

| Model | Fit (s) | Test acc |
|---|---|---|
| SVC, RBF | 19.27 | 0.9072 |
| **Random forest, 100 trees** | 13.48 | **0.9110** |
| Nystroem(500) + LinearSVC | 6.45 | 0.8860 |
| RBFSampler(500) + LinearSVC | 5.19 | 0.8552 |
| LinearSVC | 0.03 | 0.7078 |
| SGDClassifier, hinge | 0.11 | 0.7062 |

- **Kernel approximations** (Nystroem: Williams & Seeger 2001; RBFSampler / random Fourier features: Rahimi & Recht 2007) replace K with 500 explicit features + a linear model → **linear in n**, trade some accuracy for speed.
- Linear models: very fast and very wrong here, because the data is curved.

---

## 10. Choosing a model

Defaults, no tuning (5-fold CV for breast cancer [standardised] and digits [raw pixels]; test acc on 1,558 newsgroup docs):

| Data | Logistic | LinearSVC | SVC, RBF | Forest |
|---|---|---|---|---|
| Breast cancer (569 × 30) | **0.9789** | 0.9684 | 0.9771 | 0.9578 |
| Digits (1,797 × 64) | 0.9638 | 0.9521 | **0.9872** | 0.9766 |
| Newsgroups (2,341 × 10,776 TF-IDF) | 0.9146 | **0.9159** | 0.9018 | 0.8851 |

RBF wins on digits (+2 pts over best linear); ties on breast cancer; on text linear is as good or better and ~**100× faster** (0.01 s vs 1.8 s).

**What each kernel means (HTML explainer):** linear = no lift; polynomial = similarity includes feature combinations (e.g. height × weight), degree sets how complex; RBF = similarity 1 for identical points, fading smoothly to 0 with distance, the usual default because it can fit almost any shape.

**Instructor's kernel rule:** when you don't know the shape of the data → **RBF**. When you know it is well described by a low-degree polynomial → polynomial kernel. Very high polynomial degrees give unstable, overfit boundaries.

**Rules of thumb (defaults to test with CV, not laws):**

| Situation | Try first |
|---|---|
| Sparse text, very many features | LinearSVC or logistic regression |
| Few thousand to tens of thousands of rows, curved boundary | **RBF SVC**, scaled, tuned on a log grid |
| Hundreds of thousands+ rows, curved | Tree ensemble, or Nystroem + linear |
| Mixed numeric/categorical, missing values, need to explain decisions | Tree / forest |
| Features on wildly different scales, no appetite for scaling | Tree |
| Need probabilities | Logistic regression, or add calibration (Session 6) |
| Millions of rows | Linear model or gradient-boosted trees |
| Regression | Ridge first; SVR with y standardised |
| Unsure of the shape, small/medium data | Start with a linear baseline, then RBF (instructor: "when uncertain which kernel, use RBF") |

---

## 11. One-class SVM and ν (bridge to Module 5, anomaly detection)

- **No labels.** Separate the training data from the **origin** in feature space with max margin:
  min ½‖w‖² + (1/(νn)) Σξᵢ − ρ  s.t. wᵀφ(xᵢ) ≥ ρ − ξᵢ, ξᵢ ≥ 0
  **f(x) = Σ αᵢ K(xᵢ, x) − ρ**, inlier if f(x) ≥ 0. Dual: 0 ≤ αᵢ ≤ 1/(νn), Σαᵢ = 1. (With RBF, K(x, x) = 1 → all mapped points lie on a unit sphere.)
- **ν is a dial:** **ν ≥ share of training points strictly outside** and **ν ≤ share of support vectors**. Why: outside points sit at the cap 1/(νn) and weights sum to 1 → at most νn of them; every SV needs nonzero weight → at least νn.
- 1,000 standard-normal 2-D points, tol = 1e-12:

| ν | Strictly outside | Flagged by predict | SVs |
|---|---|---|---|
| 0.01 | 0.000 | 0.016 | 0.025 |
| **0.05** | **0.039** | 0.048 | **0.064** |
| 0.1 | 0.093 | 0.103 | 0.111 |
| 0.2 | 0.195 | 0.203 | 0.208 |
| 0.5 | 0.499 | 0.501 | 0.502 |

- `predict` flags slightly more (also points numerically on the boundary).
- Fresh data, ν = 0.05: flagged 5.4% of 2,000 new inliers and **all** 2,615 far points (> 4 from centre).
- ν is **not a guarantee on fresh data** (depends on drift). Evaluating detectors under an alert budget → **Session 10**. γ controls how tightly the boundary hugs the cloud.

---

## 12. Worked example by hand: XOR with K = (1 + x·z)² (memorise)

Data: x₁ = (1, 1), x₂ = (−1, −1) [y = +1]; x₃ = (1, −1), x₄ = (−1, 1) [y = −1].

1. **Gram matrix:** every x·x = 2 → Kᵢᵢ = 3² = **9**. Different points: x·z = −2 or 0 → K = (1−2)² or (1+0)² = **1**. So 9 on the diagonal, 1 elsewhere.
2. **Symmetry:** set all αᵢ = a (satisfies Σαy = 0).
3. **Quadratic term:** ΣΣ yᵢyⱼKᵢⱼ = 4·9 + Σ_{i≠j} yᵢyⱼ = 36 + (0 − 4) = **32** (since (Σy)² = 0, Σy² = 4).
4. **Dual:** 4a − ½·32a² = **4a − 16a²** → max at **a = 1/8** (value 0.25).
5. **Score:** (1 + xᵢ·x)² = 1 + 2xᵢ·x + (xᵢ·x)²; Σy = 0 and Σyx = 0 kill the first two; Σ yᵢ(xᵢ·x)² = 8x₁x₂ → **f(x) = ⅛·8x₁x₂ = x₁x₂, b = 0**.
6. **Check:** y f(x) = 1 at all four → **all four are SVs on the margin**. Only coordinate √2x₁x₂ is used, weight 1/√2 → ‖w‖² = Σα = **½**, street 2/‖w‖ = **2√2**.

sklearn `SVC(kernel="poly", degree=2, gamma=1, coef0=1, C=100)`: α·y = ±0.125, b = 0, scores (1, 1, −1, −1), Σα = 0.5, max |f − x₁x₂| over 2,000 points = 8.9e-16. Any C ≥ 0.125 gives the same answer (α = 1/8 is below the cap). Linear SVM: 0.5.

---

## 13. scikit-learn cheat sheet (Appendices C and D)

| Estimator | Tune | Defaults |
|---|---|---|
| `SVC` | C, gamma (rbf); degree, coef0 (poly) | kernel="rbf", C=1, gamma="scale" |
| `SVR` | C, gamma, epsilon; **scale y first** | rbf, C=1, epsilon=0.1 |
| `OneClassSVM` | nu, gamma (nu replaces C) | rbf, nu=0.5, gamma="scale" |

All three wrap **LIBSVM**. Useful attributes: `support_` (SV indices), `dual_coef_` (αᵢyᵢ for SVC, β for SVR), `intercept_` (b), `decision_function`.

**Gotchas:**
- `SVC(kernel="precomputed")`: you pass the Gram matrix; it **must be PSD**.
- `SVC(probability=True)` adds **Platt scaling** → slower training. Or use `CalibratedClassifierCV`.
- `kernel="sigmoid"` is offered but not a valid kernel in general.

**Troubleshooting:**

| Symptom | Likely cause → fix |
|---|---|
| CV accuracy ≈ chance for every C | γ far too large or features unscaled → scale, lower γ |
| Poor for every setting on raw features | Scale inside a Pipeline |
| Training takes forever | n too large → LinearSVC, SGDClassifier, trees, Nystroem |
| SVR underfits | ε and C in units of y → standardise y |
| `AttributeError` on `predict_proba` | `probability=True` or `CalibratedClassifierCV` |
| Odd boundary with a custom kernel | Check Gram matrix is PSD |

---

## 14. Key code (from the notebook)

```python
# Step 1: lift vs kernel (identical scores to ~1e-7)
lift = lambda a, r=0.5: np.c_[np.sqrt(2 * r) * a, a ** 2]
SVC(kernel="linear", C=1e6).fit(lift(z, 1), y)                      # lifted points in
SVC(kernel="poly", degree=2, gamma=1, coef0=1, C=1e6).fit(z[:, None], y)  # raw readings in
(2 * 3 + 1) ** 2, (2 * 3 + 0.5) ** 2                                  # K(2,3) = 49, 42.25

# Step 2: XOR, feature counts, PSD check
poly = SVC(kernel="poly", degree=2, gamma=1, coef0=1, C=100).fit(X_xor, y_xor)  # dual_coef_ = ±0.125
math.comb(64 + 3, 3)                                                  # 47905
eigvalsh(sigmoid_kernel(X5, X5, gamma=1, coef0=-1)).min()             # -78.7  -> not a kernel

# Step 3: gamma sweep + effective voters
for gamma in [0.01, 0.1, 1, 10, 100, 1000]:
    m = SVC(kernel="rbf", C=1, gamma=gamma).fit(Xm_tr, ym_tr)
    Kt = rbf_kernel(Xm_te, Xm_tr, gamma=gamma)
    voters = (Kt.sum(1) ** 2 / (Kt ** 2).sum(1)).mean()
    vote = m.decision_function(Xm_te) - m.intercept_[0]               # vote without b

# Step 4: tune C and gamma together on log grids
search = GridSearchCV(SVC(kernel="rbf"),
                      {"C": [0.1, 1, 10, 100, 1000], "gamma": [1e-5, 1e-4, 1e-3, 1e-2, 1e-1]},
                      cv=StratifiedKFold(5, shuffle=True, random_state=0)).fit(Xd_tr, yd_tr)
make_pipeline(StandardScaler(), SVC())                                # always scale for RBF
# with a pipeline the grid keys become "svc__C", "svc__gamma"

# Step 5: SVR and target scaling
m = SVR(kernel="rbf", C=10, gamma=1, epsilon=0.2).fit(x_tr[:, None], y_tr)  # 37 SVs, dual_coef_.sum() ≈ 0
TransformedTargetRegressor(regressor=make_pipeline(StandardScaler(), SVR()),
                           transformer=StandardScaler())
# nested CV: cross_val_score(GridSearchCV(ttr, {"regressor__svr__C": ...}), X, y, cv=outer)

# Step 6: cost and alternatives
make_pipeline(Nystroem(gamma=1/20, n_components=500), LinearSVC())
np.polyfit(np.log(ns), np.log(times), 1)[0]                           # exponent ≈ 1.8

# Step 7: one-class
OneClassSVM(kernel="rbf", gamma="scale", nu=0.05).fit(X_in)           # predict: +1 inlier, -1 outlier
```

### "Think" and "Try it yourself" exercises
- What would a degree-3 lift of 64 pixels cost? (47,905 features.)
- Rings needed x₁² + x₂², XOR needed x₁x₂: what would you add for two interleaved half-moons?
- Step 1 with r = 0: which coordinate does the kernel use, does it still separate? (Only z²; φ = (z²). Healthy z² ≤ 0.30, failing ≥ 1.44 → yes, still separable on these readings.)
- XOR with a degree-3 poly kernel: how many SVs?
- Find (C, γ) beating C = 1, γ = 1 on moons by CV; how much does test move?
- Sine noise 0.5: which ε is best now? (Expect ≈ noise level.)
- Fit OneClassSVM on one digit class, score the other nine as outliers.

---

## 15. Polls and quiz (with reasoning)

| # | Question | Answer | Why |
|---|---|---|---|
| Poll 1 | (1 + ab)² = φ(a)·φ(b): what is φ(z)? | **B: (√2·z, z²)** | 1 + 2ab + a²b²; constant coord dropped. A = r = ½ case |
| Poll 2 | C fixed, γ 1 → 1000 on moons | **B: train → 1.00, test falls** | Each point similar only to itself; 210/210 SVs; test 0.756 |
| Poll 3 | SVR, ε 0.05 → 0.4, C, γ fixed: SVs? | **A: fall** | More points inside tube have β = 0; 83 → 8 |
| Q1 | Degree-3 on 64 features = 47,905 features. Why is training quick? | **C: only inner products matter, K computes them from 64 inputs** | Nothing dropped (A) or stored sparse (B); not switched to linear (D). Pay instead for n × n Gram |
| Q2 | Digits, every γ = 0.1 cell ≈ 0.10 CV regardless of C | **B: γ far too large, memorises** | Gram ≈ identity; raising C didn't help (A); too-small γ is the other end (1e-5 → 0.23) |
| Q3 | 2 million rows, 30 numeric features: try first? | **D: linear model or tree ensemble, judged by CV** | Kernel SVC ≈ n²: 19 s at 64k → days at 2M; Gram can't be stored. Degree-5 poly (B) same cost; one-class (C) needs no labels |
| Extra (class) | 500k rows, mostly linear problem | **Linear SVM** | RBF only for smaller n |
| Extra (class) | House prices, small errors acceptable without penalty | **SVR** | ε-tube ignores small residuals |

---

## 16. Common traps and corrections

- **RBF ≠ plain weighted kNN.** SVM weights aren't normalised; far from all SVs the votes vanish and **b decides**. That's the large-γ failure mode.
- **Bigger γ ≠ better.** Train → 1.0 is the warning sign, not the goal. Same for huge C.
- **γ and C interact** (diagonal band): smaller γ needs larger C. Tune them **together**, on **log** grids.
- **σ = 1/√(2γ)** is the RBF bump *width*. (Transcript says "bump length epsilon = 1/√(2γ)"; it's **σ**, and ε is the SVR tube.)
- **ε and C in SVR are in the units of y** → standardise y, or defaults underfit badly (R² 0.157 vs 0.456).
- **Larger ε → fewer SVs**, not more.
- **r = 0** in the poly kernel drops all lower-order terms: often much worse.
- **The kernel trick doesn't make training free**: it removes the cost of the *features*, but you pay **n²** for the Gram matrix.
- **Sigmoid "kernel" is not PSD.** Prefer RBF.
- **Scaling hurts RBF most** (5.6 pts vs 2.3 for linear on breast cancer). Fit the scaler inside a Pipeline.
- Small test sets: 1 point = 0.011 on 90 points; don't over-read differences of 1–2 points.
- `gamma="scale"` ≠ `"auto"` on unscaled data (0.000432 vs 0.015625 on digits); equal after standardising.
- Transcript slips to ignore: "polynomial kernel is also called Gaussian" (it's RBF); Poll 3 stated as "0.5 to 0.4" (slide: 0.05 → 0.4).

---

## 17. Formula sheet

| Concept | Formula |
|---|---|
| Kernel | K(x, z) = φ(x)·φ(z) |
| Kernel dual | max Σαᵢ − ½ΣΣαᵢαⱼyᵢyⱼK(xᵢ, xⱼ), 0 ≤ αᵢ ≤ C, Σαᵢyᵢ = 0 |
| Kernel score | f(x) = Σ αᵢyᵢ K(xᵢ, x) + b |
| Offset | b = y_s − Σ αᵢyᵢK(xᵢ, x_s) (s a margin SV) |
| Polynomial | K = (γ x·z + r)^d; 1-D, d = 2: φ(z) = (√(2r)z, z², r) |
| # poly features | C(p + d, d) |
| RBF | K = exp(−γ‖x − z‖²), σ = 1/√(2γ) |
| RBF feature map (1-D, γ = ½) | φₙ(z) = e^(−z²/2) zⁿ/√(n!) |
| Taylor | eˣ = Σ xⁿ/n! |
| Effective voters | (ΣK)² / ΣK² |
| γ defaults | scale = 1/(p·Var(X)); auto = 1/p |
| Valid kernel | Gram G PSD: cᵀGc = ‖Φᵀc‖² ≥ 0 (Mercer) |
| ε-insensitive loss | L_ε(r) = max(0, \|r\| − ε) |
| SVR objective | ½‖w‖² + C Σ L_ε(yᵢ − f(xᵢ)) |
| SVR dual | max −½ΣΣβᵢβⱼKᵢⱼ − εΣ\|βᵢ\| + Σyᵢβᵢ; Σβᵢ = 0, \|βᵢ\| ≤ C; β = α − α* |
| SVR score | f(x) = Σ βᵢK(xᵢ, x) + b |
| One-class | f(x) = Σ αᵢK(xᵢ, x) − ρ; 0 ≤ αᵢ ≤ 1/(νn), Σα = 1 |
| ν property | share strictly outside ≤ ν ≤ share of SVs |
| Cost | train ≈ n²(–n³), memory n², predict ≈ #SV × p |

---

## 18. Glossary (from the flashcards, corrected)

- **SVM / SVC / SVR**: max-margin algorithm / its classifier / its regression variant (fits an ε-tube).
- **Kernel function**: similarity K(a, b) equal to a dot product in a (possibly huge) feature space.
- **Kernel trick**: computing those dot products straight from the original features, never building φ.
- **Polynomial kernel**: (γ a·b + r)^d (flashcard's "(a−b + r)*d" is a typo); interactions up to degree d.
- **Polynomial degree d**: highest interaction order. **Coefficient r (coef0)**: weights lower-order terms (r = 0 keeps only degree d).
- **RBF / Gaussian kernel**: exp(−γ‖a − b‖²); similarity by distance; infinite-dimensional feature space.
- **Gamma (γ)**: RBF scale; larger = more local influence (narrower bumps) = more overfitting risk.
- **C**: price of violations / cap on αᵢ (bump height); higher C = fewer training errors, less smooth.
- **Epsilon (ε)**: SVR tube half-width; residuals inside are ignored.
- **Margin**: distance from boundary to nearest points = 1/‖w‖ (street width 2/‖w‖).
- **Support vectors**: points on/inside the margin (SVC) or on/outside the tube (SVR); the only points with nonzero weight.
- **Gram matrix**: n × n table of K(xᵢ, xⱼ); must be PSD.
- **Hyperplane**: flat decision boundary (flat in feature space, curved in input space).
- **XOR problem**: 4 points no line separates; adding the product x₁x₂ makes them separable.
- **Taylor series**: function as an infinite sum of derivative terms; eˣ's series shows RBF is an infinite-dimensional dot product.
- **Weighted nearest neighbour**: the RBF "vote" picture, but SVM weights are *not* normalised.
- **Cross-validation**: k-fold splitting to choose C, γ, d, r, ε.
- **Overfitting**: memorising training data (train 1.0, test drops), e.g. huge γ.
- **Feature scaling**: needed for distance/penalty-based models (SVM, regularised linear/logistic regression, kNN); trees don't need it.
- **Time complexity**: kernel SVM ≈ n² (or worse); linear ≈ n; trees ≈ n log n.
- **Nystroem / RBFSampler**: approximate the kernel with explicit features → linear model at scale.
- **One-class SVM / ν**: unsupervised boundary around normal data; ν bounds the outlier share.
- **Random forest**: tree ensemble; strong on tabular data, cheap at scale, no scaling needed.
- **Logistic regression**: linear classifier with probabilities; comparable to linear SVC.

---

## 19. Logistics

- **Datasets used:** 12 sensor readings (Session 3); rings make_circles(300, noise 0.1, factor 0.4); moons make_moons(300, noise 0.25), 70/30 stratified split (210/90); digits 1,797 × 64, 75/25 stratified (1,347/450); breast cancer 569 × 30; diabetes 442 × 10; 20 Newsgroups 4 categories (same as Session 3); noisy sine; Gaussian blob for one-class. All numbers computed with scikit-learn 1.9.1; Colab may differ in the last digit, and timings depend on the machine.
- **Notebook plan (25 min):** 1 lift → kernel (4) · 2 rings, XOR, kernel identities (4) · 3 moons γ/C + who votes (4) · 4 digits grid + scaling (5) · 5 SVR ε-tube + target units (3) · 6 cost and choice (3) · 7 one-class ν (2). Cells marked **Check** assert your numbers match the slides.

- **Quiz 1**: start of **Session 5**, 15-min online MCQ, auto-graded, **covers Sessions 1–4**; best 3 of 4 quizzes count.
  Revise: S1 PCA (scaling, explained variance, choosing k, Pipelines) · S2 t-SNE/UMAP (perplexity, what plots show, embeddings as input) · S3 SVM I (margin, SVs, C, hinge vs log-loss, scaling) · **S4 SVM II (kernel trick, γ and C, SVR and ε, cost, choosing a model)**.
- **Next: Session 5, Model Evaluation I** (validation, leakage, tuning). Read Raschka (2018), *Model Evaluation, Model Selection, and Algorithm Selection in ML*, §1–3.
- **Assignment 1**: due Session 8. Instructor said it would appear on the dashboard after the Monday class and before Friday of the following week; the deadline is set from the release date. Practice-question answer key was shared, and the assignment will have similar questions.
- Some classes may be rescheduled or brought forward (instructor's schedule + tech fest); notices will follow.
- HTML simulators for C/γ, SVR ε-tube etc. are on the notice board (`Support_vector_machines_II__kernels_and_regression.html`).

**Conclusions (slide 49):**
1. A kernel is an inner product in a space we never build: it lifts the data without a bigger dataset, at the cost of an n × n Gram matrix.
2. An RBF score is a weighted vote of nearby SVs: γ sets how many vote, C how loud; tune both on log grids with scaled features, because a huge γ memorises.
3. SVR ignores points inside an ε-tube, and kernel SVMs cost about n²: compare with linear models and trees by cross-validation.

**References:** Boser, Guyon & Vapnik (1992) · Cortes & Vapnik (1995) · Drucker et al. (1997) SVR · Smola & Schölkopf (2004) SVR tutorial · Schölkopf et al. (2001) one-class · Mercer (1909) · Keerthi & Lin (2003) · Hsu, Chang & Lin (2003) practical guide · Rahimi & Recht (2007) random features · Williams & Seeger (2001) Nyström · ISLP Ch. 9 · Géron Ch. 5 · StatQuest SVM Parts 1–3 · sklearn SVM guide.
