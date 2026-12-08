# ADSA 2: Combinatorics Basics (30 Oct)

> Built from the class transcript, the board notes (PDF), `revision.txt` and `flashcards.csv`.

**Plan for the class:** finish **Tower of Hanoi**, brush up on **counting** (only what's needed to count iterations later, especially in **backtracking**, not JEE-level maths), then two problems: **Pascal's Triangle** and **Grid Unique Paths**.

---

## 1. Tower of Hanoi (TOH)

### Problem
- 3 pillars: **Source (A)**, **Auxiliary/helper (B)**, **Destination (C)**. `n` disks of different sizes are stacked on the source, largest at the bottom.
- Move the whole stack to the destination. The rules:
  1. Move only **one disk at a time**.
  2. You can only take the **top** disk of a pillar.
  3. **Never place a larger disk on a smaller one.**

### Key Insight
- The **largest disk must be the bottom-most disk** on the destination.
- To move it, two things must hold: (a) it must be the only disk left on the source, and (b) the destination must be **empty**.
- So first move the top `n−1` disks **source → auxiliary**, using the destination as a temporary helper. That's the **same problem with n−1 disks** → recursion.

### The 3 Steps
1. `TOH(n−1, src → aux, using dest)`: clears the way.
2. Move disk `n`: **src → dest** (this one you print yourself).
3. `TOH(n−1, aux → dest, using src)`: stacks the rest on top.

**Trust the recursion:** assume each recursive call does its job completely. Inside the current frame, `src`/`dest`/`aux` don't change, because they're **passed by value**.

```java
void TOH(int n, char src, char dest, char aux) {
    if (n == 0) return;                       // base case: no disks, nothing to do
    TOH(n - 1, src, aux, dest);               // 1. top n-1: src -> aux
    System.out.println(src + " -> " + dest);  // 2. largest disk: src -> dest
    TOH(n - 1, aux, dest, src);               // 3. n-1 disks: aux -> dest
}
// Call: TOH(n, 'A', 'C', 'B');
```
- If the question asks for the **list of moves** instead of printing them, append each move to a list. The base case then just returns.
- **Alternate base case** (used in `revision.txt`): stop at `n == 1` and move that single disk directly. Both versions give the same moves; `n == 0` is simpler because it needs no special print.

```python
def hanoi(n, source, destination, auxiliary):
    if n == 1:
        print(f"Move disk 1 from {source} to {destination}")
        return
    hanoi(n-1, source, auxiliary, destination)
    print(f"Move disk {n} from {source} to {destination}")
    hanoi(n-1, auxiliary, destination, source)
```

### Dry run (n = 3, A → C using B)
| # | Move | Note |
|---|---|---|
| 1 | A → C | |
| 2 | A → B | |
| 3 | C → B | top 2 disks are now on B |
| 4 | **A → C** | largest disk placed |
| 5 | B → A | |
| 6 | B → C | |
| 7 | A → C | done |

Board states: `[3 disks on A]` → `[big on A, 2 on B]` → `[2 on B, big on C]` → `[all on C]`.

> **Homework from class:** dry-run n = 3 yourself using **function frames**, like the factorial dry-run. n = 4 gives 15 moves and n = 5 gives 31, too long to do by hand.

### Complexity
- **Moves:** `T(n) = 2·T(n−1) + 1` → **2ⁿ − 1** moves (3 → 7, 4 → 15, 5 → 31).
- **TC: O(2ⁿ)**. Each call spawns **2 calls on n−1**, so the recursion tree doubles every level:
  ```
          N
       /     \
     N-1     N-1
    /  \     /  \
  N-2 N-2  N-2  N-2   ...
  ```
  - It's a *perfect* exponential, **worse than Fibonacci**. In Fibonacci one branch is `n−2`, so some branches end early. Here every branch goes all the way down to depth n.
  - It can be proved formally using substitution on the recurrence (to be covered later).
- **SC: O(n)**: the maximum recursion depth is n (n → n−1 → … → 0).

---

## 2. Counting Fundamentals

### 2.1 Basic Choices: T/F Questions
**Q: 3 True/False questions. How many ways can you answer them?**
- Each question has 2 choices, and you answer Q1 **and** Q2 **and** Q3 → `2 × 2 × 2 = 8`.

```
TTT  TTF  TFT  TFF  FTT  FTF  FFT  FFF
```

### 2.2 Subarray vs Subsequence vs Subset
| Term | Contiguous? | Relative order kept? | Duplicates allowed? |
|---|---|---|---|
| **Subarray** | ✅ Yes | ✅ Yes | ✅ (if the array has them) |
| **Subsequence** | ❌ No | ✅ **Yes** | ✅ Yes |
| **Subset** | ❌ No | ❌ Order doesn't matter | ❌ No (it's a set) |

