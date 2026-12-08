# ADSA 1 — Binary Search Trees 1 (5 Nov)

> Built from the class transcript, the board notes (PDF), `revision.txt` and `flashcards.csv`.

---

## 0. Quick Recap: Binary Tree Traversals

| Traversal | TC | SC | Why |
|---|---|---|---|
| Recursive pre / in / post-order (DFS) | O(n) | O(n) | Every node visited once; recursion call stack can be n deep (skewed tree) |
| Iterative pre / in / post-order | O(n) | O(n) | You replace the recursion call stack with **your own stack** |
| Level order (BFS, uses a queue) | O(n) | O(n) | Queue can hold a whole level |

- **Binary tree**: every node has **at most 2** children (0, 1 or 2), called left and right.
- Trees are **hierarchical**: HTML DOM, org charts, family trees, file directories.

---

## 1. Motivation: Binary Search

Searching a **sorted array** for a target (e.g. 23):
1. Look at the middle element.
2. If target < mid → discard the right half; if target > mid → discard the left half.
3. Repeat on the remaining half.

Board example (target 23): mid = **50** → 23 < 50 → discard right half. New mid = **19** → 23 > 19 → discard left half. Continue on what's left.

Search space: `n → n/2 → n/4 → … → 1` ⇒ **log₂ n steps** ⇒ **O(log n)**, and it's **guaranteed** (never worse).

**Idea:** design a tree so that one look at the root lets us discard half the tree, just like binary search does with the middle element. That tree is a **BST**.

---

## 2. Binary Search Tree (BST): Definition

A binary tree where, **for every node**:

```
all values in left subtree  <  node.val  <  all values in right subtree
```

- The rule applies **recursively to every subtree**, not just to a node's direct children.
- **Duplicates**: pick a rule (e.g. equal values always go left, or always right) and follow it at **every** node. In class we assume all values are distinct.
- A **single node** (left = right = null) **is a valid BST**, just as a one-element array is sorted.

### Every subtree has a valid value range
Each node narrows the allowed range for its subtrees. Example from the board:

```
              50
           /      \
         30        70
        /  \         \
      15    40        75
     /  \            /  \
   10    19        72    100
```

| Subtree | Allowed range | Why |
|---|---|---|
| Left of 50 (rooted at 30) | (−∞, 49] | must be < 50 |
| Left of 30 (rooted at 15) | (−∞, 29] | < 30 (and < 50) |
| Right of 15 (rooted at 19) | [16, 29] | > 15 and < 30 |
| Right of 30 (rooted at 40) | [31, 49] | > 30 and < 50 |
| Right of 70 (rooted at 75) | [71, ∞) | > 70 |
| Left of 75 (72) | [71, 74] | > 70 and < 75 |

**⚠ Common trap from class:** originally the board had **51** where 40 is now. 51 > 30, so it looks fine locally, but it's in the **left subtree of 50**, so it must be < 50 → **invalid BST**. Likewise **35** can't be the right child of 15 there, because that subtree must be < 30. Always check the node against **all its ancestors**, not just its parent.

### Key property
**In-order traversal (Left → Root → Right) of a BST gives values in sorted order.**

### Applications
- Fast lookup: dictionaries, symbol tables.
- Keeping data **ordered** while it changes (sorted output via in-order).
- Underlies HashMap buckets, TreeMap/TreeSet and DB indexes (see §5).

---

## 3. Searching in a BST (with walkthroughs)

Using the tree above:

- **Search 72:** 72 > 50 → right; 72 > 70 → right; 72 < 75 → left → **found 72** ✅
- **Search 20:** 20 < 50 → left; 20 < 30 → left; 20 > 15 → right; 20 > 19 → right → **null** → **not present** ❌

Each comparison discards one whole subtree. On a balanced tree this takes **O(log n)**.

### The catch: skewed trees
```
        50
       /
     40
     /
   30
   /
 20
 /
5          search(5): 50 → 40 → 30 → 20 → 5
```
This is a **valid BST**, but every "discarded" half is **empty**, so you visit every node ⇒ **O(n)**.

