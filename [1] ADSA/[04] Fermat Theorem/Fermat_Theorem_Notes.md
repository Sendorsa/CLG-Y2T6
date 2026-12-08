# ADSA 1 — Modular Arithmetic & Fermat's Little Theorem (2 Nov)

> Built from the class transcript, the board notes (PDF, 9 pages), `revision.txt` and `flashcards.csv`.

**Admin reminder from class:** finish the in-class problems in the **same day's lab**. Assignment tests are built from assignment and lab questions (PSP doesn't count toward grades), so a backlog hurts.

---

## 1. The Mod Operator

`a % n` gives the **remainder** of `a ÷ n`.

**How division gets the remainder:** subtract the **largest multiple of n that is ≤ a**. What's left is the remainder.

| Expression | Largest multiple of 9 ≤ a | Remainder |
|---|---|---|
| `60 % 9` | 54 | 60 − 54 = **6** |
| `−60 % 9` | **−63** (not −54, because −54 > −60) | −60 − (−63) = **3** |

**Key facts**
- A remainder is **never negative**.
- `a % n` always lies in **[0, n−1]**, whatever `a` is. That bounded output is why mod is everywhere in hashing and cryptography.

> ⚠️ **Code gotcha (not covered in class, but you'll hit it):** in Java and C++, `-60 % 9` returns **−6**, not the mathematical 3. To get the true remainder, use `((a % m) + m) % m`.

---

## 2. Why Mod Matters: Hash Maps

**Question:** how does a HashMap give O(1) insert and search when an array needs O(n) search, or O(log n) search with O(n) sorted inserts?

**Answer: a hash function.**
1. Back the map with an array of size `N` (indexes `0 … N−1`).
2. A **hash function** maps any key to an index in `[0, N−1]`. Mod is the simplest one, because its output is always in that range.
3. Store the entry at that index.

**Building better hash functions for a string like `"abc"`:**

| Version | Formula |
|---|---|
| Basic | `(a + b + c) % N` (sum of ASCII values) |
| Better (position-aware) | `(a·0 + b·1 + c·2) % N` |
| Even better (prime powers) | `(a·p⁰ + b·p¹ + c·p²) % N` |

**Collisions:** there are limited slots and unlimited keys, so two keys will sometimes get the same index (e.g. `h("abc") = h("xztp") = 3`).
- **Fix:** each slot holds the **head of a linked list** or the **root of a (balanced) binary tree**, and every key that hashes to that index goes in that structure.
- **Why it's still fast:** a good hash function spreads `Q` keys evenly, about `Q/N` per slot. With a balanced tree per slot, the worst case is **O(log(Q/N))**.

Mod also powers HashSet, TreeMap/TreeSet-style designs and much of cryptography.

---

## 3. Properties of Modular Arithmetic

```
(a + b) % M  = ((a % M) + (b % M)) % M
(a × b) % M  = ((a % M) × (b % M)) % M
(a − b) % M  = ((a % M) − (b % M) + M) % M      ← add M so the result can't go negative
(a^b)   % M  = ((a % M)^b) % M
```

**Why the power rule holds:** `a^b = a × a × … × a` (b times). Apply the multiplication rule b times to get `(a%M × a%M × … ) % M = (a%M)^b % M`.

### Division does NOT work this way ❌

```
(a / b) % M  ≠  ((a % M) / (b % M)) % M
```

Instead, rewrite division as multiplication by an inverse:

```
(a / b) % M  =  ((a % M) × (b⁻¹ % M)) % M
```

Here `b⁻¹ % M` is the **modular inverse** of b with respect to M. It is **not** the same as `1/b`.

---

## 4. Modular (Multiplicative) Inverse

| Term | Meaning |
|---|---|
| **Multiplicative inverse** | `a × b = 1` → `b = 1/a = a⁻¹` (plain reciprocal) |
| **Modular inverse** | `y` is the inverse mod of `x` w.r.t. `M` if **`(x · y) % M = 1`** |

- It is always defined **with respect to a specific M**. If `y` works for `M`, it may not work for some other modulus.
- It's **symmetric**: if `y` is the inverse of `x` mod M, then `x` is the inverse of `y` mod M.

### Worked examples (brute force: try x = 1, 2, 3, …)

| Find | Search | Answer |
|---|---|---|
| inverse of 3 w.r.t. 7 | `(3·x) % 7 = 1` | **x = 5** (15 % 7 = 1), so 3 is also the inverse of 5 |
| inverse of 10 w.r.t. 13 | `(10·x) % 13 = 1` | **x = 4** (40 % 13 = 1) |
| inverse of 6 w.r.t. 8 | `(6·x) % 8 = 1` | **Doesn't exist ❌**: both even, the remainder is always even |
| inverse of 6 w.r.t. 15 | `(6·x) % 15 = 1` | **Doesn't exist ❌**: gcd(6, 15) = 3 |

### Existence condition

> **The inverse of `a` mod `M` exists ⇔ `a` and `M` are co-prime, i.e. `gcd(a, M) = 1`.**

**Proof by contradiction:**
1. `a·x ≡ 1 (mod M)` means `(a·x) % M = 1`.
2. So `a·x = K·M + 1` for some quotient K, which gives **`a·x − K·M = 1`**.
3. Suppose `gcd(a, M) = d > 1`. Write `a = K₁·d` and `M = K₂·d`.
4. Then `a·x − K·M = K₁·d·x − K·K₂·d = d·(K₁·x − K·K₂)`.
5. That is `d` (an integer > 1) times an integer, so it **can never equal 1**. This contradicts step 2.
6. So an inverse can exist only when `gcd(a, M) = 1`. ∎

**Congruence (`≡`):** `A ≡ B (mod M)` means A and B leave the same remainder when divided by M.

---

## 5. Fast Exponentiation — `pow(a, n, p)` = aⁿ % p in O(log n)

**Idea:** halve the exponent each step.
- `a¹⁰⁰ = (a⁵⁰)²`, `a⁵⁰ = (a²⁵)²`
- Odd exponent: `a²⁵ = a · a²⁴ = a · (a¹²)²`, then `a¹² = (a⁶)²`, `a⁶ = (a³)²`, …
- The exponent halves every step, so it reaches 0 or 1 in **log n** steps, then the calls unwind.

```java
long pow(long a, long n, long p) {
    if (n == 0) return 1 % p;
    long half = pow(a, n / 2, p);
    long res = (half * half) % p;
    if (n % 2 == 1) res = (res * (a % p)) % p;
    return res;
}
```
**Time:** O(log n). Use `long` so `half * half` doesn't overflow before the mod.

**Why `% (10⁹ + 7)` in problems?** It keeps answers inside the integer range. 10⁹+7 is a large **prime**, which is what makes Fermat (below) usable.

---

## 6. Fermat's Little Theorem ⭐

For a **prime `p`** and an integer `a` **not divisible by p**:

```
aᵖ     ≡ a (mod p)
aᵖ⁻¹   ≡ 1 (mod p)        →   aᵖ⁻¹ % p = 1
aᵖ⁻²   % p = a⁻¹ % p      ← divide both sides by a
```

> **Modular inverse under a prime: `a⁻¹ ≡ aᵖ⁻² (mod p)`**. Compute it with `pow(a, p−2, p)` in **O(log p)**.

**Example:** `3⁻¹ mod 7 = 3⁵ mod 7 = 243 mod 7 = 5` ✅ (matches the brute-force result).

**DSA tip:** "p is prime" is a deliberate detail in the question, and it's the hint to use Fermat.

**Modulus not prime?** Fermat doesn't apply. Use the **Extended Euclidean Algorithm**, which works whenever `gcd(a, M) = 1`. It rarely shows up in DSA interviews but matters in competitive programming.

---

## 7. Problem: nCr % p (p prime)

```
nCr = n! / ((n−r)! · r!)

nCr % p = ( n! % p  ×  ((n−r)!)⁻¹ % p  ×  (r!)⁻¹ % p ) % p
        = ( n! % p  ×  ((n−r)!)^(p−2) % p  ×  (r!)^(p−2) % p ) % p
```
Brute-forcing the inverse of a huge factorial is impossible, so use Fermat.

### Step 1: factorials mod p, O(N)
```java
fact[0] = 1; fact[1] = 1;
for (int i = 2; i <= N; i++)
    fact[i] = (i * fact[i - 1]) % p;     // use long
```

### Step 2: inverse factorials

Option A: call `pow(fact[i], p−2, p)` for every i. That costs **O(N log p)**.

Option B (better): **one** pow call, then walk downwards.

**Key trick:** if you know `((x+1)!)⁻¹`, then
```
(x!)⁻¹ % p  =  ((x+1) × ((x+1)!)⁻¹) % p
```
**Why:** `1/9! = 10/(10 × 9!) = 10/10! = 10 × (10!)⁻¹`. Multiplying the larger inverse by the extra term gives the smaller one.

```java
invFact[0] = invFact[1] = 1;
invFact[N] = pow(fact[N], p - 2, p);          // O(log p), once
for (int i = N - 1; i >= 1; i--)
    invFact[i] = ((i + 1) * invFact[i + 1]) % p;   // O(1) each
```

### Step 3: answer each query in O(1)
```java
long nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] * invFact[r] % p * invFact[n - r] % p;
}
```
**Total:** O(N + log p) precompute, O(1) per query.

---

## 8. Exponent Reduction (Fermat on the power)

### Quiz: `3¹⁰⁰² % 11` (p = 11 is prime, so p − 1 = 10)
```
3¹⁰⁰² = (3¹⁰)¹⁰⁰ × 3²
      → ((3¹⁰ % 11)¹⁰⁰ % 11 × 3² % 11) % 11
      → (1¹⁰⁰ % 11 × 9 % 11) % 11          ← 3¹⁰ % 11 = 1 by Fermat
      = 9
```

**Generalising:** write `N = (p−1) + (p−1) + … + (p−1) + c`. Each `a^(p−1)` block becomes 1, and 1 × 1 × … = 1, so only `a^c` survives. Here `c = N % (p−1)` (e.g. `1002 = 10 + 10 + … (100 times) + 2`).

> **`aᴺ % p = a^(N % (p−1)) % p`** (p prime, a not divisible by p)

Use mod **p** on the base and mod **(p−1)** on the exponent.

---

## 9. Problem: a^(b!) % (10⁹+7)

**Given** a, b ≤ 10⁹. **Find** `a^(b!) % (10⁹+7)`.

b! overflows every data type, so you can't compute the exponent directly. 10⁹+7 is **prime**, so reduce the exponent with section 8:

```
a^(b!) % p  =  a^(b! % (p−1)) % p
```

```java
long factorial(long N, long m) {          // N! % m
    long fact = 1;
    for (long i = 2; i <= N; i++)
        fact = (fact * i) % m;            // long, or this overflows
    return fact;
}

long solve(long a, long b) {
    long p = 1_000_000_007L;
    long x = factorial(b, p - 1);         // O(b)  ← exponent taken mod (p−1)
    return pow(a, x, p);                  // O(log x)
}
```
**Time:** O(b) + O(log x) = **O(b)**.

> ⚠️ Edge case (not discussed in class): if `a % p == 0`, Fermat doesn't apply and the answer is 0. Handle it separately.

---

## 10. Problem: Excel Column Number → Title

`1 → A, 2 → B, …, 26 → Z, 27 → AA, 28 → AB, …, 52 → AZ, 53 → BA, …, 702 → ZZ, 703 → AAA`

**Examples:** `30 → AD`, `50 → AX`, `500 → SF`

**Board attempt: plain base-26 division**
```
26 | 500   remainder 6  → F
26 |  19   remainder 19 → S      read bottom-up → "SF" ✅ (happens to work)
   |   0
```
**Why plain base-26 fails in general:** it breaks whenever a remainder is 0. For example, `26 % 26 = 0` has no letter, but the answer should be `Z`. Excel columns form a **bijective base-26** system with digits 1–26 (A–Z) and **no zero**. The columns run in blocks: `A…Z`, then `AA…AZ`, `BA…BZ`, …, `ZA…ZZ`, then `AAA…`.

**Fix:** shift every digit down by one (`0→A, 1→B, …, 25→Z`) by doing **N − 1** before each mod and divide.

```java
String convertToTitle(int N) {
    String ans = "";
    while (N > 0) {
        char ch = (char) ((N - 1) % 26 + 'A');
        ans = ch + ans;          // prepend
        N = (N - 1) / 26;
    }
    return ans;
}
```

**Trace, N = 500:**
| N | (N−1) % 26 | char | next N = (N−1)/26 |
|---|---|---|---|
| 500 | 499 % 26 = 5 | F | 19 |
| 19 | 18 | S | 0 |
→ **"SF"**

**Reverse (title → number)** (mentioned in class as the easier version):
```java
int titleToNumber(String s) {
    int ans = 0;
    for (char c : s.toCharArray()) ans = ans * 26 + (c - 'A' + 1);
    return ans;
}
```

---

## 11. Cheat Sheet

| Concept | Formula / Rule | Complexity |
|---|---|---|
| Range of `a % n` | `[0, n−1]`, never negative | — |
| Safe subtraction | `((a%M) − (b%M) + M) % M` | — |
| Division under mod | `a × b⁻¹ (mod M)` | — |
| Inverse exists | `gcd(a, M) = 1` | — |
| Fermat | `aᵖ⁻¹ ≡ 1 (mod p)`, p prime, p ∤ a | — |
| Inverse, prime p | `a⁻¹ = aᵖ⁻² % p` | O(log p) |
| Inverse, any M | Extended Euclidean | O(log M) |
| Fast power | square and halve | O(log n) |
| Inverse factorial chain | `(x!)⁻¹ = (x+1)·((x+1)!)⁻¹` | O(1) each |
| nCr % p | `n! · (r!)⁻¹ · ((n−r)!)⁻¹` | O(N) precompute, O(1) query |
| Exponent reduction | `aᴺ % p = a^(N % (p−1)) % p` | — |
| Excel title | `(N−1) % 26`, then `N = (N−1)/26` | O(log₂₆ N) |

---

## 12. Quick Self-Test

1. `−60 % 9`? → **3**
2. Inverse of 3 mod 7? → **5**
3. Inverse of 10 mod 13? → **4**
4. Does the inverse of 6 mod 15 exist? → **No**, gcd = 3
5. Why can't you write `(a/b) % M = (a%M / b%M) % M`? → Division doesn't distribute over mod. Multiply by `b⁻¹ mod M` instead.
6. `3¹⁰⁰² % 11`? → **9**
7. Given `(10!)⁻¹ % p = x`, find `(9!)⁻¹ % p`. → **`(10 · x) % p`**
8. What's the time complexity of `pow(a, n, p)`, and why? → **O(log n)**, because the exponent halves each call
9. Column title for 50? → **AX**. For 500? → **SF**
10. Inverse mod when M isn't prime? → **Extended Euclidean Algorithm** (needs gcd = 1)
