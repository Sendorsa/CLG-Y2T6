# ADSA 1: Morris Inorder Traversal & Lowest Common Ancestor (30 Nov)

> Built from the class transcript, the board notes (PDF), `revision.txt` and `flashcards.csv`.

**This class covered:**
1. **Morris Inorder Traversal**: inorder in **O(1) extra space** (finishing last class's question).
2. **Lowest Common Ancestor (LCA)** of two nodes in a binary tree, two approaches.

**Assignment:** finish Morris inorder and LCA **before** starting the lab.

---

## 1. Morris Inorder Traversal

### Problem
Print the inorder traversal (**Left subtree → root.val → Right subtree**) of a binary tree **without extra space**: no recursion, no stack.

### Why normal traversal needs space
- In a tree you can only go **parent → child** (left or right), never back up.
- After finishing the left subtree you need a way **back to the root**.
- Recursion keeps the parent on the **call stack**. The iterative version keeps it on **your own stack**. Both cost O(H).
- Writing Morris recursively would bring the call stack back, so it **must be iterative**. The *idea* is still recursive, because each subtree is handled the same way.

### Key idea: a temporary link (threading)
- Standing at `curr`, the **last** node visited in the inorder of its left subtree is the **rightmost node of the left subtree**. That node is `curr`'s **inorder predecessor** (`pred`).
- `pred.right` is **guaranteed to be null** (it's the rightmost), so we can reuse it: set `pred.right = curr`.
- After the left subtree is done, following `.right` from `pred` lands back on `curr`, so no stack is needed.
- The code "thinks" it moved to a right child, but it is really standing on the parent/ancestor.

### First visit or second visit?
While walking right to find `pred`, stop at **either** `pred.right == null` **or** `pred.right == curr`.

| Loop stopped because… | Meaning | Action |
|---|---|---|
| `pred.right == null` | 1st visit: left subtree not processed yet | **Create link** `pred.right = curr`, then `curr = curr.left` |
| `pred.right == curr` | 2nd visit: left subtree fully processed | **Break link** `pred.right = null`, **print** `curr`, then `curr = curr.right` |

> Without the `pred.right != curr` check, the search for the rightmost node follows the temporary link and loops forever or ends on a random node (in class it ended at the wrong node).

### Algorithm
```
curr = root
while curr != null:
    if curr.left == null:            // no left subtree → nothing to do first
        print curr.val
        curr = curr.right            // may be a real right child OR a temporary link
    else:
        pred = rightmost node of curr.left (stop if pred.right == curr)
        if pred.right == null:       // first visit
            pred.right = curr
            curr = curr.left
        else:                        // pred.right == curr → second visit
            pred.right = null
            print curr.val
            curr = curr.right
```
Loop condition is `curr != null`: once `curr` is null every node has been printed, and touching `curr.left` would throw a **NullPointerException**.

### Java code
```java
void morrisInorder(TreeNode root) {
    TreeNode curr = root;
    while (curr != null) {
        if (curr.left == null) {
            System.out.print(curr.val + " ");   // board had print(root.val) — it's curr!
            curr = curr.right;
        } else {
            // find rightmost node of left subtree (inorder predecessor)
            TreeNode pred = curr.left;
            while (pred.right != null && pred.right != curr) {
                pred = pred.right;
            }
            if (pred.right == null) {           // 1st visit: create thread
                pred.right = curr;
                curr = curr.left;
            } else {                            // 2nd visit: remove thread, print
                pred.right = null;
                System.out.print(curr.val + " ");
                curr = curr.right;
            }
        }
    }
}
```

### Dry run 1 (board): `5(3(2,4), 7(6, 8(10, -)))`
```
            5
          /   \
         3     7
        / \   / \
       2   4 6   8
                /
               10
```
Expected inorder: **2, 3, 4, 5, 6, 7, 10, 8**

| curr | What happens | Printed |
|---|---|---|
| 5 | left exists; rightmost of LST = 4; link 4→5; go left | |
| 3 | left exists; rightmost = 2; link 2→3; go left | |
| 2 | left null → print; go right (= 3 via link) | 2 |
| 3 | search: 2.right == 3 → 2nd visit; break link; print; go right | 3 |
| 4 | left null → print; go right (= 5 via link) | 4 |
| 5 | search: 3 → 4, 4.right == 5 → break link; print; go right | 5 |
| 7 | rightmost of LST = 6; link 6→7; go left | |
| 6 | left null → print; go right (= 7) | 6 |
| 7 | 6.right == 7 → break; print; go right | 7 |
| 8 | rightmost of LST = 10; link 10→8; go left | |
| 10 | left null → print; go right (= 8) | 10 |
| 8 | 10.right == 8 → break; print; go right (null) → **stop** | 8 |

The tree is back to its original shape at the end, because every link is removed.

### Dry run 2 (board): `11(6(2, 9(13, -)), 15(7, 21(18(16, -), -)))`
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
- At 11: rightmost of LST = 9 → link 9→11. At 6: rightmost = 2 → link 2→6.
- Print 2 → right goes to 6 → search finds 2.right == 6 → break, print 6 → go to 9.
- 9 has left 13 → link 13→9 → print 13 → back to 9 → break, print 9 → right goes to 11 via link → break, print 11 → right subtree…
- **Output:** 2, 6, 13, 9, 11, 7, 15, 16, 18, 21

### Complexity
- **Time: O(N).** Each node is touched at most ~3 times (print, create link, break link), about 3N steps in total.
- **Space: O(1).** Only `curr` and `pred`.

---

## 2. Lowest Common Ancestor (LCA)

### Definitions
- **Ancestor** of a node: any node on the path from the root to it. **A node is an ancestor of itself.**
- **LCA(n1, n2)**: the **deepest** (lowest, closest to the leaves) node that is an ancestor of **both**.
- Assume **unique values** in the tree, so nodes can be given as values or as references.
- Signature: `TreeNode LCA(TreeNode root, int n1, int n2)`

### Board tree
```
                 15
              /      \
            10        13
           /  \      /  \
          5    24   18   35
         / \   /   /  \
        3   8 11  16   20
                         \
                          22
```

| Query | Ancestors | LCA |
|---|---|---|
| LCA(16, 35) | 16: 16, 18, 13, 15 · 35: 35, 13, 15 | **13** |
| LCA(20, 18) | 20: 20, 18, 13, 15 · 18: 18, 13, 15 | **18** (a node is its own ancestor) |
| LCA(11, 35) | 11: 11, 24, 10, 15 · 35: 35, 13, 15 | **15** (root) |
| LCA(3, 24) | both in left subtree of 15 | **10** |
| LCA(16, 22) | both in right subtree of 15 | **18** |
| LCA(5, 35) | one on each side of root | **15** |

---

### Approach 1: Root-to-node path comparison
1. Find the **root → node path** for both nodes (a question from the previous assignment, done with recursion).
2. Walk both paths with two pointers **while the values are equal**. The last equal node is the LCA.

Example LCA(20, 16):
```
path(20) = 15, 13, 18, 20
path(16) = 15, 13, 18, 16
            ✓   ✓   ✓   ✗   → answer = 18
```

```java
boolean getPath(TreeNode root, int x, List<TreeNode> path) {
    if (root == null) return false;
    path.add(root);
    if (root.val == x) return true;
    if (getPath(root.left, x, path) || getPath(root.right, x, path)) return true;
    path.remove(path.size() - 1);          // backtrack: x not in this subtree
    return false;
}

TreeNode LCA(TreeNode root, int n1, int n2) {
    List<TreeNode> p1 = new ArrayList<>(), p2 = new ArrayList<>();
    if (!getPath(root, n1, p1) || !getPath(root, n2, p2)) return null;
    TreeNode ans = null;
    for (int i = 0; i < p1.size() && i < p2.size() && p1.get(i) == p2.get(i); i++)
        ans = p1.get(i);
    return ans;
}
```
- **Time O(N)**, **Space O(N)** for the path lists plus the recursion stack.
- **Downside:** interviewers often **don't allow external lists/vectors/hashmaps**. They want one function that returns the answer directly, which leads to Approach 2.

---

### Approach 2: Single post-order traversal (no lists)

#### The 3 cases at any root
| Case | Example | Answer |
|---|---|---|
| Both nodes in **left** subtree | LCA(3, 24) | whatever the **left** subtree returns |
| Both nodes in **right** subtree | LCA(16, 22) | whatever the **right** subtree returns |
| One on **each side** | LCA(5, 35) | **root** itself |

#### Recast as a search
Each call **searches** for n1 or n2 in its subtree:
- Found one → **return that node** and don't search below it, since its own subtree can't contain a deeper common ancestor.
- Found nothing → return `null`.
- Combine:
  - left ≠ null **and** right ≠ null → nodes are split, so **root is the LCA**
  - only one non-null → **bubble it up** (it is either a found node or an LCA already computed lower down)
  - both null → null

This is the **same pattern** as height, isBST and largest BST subtree: collect answers from left and right, decide at the root, return upward. That is **post-order traversal**, which you use whenever a node needs data from both subtrees.

#### Java code
```java
TreeNode LCA(TreeNode root, int n1, int n2) {
    if (root == null) return null;                          // not found here
    if (root.val == n1 || root.val == n2) return root;      // found → stop searching

    TreeNode left  = LCA(root.left,  n1, n2);
    TreeNode right = LCA(root.right, n1, n2);

    if (left == null)  return right;    // both on right (or nowhere)
    if (right == null) return left;     // both on left
    return root;                        // one on each side
}
```

#### Dry run: LCA(3, 24) (board)
- 15 → 10 → 5 → **3 matches → returns 3**. 5 → 8 → both children null → 8 returns null.
- **5**: left = 3, right = null → returns **3**.
- 10 → **24 matches → returns 24** (its subtree isn't searched).
- **10**: left = 3, right = 24 → both non-null → returns **10**.
- 15 → 13 → 18 → 16, 20, 22 all return null; 35 → null → **13 returns null**.
- **15**: left = 10, right = null → returns **10**. ✅

#### Complexity
- **Time: O(N).** Each node is visited once.
- **Space: O(H)** for the recursion call stack, which is **O(N) in the worst case** (skewed tree). The board says O(N). It is **not O(1)**: no list is used, but recursion still costs space.

---

## 3. Complexity Summary

| Algorithm | Time | Space |
|---|---|---|
| Recursive / stack inorder | O(N) | O(H) |
| **Morris inorder** | O(N) | **O(1)** |
| LCA via path comparison | O(N) | O(N) (lists + stack) |
| **LCA via single post-order** | O(N) | O(H), worst O(N) |

---

## 4. Common Mistakes / Gotchas
- **Morris:** the predecessor loop must stop on `pred.right == curr` as well as `null`. Otherwise it follows the thread forever.
- **Morris:** always **break the link** on the 2nd visit, or the tree stays modified.
- **Morris:** print `curr.val`, not `root.val` (the board copy has this slip).
- **Morris:** loop on `curr != null`. Dereferencing a null `curr` gives a NullPointerException.
- **LCA:** a node **is its own ancestor**, so LCA(20, 18) = 18, not 13.
- **LCA:** return as soon as `root.val` matches. Don't keep searching below it.
- **LCA Approach 2 assumes both nodes exist.** If only one exists, it returns that node instead of null. Check existence first if that's not guaranteed.
- LCA recursion is **post-order** (left and right first, then decide at the root), even though the match check happens before the calls.
- "No extra list" ≠ O(1) space: the **call stack** counts.

---

## 5. Flashcards (quick self-test)

| Q | A |
|---|---|
| Inorder traversal? | Left subtree → root → right subtree, recursively |
| Preorder? | Root before left and right subtrees |
| Postorder? | Left → right → root; used when a node needs data from its subtrees |
| Why does inorder normally need space? | You can't go child → parent; the stack (call or explicit) stores the way back |
| Morris traversal? | Inorder in O(1) space by creating and removing temporary links to predecessors |
| Inorder predecessor? | Rightmost node of a node's left subtree, visited just before it in inorder |
| Rightmost node? | Reached by repeatedly moving right until the right child is null |
| Which pointer holds the Morris thread? | The predecessor's `right` (guaranteed null) |
| How do you detect the 2nd visit? | While finding pred, `pred.right == curr` |
| Morris time / space? | O(N) / O(1) |
| Call stack? | Memory holding pending recursive calls, so recursion uses extra space |
| Ancestor? | Node on the root → node path; a node is its own ancestor |
| LCA? | Deepest node that is an ancestor of both given nodes |
| Root-to-node path? | Sequence of nodes from the root down to the given node |
| LCA approach 1? | Get both root → node paths; last common node is the LCA |
| LCA approach 2 rule? | left & right both non-null → root; else return the non-null one |
| LCA base cases? | `root == null` → null; `root.val == n1 or n2` → root |
| LCA time / space? | O(N) / O(H), worst O(N) |
| Leaf node? | Node with no left or right child |
| BST? | Every left-subtree value < node < every right-subtree value |
| Tree height? | Number of nodes on the longest path from a node down to a leaf |
| Null Pointer Exception? | Accessing a member of a null reference; avoid by checking the node isn't null |
| Space complexity? | Extra memory used as a function of input size, including the recursion stack |