- **Subsequence**: delete some, all or none of the elements and keep the relative order of what's left.
  - Array `[1, 3, 8, 6, 5, 5]` → `[1,8,5]` ✓, `[1]` ✓, `[3]` ✓, `[3,5]` ✓, `[3,8,6]` ✓, `[5,5]` ✓ (a valid subsequence, but **not** a valid subset because of the duplicate).
- Every subarray is a subsequence. The reverse isn't true.
- The **array itself** is a subsequence (delete nothing), and so is the **empty** one (delete everything).
- In problem solving, "subsequence" and "subset" are often used **interchangeably**, but mathematically they differ.

### 2.3 Number of Subsequences = 2ⁿ
- For each element there are 2 choices: **pick it or don't pick it**. That's the same as a T/F question.
- `n` elements → `2 × 2 × … × 2` = **2ⁿ** subsequences.

`[1, 2, 3]`:
| Choice | Subsequence | Choice | Subsequence |
|---|---|---|---|
| T T T | [1,2,3] | F T T | [2,3] |
| T T F | [1,2] | F T F | [2] |
| T F T | [1,3] | F F T | [3] |
| T F F | [1] | F F F | [] |

### 2.4 Generating All Subsequences with Bitmasks
- Replace T/F with **1/0**. With n bit positions you get 2ⁿ distinct numbers, from `0` to `2ⁿ − 1`.
- Each number is a **bitmask**: bit `i` set → pick `arr[i]`, bit unset → skip it.

| Number | Bits | Subsequence of [1,2,3] |
|---|---|---|
| 0 | 000 | [] |
| 1 | 001 | [1] |
| 2 | 010 | [2] |
| 3 | 011 | [1,2] |
| … | … | … |
| 7 | 111 | [1,2,3] |

```java
void printSubsequences(int[] arr) {
    int n = arr.length;
    for (int mask = 0; mask < (1 << n); mask++) {     // 0 .. 2^n - 1
        List<Integer> sub = new ArrayList<>();
        for (int i = 0; i < n; i++)
            if (((mask >> i) & 1) == 1) sub.add(arr[i]); // bit i set -> pick arr[i]
        System.out.println(sub);
    }
}
```
- **TC: O(n · 2ⁿ)**: 2ⁿ masks, each checking n bits. (This is implemented properly in a later class.)

### 2.5 Rule of Product (AND) and Rule of Sum (OR)
> **AND → multiply. OR → add.**

**Q: 10 pens and 7 notebooks. How many pen–notebook pairs?**
- Each pen can pair with any of the 7 notebooks: pick a pen **AND** a notebook → `10 × 7 = 70`.

**Q: Hyderabad → Mumbai has 3 roads, Mumbai → Delhi has 4 roads. You must go via Mumbai.**
- H→M **AND** M→D → `3 × 4 = 12`.

**Q: Same, but you can also go via Nagpur (H→N: 2 roads, N→D: 3 roads).**
- (Via Mumbai) **OR** (via Nagpur) → `3×4 + 2×3 = 12 + 6 = 18`.

---

## 3. Permutations (Arrangements: order matters)

