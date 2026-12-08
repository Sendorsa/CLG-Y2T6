# ADSA 1: Binary Search Trees 3 (23 Nov)

> Built from the class transcript, the board notes (PDF), the Scaler Companion revision summary and `flashcards.csv`.

**Topics:** (1) post-order traversal as a "data flows from leaf to root" pattern, (2) checking a BST using a custom `Data` class, (3) the **largest BST subtree** in a binary tree, (4) **K-th minimum** (in an unsorted array and in a BST), (5) **Morris inorder traversal** (inorder in O(1) space).

---

## 0. Which Traversal When? (the big idea of this class)

| Traversal | Order | Use it when… | Examples |
|---|---|---|---|
| **Pre-order** | Root → L → R | You can **fail fast**: decide at the root before looking at children | Are two trees the same? Are they mirror images? |
| **Post-order** | L → R → Root | The root needs **information from both subtrees** to decide (data flows **leaf → root**) | Height, isBST, largest BST subtree, size, diameter |
| **In-order** | L → Root → R | You want BST nodes **in sorted order** | K-th minimum, validate BST via sorted check |

> **Key fact:** In-order traversal of a BST always gives a **sorted** sequence. To walk a BST in sorted order you don't need to store it in a list first. Just do the in-order traversal.

---

## 1. Warm-up: Height of a Binary Tree (post-order)

The root asks both children: *"what is your height?"*, then combines.

```
height(null) = 0
height(node) = max(height(node.left), height(node.right)) + 1
```

```java
int height(Node root) {
    if (root == null) return 0;
    return Math.max(height(root.left), height(root.right)) + 1;
}
```
- Time **O(N)**, space **O(H)** (call stack).

This is the template for the rest of the class: **ask children, combine, return up.**

---

## 2. Is a Binary Tree a BST? (post-order with a `Data` class)

### What the root needs from each subtree
A tree rooted at `root` is a BST **iff**:
1. Left subtree is a BST, **and**
2. Right subtree is a BST, **and**
3. `max(left subtree) < root.val`, **and**
4. `min(right subtree) > root.val`.

So each subtree must return **three things**: `isBST`, `min`, `max`.

```
        isBST            isBST
        min    →  ( root )  ←  min
        max                    max
       /  \                   /  \
      / L  \                 / R  \
```

### Returning multiple values → custom class
A function can't return 3 separate values in Java, so make a class and return an object of it.

```java
class Data {
    boolean isBST;
    long min, max;
    Data(boolean isBST, long min, long max) {
        this.isBST = isBST; this.min = min; this.max = max;
    }
}
```

### Base case (the tricky part)
A `null` subtree **is a BST** (`true`). But what min/max should it return?
- The parent checks `left.max < root.val` and `right.min > root.val`.
- An empty subtree must **never** make that check fail, so:
  - `min = +∞` (`Long.MAX_VALUE`): every value is smaller than it.
  - `max = -∞` (`Long.MIN_VALUE`): every value is bigger than it.

> Why `long` and not `int`? If a node holds `Integer.MAX_VALUE`, then `left.max < root.val` with `max = Integer.MIN_VALUE`… works, but `right.min > root.val` with `min = Integer.MAX_VALUE` **fails** for a node whose value is `Integer.MAX_VALUE`. Using `long` sentinels avoids that edge case. (The Companion summary uses `Integer.MAX/MIN`; prefer `long`.)

### Code
```java
Data checkBST(Node root) {
    if (root == null)
        return new Data(true, Long.MAX_VALUE, Long.MIN_VALUE);

    Data l = checkBST(root.left);
    Data r = checkBST(root.right);

    boolean bst = l.isBST && r.isBST
               && l.max < root.val
               && r.min > root.val;

    long min = Math.min(root.val, Math.min(l.min, r.min));
    long max = Math.max(root.val, Math.max(l.max, r.max));
    return new Data(bst, min, max);
}

boolean isValidBST(Node root) { return checkBST(root).isBST; }
```
- Min of the whole tree = min of (left min, right min, root). Same for max. The `±∞` of null children simply lose to real values.
- Time **O(N)** (each node visited once), space **O(H)**.
- Fail-fast shortcut: if either child returns `isBST = false`, the whole tree is already not a BST. `&&` short-circuits, so the range checks are skipped.
- Only `l.max` and `r.min` are used by the check. `l.min` and `r.max` are still returned because the **parent** needs this tree's overall min/max.