- **Skewed (degenerate) tree**: nodes form a chain; height = number of nodes. It effectively behaves like a **linked list**.
- **Binary search guarantees O(log n). A plain BST does NOT**: its cost depends on its **height**, so worst case is **O(n)**.
- **Worst-case TC of BST operations = O(h)**: O(log n) if balanced, O(n) if skewed. When asked for complexity, **always assume the worst case (skewed)**.
- In practice, fully skewed trees are uncommon. Usually both branches have nodes, so each comparison does discard some nodes. But the **guarantee** is gone. So why study BSTs at all? Because adding balancing rules on insert (§5) gets the guarantee back.

---

## 4. Insertion Order Defines the Structure

Insert `15, 20, 12, 25, 30` one by one (each goes to the first null on its search path):

```
15        15        15          15            15
            \      /  \        /  \          /  \
             20   12   20     12   20       12   20
                                     \             \
                                      25            25
                                                      \
                                                       30
```
- After `12`, the tree happens to be balanced (just luck).
- After `25, 30` it starts to skew to the right.
- **The insertion order decides the height**, and the height decides search time.
- Inserting already-sorted data into a plain BST gives a fully **skewed** tree.

---

## 5. Self-Balancing BSTs: Where BSTs Are Really Used

Fix: on **every insertion**, rebalance so the height stays **≈ log n**. Then search and insert are **guaranteed O(log n)**. (Details come in the later *Advanced Tree Structures* module.)

### Height-balanced tree / AVL tree
- An **AVL tree** uses **rotations** after insertion to keep height logarithmic.
- A **rotation** is an **O(1)** restructuring of a few nodes. The root may change: insert `15, 20, 30` → rotation makes **20** the root with 15 on the left and 30 on the right.
- Why rebalancing is cheap: the tree was **already balanced** before the insertion, so you only fix the small imbalance the new node causes, never the whole tree. It never becomes skewed in the first place.
- 📌 *Explore after class: rotations in AVL trees.*

### Java HashMap / HashSet → Red-Black Tree
```
val → hashCode(val) % N → bucket index in [0, N−1]
```
- Several keys can land in the same bucket (collision). The bucket stores a **tree** of those keys.
- Java uses a **Red-Black tree** (a self-balancing BST) for crowded buckets.
- Worst case for a HashMap = all keys in **one** bucket. Because that bucket is a balanced BST, a search is still **O(log n)**, not O(n).

### TreeMap / TreeSet
- **TreeMap** = a sorted map backed by a **single balanced BST**; keys stay ordered.
- **TreeSet** = a sorted set backed by a balanced BST.
- Because the data stays **in order**, order-based queries are easy (smallest/largest, values around a given key, percentile-style lookups). A HashMap can't do these efficiently.
- Covered in a later class.

### Database indexes → B+ Tree
- A query that searches a column often (e.g. `id`) is slow if it **scans the whole table**.
- **Building an index** on that column creates a **B+ tree**: an **n-ary**, height-balanced tree. Each node holds a sorted array of keys plus child pointers.
- It works logically like a BST: data is sorted, values between two keys go into the child between them.
- Search walks the tree to find the location, then reads only that part of the disk. That cuts latency.
- An index can be built over any column (doesn't need to be unique).

### Why not just use a sorted array?
Use an **ArrayList** so there's room for the extra element. Inserting 10 into `<3, 8, 12, 19, 31, 50, 70>`: binary search finds the position in O(log n), but every larger element must **shift right** ⇒ **O(n)** (worst case: inserting a tiny value like 1 shifts everything).

| Structure | Search | Insert |
|---|---|---|
| Sorted array | O(log n) guaranteed | **O(n)** (shifting) |
| Plain BST | O(h): O(n) worst | O(h): O(n) worst |
| **Balanced BST** (AVL / Red-Black) | **O(log n)** | **O(log n)** |

That's why balanced BSTs are everywhere: HashMap, HashSet, TreeMap, TreeSet, DB indexes.

---

## 6. Which Traversal Should I Use? (Problem-solving rule)

| Use case | Traversal | Examples |
|---|---|---|
| Decide at the root first; stop early if it fails | **Pre-order** (Root → L → R) | Search in BST, check if two trees are **identical**, check if trees are **mirror images** |
| Need data from **both** children before deciding at the root | **Post-order** (L → R → Root) | Height, diameter, LCA, largest BST inside a binary tree |
| Need values in **sorted order** (smallest → largest) | **In-order** (L → Root → R) | Anything that needs the BST's sorted sequence |

### Fail fast
- **Fail fast** = stop as early as possible when a mismatch is found, so you skip pointless work.
- Example: are two trees identical? Any traversal works (in/pre/post/level/vertical/zigzag), all O(n). But with **pre-order**, if the roots differ you return `false` **immediately** without touching the subtrees.
- The board shows two copies of the same tree (`11 → 6, 15 → …`) for this check. Note it's a plain **binary tree**, not a BST (e.g. 13 sits in 11's left subtree). Identical/mirror checks work on any binary tree.
- Search doesn't need in-order: in-order would walk from the smallest value linearly. Instead, use the BST order to go left/right like binary search.