### 3.1 n things in n positions = n!
**Q: Arrange `a, b, c` (3 positions).**
```
abc  acb  bac  bca  cab  cba     → 6 = 3 × 2 × 1
```
- First position: n choices, second: n−1, …, last: 1 → **n!**
- ⚠ The question "how many ways to arrange 3 chars?" is **incomplete** until you know the number of **positions**. The answer changes with it.
- **n! means the number of ways to arrange n distinct elements.** It happens to equal 1×2×…×n, but the *meaning* is arrangements.

### 3.2 Why 0! = 1
- If you read n! as a product, 0! looks like it "should" be 0.
- But n! counts **arrangements**: there is **exactly one** way to arrange nothing, which is doing nothing. (Same idea as the empty subsequence.) So **0! = 1**.

### 3.3 n things in r positions = ⁿPᵣ
| Setup | Count |
|---|---|
| 5 elements, 2 positions | 5 × 4 = **20** |
| 5 elements, 3 positions | 5 × 4 × 3 = **60** |
| n elements, 3 positions | n(n−1)(n−2) |
| n elements, 4 positions | n(n−1)(n−2)(n−3) |
| n elements, **r** positions | n(n−1)(n−2)…(**n−r+1**) |

Multiply and divide by `(n−r)!` to complete the factorial:

$$ {}^nP_r = n(n-1)\cdots(n-r+1) = \frac{n!}{(n-r)!} $$

---

## 4. Combinations (Selections: order doesn't matter)

### 4.1 From ⁿPᵣ to ⁿCᵣ
**Q: Select 3 cricketers out of 4 (P1–P4).**
- ❌ A common wrong answer is **24**. That's ⁴P₃, which counts **arrangements**.
- Only 4 distinct **selections** exist: `{P1,P2,P3}`, `{P1,P2,P4}`, `{P2,P3,P4}`, `{P1,P3,P4}`.
- Each selection of 3 was counted **3! = 6 times** among the arrangements (P1P2P3, P1P3P2, P2P1P3, …).
- So divide out the over-count: `24 / 3! = 4` ✓

$$ {}^nC_r = \frac{{}^nP_r}{r!} = \frac{n!}{r!\,(n-r)!} $$

**Example:** choose 2 of 4 → ⁴C₂ = 4! / (2!·2!) = 24 / 4 = **6** → {12, 13, 14, 23, 24, 34}.

### 4.2 Special values
| Value | Meaning | Result |
|---|---|---|
| ⁿC₀ | ways to select **nothing** (the empty subset) | **1** |
| ⁿC₁ | ways to select 1 of n | **n** (= n!/((n−1)!·1!)) |
| ⁿCₙ | select all (the whole array) | **1** |

### 4.3 Sum of a row = 2ⁿ
$$ {}^nC_0 + {}^nC_1 + {}^nC_2 + \dots + {}^nC_n = 2^n $$
- ⁿCₖ = the number of subsequences of **size k** (ⁿC₀ → `[]`, ⁿC₁ → `[1],[2],…`, ⁿC₂ → `[1,2],[1,3],…,[2,3],…`).
- Adding over every size gives the **total number of subsequences = 2ⁿ**.

### 4.4 Symmetry
$$ {}^nC_r = {}^nC_{n-r} $$
- Choosing **r to keep** is the same as choosing **n−r to discard**.

### 4.5 Pascal's Identity (recursive nCr) ⭐
Look at the last element `aₙ`. There are 2 choices (**OR** → add):
- **Pick it** → choose the remaining r−1 from n−1 → `ⁿ⁻¹Cᵣ₋₁`
- **Don't pick it** → still choose r from n−1 → `ⁿ⁻¹Cᵣ`

$$ {}^nC_r = {}^{n-1}C_{r-1} + {}^{n-1}C_r $$

As a recursive function: `f(n, r) = f(n−1, r−1) + f(n−1, r)`, with base cases `f(n, 0) = 1` and `f(n, n) = 1`.

