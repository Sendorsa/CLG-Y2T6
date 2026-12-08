# ADSA 1 — Recursion Revision (29 Oct)

> Built from the class transcript, the board notes (PDF), `revision.txt` and `flashcards.csv`.

---

## 0. Course Overview (Module Roadmap)

**This module:** Recursion revision → Combinatorics → Modular arithmetic → **BST** → TreeMap / TreeSet → **Tries** → **Heaps** (Priority Queue) → **Greedy** → **Backtracking** (4 classes, hardest topic).
**Next module:** Dynamic Programming (backtracking + storing results so a path is never re-explored), Graphs, more.

| Topic | One-liner |
|---|---|
| Combinatorics / Modular arithmetic | Discrete-maths counting and advanced mod properties, used to optimize code |
| BST | Binary tree optimized for **searching**: construct, edit, delete, interview problems |
| TreeMap / TreeSet | Like HashMap / HashSet, but keep entries **ordered** (tree-based) |
| Tries | Tree optimized for **string searching** |
| Heap | Tree behind a **Priority Queue**, e.g. picking the min-weight edge each step in Dijkstra |
| Greedy | Take the locally best choice each step, which leads to the global best (e.g. **Dijkstra**, **Prim's**) |
| Backtracking | Brute-force exploration of all paths, undoing choices at dead ends |

**Why backtracking is hard:** often no optimal strategy exists (e.g. "is there a path from A to B with no map?"). You must brute-force every path and backtrack from dead ends, and writing that brute force correctly takes practice.

**Grading**
| Component | Weight |
|---|---|
| Assignments (4 contests, **best 3** count) | 30% |
| Mid-term | 30% |
| End-term | 40% |

- PSP is **not** counted (practice only). Contest questions come from the assignment section.
- Attendance: min **75%**; each 10% below → one grade down.
- Participation penalty: sleeping or doing other things in class → **−15%** of the total score.
- Labs: **no AI**, not even for hints or debugging. Debugging your own code is the skill being built.
- In class: you're expected to **attempt** every problem in the time given. A brute-force idea, or even no idea, is fine as long as you're working on it.

---

## 1. Recursion Basics

- **Recursion**: a function calls itself to solve smaller instances of the same problem.
- **Base case**: the condition where the function stops recursing and returns directly.
- **Trust the recursion**: assume the recursive call returns the correct answer for the smaller input. Build the current step on that, then add base cases and edge cases. For real problems you can't dry-run a huge recursion tree, so this step is essential.

### Factorial
`N! = N × (N−1)!`, and `0! = 1`

```java
int fact(int n) {
    if (n == 0) return 1;      // base case
    return n * fact(n - 1);
}
```
- **TC:** O(n) **SC:** O(n) (recursion stack)

**⚠ Bug from the board:** with base case `if (n == 1) return 1`, calling `fact(0)` → `fact(-1)` → `fact(-2)` → … never hits the base case. It doesn't loop forever: it crashes with a **StackOverflowError** once the stack memory runs out. Always check that **every valid input** (including 0) reaches a base case.

---

## 2. The Call Stack

- A region of RAM called the **stack** stores **function frames**. A frame is one call's local variables and state.
- This applies to every function call, not only recursion. When `A` calls `B`, A's frame is kept so its state can be restored when `B` returns.
- **LIFO**: the latest call is on top. When it returns, its frame is **popped**.
- **Stack overflow**: recursion depth exceeds the stack memory the OS allocated.
- ⇒ Every recursive program has a **hidden space cost**: the stack space.

`fact(3)` → `fact(2)` → `fact(1)`: 3 calls, max stack size 3.

---

## 3. Time & Space Complexity of Recursion

**Recursion tree**: a diagram where each recursive call is a node and its sub-calls are its children. Use it to count calls (time) and measure depth (space).

| | Rule |
|---|---|
| **Time** | (number of calls) × (work per call, excluding recursive calls) |
| **Space** | **maximum depth** of the recursion tree. It is *not* the total number of calls |

### Fibonacci (the classic example)
```java
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```
- Recurrence: `T(N) = T(N−1) + T(N−2)`. Each call branches into 2, so the number of calls grows like 1, 2, 4, 8, 16 …
- **TC: O(2ⁿ)**: about 2ⁿ calls × O(1) work each. The exact count is lower because not every branch reaches full depth, but the *growth rate* is exponential.
- **SC: O(n)**, not O(2ⁿ). Calls return and get **popped**, so only one root-to-leaf path is on the stack at a time.

Stack trace for `fib(4)`: push f(4) → push f(3) → push f(2) → f(1) returns → f(0) returns → **pop f(2)** → f(1) returns → **pop f(3)** → push f(2) (right subtree) … The maximum depth is about n.

```
              f(4)
           /        \
        f(3)        f(2)
       /    \      /    \
    f(2)   f(1)  f(1)  f(0)
   /    \
 f(1)  f(0)
```

---

## 4. Pass by Value vs Pass by Reference (Java)

- **Pass by value**: a **copy** of the argument goes into the callee's frame. Changing it inside the function doesn't affect the caller's variable. The copy is discarded when the frame is popped.
  ```java
  int a = 10;
  f(a);          // inside f, a = 8 changes only the copy
  // a is still 10 here
  ```
- **Pass by reference**: the memory address is passed, so the callee can modify the original.
- **Java is ALWAYS pass by value.**
  - Primitives: the value is copied.
  - Objects/arrays/lists: the **reference is copied**. So:
    - `list.set(i, x)` / `arr[i] = x` inside the function → **visible** to the caller (same object).
    - `list = null` / `list = new ArrayList<>()` inside the function → **not visible** (only the local copy of the reference changes).
- This is why tree functions **return the new root** and the caller reassigns it (`root.left = f(root.left)`). Setting `root = null` inside a function does nothing to the caller's `root`.

---

## 5. Quiz Questions

### Q1: Print before and after the recursive call
```java
void f(int n) {
    if (n == 0) return;
    System.out.print(n);
    f(n - 1);
    System.out.print(n);
}
// f(3)  →  3 2 1 1 2 3
```
**Why:** the first print runs on the way **down** (3, 2, 1). `f(0)` returns. Then each paused frame resumes and prints its **own** `n` on the way **up** (1, 2, 3). `n` is unchanged because it is passed by value.

### Q2: Static counter + short-circuit
```java
static int c = 0;
boolean check(int n) {
    c++;
    if (n == 0) return false;
    return n > 5 && check(n - 1);
}
// check(8)  →  c = 4
```
| Call | c after `c++` | `n > 5`? |
|---|---|---|
| check(8) | 1 | true → call check(7) |
| check(7) | 2 | true → call check(6) |
| check(6) | 3 | true → call check(5) |
| check(5) | 4 | **false** → `check(4)` is **never called** |

- **Static variable**: one shared class-level memory location, so changes persist across all recursive calls.
- **Short-circuit evaluation:**
  - `A && B`: if A is **false**, B is skipped.
  - `A || B`: if A is **true**, B is skipped.

---

## 6. Problem: Recursively Remove All Leaves of a Binary Tree

**Terms:** a **binary tree** has nodes with at most 2 children (left, right). A **leaf** has no children.

**Task:** repeatedly remove all current leaves until only the root remains. Return a `List<List<Integer>>`: the leaves removed in each round.

```
        1
       / \          round 1: remove [4, 5, 3]
      2   3         round 2: remove [2]
     / \            remaining: 1
    4   5           output: [[4,5,3], [2]]
```

Bigger board example:
```
            11
          /    \
        6        15
       / \      /  \
      2   9    7    21
         /         /
        13        18
                 /
                16
Output: [[2,13,7,16], [9,18], [6,21], [15]]   → root 11 remains
```

### Helper: delete the current leaves once (pre-order)
```java
TreeNode deleteLeaves(TreeNode root) {
    if (root == null) return null;
    if (root.left == null && root.right == null) return null;  // leaf → remove
    root.left  = deleteLeaves(root.left);
    root.right = deleteLeaves(root.right);
    return root;
}
```
- **TC:** O(N) **SC:** O(N) (worst case: skewed tree, depth = N)
- It returns the new subtree and the caller reassigns it, because Java is pass by value (see §4).
- The `root == null` check must come **first**. Reading `root.left` on a null reference throws a **NullPointerException**. The same rule applies to any field or method access on `null`.
- The removal is recursive, but the code can be iterative or recursive. Either is allowed.

### Approach 1: Brute force
Call `deleteLeaves` in a loop until the root becomes a leaf, recording the deleted nodes each round.
- **TC: O(N²)**. In a **skewed tree** (every node has one child), each round removes only 1 node, so there are N rounds × O(N) each.
- **SC: O(N)**. The calls run one after another, not nested, so only one call's stack is in use at a time.

### Approach 2 (Optimal): Group nodes by height
**Key insight:** the round in which a node is removed = **its height**.
- **Height** = max number of edges from the node down to a leaf. A leaf has height 0 and `null` has height −1. Height can also be counted in **nodes**; this problem uses **edges**, so the example tree's height is 4.
- `height(node) = 1 + max(height(left), height(right))`
- Leaves (height 0) go in round 0. Height-1 nodes become leaves after that, so they go in round 1, and so on.

Heights in the example: 2, 13, 7, 16 → 0 · 9, 18 → 1 · 6, 21 → 2 · 15 → 3 · 11 → 4

So you don't delete anything. Run the normal **height function** and drop each node into `result[height]` (a "height map").

```java
int height(TreeNode root, List<List<Integer>> result) {
    if (root == null) return -1;

    int leftHt  = height(root.left,  result);
    int rightHt = height(root.right, result);
    int currHt  = 1 + Math.max(leftHt, rightHt);

    if (currHt == result.size())          // this height's list doesn't exist yet
        result.add(new ArrayList<>());
    result.get(currHt).add(root.val);

    return currHt;
}
```
- Post-order traversal: children are processed before the parent, so lists are created in increasing height order. That makes `currHt == result.size()` the correct check.
- The list index acts as the key. A `HashMap<Integer, List<Integer>>` (height → nodes) works too.
- The root ends up in the last list. Drop that list if the output should stop when only the root remains. Then set `root.left = root.right = null` to get the final tree.
- **TC: O(N)**: one traversal with O(1) extra work per node. **SC: O(N)**: recursion depth plus output.

---

## 7. Problem: Tower of Hanoi

**Setup:** 3 pillars: **Source (S)**, **Auxiliary (A)**, **Destination (D)**. N disks on S, largest at the bottom.
**Rules:** move one disk at a time (always the top disk), and never place a larger disk on a smaller one.
**Task:** print every move (e.g. `S -> D`).

### Recursive strategy (trust the recursion)
1. Move the top **N−1** disks from **S → A** (using D as helper)
2. Move the **N-th** (largest) disk from **S → D**
3. Move the **N−1** disks from **A → D** (using S as helper)

Base case: N = 1 → move directly S → D (or N = 0 → do nothing).

```java
void hanoi(int n, char src, char aux, char dest) {
    if (n == 0) return;
    hanoi(n - 1, src, dest, aux);                    // step 1
    System.out.println(src + " -> " + dest);         // step 2
    hanoi(n - 1, aux, src, dest);                    // step 3
}
// hanoi(3, 'S', 'A', 'D')
```

### Trace for N = 3 (7 moves)
| # | Move | Effect |
|---|---|---|
| 1 | S → D | smallest to D |
| 2 | S → A | middle to A |
| 3 | D → A | smallest on top of middle (A) |
| 4 | S → D | **largest to D** |
| 5 | A → S | smallest back to S |
| 6 | A → D | middle onto largest |
| 7 | S → D | smallest on top. Done ✅ |

### Number of moves
`T(N) = 2·T(N−1) + 1`, `T(1) = 1` ⇒ **T(N) = 2ᴺ − 1**

| N | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Moves | 1 | 3 | 7 | 15 | 31 |

- **TC: O(2ᴺ)** **SC: O(N)** (recursion depth)

---

## 8. Quick-Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Recursion | Function calls itself on a smaller input. It needs a base case that every valid input reaches |
| Stack overflow | Too-deep recursion (often a missing or wrong base case) |
| NullPointerException | Accessing a field or method on `null`. Null-check before `root.left` |
| Recursion tree | Calls drawn as nodes. #nodes gives time, depth gives space |
| Time complexity | #calls × work per call |
| Space complexity | **Max recursion depth**, not #calls |
| Factorial | TC O(n), SC O(n) |
| Fibonacci (naive) | TC O(2ⁿ), SC O(n) |
| Java parameter passing | Always by value. For objects, the *reference* is copied |
| Static variable | Shared across all calls. Changes persist |
| `&&` / `\|\|` | Short-circuit: the 2nd operand is skipped if the 1st decides the result |
| Pre-order / Post-order | Node before children / node after children |
| Tree height | Edges to deepest leaf. Leaf = 0, null = −1 |
| Skewed tree | Each node has one child. Height ≈ N, the worst case for depth |
| Remove leaves repeatedly | Round = height. One post-order pass, O(N) |
| Tower of Hanoi | N−1 to Aux, largest to Dest, N−1 to Dest. **2ᴺ − 1** moves, O(2ᴺ) |

### Practice
- [ ] Implement Tower of Hanoi printing all moves (discussed again next class).
- [ ] Solve `T(N) = T(N−1) + T(N−2)` by substitution to confirm it is exponential.
- [ ] Read up: why Java has no pass by reference, yet objects can still be mutated inside functions.