### Dry run (board example)
```
              11
            /    \
           6      15
          / \       \
         2   9       21
                    /
                  18
                  /
                16
```
Returned `(isBST, min, max)` bottom-up:

| Node | Left gets | Right gets | Returns |
|---|---|---|---|
| null | | | `(T, +∞, -∞)` |
| 2 | null | null | `(T, 2, 2)` |
| 9 | null | null | `(T, 9, 9)` |
| 6 | `(T,2,2)` | `(T,9,9)` | 2 < 6 < 9 → `(T, 2, 9)` |
| 16 | null | null | `(T, 16, 16)` |
| 18 | `(T,16,16)` | null | `(T, 16, 18)` |
| 21 | `(T,16,18)` | null | `(T, 16, 21)` |
| 15 | null | `(T,16,21)` | `(T, 15, 21)` |
| 11 | `(T,2,9)` | `(T,15,21)` | 9 < 11 < 15 → **`(T, 2, 21)`** ✅ |

---

## 3. Largest BST Subtree in a Binary Tree

### Problem
Given a **binary tree** (not necessarily a BST), return the **number of nodes** in the largest subtree that is itself a valid BST.
- A "subtree" = a node **plus all its descendants**. You can't take part of the left side and part of the right side.

### Where can the answer be?
For any node, exactly one of:
1. The **whole tree** rooted here is a BST → answer = its size.
2. The answer is somewhere in the **left** subtree.
3. The answer is somewhere in the **right** subtree.

### What each subtree returns
Same as isBST plus one extra field:
`isBST`, `min`, `max`, **`ans`** (size of the largest BST found inside this subtree).