```java
int nCr(int n, int r) {
    if (r == 0 || r == n) return 1;
    return nCr(n - 1, r - 1) + nCr(n - 1, r);
}
```
> This "pick / don't pick" pattern is the core of **backtracking** and **DP** later on.

---

## 5. Problem: Pascal's Triangle

**Print the triangle for a given n.** Row `i` contains `ⁱC₀, ⁱC₁, …, ⁱCᵢ`.

```
row 0:         1                 0C0
row 1:        1 1                1C0 1C1
row 2:       1 2 1               2C0 2C1 2C2
row 3:      1 3 3 1              3C0 3C1 3C2 3C3
row 4:     1 4 6 4 1             4C0 4C1 4C2 4C3 4C4
```

### Approach 1: Formula for each entry → **O(n³)**
- Compute `n! / ((n−r)! r!)` for each of the ~n² entries. Each factorial is **O(n)** → O(n³) total. (Factorials also overflow quickly.)

### Approach 2: Pascal's Identity, row by row → **O(n²)** ✅
- Store the values in an `(n+1) × (n+1)` matrix `C`.
- The first column `C[i][0]` (ⁱC₀) and the diagonal `C[i][i]` (ⁱCᵢ) are always **1**, so hardcode them.
- Every other cell = **cell above + cell above-left**. Both are already filled in the previous row, so you don't need any recursion:
  - ²C₁ = ¹C₁ + ¹C₀
  - ³C₁ = ²C₁ + ²C₀
  - ³C₂ = ²C₂ + ²C₁

```java
int[][] pascal(int N) {
    int[][] C = new int[N + 1][N + 1];
    for (int i = 0; i <= N; i++) {
        C[i][0] = 1;
        C[i][i] = 1;
        for (int j = 1; j < i; j++)
            C[i][j] = C[i - 1][j] + C[i - 1][j - 1];
    }
    return C;
}
```
- **TC: O(n²)**: n² cells, each a single O(1) addition. This is optimal because you must fill all n² values anyway. A HashMap or other tricks only change constant factors, not the complexity.
- **SC: O(n²)** for the matrix.

---

## 6. Problem: Grid Unique Paths

**Given an N × M grid, start at `(0,0)`. From any cell you can go only Right or Down. Count the paths to `(N−1, M−1)`.**
- Two paths are different if at least one cell differs.

### Approach 1: Combinatorics (no obstacles)
- Every path, whatever its shape, needs exactly **M−1 rights** and **N−1 downs** → **M+N−2** moves in total.
- A path is decided by choosing **which** of those moves are rights (or which are downs):

$$ \text{paths} = {}^{M+N-2}C_{M-1} = {}^{M+N-2}C_{N-1} $$

- ⚠ This **breaks when some cells are blocked**, because some of those paths become invalid.

### Approach 2: Recursion / DP (also works with blocked cells) ✅
- The end cell `E` can only be reached in one step from **X = the cell above** or **Y = the cell to the left**.
- If there are `a` ways S→X and `b` ways S→Y, then each has exactly one step to E, and it's X **OR** Y → **a + b**.
- The same logic applies to every cell:

$$ \text{ways}(i, j) = \text{ways}(i-1, j) + \text{ways}(i, j-1) $$

- **Base cases:** the first row and first column are all **1** (you can only keep going right / keep going down). A **blocked cell = 0** ways.

DP table (no blocks). The top-left cell is S, and every other cell = top + left:
```
 S  1  1  1  1
 1  2  3  4  5
 1  3  6 10 15
 1  4 10 20 35
 1  .  .  .  .
 1  .  .  .  E
```
(It's Pascal's triangle rotated: the same identity.)

**Recursive version**
```java
int ways(int i, int j) {                 // ways to reach (i, j) from (0, 0)
    // with obstacles: if (blocked[i][j]) return 0;
    if (i == 0 || j == 0) return 1;      // first row / column
    return ways(i - 1, j) + ways(i, j - 1);
}
// answer = ways(N-1, M-1)
```
- Plain recursion recomputes the same cells many times → exponential. Store the results to fix that (DP, next module).

