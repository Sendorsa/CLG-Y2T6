# ADSA 1: TreeSet & TreeMap (3 Dec)

> Built from the class transcript, the board notes (PDF), `revision.txt` and `flashcards.csv`.

**This class covered:**
1. **Why TreeSet / TreeMap exist**: comparing ArrayList (unsorted / sorted), HashSet and BST on one set of queries.
2. **TreeSet & TreeMap in Java**: what they are internally and their API (`floor`, `ceiling`, `higher`, `lower`, …).
3. **Problem: Flip & Find Nearest 1** in a binary string (solved with a TreeSet).
4. **Backtracking: Root-to-Node Path** in a binary tree (a leftover problem from earlier classes), plus how it gives LCA.

---

## 1. The Motivating Problem

You get a stream of queries and must support **all** of these as fast as possible:

| Query | Meaning |
|---|---|
| `add(x)` | insert x |
| `find(x)` / `check(x)` | is x present? |
| `del(x)` | remove x |
| `getMin()` | smallest element |
| `getMax()` | largest element |
| `nearestLarger(x)` | smallest element **≥ x** (ceiling) |
| `nearestSmaller(x)` | largest element **≤ x** (floor) |

(Assume no duplicates. If duplicates matter, keep a frequency count in a map.)

### Comparing data structures

| Operation | ArrayList (unsorted) | ArrayList (sorted) | HashSet | BST (plain) | **Balanced BST (TreeSet)** |
|---|---|---|---|---|---|
| `add(x)` | **O(1)** append | O(N) (shifting) | **O(1)** avg | O(H) → O(N) | **O(log N)** |
| `find(x)` | O(N) | O(log N) binary search | **O(1)** avg | O(H) → O(N) | **O(log N)** |
| `del(x)` | O(N) find + shift | O(N) (shifting) | **O(1)** avg | O(H) → O(N) | **O(log N)** |
| `getMin()` | O(N) | **O(1)** first element | O(N) | O(H) → O(N) | **O(log N)** |
| `getMax()` | O(N) | **O(1)** last element | O(N) | O(H) → O(N) | **O(log N)** |
| `nearestLarger(x)` | O(N) | O(log N) binary search | O(N) | O(H) → O(N) | **O(log N)** |
| `nearestSmaller(x)` | O(N) | O(log N) binary search | O(N) | O(H) → O(N) | **O(log N)** |

**Why each one behaves this way:**
- **Unsorted ArrayList**: adding at the end is O(1) (`add(7) → <7>`, `add(3) → <7,3>`, `add(4) → <7,3,4>`). Everything else needs a full scan. `list.contains()` is **still O(N)**: it loops internally. Calling a library function does not make it O(1). Delete is find (O(N)) + shift (O(N)). *(You could keep a running `min`/`max` variable updated on each add, but a raw unsorted list needs O(N).)*
- **Sorted ArrayList**: binary search makes find / floor / ceiling O(log N). Floor/ceiling are found **directly** by binary search, so you don't need to find x first. Min/max are at the ends (O(1)). But **insert and delete need shifting**, which is O(N). Example: inserting 5 into `<3, 4, 7, 10, 13>` finds the spot in O(log N), then shifts 7, 10 and 13 right.
- **HashSet**: add/find/del are O(1) on average. There is **no order**: the hash function always gives the same index for the same value, but you can't predict which index. Add 1 then 2, and iteration may still give 2 first. So min, max, floor and ceiling all need a full scan.
- **Plain BST**: every operation is O(H). A **skewed** tree has H = N, which makes it as bad as a linked list.
- **Balanced BST** (AVL, Red-Black tree): the height is kept at **O(log N)** after every insert/delete (with only O(1) extra work in a Red-Black tree), so **every operation is O(log N)**.

> **Key takeaway: there's always a trade-off.** Each structure is best at some operations and bad at others. A balanced BST finds the **sweet spot**: nothing is O(1), but nothing is O(N) either. Pick a data structure based on **which queries you actually need**.

### How a HashSet / HashMap works internally (as taught in class)
- A **fixed-size array** of buckets. A **hash function** `h(x)` maps a value to an index.
- Each bucket holds a **balanced BST**. So even with a terrible hash function where everything collides into one bucket, the worst case is **O(log N)**, not O(N).
- With a decent hash function that's extremely improbable, so we quote the **average case O(1)** for hash structures.
- (Java detail: buckets start as linked lists and turn into Red-Black trees once they get large, >8 entries.)

---

## 2. TreeSet

- A Java Collections class that is **a Red-Black tree** (a self-balancing BST). It's **one single balanced tree**, unlike a HashSet, which is an array of trees.
- Stores **unique** elements in **sorted order** (an inorder traversal of a BST is sorted).
- Internally it's a tree, *not* a sorted list, but you can think of it and iterate over it as sorted.