```
if (left.isBST && right.isBST && left.max < val < right.min)
     ans = left.ans + right.ans + 1      // whole tree is a BST
else
     ans = max(left.ans, right.ans)       // pick the better side
```
(When a child is a BST, its `ans` *is* its full size, so `left.ans + right.ans + 1` is the whole tree's size.)

### Code
```java
class Data {
    boolean isBST;
    long min, max;
    int ans;              // size of largest BST inside this subtree
    Data(boolean b, long mn, long mx, int a) { isBST = b; min = mn; max = mx; ans = a; }
}

Data largest(Node root) {
    if (root == null)
        return new Data(true, Long.MAX_VALUE, Long.MIN_VALUE, 0);

    Data l = largest(root.left);
    Data r = largest(root.right);

    if (l.isBST && r.isBST && l.max < root.val && r.min > root.val) {
        return new Data(true,
                        Math.min(root.val, l.min),
                        Math.max(root.val, r.max),
                        l.ans + r.ans + 1);
    }
    // Not a BST: min/max no longer matter (parent will see isBST = false)
    return new Data(false, Long.MIN_VALUE, Long.MAX_VALUE, Math.max(l.ans, r.ans));
}

int largestBSTSubtree(Node root) { return largest(root).ans; }
```
- Time **O(N)**, space **O(H)**.
- Brute force (run isBST at every node) would be **O(N²)**. Post-order computes everything in one pass.

### Dry run (board example) → answer **5**
```
              11
            /    \
           6      15
          / \    /  \
         2   9  7    21
            /        /
          13       18
                   /
                 16
```
Returned `(isBST, min, max, ans)`:

| Node | Returns | Why |
|---|---|---|
| null | `(T, +∞, -∞, 0)` | base case |
| 2 | `(T, 2, 2, 1)` | leaf |
| 13 | `(T, 13, 13, 1)` | leaf |
| 9 | `(F, –, –, 1)` | left max 13 > 9 ✗ → max(1, 0) |
| 6 | `(F, –, –, 1)` | right child not a BST → max(1, 1) |
| 7 | `(T, 7, 7, 1)` | leaf |
| 16 | `(T, 16, 16, 1)` | leaf |
| 18 | `(T, 16, 18, 2)` | 16 < 18 |
| 21 | `(T, 16, 21, 3)` | 18 < 21 |
| 15 | `(T, 7, 21, 5)` | 7 < 15 < 16 → 1 + 3 + 1 |
| 11 | **`(F, –, –, 5)`** | left is not a BST → max(1, 5) |

> **Lesson:** design the returned object correctly and recursion does the rest. The only thing you think about is **how to combine left and right data at the root.**

---

## 4. K-th Minimum

`k` starts from **1** (1st minimum = smallest).

### 4a. K-th minimum in an unsorted array
Example: `[7, 1, 10, 3, 2, 15, 20, 4]`, k = 3 → **3**

| Approach | Idea | Time | Extra space |
|---|---|---|---|
| Sort | Sort, return `a[k-1]` | O(N log N) | O(1)–O(N) (wasteful: sorts beyond index k) |
| Priority queue | Max-heap of size k; top = k-th min (or min-heap of all N, pop k times: O(N + k log N), O(N) space) | O(N log k) | **O(k)** |
| Selection / bubble / insertion sort | Run k passes | O(N·k) → **O(N²)** if k ≈ N/2 (≈ N²/2) | O(1) |
| **Quick select** | Partition like quicksort, recurse into one side only | Avg **O(N)**, worst O(N²) | O(1) (iterative) |
| **Binary search on answer** | See below | O(N · log(max − min)) | **O(1)** |

**Binary search on the answer** (the "guess and check" idea from class):
- Guess a value `x` (e.g. 7) as the k-th minimum. Count how many elements are smaller.
  - Exactly `k-1` smaller (and `x` is in the array) → `x` is the answer.
  - **More** than `k-1` smaller → answer is **smaller** than `x` → go left.
  - **Fewer** → answer is **larger** → go right.
- Search space = `[min, max]` of the array.

```java
int kthMin(int[] a, int k) {
    int lo = Integer.MAX_VALUE, hi = Integer.MIN_VALUE;
    for (int x : a) { lo = Math.min(lo, x); hi = Math.max(hi, x); }
    int ans = hi;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int cnt = 0;
        for (int x : a) if (x <= mid) cnt++;   // how many are <= mid
        if (cnt >= k) { ans = mid; hi = mid - 1; } // mid could be the answer, try smaller
        else lo = mid + 1;
    }
    return ans;
}
```
> Very common interview question. Know all approaches and their trade-offs (sort / PQ / quick select / binary search).

### 4b. K-th minimum in a BST
Board example:
```
            20
          /    \
        15      30
       /  \       \
     10    18      35
          /       /
        17      32
```
In-order: `10, 15, 17, 18, 20, 30, 32, 35`
- k = 4 → **18**
- k = 7 → **32**

**Idea:** In-order visits nodes in sorted order. Decrement `k` each time you **visit** a node; when it hits 0, that node is the answer.

```
inorder(root.left);
k--;
if (k == 0) { answer = root.val; return; }
inorder(root.right);
```

⚠️ **The board version has bugs** (the instructor said "the logic is correct but this exact thing will not work; figure out why"):
1. **`k` must be shared across all calls.** In Java, `int` is passed **by value**. If `k` is a parameter, each call decrements its own copy. Make it a field (or pass an `int[]`/counter object).
2. **`return` only exits the current call.** The parent keeps going and recurses right. You need a stop check (`if (k <= 0) return;` at the top) or to return a result.

Board trace for **k = 3** (k drops each time a node is visited in-order):

| Visit order | Node | k after `k--` |
|---|---|---|
| 1 | 10 | 2 |
| 2 | 15 | 1 |
| 3 | 17 | **0 → answer = 17** |

Nodes 20, 30, 32, 35 and the right side are never needed.

Fixed version:
```java
int k, ans;

int kthSmallest(Node root, int K) {
    k = K;
    inorder(root);
    return ans;
}

void inorder(Node root) {
    if (root == null || k <= 0) return;   // stop early once found
    inorder(root.left);
    if (--k == 0) { ans = root.val; return; }
    inorder(root.right);
}
```
- Time **O(H + k)**, space **O(H)** (recursion stack).
- Want **O(1)** space? → no recursion, no stack → **Morris traversal** (next section).

---

## 5. Morris Inorder Traversal (inorder with O(1) extra space)

### Problem
Do an in-order traversal of a binary tree with **space complexity O(1)**: no recursion (uses the call stack), no explicit stack, no map/array.

### Why do normal traversals need space?
Recursion and the iterative version both use a stack to store the **parent**, so that **after finishing the left subtree you can come back to the root**. Morris finds another way back.

### Key observations
1. In in-order, the **last node processed in the left subtree** is its **rightmost node**. This is the **inorder predecessor** of the root.
2. The rightmost node's **right pointer is always `null`** (otherwise it wouldn't be the rightmost).
3. So **temporarily** point that `null` right pointer back to the root (a **thread**). After the left subtree is done, following `.right` brings you back to the root. No stack needed.
   - Board example: add node `11` as the **left** child of `4`. The last node processed in 3's subtree is **still 4**, because the rightmost node is always last; left children are never last.