**Iterative version (DP table)**
```java
int uniquePaths(int N, int M) {
    int[][] dp = new int[N][M];
    for (int i = 0; i < N; i++) dp[i][0] = 1;
    for (int j = 0; j < M; j++) dp[0][j] = 1;
    for (int i = 1; i < N; i++)
        for (int j = 1; j < M; j++)
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];   // blocked -> set dp[i][j] = 0
    return dp[N - 1][M - 1];
}
```
- **TC: O(N·M)**, **SC: O(N·M)**.
- With obstacles, a blocked cell in the first row or column also makes every cell **after it** in that row or column 0.

> **Practice from class:** implement this problem **both ways**, recursive (with base case) and iterative (matrix). The class ended with a lab on these problems.

---

## 6.5 Key Terms (from the flashcards)
| Term | Definition |
|---|---|
| Recursion | A function solves a problem by calling itself on smaller subproblems |
| Base case | The condition where recursion stops without further calls (e.g. `n == 0`) |
| Recursion tree | A diagram of how the calls branch at each level down to the base case |
| Function frame | A call-stack record holding one call's parameters and local variables |
| Pass by value | Parameters are copied, so changes inside a call don't affect the caller |
| Auxiliary pillar | The helper pillar that holds disks while the largest disk moves |
| Time complexity | How the number of operations grows with the input size |
| Space complexity | Memory used; for recursion, the **maximum depth** of calls |
| Bitmask | An integer whose set bits mark which elements are selected |
| Blocked cells | Cells you can't enter. They break the closed-form formula, so you need the DP table |

---

## 7. Formula Cheat Sheet

| Concept | Formula / Fact |
|---|---|
| AND (sequential steps) | multiply |
| OR (alternatives) | add |
| Subsequences / subsets of n | 2ⁿ |
| Arrange n in n spots | n! (0! = 1) |
| Arrange n in r spots | ⁿPᵣ = n! / (n−r)! |
| Choose r of n | ⁿCᵣ = n! / (r!(n−r)!) = ⁿPᵣ / r! |
| ⁿC₀, ⁿC₁, ⁿCₙ | 1, n, 1 |
| Symmetry | ⁿCᵣ = ⁿCₙ₋ᵣ |
| Pascal's identity | ⁿCᵣ = ⁿ⁻¹Cᵣ₋₁ + ⁿ⁻¹Cᵣ |
| Row sum | Σ ⁿCₖ = 2ⁿ |
| Grid paths N×M | ⁽ᴹ⁺ᴺ⁻²⁾C₍ᴹ⁻¹₎ |
| TOH moves / TC / SC | 2ⁿ−1 / O(2ⁿ) / O(n) |
| Pascal's triangle | O(n²) via identity (O(n³) via formula) |

---

## 8. Quick Self-Test
1. Why must the destination pillar be empty when the largest disk moves? → It has to be the bottom-most disk.
2. Why is TOH worse than Fibonacci's recursion? → Both branches go to depth n, so the tree is a full binary tree.
3. Is `[5,5]` a subsequence of `[1,3,8,6,5,5]`? A subset? → Subsequence yes, subset no (duplicates).
4. Pick 3 of 4 players. Why is 24 wrong? → It counts arrangements. Divide by 3! → 4.
5. What's ⁿC₀ and why? → 1: there's one way to select nothing (the empty subset).
6. Derive Pascal's identity in one line. → Last element: pick it (ⁿ⁻¹Cᵣ₋₁) OR skip it (ⁿ⁻¹Cᵣ).
7. Why does ⁽ᴹ⁺ᴺ⁻²⁾Cᴹ⁻¹ fail for grids with obstacles? → Some of the counted paths pass through blocked cells. Use the DP instead.
8. Paths in a 4×5 grid? → ⁷C₄ = 35 (matches the DP table).