### Thinking about recursion on trees
See every tree as **root + left subtree (LST) + right subtree (RST)**. Don't dive into the subtrees' structure:
- **Pre-order logic**: do the work at the root, then recurse the same way on LST / RST.
- **Post-order logic**: **trust the function call** to return correct data from LST and RST, then combine at the root.
If the root's logic is right, the recursion is right.

---

## 7. Code: Search in BST

Return 1 if `K` is present, else 0. Pre-order: check root first, then go to **only one** side.

```java
int search(TreeNode root, int K) {
    if (root == null) return 0;          // reached null → not present
    if (root.val == K) return 1;         // found at root

    if (K < root.val)
        return search(root.left, K);     // discard right subtree
    else
        return search(root.right, K);    // discard left subtree
}
```

Iterative version (truly O(1) extra space):
```java
TreeNode search(TreeNode node, int target) {
    while (node != null && node.val != target)
        node = (target < node.val) ? node.left : node.right;
    return node;   // null if not found
}
```

- **TC: O(n)** worst case (skewed); O(log n) if balanced. Generally O(h).
- **SC (as taught): O(1)** because this is **tail recursion**.

### Tail recursion
- **Tail recursion**: the recursive call **is** the return value (`return search(...)`). The parent has no work left after the call, so its state need not be kept and its frame can be dropped.
- **Contrast with Fibonacci**: `fib(4) = fib(3) + fib(2)`. After `fib(3)` returns, the parent still has to add `fib(2)`, so its state **must stay** on the call stack. That's not tail recursion.

> ⚠ **Exam/interview nuance:** the O(1) only holds when the language/compiler does **tail-call optimization**. **Java does not**, so recursive search in Java really uses **O(h)** stack. For true O(1) space, write the **iterative** version above.

---

## 8. Code: Insert into BST

Insert `K` so the result is still a BST (no height balancing; values are distinct). The new node always goes at the **first null** on the search path.

Example: insert **19** into the tree `15 → (12, 20 → 25 → 30)`: 19 > 15 → right; 19 < 20 → left; `20.left` is null → place 19 there.

```java
TreeNode insert(TreeNode root, int K) {
    if (root == null)
        return new TreeNode(K);                 // empty spot → new node goes here

    if (K < root.val)
        root.left = insert(root.left, K);       // reattach the (possibly new) left subtree
    else
        root.right = insert(root.right, K);     // reattach the (possibly new) right subtree

    return root;                                // root is unchanged → return it
}
// Usage in main:  root = insert(root, 10);
```

Variant from `revision.txt`: it **ignores duplicates** instead of sending them right:
```java
if (val < node.val)      node.left  = insert(node.left, val);
else if (val > node.val) node.right = insert(node.right, val);
// val == node.val → do nothing
```

- **TC: O(n)** worst case (skewed), O(h) generally.
- **SC: O(n)**. This is **not** tail recursion, because after the call we still assign `root.left = …` / `root.right = …`.

### Why return `TreeNode` and not `void`? (Java is pass-by-value)
- The tree **objects** live in **heap memory** (allocated on demand); the **references** (`root`) live in **stack memory**, one per function frame.
- Java is **always pass-by-value**: calling `insert(root, k)` **copies the reference**. Both copies point to the same node.
- `root.left = …` inside the function → modifies the **shared object** → visible to the caller ✅
- `root = new TreeNode(k)` inside the function → only re-points the **local copy**. When the function returns, its frame is popped; the caller's `root` still points to the old object (or null) ❌. The unreachable object is cleaned up by the **garbage collector**.
- So if the root itself might change (e.g. tree was empty), **return the new root** and let the caller reassign it.
- Same reason linked-list functions return `ListNode`: the **head may change**.

---

## 9. Code: Smallest and Largest Value