### Creating and filling
```java
import java.util.*;

TreeSet<Integer> ts = new TreeSet<>();
ts.add(10);
ts.add(33);

ArrayList<Integer> list = new ArrayList<>();
list.add(3); list.add(6); list.add(1); list.add(6);   // <3, 6, 1, 6>

ts.addAll(list);   // accepts any Collection (ArrayList, HashSet, ...)
// duplicates dropped → {3, 6, 1}; stored sorted → {1, 3, 6}
```

### Core API

| Method | Returns | Time |
|---|---|---|
| `add(x)` | adds x (ignored if already there) | O(log N) |
| `remove(x)` | removes x | O(log N) |
| `contains(x)` | true / false | O(log N) |
| `size()` | number of elements (stored as a field) | **O(1)** |
| `first()` / `last()` | min / max | O(log N) |
| `pollFirst()` / `pollLast()` | **removes** and returns min / max (`null` if empty) | O(log N) |
| `ceiling(x)` | smallest element **≥ x** (nearest greater, inclusive) | O(log N) |
| `floor(x)` | largest element **≤ x** (nearest smaller, inclusive) | O(log N) |
| `higher(x)` | smallest element **> x** (strictly greater) | O(log N) |
| `lower(x)` | largest element **< x** (strictly smaller) | O(log N) |
| for-each loop | iterates in **sorted order** | O(N) total |
| `headSet(x)` / `tailSet(x)` / `subSet(a, b)` | sorted views of elements < x / ≥ x / in [a, b) | O(log N) to make, O(k) to iterate k elements |

> **Inclusive vs exclusive:** `ceiling` / `floor` **include** x itself. `higher` / `lower` **exclude** it.
> E.g. in `{1, 3, 6}`: `ceiling(6) = 6`, `higher(6) = null`, `floor(5) = 3`, `lower(3) = 1`.

> ⚠️ `floor`, `ceiling`, `higher` and `lower` return **`null`** when no such element exists. Store the result in an `Integer`, not an `int`. Auto-unboxing `null` throws a **NullPointerException**.

```java
for (int v : ts) System.out.print(v + " ");   // 1 3 6  (sorted)
```

### Memory trick
```
        lower(x)   floor(x)   x   ceiling(x)   higher(x)
   ... ──  <x  ──── ≤x ─────  ●  ──── ≥x ─────── >x ── ...
```

---

## 3. TreeMap

- **TreeSet + values**: also a single **Red-Black tree**, but each node stores a **(key, value)** pair.
- The tree is ordered **only by key**. The value plays no part in search or insert. Left subtree keys < node key < right subtree keys. The values can be anything.

```
          (K:10, V:100)
          /           \
  (K:7, V:200)    (K:12, V:9)     ← ordered by key; values unordered
```

- Use case: you want keys (e.g. **student IDs**) kept **sorted** with log-time navigation, **and** you want to fetch the object attached to each key (the Student).
- **Search by key → O(log N).** Search by **value → O(N)**: you must scan every entry (same as a HashMap, where `get(key)` is O(1) but finding a value is O(N)).

### API (HashMap methods + navigation, with `Key` in the names)

| Method | What it does |
|---|---|
| `put(k, v)`, `get(k)`, `remove(k)`, `replace(k, v)`, `containsKey(k)` | the usual map operations, **O(log N)** |
| `getOrDefault(k, def)` | value for k if present, else `def` (also exists in HashMap) |
| `firstKey()` / `lastKey()` | smallest / largest key |
| `ceilingKey(k)` / `floorKey(k)` | smallest key ≥ k / largest key ≤ k |
| `higherKey(k)` / `lowerKey(k)` | smallest key > k / largest key < k |
| `firstEntry()`, `floorEntry(k)`, `ceilingEntry(k)`, `pollFirstEntry()` … | same, but return a key-value `Map.Entry` |

```java
TreeMap<Integer, Integer> tm = new TreeMap<>();
tm.put(10, 100); tm.put(7, 200); tm.put(12, 9);
tm.getOrDefault(5, 0);   // 0 (key 5 is absent)
tm.floorKey(11);         // 10
tm.ceilingKey(11);       // 12
for (Map.Entry<Integer,Integer> e : tm.entrySet())   // iterates in key order: 7, 10, 12
    System.out.println(e.getKey() + " -> " + e.getValue());
```

---

## 4. HashMap/HashSet vs TreeMap/TreeSet: why keep both?

**Q (asked in class):** If a single balanced BST handles everything in O(log N), why bother with the more complex HashMap (hash function + array + many trees)?

