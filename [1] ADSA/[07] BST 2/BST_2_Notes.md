# ADSA 1: Binary Search Trees 2 (19 Nov)

> Built from the class transcript, the board notes (PDF), the Scaler Companion revision summary and `flashcards.csv`.

**Topics:** (1) deleting a value from a BST, (2) checking whether a binary tree is a valid BST, first with pre-order and min/max ranges, then with post-order and a custom result class.

---

## 0. Quick Recap

- **BST property:** for **every** node, `all values in left subtree < node.val < all values in right subtree`.
- The property must hold for **every node against all of its ancestors**, not just against its direct parent.
- Last class: **search** and **insert** in a BST, and building a BST from a sorted array.
- Search/insert/delete all cost **O(h)**, where h is the tree height (O(log n) balanced, O(n) skewed).

---

## 1. Delete a Value from a BST

### Problem
Given the root of a BST and a value `K`, delete the node holding `K` and **return the root of the resulting tree**. Afterwards:
1. `K` must not be present.
2. The tree must **still be a valid BST**.

### More than one answer can be correct
Any result that is a valid BST without `K` is accepted. Only the subtree where the deletion happens changes; the rest stays the same.

Board example tree:
```
            15
          /    \
        12      20
       /  \    /  \
     10    14 16   27
    /
   8
```

**Delete 10** (one child): 8 moves up to become 12's left child.
```
            15
          /    \
        12      20
       /  \    /  \
      8    14 16   27
```

**Delete 12** (two children): two valid answers.
```
 Option A: replace with 14 (successor:         Option B: replace with 10 (predecessor:
           min of 12's right subtree)                     max of 12's left subtree)
            15                                          15
          /    \                                      /    \
        14      20                                  10      20
       /       /  \                                /  \    /  \
     10       16   27                             8   14  16   27
    /
   8
```
Both are valid BSTs. These are exactly the two choices of Case III below.

**Delete 15** (the root, two children): two valid answers.
```
 Replace with 14 (max of LEFT subtree)        Replace with 16 (min of RIGHT subtree)
            14                                          16
          /    \                                      /    \
        12      20                                  12      20
       /       /  \                                /  \       \
     10       16   27                            10    14      27
    /                                           /
   8                                           8
```

---

### Step 1: First *find* the node (same as BST search)

```java
TreeNode delete(TreeNode root, int K) {
    if (root == null) return null;              // K not in tree: nothing to delete

    if (root.val > K) {
        root.left = delete(root.left, K);       // K can only be on the left
    } else if (root.val < K) {
        root.right = delete(root.right, K);     // K can only be on the right
    } else {
        // root.val == K: this is the node to delete (3 cases below)
    }
    return root;                                 // IMPORTANT: return the (updated) root
}
```

**Key idea, "return the updated subtree root":**
Every recursive call **returns the new root of the subtree it was given**, and the parent **re-attaches** it with `root.left = ...` or `root.right = ...`. That is how the tree gets rewired without parent pointers.

- If `root.val > K`, the right subtree is untouched; only `root.left` may change.
- We do **not** return immediately in the `>` and `<` branches; we update a child and then `return root` at the end.

---

### Step 2: The three deletion cases (when `root.val == K`)

#### Case I: the node is a **leaf** (no children)
Return `null`. The parent sets its child link to null, and the node is gone.

```java
if (root.left == null && root.right == null) return null;
```

Dry run, deleting 8: `del(15,8)` goes to `del(12,8)`, then `del(10,8)`, then `del(8,8)`, which returns **null**, so `10.left = null`.

#### Case II: the node has **exactly one child**
Return the **non-null child**. That child may be the root of a whole subtree, and the **entire subtree** moves up.

```java
if (root.left == null)  return root.right;
if (root.right == null) return root.left;
```