- **Smallest** = **leftmost node**: keep going left while a left child exists.
- **Largest** = **rightmost node**: keep going right while a right child exists.
- No need for an in-order traversal (that would be O(n)).

Board example: `50 → 30 → 15 → 10`; 10 has no left child ⇒ **min = 10**, even though 15's right subtree (19, 17, 20, 16, 18) is deep. Max = `50 → 70 → 75 → 100` ⇒ **100**.

```java
TreeNode findMin(TreeNode node) {
    while (node.left != null) node = node.left;
    return node;
}

TreeNode findMax(TreeNode node) {
    while (node.right != null) node = node.right;
    return node;
}
```
- **TC: O(h)**, O(n) worst. **SC: O(1)**.
- Assumes a non-empty tree; check `node != null` first in real code.

---

## 10. Complexity Cheat Sheet

| Operation | Balanced BST | Skewed BST (worst) | SC |
|---|---|---|---|
| Search (recursive) | O(log n) | O(n) | O(1) with TCO / O(h) in Java |
| Search (iterative) | O(log n) | O(n) | O(1) |
| Insert (recursive) | O(log n) | O(n) | O(h) → O(n) worst |
| Find min / max | O(log n) | O(n) | O(1) |
| Any full traversal | O(n) | O(n) | O(h) recursive / O(n) iterative |

---

## 11. Common Mistakes

1. Checking the BST property only against the **parent** instead of **all ancestors** (the 51 / 35 traps).
2. Saying BST search is "always O(log n)". It's **O(h)**, so **O(n) worst case**.
3. Writing `void insert(...)` and doing `root = new TreeNode(k)`: the caller never sees it.
4. Forgetting `root.left = insert(root.left, K)`: calling `insert(root.left, K)` without assigning the result loses the new node.
5. Forgetting the recursion stack when computing space complexity.
6. Using in-order traversal (O(n)) to search or to find min/max, when the BST order allows O(h).

---

## 12. Flashcard Q&A

| Q | A |
|---|---|
| Binary tree? | Each node has at most two children (left, right) |
| Binary search? | Search a sorted array by checking the middle and discarding half each step |
| Logarithmic time? | Running time ∝ log n (binary search, balanced BST operations) |
| Recursion call stack? | Memory holding the state of pending recursive calls |
| BST? | Left subtree values < node < right subtree values, at every node |
| In-order of a BST gives? | Values in sorted order |
| Skewed tree? | Degenerate chain; height = number of nodes |
| Height-balanced tree? | Height kept at log n by rebalancing on every insert |
| BST search? | Compare with root, recurse into only left or right |
| BST insert? | Walk the search path to the first null and attach there |
| Min / max of BST? | Leftmost / rightmost node |
| Pre-order used for? | Search, identical/mirror tree checks (fail fast) |
| Post-order used for? | When the parent needs children's data (height, diameter, LCA) |
| Fail fast? | Stop as early as possible on a mismatch |
| Base case (tree recursion)? | Usually reaching a null node |
| Tail recursion? | Recursive call is the return value; no parent state kept |
| Pass by value in Java? | References are copied; reassigning a local reference doesn't affect the caller |
| Heap vs stack memory? | Heap: objects (tree nodes). Stack: local variables/references per call |
| Garbage collector? | Frees objects no longer reachable by any reference |
| Java HashMap collisions? | Bucket holds a Red-Black tree → worst-case O(log n) |
| AVL tree? | Self-balancing BST using O(1) rotations on insert |
| Tree rotation? | O(1) restructuring of a few nodes to fix height imbalance after insert |
| B+ tree? | n-ary height-balanced tree used for DB indexes |
| Database index? | Sorted tree over a column so searches avoid a full table scan |
| TreeMap / TreeSet? | Sorted map/set backed by one balanced BST |

---

## 13. Practice / To-Do

- [ ] Search in BST (assignment problem) and insert into BST: write both recursively **and** iteratively.
- [ ] Is this a valid BST? (use the **range** idea: pass `(min, max)` down the recursion)
- [ ] Check two trees identical / mirror (pre-order, fail fast).
- [ ] Read up on **AVL rotations** (LL, RR, LR, RL).
- [ ] Upcoming in the course: LCA, diameter, largest BST in a binary tree (post-order), TreeMap/TreeSet.
- 📅 **First assignment test: 23rd (after the holidays).** Solve the assignment problems **without help**, so you can handle errors, WA and TLE on your own in the exam.