**A:** **Speed for the common case.** In a TreeSet, the cost depends on N: log N grows with the number of elements. A hash structure **spreads the data over many small buckets**, so the cost **stops depending on N** and becomes **O(1) on average**.
- Need only add / find / delete? → **HashMap / HashSet** (O(1)). This is most problems, which is why hashing was taught first.
- Need **ordering**: min/max, floor/ceiling, sorted iteration, range queries? → **TreeMap / TreeSet** (O(log N)).
- Only ever appending? → a plain **ArrayList** is enough.

| | HashSet / HashMap | TreeSet / TreeMap |
|---|---|---|
| Internal structure | array of buckets (each a balanced BST) | one Red-Black tree |
| add / find / delete | **O(1)** average | O(log N) |
| min / max / floor / ceiling | O(N) | **O(log N)** |
| Iteration order | arbitrary | **sorted** |
| Duplicates (set) | no | no |

> **Choosing a data structure always depends on the use case.**

---

## 5. Problem: Flip & Find Nearest 1

### Problem
Given a **binary string** and **Q queries** of two types:
- **Type 1: `flip(i)`**: toggle the bit at index i (0 → 1, 1 → 0). No output.
- **Type 2: `findOne(i)`**: return the **index of the nearest 1** to index i.

### Dry run (from the board)
```
index:   0 1 2 3 4 5 6 7
start:   1 0 0 1 1 1 0 0
flip(4): 1 0 0 1 0 1 0 0
flip(3): 1 0 0 0 0 1 0 0
flip(7): 1 0 0 0 0 1 0 1
findOne(4) → 5
findOne(3) → 5      (5 is 2 away, 0 is 3 away)
findOne(1) → 0
flip(5):  1 0 0 0 0 0 0 1
findOne(6) → 7      (index 7 was 0 at the start but is now the answer)
flip(7):  1 0 0 0 0 0 0 0
findOne(6) → 0      (only remaining 1)
```

### Brute force: O(N) per query
From index i, expand left and right until you hit a 1. With a long run of zeros (e.g. `1 0 0 0 0 … 0 0 0 1`) this is **O(N) per find**, so **O(N·Q)** overall.

### Optimal: TreeSet of the indices holding a 1
- Store **only the indices where the bit is 1** (e.g. `{3, 7, 8}`), not the bits themselves.
- **flip(i):** if i is in the set, remove it, otherwise add it. → O(log N)
  - e.g. `flip(0)` turns `{3, 7, 8}` into `{0, 3, 7, 8}`.
- **findOne(i):** `lo = floor(i)` (nearest 1 on the left, or at i) and `hi = ceiling(i)` (nearest 1 on the right). Return whichever is closer. → O(log N)
  - e.g. with `{3, 7, 8}`: `findOne(10)` gives floor = 8 and ceiling = null, so the answer is **8**. `findOne(4)` gives floor = 3 and ceiling = 7, so the answer is **3**.
- **Total: O(N log N) to build + O(Q log N)** for the queries. Space O(N).

```java
TreeSet<Integer> ones = new TreeSet<>();
for (int i = 0; i < s.length(); i++)
    if (s.charAt(i) == '1') ones.add(i);

void flip(int i) {
    if (ones.contains(i)) ones.remove(i);
    else ones.add(i);
}

int findOne(int i) {
    Integer lo = ones.floor(i);     // Integer, not int: may be null
    Integer hi = ones.ceiling(i);
    if (lo == null && hi == null) return -1;      // no 1 anywhere
    if (lo == null) return hi;
    if (hi == null) return lo;
    return (i - lo <= hi - i) ? lo : hi;          // tie → smaller index (check your problem's rule)
}
```
> This is the "lower bound / upper bound" idea from binary search, but on a structure that also supports fast insert/delete, which a sorted array can't do.

---

## 6. Backtracking: Path from Root to a Given Node

### What is backtracking?
- A problem-solving paradigm with **no clever shortcut**. It's a structured **brute force** that **explores all possibilities**.
- **Make a decision → explore → if it leads to a dead end, revert the decision** and try the next option.