Examples from the board:
- Delete 10 where 10's only child is 8 (with 7 and 9 under it): 12's left becomes the subtree `8(7, 9)`.
- Delete 10 where 10's only child is 11 (with 10.5 and 11.5 under it): 12's left becomes the subtree `11(10.5, 11.5)`.

> Case I is actually covered by Case II: if both children are null, `root.left == null` returns `root.right`, which is `null`. Writing it separately just makes it easier to read.

#### Case III: the node has **both children**
Trick: **replace the node's value with a value that keeps the BST valid, then delete that value instead.** That value always sits in a node with at most one child, so its deletion is Case I or II.

Which values can replace it?

| Candidate | How to find it | Why it works |
|---|---|---|
| **In-order predecessor**: max of the LEFT subtree | go to `root.left`, then keep going **right** | It is larger than everything else on the left and smaller than everything on the right |
| **In-order successor**: min of the RIGHT subtree | go to `root.right`, then keep going **left** | It is smaller than everything else on the right and larger than everything on the left |

Why not something else? Replacing 15 with 12 breaks the BST because 14 would still be in the left subtree, and 14 > 12. Replacing it with 8 fails because 10, 12 and 14 would then be on the left but larger than 8. Only the **extreme** value of a subtree (max of left / min of right) is safe.

Board code (predecessor version):
```java
TreeNode temp = root.left;
while (temp.right != null) temp = temp.right;   // max of left subtree

root.val = temp.val;                             // copy predecessor's value up
root.left = delete(root.left, temp.val);         // delete the duplicate from the left subtree
```

