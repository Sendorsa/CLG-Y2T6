# Recursion Revision — Lecture Notes

## 1. Course Overview

### Modules Covered
- **Recursion revision** — heavily used throughout the module
- **Maths** — counting, modular arithmetic (advanced concepts)
- **Binary Search Trees (BST)** — construction, editing, deletion
- **Advanced tree structures** — TreeMap, TreeSet (ordering in key-value pairs)
- **Tries** — optimized for string searching
- **Heaps** — used in Dijkstra's algorithm (priority queue implementation)
- **Greedy algorithms** — e.g., Kruskal's, Prim's. *"Take the best local decision that leads to global optimum"*
- **Backtracking** (next module) — brute force traversal when no optimal approach exists
- **Dynamic Programming** (next module) — optimization of backtracking via memoization
- **Graphs** (next module)

---

## 2. Grading & Attendance

| Component | Weightage |
|-----------|-----------|
| Midterm exam | **30%** |
| End-term exam | **40%** |
| Assignments (best 3 of 4 contests) | **30%** → best 3 contribute **75%** of the assignment weight |
| Note: PSP is practice-only, not graded | |

- **Attendance**: Minimum **75%–80%** required. Below threshold → grade downgrade per 10% gap.
- **Class participation**: Sleeping/distractions → **−15%** of overall score (≈ 1–3 grades).

---

## 3. Recursion Fundamentals

### The Base Case
Without a proper base case, recursion causes **stack overflow** (infinite function calls exhaust stack memory → runtime error).

**Wrong example — factorial:**
```java
// Missing/negative base case → infinite recursion
if (n == 1) return 1;          // misses n = 0
return n * factorial(n - 1);
```

- `0! = 1` must be handled.
- Each call creates a new **stack frame** holding local variables & state.
- Stack is **LIFO** (Last In, First Out).

---

## 4. Time vs Space Complexity in Recursion

### Key distinction:
| Concept | Definition |
|---------|-----------|
| **Time complexity** | Total number of function calls |
| **Space complexity** | **Maximum depth** the call stack ever reaches (NOT total calls) |

Because frames are **pushed and popped**, only active frames occupy space simultaneously.

### Examples:

#### (a) Factorial — `factorial(n)`
- **Time**: O(n) — n sequential calls
- **Space**: O(n) — max stack depth = n

#### (b) Fibonacci — naive `fib(n) = fib(n-1) + fib(n-2)`
- **Time**: O(2ⁿ) — exponential growth (each call branches into 2)
- **Space**: O(n) — *not* O(2ⁿ), because frames pop as they return

#### (c) Leaf removal in a tree — iterative-delete approach
- Calling `deleteLeaves()` repeatedly while root is leaf:
- **Time**: O(n²) — up to n iterations, each visits the tree
- **Space**: O(n) — only one recursive depth at a time

---

## 5. Short-Circuit Evaluation in Recursion

In recursive boolean functions, **short-circuit evaluation** terminates early without making further recursive calls once the left-hand condition evaluates to `false`.

```java
boolean check(int n) {
    return n > 5 && check(n - 1);   // if n <= 5, right side is never evaluated
}
```

---

## 6. Pass by Value in Java

- **Everything is passed by value** in Java (including references).
- Reassigning a parameter *inside* the function does **not** affect the caller's variable.
- Example: `root = root.left` inside a function won't change the caller's `root`.

**Fix:** Return the updated node and reassign at the call site:
```java
root.left = removeLeaves(root.left);
root.right = removeLeaves(root.right);
return root;   // ← must return to propagate changes
```
This also applies to linked list operations (head can change).

---

## 7. Problem: Remove Leaves of a Binary Tree (by Height) — O(n) Approach

### Insight
Nodes deleted in each iteration all share the **same height**:
- Iteration 1 → nodes at height **0** (leaf nodes)
- Iteration 2 → nodes at height **1** (become leaves after level 1 removed)
- Iteration k → nodes at height **k**

### Algorithm
1. Compute height of each node during a post-order traversal.
2. Group nodes by their height into `List<List<Integer>> result`.
3. No actual deletion needed — just return empty tree (`root.left = root.right = null`).

### Height calculation (edges):
- `null` → height **-1**
- Leaf node → height **0**
- Internal node → `1 + max(height(left), height(right))`

```java
List<List<Integer>> result = new ArrayList<>();

int getHeight(TreeNode root, List<List<Integer>> result) {
    if (root == null) return -1;
    
    int lh = getHeight(root.left, result);
    int rh = getHeight(root.right, result);
    int currentHeight = 1 + Math.max(lh, rh);
    
    // Ensure list has sub-list for this height
    if (result.size() <= currentHeight) {
        result.add(new ArrayList<>());
    }
    result.get(currentHeight).add(root.val);
    
    return currentHeight;
}
```

- **Time**: O(n) — visit every node once (post-order traversal)
- **Space**: O(n) — recursion stack + output list

---

## 8. Tower of Hanoi — Classic Recursion Problem

### Rules
1. Move **n** disks from **source** to **destination** pillar.
2. Use the **auxiliary** pillar for temporary storage.
3. Never place a **smaller disk below a larger** disk.
4. Only one disk moves at a time; always move the **topmost** disk.

### Number of Steps
- **n = 1** → 1 step
- **n = 2** → 3 steps (2² − 1)
- **n = 3** → 7 steps (2³ − 1)
- **n = k** → **2ᵏ − 1** steps
- n = 4 → **15** steps
- n = 5 → **31** steps

### General recurrence: T(n) = 2T(n−1) + 1

### Recursive Strategy (for n disks, source → destination via auxiliary):
```java
void solve(int n, String source, String dest, String aux) {
    if (n == 1) {
        System.out.println(source + " -> " + dest);
        return;
    }
    // Move n-1 disks to auxiliary
    solve(n - 1, source, aux, dest);
    
    // Move the largest disk to destination
    System.out.println(source + " -> " + dest);
    
    // Move n-1 from auxiliary to destination
    solve(n - 1, aux, dest, source);
}
```

- **Time**: O(2ⁿ) — exponential
- **Space**: O(n) — max recursion depth

---

### Example for Three Disks (step-by-step)

| Step | Move |
|------|------|
| 1 | Source → Destination |
| 2 | Source → Auxiliary |
| 3 | Destination → Auxiliary |
| 4 | Source → Destination |
| 5 | Auxiliary → Source |
| 6 | Auxiliary → Destination |
| 7 | Source → Destination |

---

## 9. Conclusion

The class emphasised the vital role of recursion and advanced data structures like binary search trees and tries in efficiently solving algorithmic problems. Mastery of these concepts involves understanding their theoretical underpinnings (time and space complexities), implementing them to tackle specific problems (Tower of Hanoi, leaf removal), and embracing the depth of recursive thinking. Continued practice sets the best groundwork for developing robust algorithmic solutions — foundational knowledge critical for cracking interviews at top-tier technology firms.

---

## 10. Key Takeaways

| Topic | Key Point |
|-------|-----------|
| Stack frames | Each call gets its own memory for local variables (LIFO) |
| Space complexity | Depends on **max stack depth**, not total calls |
| Pass by value | Java never changes caller's variable by reassigning a parameter |
| Tree modification in Java | Always **return the updated node** and reassign at call site |
| Leaf removal | Grouping by height → O(n) vs iterative deletion → O(n²) |
| Tower of Hanoi | Classic example of exponential recursion; 2ⁿ − 1 steps |
| Trust the recursion | Design recursive equation & base cases, then **assume** it works |