4. Do this at **every** node you enter, so every left subtree has a path back to its root. A real right child needs no thread: after it's processed you go back up through the thread made by an ancestor.
5. You **must remove the thread** afterwards so the tree is unchanged when the function ends. (Modifying it *during* execution is fine.)

```
        5                     5   ←──┐
       / \                   / \     │ thread
      3   7       →         3   7    │ (4.right = 5)
     / \                   / \       │
    2   4                 2   4 ─────┘
```

### The challenge: first visit or second visit?
When you're at a node and look at its left subtree's rightmost node `pre`:
- `pre.right == null` → **first visit**. Left subtree not done yet. Create the thread, go left.
- `pre.right == curr` → **second visit**. You came back via the thread, so the left subtree is done. Remove the thread, process `curr`, go right.

That's how you tell first from second visit **without a map or visited array**: the thread itself is the marker.
(While searching for `pre`, stop if `pre.right == curr`, otherwise you'd loop forever around the thread.)

### Algorithm
```
curr = root
while curr != null:
    if curr.left == null:
        visit(curr)
        curr = curr.right            // real right child OR a thread back up
    else:
        pre = curr.left
        while pre.right != null and pre.right != curr:
            pre = pre.right          // rightmost of left subtree
        if pre.right == null:        // 1st time here
            pre.right = curr         //   create thread
            curr = curr.left
        else:                        // 2nd time here (pre.right == curr)
            pre.right = null         //   remove thread
            visit(curr)
            curr = curr.right
```

### Java code
```java
List<Integer> morrisInorder(Node root) {
    List<Integer> ans = new ArrayList<>();
    Node curr = root;
    while (curr != null) {
        if (curr.left == null) {
            ans.add(curr.val);
            curr = curr.right;
        } else {
            Node pre = curr.left;
            while (pre.right != null && pre.right != curr) pre = pre.right;

            if (pre.right == null) {      // create thread
                pre.right = curr;
                curr = curr.left;
            } else {                      // remove thread, visit
                pre.right = null;
                ans.add(curr.val);
                curr = curr.right;
            }
        }
    }
    return ans;
}
```
(The output list is the answer, not extra working space.)

### Dry run on `5(3(2,4), 7(6,8))`
| curr | Action | Output |
|---|---|---|
| 5 | pre = 4, 4.right null → thread 4→5, go left | |
| 3 | pre = 2, 2.right null → thread 2→3, go left | |
| 2 | no left → visit, go right (thread → 3) | 2 |
| 3 | pre = 2, 2.right == 3 → remove thread, visit, go right | 3 |
| 4 | no left → visit, go right (thread → 5) | 4 |
| 5 | pre = 4, 4.right == 5 → remove thread, visit, go right | 5 |
| 7 | pre = 6 → thread 6→7, go left | |
| 6 | no left → visit, go right (→ 7) | 6 |
| 7 | pre = 6, 6.right == 7 → remove, visit, go right | 7 |
| 8 | no left → visit, go right (null) → stop | 8 |

Result: `2 3 4 5 6 7 8` ✅, and the tree is back to its original shape.

### Complexity
- **Time O(N):** each edge is walked a constant number of times (about 3) while finding predecessors.
- **Space O(1):** only `curr` and `pre`.

### Combine with K-th minimum
Replace `ans.add(curr.val)` with `if (--k == 0) result = curr.val;`. That gives the **K-th smallest in a BST in O(1) space**.
⚠️ Don't `break` out of the loop early unless you're fine leaving threads in the tree. Finish the loop (or clean up) to restore the structure.

---

## 6. Complexity Summary

| Problem | Time | Space |
|---|---|---|
| Height | O(N) | O(H) |
| isBST (post-order + Data) | O(N) | O(H) |
| Largest BST subtree | O(N) | O(H) |
| K-th min in array: PQ | O(N log k) | O(k) |
| K-th min in array: quick select | Avg O(N) | O(1) |
| K-th min in array: binary search on answer | O(N log range) | O(1) |
| K-th min in BST: recursive inorder | O(H + k) | O(H) |
| Morris inorder | O(N) | **O(1)** |

H = height: O(log N) when balanced, **O(N) for a skewed tree** (every node has one child), which is why recursion can cost O(N) space.

---

## 7. Common Mistakes / Gotchas
- **isBST base case:** null returns `min = +∞, max = -∞` (reversed on purpose). Mixing them up marks valid trees as invalid.
- Checking only `root.left.val < root.val < root.right.val` is **wrong**. You need the min/max of the **whole** subtree.
- **Largest BST:** when the tree isn't a BST, return `max(l.ans, r.ans)`, **not** `l.ans + r.ans + 1`.
- **K-th min recursion:** `k` must be a shared counter (field), not a by-value parameter, and you need an early stop.
- **Morris:** always stop the predecessor search at `pre.right == curr`, and always remove the thread.

---

## 8. Flashcards (quick self-test)

| Q | A |
|---|---|
| BST property? | Every node: all left-subtree values < node < all right-subtree values |
| Post-order is used when…? | The root needs data from both subtrees (data flows leaf → root) |
| Pre-order is used when…? | Fail-fast checks: same tree, mirror images |
| In-order of a BST gives…? | A sorted sequence |
| Height formula? | `1 + max(leftHeight, rightHeight)`, null = 0 |
| Valid BST check? | Both subtrees are BSTs AND `left.max < root < right.min` |
| Subtree range? | min & max of a subtree, returned upward to validate the BST property |
| Why a Data class? | To return several values (isBST, min, max, size) from one recursive call |
| Largest BST subtree? | Node count of the largest subtree that is a valid BST, in O(N) via post-order |
| K-th minimum? | k-th smallest element, k counted from 1 |
| PQ approach for k-th min? | Keep k elements in a heap: O(N log k) time, O(k) space |
| Quick select? | Quicksort-style partition, recurse into one side only: avg O(N) |
| Binary search for k-th min? | Search the value range; count elements ≤ mid; move left/right |
| Selection sort for k-th min? | O(1) space but O(N²) time when k ≈ N/2 |
| Call stack cost in tree recursion? | O(H); O(N) for a skewed tree |
| Explicit stack? | Programmer-managed stack simulating recursion in iterative traversal |
| Inorder predecessor? | Rightmost node of the left subtree |
| Threading? | Temporarily link the rightmost node's null right pointer to an ancestor, then restore it |
| Skewed tree? | Every node has only one child; height = number of nodes |
| Why can't Morris use a map to mark visits? | A map/array is extra space; the thread itself (`pre.right == curr`) marks the 2nd visit |
| Space complexity? | Extra memory used, excluding the input |