### Problem
Given the root of a **binary tree** (not a BST, so there's no ordering to guide you) and a target value, return the **list of nodes from the root to the target**.

### Idea
- Carry **one shared list** through all the recursive calls (used like a stack).
- At each node: **add it** to the path (decision: "this node is on the path").
- If it's the target → **return true**.
- Else try **left**. If found → return true (keep the decision).
- Else try **right**. If found → return true.
- Neither side has it → **revert**: remove the last element and **return false**.
- The function must return a **boolean** so the parent knows whether the child call succeeded (same as a normal `find` in a tree). Once a call returns true, the remaining calls stop.

### Dry run (board tree, target = 12)
```
              9
            /   \
           6     4
          / \   / \
         2   3 8   1
        / \  /     /
       7  11 5    12
        \     \
        14    20
                \
                31
```
```
[9] → [9,6] → [9,6,2] → [9,6,2,7] → 7.left null → [9,6,2,7,14] → dead end, remove 14
    → remove 7 → [9,6,2,11] → dead end, remove 11 → remove 2
    → [9,6,3] → [9,6,3,5] → [9,6,3,5,20] → [9,6,3,5,20,31] → dead end … remove 31,20,5,3
    → remove 6 → back at [9] → explore right: [9,4] → [9,4,8] ✗ → [9,4,1] → [9,4,1,12] ✓
Answer: [9, 4, 1, 12]
```

### Code
```java
public ArrayList<Integer> solve(TreeNode root, int target) {
    ArrayList<Integer> path = new ArrayList<>();
    findPath(root, target, path);
    return path;
}

private boolean findPath(TreeNode node, int target, ArrayList<Integer> path) {
    if (node == null) return false;              // dead end: target not on this branch

    path.add(node.val);                          // decision: include node
    if (node.val == target) return true;         // found → keep the path

    if (findPath(node.left, target, path)) return true;    // found in left subtree
    if (findPath(node.right, target, path)) return true;   // found in right subtree

    path.remove(path.size() - 1);                // revert decision (backtrack)
    return false;
}
```
- **Time O(N)** (each node is visited once), **Space O(H)** for the recursion and the path.
- Use `path.remove(path.size() - 1)` (remove **by index**). On an `ArrayList<Integer>`, `remove(int)` removes by index, so make sure you pass the index, not the value.

### Related uses of the same template
- **LCA via paths:** get `path(root→p)` and `path(root→q)`, walk both with **two pointers** while they match, and the **last common node** is the LCA. Works, but costs extra space. The **post-order approach** (last class) is better. Practise both.
- **Path with a given sum:** keep adding node values to a running sum. Return true if you hit the target, otherwise **subtract it back (revert)** on the way out.
- In general, any **root-to-node** question uses this include → explore → revert pattern.

Also mentioned as homework from previous classes: **LCA of the deepest leaves**.

---

## 7. Quick Revision / Flashcards

| Term | Meaning |
|---|---|
| **TreeSet** | Java set of unique elements in sorted order, backed by a Red-Black tree, O(log N) operations |
| **TreeMap** | Java map with keys kept sorted, backed by a Red-Black tree, O(log N) operations |
| **Red-Black tree** | Self-balancing BST that keeps height O(log N) during insert/delete |
| **AVL tree** | Self-balancing BST that keeps height balanced using rotations after inserts |
| **Balanced BST** | BST whose height is kept logarithmic, so operations are O(log N) |
| **BST** | Left subtree keys < node key < right subtree keys |
| **Skewed tree** | Unbalanced BST with height N, so operations are linear (like a linked list) |
| **HashSet** | Unordered set with average O(1) add, remove and contains, using hashing |
| **HashMap** | Key-value structure with average O(1) operations, made by hashing keys into an array of buckets |
| **Hash function** | Maps a value to an index in the hash structure's array |
| `floor(x)` | greatest element **≤ x**, or null |
| `ceiling(x)` | smallest element **≥ x**, or null |
| `higher(x)` | smallest element **> x**, or null |
| `lower(x)` | greatest element **< x**, or null |
| `pollFirst()` | removes and returns the smallest element, or null if empty |
| `getOrDefault(k, d)` | value for k, or d if k is absent |
| **Inorder traversal** | Left, root, right. On a BST it visits keys in sorted order |
| **Binary search** | Halve the search range of a sorted array each step, O(log N) |
| **Lower bound** | first element **not less than** target (≈ ceiling) |
| **Upper bound** | first element **greater than** target (≈ higher) |
| **Backtracking** | Explore choices and revert a decision when it leads to a dead end |
| **Stack** | LIFO. Used to track the current path during recursion |

### Self-test
1. Why is a sorted ArrayList's `add` O(N) even though binary search finds the spot in O(log N)? → *shifting elements.*
2. Why is HashSet's `getMin` O(N)? → *the hash function gives no order.*
3. Worst-case `find` in a plain BST? → *O(N), when the tree is skewed.*
4. `ceiling` vs `higher`? → *≥ (inclusive) vs > (strict).*
5. What does TreeMap order its nodes by? → *keys only. Searching by value is O(N).*
6. When would you pick HashMap over TreeMap? → *when you don't need order: O(1) vs O(log N).*
7. Nearest-1 query in O(log N)? → *TreeSet of 1-indices, compare `floor(i)` and `ceiling(i)`.*
8. In root-to-node path, why return boolean? → *so the parent knows whether to stop or to backtrack.*