> **Pitfall from class:** write `root.left = delete(root.left, temp.val)`, **not** `temp = delete(...)`. The returned subtree must be re-attached to `root.left`. (If you had tracked `temp`'s parent you could splice it directly as `parent.right = temp.left` and save a few steps, but the recursive call is simpler.)

---

### Full code

```java
TreeNode deleteNode(TreeNode root, int K) {
    if (root == null) return null;

    if (root.val > K) {
        root.left = deleteNode(root.left, K);
    } else if (root.val < K) {
        root.right = deleteNode(root.right, K);
    } else {
        // Case I + II: zero or one child
        if (root.left == null)  return root.right;
        if (root.right == null) return root.left;

        // Case III: two children, so use the in-order predecessor
        TreeNode temp = root.left;
        while (temp.right != null) temp = temp.right;
        root.val = temp.val;
        root.left = deleteNode(root.left, temp.val);
    }
    return root;
}
```

**Successor variant** (Case III only):
```java
TreeNode temp = root.right;
while (temp.left != null) temp = temp.left;      // min of right subtree
root.val = temp.val;
root.right = deleteNode(root.right, temp.val);
```

### Complexity
| | Cost | Why |
|---|---|---|
| Time | **O(h)** | One path down to find K, then one more path down to find and delete the predecessor or successor |
| Space | **O(h)** | Recursion stack |

h = O(log n) for a balanced tree, O(n) for a skewed one.

---

## 2. Check if a Binary Tree is a Valid BST

### Problem
Given a binary tree (BT), return `true` if it is a valid BST.

Board examples:
| Tree | Answer | Reason |
|---|---|---|
| `11` with left subtree `6(2, 9(13))` and right subtree `15(7, 21(18(16)))` | **False** | 13 is in 11's left subtree but 13 > 11; 7 is in 15's subtree, on the right of 11, but 7 < 11 |
| `9(6(2(7, 11)…), 4(8, 1(12)))` | **False** | 4 is on the right of 9 but 4 < 9, and more |
| Single node `7` | **True** | A single node is always a BST |
| `7 → 5 → 4` (each a left child) | **True** | A skewed tree is fine if the order holds |
| `null` (empty tree) | **True** | |

### Common mistake: checking only parent vs child
```
        10
       /  \
      5    15
       \
        12      ← 12 > 5 is fine for its parent, but 12 > 10 while it is in 10's LEFT subtree, so this is NOT a BST
```
Each node must respect the bounds set by **all** of its ancestors.

---

### Approach 1: Pre-order with a (min, max) range ✅ (simple, recommended first)

**Idea:** every node in a BST must lie in a specific range that its ancestors decide.
- Root: `(−∞, +∞)`
- Going **left** from node A: `(min, A.val)`. The upper bound tightens; the lower bound is inherited.
- Going **right** from node A: `(A.val, max)`. The lower bound tightens; the upper bound is inherited.

Board example, with ranges written as inclusive integers:
```
                     15  [-∞, ∞]
                  /             \
        12 [-∞, 14]              20 [16, ∞]
         /       \               /       \
  10 [-∞, 11]   14 [13, 14]   16 [16, 19]  27 [21, ∞]
     /
  8 [-∞, 9]
```
Every value lies in its range, so it **is a BST**. If 16 were replaced by 14, it would fall outside `[16, 19]`, so the tree would **not be a BST**.

**Why pre-order?** Check the **root first**. If it is out of range, return `false` right away; there is no need to explore its subtrees. Only if the root is OK do we recurse into the children with the updated ranges.

```java
boolean isBST(TreeNode A, long min, long max) {
    if (A == null) return true;                       // empty tree is a BST

    if (A.val > min && A.val < max) {                 // root is in range
        return isBST(A.left,  min,   A.val)           // left: same min, max = A.val
            && isBST(A.right, A.val, max);            // right: min = A.val, same max
    }
    return false;
}

// call:
isBST(root, Long.MIN_VALUE, Long.MAX_VALUE);
```

**Why `long` and not `int`?** A node may hold `Integer.MIN_VALUE` or `Integer.MAX_VALUE`. With `int` bounds of `INT_MIN`/`INT_MAX` and **strict** `<`/`>` checks, such a node would be wrongly rejected. `long` bounds sit outside every possible int value.

| | Cost |
|---|---|
| Time | **O(n)**: each node is checked once |
| Space | **O(h)**: recursion stack |

---

### Approach 2: Post-order returning (isBST, min, max) ⭐ (key pattern for hard tree problems)

**Idea:** ask both subtrees first, then decide at the root, which is post-order: left, right, then root.

Is `isBST(left) && isBST(right)` enough? **No.** Counter-example from the board:
```
            10
          /    \
        15      21
       /  \    /  \
     14   20  7    50
```
Both subtrees are BSTs on their own (each returns T), but the whole tree is **not**: 15 > 10 is on the left, and 7 < 10 is on the right.

So each subtree must also report its **min** and **max**:
- Every value on the left must be smaller than the root, so we need `left.max < root.val`.
- Every value on the right must be larger than the root, so we need `right.min > root.val`.

You don't need to compare the root with every node; the extremes are enough.

**Returning three things:** make a custom class.
```java
class TreeData {
    boolean isBST;
    long min, max;
    TreeData(boolean isBST, long min, long max) {
        this.isBST = isBST; this.min = min; this.max = max;
    }
}

TreeData check(TreeNode A) {
    // Empty tree: valid, and its min/max must never block the parent's check
    if (A == null) return new TreeData(true, Long.MAX_VALUE, Long.MIN_VALUE);

    TreeData L = check(A.left);
    TreeData R = check(A.right);

    if (L.isBST && R.isBST && L.max < A.val && A.val < R.min) {
        return new TreeData(true,
                            Math.min(L.min, A.val),   // subtree min
                            Math.max(R.max, A.val));  // subtree max
    }
    return new TreeData(false, 0, 0);                 // min/max irrelevant once invalid
}

// answer: check(root).isBST
```

> The board wrote `int min, max`. That works if you handle null children separately. Using `long` with the "empty tree returns min = +∞, max = −∞" trick removes all the null special cases.

| | Cost |
|---|---|
| Time | **O(n)** |
| Space | **O(h)** |

**Why learn this if pre-order is shorter?** The pattern "each subtree returns a small summary object and the root combines the summaries" solves many advanced tree problems. Today's lab problem **Largest BST Subtree** needs it: add a `size` field. If a subtree is a valid BST, then `size = L.size + R.size + 1`; otherwise carry up `max(L.best, R.best)`.

---

### (Extra) Approach 3: In-order traversal
The in-order traversal of a BST is **strictly increasing**. Do an in-order traversal while tracking the previous value; if any value is `<= prev`, the tree is not a BST. This is O(n) time and O(h) space. (It came up briefly in class, but the instructor focused on approaches 1 and 2.)

---

## 3. Pre-order vs Post-order at a Glance

| | Pre-order (range) | Post-order (TreeData) |
|---|---|---|
| Information flow | **Top-down**: parent passes the allowed range to its children | **Bottom-up**: children return a summary to the parent |
| Early exit | Yes, returns false as soon as the root is out of range | No, both subtrees are always explored |
| Extra object | None | Custom class |
| Code size | Very short | Longer |
| Reuse | Validation only | Largest BST subtree and similar "subtree summary" problems |

---

## 4. Common Pitfalls Checklist

- [ ] Delete: forgetting `return root;` at the end. That loses the whole tree.
- [ ] Delete: in the `<` and `>` branches, **assign** the recursive result (`root.left = ...`) instead of just calling it.
- [ ] Delete, Case III: re-attach with `root.left = delete(root.left, temp.val)`, not `temp = ...`.
- [ ] Delete, Case II: return the **whole child subtree**, not just the child's value.
- [ ] Validate: checking only `left.val < root.val < right.val`. This is wrong; the bounds must come from **all ancestors**.
- [ ] Validate: using `int` bounds. A node equal to `INT_MIN`/`INT_MAX` breaks it, so use `long`.
- [ ] Validate: an empty tree and a single node are both **valid BSTs**.
- [ ] Post-order: "both subtrees are BSTs" is **not enough**; also check `L.max < root < R.min`.

---

## 5. Flashcards (Quick Revision)

| Term | Meaning |
|---|---|
| **BST Deletion** | Remove a node by value while keeping the tree a valid BST; 3 cases based on how many children it has |
| **Leaf Node** | No children; delete by returning `null` to the parent |
| **Single Child Node** | Exactly one non-null child; delete by returning that child's subtree in its place |
| **Two Children Node** | Replace its value with the predecessor or successor, then delete that value from the subtree it came from |
| **In-order Predecessor** | Largest value in the left subtree: go left once, then right as far as possible |
| **In-order Successor** | Smallest value in the right subtree: go right once, then left as far as possible |
| **Valid BST** | Every node satisfies the ordering with respect to **all ancestors**, not just its parent |
| **Min-Max Range** | Open interval `(min, max)` each node must fall in, inherited from its ancestors and tightened going down |
| **Pre-order Traversal** | Root first, then left and right subtrees; allows an early return on a violation |
| **Post-order Traversal** | Left and right subtrees first, then decide at the root using their returned values |
| **Long Bounds** | Use `long` for min/max so node values equal to int limits don't break the check |
| **Updated Subtree Root** | The value a recursive call returns, which the parent assigns back to its child link to reconnect the modified subtree |
| **Custom Result Class** | A class (`TreeData`) bundling `isBST`, `min` and `max` so one post-order call returns all three |

---

## 6. Self-Test

1. In the board tree, delete 20. What are the two valid results? (16 or 27 takes its place.)
2. Why can't we replace a two-child node with **any** leaf?
3. What does `deleteNode` return when K is not in the tree? (The original root, unchanged.)
4. Write the ranges for every node of a tree you draw yourself, then plant a violation 2 levels deep and find it.
5. Why does the post-order approach return `min = +∞, max = −∞` for `null`?
6. Change `TreeData` to solve **Largest BST Subtree**.
