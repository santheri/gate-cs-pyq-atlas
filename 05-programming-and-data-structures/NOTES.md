# 📚 Programming and Data Structures — Study Notes

![Subject](https://img.shields.io/badge/Subject-Programming%20%26%20DS-blue) ![Priority](https://img.shields.io/badge/Priority-S-red) ![Sprint](https://img.shields.io/badge/Sprint-23--24%20Dec%202026-orange) ![Weightage](https://img.shields.io/badge/Approx.%20weightage-~8.7%20marks-green) ![Attempt](https://img.shields.io/badge/GATE-2027%20serious%20%2B%202028%20main-purple)

> [!IMPORTANT]
> **Sprint slot:** Days 1–2, **Wed 23 – Thu 24 Dec 2026**, from **9:00 am**. Day 1: C, recursion, arrays, linked lists, stacks, queues. Day 2: trees, BST, heaps, hashing, AVL/graph basics. One of the biggest core subjects (~8.7 avg marks, analyst estimate); C-output questions are its most repeated pattern. Treat 2027 as real — traces and errors logged here compound into 2028.

## 🧭 How to use these notes

1. **Trace on paper first**, then uncover answers — GATE rewards tracing speed, not recognition.
2. **Then timed PYQs:** [GATE Overflow topic tests](https://gateoverflow.in/topic-exams), full papers from [previous years](https://gateoverflow.in/previous-years).
3. **Log misses** in the [error log](../error-log/README.md): `C` concept, `S` silly, `T` time, `N` never seen.
4. **Revise** from the cheat sheet + checklist on 3 Jan and January mornings.

## 🗺️ Topic map

| Topic | Tier | PYQ pattern GATE repeats |
|---|---|---|
| 🔴 C: pointers, arrays, strings, `static`, recursion, precedence | Must-master | "What does this print?" — pointer arithmetic, pass-by-value, static persistence, short-circuiting |
| 🔴 Binary trees & BST | Must-master | Traversal reconstruction, insertion/deletion/search cost, height–node–leaf counting |
| 🔴 Heaps & priority queues | Must-master | Build-heap cost, insert/extract traces, array index arithmetic |
| 🟠 Linked lists, stacks, queues | High-yield | Pointer-manipulation traces, infix/postfix evaluation, circular-queue conditions |
| 🟠 Hashing | High-yield | Probing sequences, load factor, possible insertion orders, expected probes |
| 🟡 AVL trees, graph representation | Good-to-cover | Rotations, balance factors, adjacency matrix vs list space/degree queries |

## 🧠 Important concepts in very simple words

Read this first if a topic feels rusty. Each idea is said plainly, then the detailed section below gives the exact rules, formulas and traces.

### 📍 Pointer: a note with an address on it
- A variable is like a box holding a value. A **pointer** is a different box that holds the *address* (location) of another box.
- `*p` means "open the box at the address in `p`". `&x` means "write down the address of `x`".
- Analogy: `p` is a slip of paper with a house address; `*p` is walking into that house.
- **Remember this line:** changing `p` changes which house you point to; changing `*p` changes what is inside the house.

### 🧱 Array: boxes in one straight row
- An array keeps its items side by side in memory, with no gaps. `a[i]` is just "start at `a`, step `i` boxes forward".
- In most expressions the array name quietly turns into the address of its first box. This quiet change is called **decay** (the array "falls back" to a plain address).
- So `a[i]`, `*(a+i)` and `i[a]` all mean the same thing.
- **Remember this line:** `sizeof(a)` sees the whole row, but once the array decays to an address, `sizeof` only sees one address.

### 🔤 String: letters plus a hidden stop sign
- A C string is letters in a row, ending with a hidden zero byte `'\0'` that means "stop here".
- `char s[] = "gate"` makes your own copy, so you may change its letters. `char *t = "gate"` only points at the ready-made text, so you must not write into it.
- **Remember this line:** `sizeof` counts the hidden stop sign; `strlen` does not.

### 📋 Pass-by-value: the function gets a photocopy
- C always hands a function a *copy* of each argument. Scribbling on the copy never changes the original.
- If you want the function to change your variable, hand it the *address*; it can then walk to the original box and change what is inside.
- Analogy: giving someone a photocopy of a form vs giving them your house key.
- **Remember this line:** ask of every write — "am I changing the original box, or only a copy?"

### 💾 `static`: a box that remembers between calls
- A normal local variable is made fresh on every call and thrown away when the function returns.
- A `static` local is made only once, keeps its value between calls, but can still be seen only inside its own block.
- Analogy: a notebook kept in a drawer — you open the same notebook every visit instead of a blank page.
- **Remember this line:** `static` is initialised once, not once per call, and it survives recursion.

### 🚦 Precedence and short-circuit: who goes first, who gets skipped
- **Precedence** is the rule for which operator acts first when there are no brackets, like "multiply before add" in school maths.
- With `&&` and `||`, C stops early once the answer is already decided. This is **short-circuiting**: in `p != NULL && *p > 0`, the right side runs only if `p` is a real address.
- **Remember this line:** `*p++` uses the value first and moves `p` after; `(*p)++` increases the value inside the box.

### 🪜 Recursion: a function that calls a smaller copy of itself
- Each call gets its own separate workspace (its own copies of local variables), stacked like plates. Only `static` and global variables are shared.
- Work written *before* the recursive call happens on the way down; work written *after* it happens on the way back up.
- Analogy: asking a friend to solve a smaller version, then finishing your part when they reply.
- **Remember this line:** to trace recursion, draw the calls as a tree and mark what prints going down vs coming up.

### 🌳 Binary tree words: full, complete, perfect, leaf
- A **leaf** is a node with no children. **Height** here counts edges (steps) on the longest root-to-leaf path, so a lone root has height 0.
- **Full:** every node has 0 or 2 children, never 1. **Complete:** levels fill left to right with no gaps. **Perfect:** every leaf is at the same depth and every internal node has 2 children.

| Word | Plain meaning | Where you meet it |
|---|---|---|
| Full | No node has exactly one child | Leaf counting: leaves = two-child nodes + 1 |
| Complete | Filled left to right, no gaps | Heaps stored in an array |
| Perfect | A full tree with all leaves level | Maximum nodes for a given height |

- **Remember this line:** in a full binary tree, leaves $n_0$ and two-child nodes $n_2$ always satisfy $n_0 = n_2 + 1$.

### 🚶 Traversals: four ways to walk a tree
- **Preorder** says the root before its subtrees; **inorder** says left subtree, root, right subtree; **postorder** says the root last; **level order** goes row by row using a queue.
- Analogy: preorder is announcing a manager before their teams; postorder is collecting reports from teams before the manager speaks.
- **Remember this line:** preorder + inorder (or postorder + inorder) rebuilds one exact tree; preorder + postorder alone does not.

### 🔍 BST: a tree that is always sorted left-to-right
- In a **binary search tree (BST)**, everything in the left subtree is smaller than the node, and everything in the right subtree is bigger. This holds for whole subtrees, not just immediate children.
- Searching is like a guessing game: at each node, go left if your key is smaller, right if bigger. A balanced tree needs about $\log n$ steps; a lopsided chain needs $n$.
- **Remember this line:** inorder traversal of a BST prints keys in sorted order — the fastest check that a tree really is a BST.

### 🏔️ Heap: the biggest item is always on top
- A **max-heap** is a complete tree where every parent is at least as big as its children. Only the root is guaranteed to be the maximum; the rest is *not* sorted.
- Because the tree has no gaps, it fits in a plain array: children of index $i$ (0-based) sit at $2i+1$ and $2i+2$.
- Analogy: a pile where the heaviest stone is on top, but stones below are in no particular order.
- **Remember this line:** peek is $O(1)$; insert and extract-max are $O(\log n)$; searching for an arbitrary key is $\Theta(n)$.

### 🧮 Build-heap: why making a heap is only $\Theta(n)$
- Building a heap bottom-up fixes small subtrees first. Most nodes are near the bottom and barely move; only a few nodes near the top can fall far.
- Adding items one by one instead can cost $\Theta(n \log n)$, because every new item may climb all the way up.
- **Remember this line:** bottom-up build-heap is $\Theta(n)$; $n$ separate insertions can be $\Theta(n \log n)$.

### 🔗 Linked list: boxes joined by address notes
- Each node holds a value plus the address of the next node. There is no jumping straight to the $i$-th item — you walk from the head.
- The golden rule of pointer surgery: **save the next address before you overwrite it**, or the rest of the list is lost forever.
- Analogy: a treasure hunt where each clue tells you where the next clue is; lose one clue and the hunt ends.
- **Remember this line:** insert/delete at a known spot is $O(1)$; finding the spot is $\Theta(n)$.

### 🥞 Stack: a pile of plates (last in, first out)
- You push items on top and pop from the top, so the last item added is the first one removed. This is called **LIFO**.
- For postfix expressions (operators written after their operands, like `5 3 +`), push numbers; when an operator arrives, pop two numbers, apply it, push the result.
- **Remember this line:** the first number popped is the *right* operand — this matters for `-` and `/`.

### 🚶‍♂️ Queue: a line at a counter (first in, first out)
- Items join at the rear and leave from the front, so the first item added is the first removed. This is called **FIFO**. It is the engine behind level-order and BFS.
- A **circular queue** reuses freed array slots by wrapping around. In the usual scheme one slot is left empty on purpose, so "full" and "empty" do not look the same.
- **Remember this line:** with the wasted-slot scheme, an array of size $n$ holds at most $n-1$ items; full means `(rear+1) % n == front`.

### #️⃣ Hashing: compute the shelf number from the key
- A **hash function** turns a key into a slot number, like computing which shelf a book belongs on instead of scanning every shelf.
- The **load factor** $\alpha = n/m$ says how full the table is: $n$ keys in $m$ slots. The fuller it gets, the slower everything becomes.
- A **collision** is two keys wanting the same slot. It cannot be avoided, only handled well.
- **Remember this line:** hashing is expected $O(1)$, never guaranteed $O(1)$ — the worst case is $\Theta(n)$.

### 🅿️ Probing and chaining: what to do when the slot is taken
- **Chaining:** each slot keeps a small list of the keys that landed there, like several books sharing one shelf.
- **Open addressing:** if your slot is taken, try another slot by a fixed rule (**probing**): next slot (linear), jump by squares (quadratic), or use a second hash for the step size (double hashing).
- Linear probing creates long occupied runs that keep growing — this is **primary clustering**, like cars bunching behind a slow truck.
- **Remember this line:** deleting in open addressing leaves a **tombstone** (a "was here" marker), never a truly empty slot, or later searches would stop too early.

> [!TIP]
> If you can say each "Remember this line" out loud without looking, you are ready for the detailed sections and the timed practice at the end.

---

## 1. 🔴 Programming in C

### 1.1 Pointers and arrays: one idea, two types

**In simple words:** a pointer stores an address, and an array is a row of boxes whose name usually turns into the address of the first box.

A **pointer** stores an address; its type sets the step size of `p+1` and how `*p` is read. An **array** is contiguous; in most expressions its name *decays* to `&a[0]`, so `a[i] == *(a+i) == i[a]`. No decay under `sizeof`/`&`: `sizeof(a)` is the whole array and `&a+1` jumps past all of it.

```c
int a[] = {4, 7, 10, 13};
int *p = a;              /* p == &a[0] */
printf("%d %d %d\n", *(p+2), p[1], *a);   /* 10 7 4 */
printf("%zu %zu\n", sizeof(a), sizeof(p));/* 16 and 8 on a 64-bit system */
```

> [!WARNING]
> `a++` is illegal (an array name is not a modifiable lvalue) but `p++` is fine. Inside a function, a parameter written `int a[]` **is** a pointer, so `sizeof(a)` there gives the pointer size — a favourite trap.

**2-D arrays** are row-major: `m[i][j]` is at offset $i \times \text{cols} + j$; `m` decays to a pointer to a *row*, so `m+1` skips a row.

```c
int m[2][3] = {{1,2,3},{4,5,6}};
printf("%d %d\n", *(*(m+1)+2), m[1][0]);  /* 6 4 */
int (*row)[3] = m;      /* pointer to array of 3 ints */
int *flat = &m[0][0];   /* flat[4] == 5 */
```

**Trace:** `m+1` → row `{4,5,6}`; `*(m+1)` → `&m[1][0]`; `+2` → `&m[1][2]`; `*` → `6`. ✅

### 1.2 Strings: array vs pointer to literal

**In simple words:** `char s[]` is your own writable copy of the text; `char *t` only points at ready-made text you must not write into.

```c
char s[] = "gate";   /* own copy: 5 bytes incl. '\0', writable */
char *t  = "gate";   /* points into a string literal, read-only */
s[0] = 'G';          /* fine: "Gate" */
t++;                 /* fine: now points at "ate" */
/* t[0] = 'G';        undefined behaviour — never write to a literal */
printf("%zu %zu\n", sizeof(s), strlen(s));  /* 5 4 */
```

`sizeof` counts `'\0'`, `strlen` doesn't. `char *names[]` is an array of pointers (strings sized as needed); `char names[][4]` reserves 4 bytes/row. `==` on strings compares addresses — use `strcmp`.

### 1.3 Pass-by-value, always

**In simple words:** a function only ever receives copies — pass an address if you want it to change the original.

C copies every argument. To change the caller's variable, pass its address and dereference (the pointer is still passed by value).

```c
void swap_bad(int x, int y){ int t=x; x=y; y=t; }        /* swaps copies */
void swap_ok(int *x, int *y){ int t=*x; *x=*y; *y=t; }   /* swaps originals */
void bump(int a[]){ a[0] = 99; }   /* array decays: caller sees the change */
```

> [!TIP]
> For every write ask: *"caller's memory or a copy's?"* — especially when `p` was reassigned locally.

### 1.4 `static`, scope and lifetime

**In simple words:** a `static` local is created once and remembers its value between calls, but stays visible only inside its block.

A `static` local is initialised **once**, lives for the whole program, visible only in its block. Globals/statics default to `0`; ordinary locals are uninitialised.

```c
int f(int n){
    static int c = 0;
    c += n;
    if (n <= 1) return c;
    return f(n-1);
}
printf("%d ", f(4)); printf("%d\n", f(2));   /* separate calls: argument order in one printf is unspecified */
```

**Trace:** `f(4)`: `c=4 → f(3)`: `c=7 → f(2)`: `c=9 → f(1)`: `c=10`, returns 10. The static survives, so `f(2)`: `c=12 → f(1)`: `c=13`. Output: **`10 13`**. Without `static`, the second call would print `3`.

### 1.5 Operator precedence and evaluation

**In simple words:** precedence decides which operator acts first, and `&&`/`||` may skip the right side entirely once the answer is known.

High → low (the rows GATE actually tests):

| Level | Operators | Associativity |
|---|---|---|
| 1 | `()` `[]` `.` `->` postfix `++ --` | left |
| 2 | unary `! ~ - + * &` prefix `++ --` `sizeof` cast | right |
| 3 | `* / %` | left |
| 4 | `+ -` | left |
| 5 | `<< >>` | left |
| 6 | `< <= > >=` | left |
| 7 | `== !=` | left |
| 8 | `&` then `^` then `\|` | left |
| 9 | `&&` then `\|\|` | left |
| 10 | `?:` | right |
| 11 | `= += -= ...` | right |

Worked readings of the table:

- `2+3*4 = 14` (multiplication first)
- `a < b == c` is `(a<b) == c`
- `*p++` is `*(p++)` — use the value, then move `p`
- `(*p)++` and `++*p` increment the pointed-to value
- `&&`/`||` **short-circuit**, so `p != NULL && *p > 0` is safe
- `-7/2 = -3` and `-7%2 = -1` (truncation toward zero)
- `char` promotes to `int` in expressions

> [!WARNING]
> Modifying a variable twice between sequence points (`i = i++ + ++i;`) is **undefined behaviour**. Function-argument evaluation order is also unspecified — trace only defined, sequenced code.

### 1.6 Recursion: draw the call tree

**In simple words:** each recursive call gets its own workspace; work before the call runs going down, work after it runs coming back up.

Each call gets its own frame; only `static`/global state is shared. Work before the recursive call runs on the way down, work after it on the way up.

```c
void rec(int n){
    if (n == 0) return;
    printf("%d ", n);
    rec(n-1);
    printf("%d ", n);
}
rec(3);   /* 3 2 1 1 2 3 */
```

Counting calls = writing the recurrence: naive Fibonacci $T(n)=T(n-1)+T(n-2)+O(1)=\Theta(\phi^n)$; two half-size calls $T(n)=2T(n/2)+O(1)=\Theta(n)$. **Tail recursion** (call is last action) can use $O(1)$ extra space, though C doesn't guarantee it.

**GATE asks:** program output (pointers/`static`/recursion), call counts, return values.

**Traps:** `sizeof` after decay; `&a` vs `a`; writing to literals; `static` re-init assumption; `*p++` precedence.

**Quick check:**

1. For `int a[5]`, what are `sizeof(a)` and `sizeof(a+0)` on 64-bit?
2. What does this print?

   ```c
   int x = 5;
   int *p = &x;
   printf("%d", (*p)++);
   printf("%d", x);
   ```

3. Why does `swap_bad` fail but `bump` succeed?

<details>
<summary>✅ Quick-check answers</summary>

1. 20 and 8 (decay).
2. Prints `5` then `6`.
3. `swap_bad` receives copies of two ints; `bump` receives a copy of the *address*, so writing through it reaches the caller's array.

</details>

---

## 2. 🔴 Binary trees and BSTs

### 2.1 Definitions and counting properties

**In simple words:** height counts edges here, and full/complete/perfect are three different promises about a tree's shape — do not mix them up.

**Height** here = edges on the longest root-to-leaf path (leaf 0, empty −1); some GATE questions count nodes — read the statement. **Full:** every node has 0 or 2 children. **Complete:** levels filled left-to-right (heaps). **Perfect:** all leaves at one depth.

> [!IMPORTANT]
> **Leaf theorem:** in a full binary tree, if $n_0$ = leaves and $n_2$ = nodes with two children, then
> $$n_0 = n_2 + 1$$
> Proof: nodes $n=n_0+n_1+n_2$, edges $n-1=n_1+2n_2$; subtract → $n_0=n_2+1$ (any binary tree).

Height $h$ ⇒ at most $2^{h+1}-1$ nodes; $n$ nodes ⇒ height between $\lceil\log_2(n+1)\rceil-1$ and $n-1$. Distinct binary-tree shapes (= BSTs on $n$ distinct keys) = Catalan number:

$$C_n = \frac{1}{n+1}\binom{2n}{n}, \qquad C_0=1,\ C_1=1,\ C_2=2,\ C_3=5,\ C_4=14$$

### 2.2 Traversals and reconstruction

**In simple words:** a traversal is just a fixed walking order; pairing inorder with preorder or postorder lets you rebuild the exact tree.

Insert `8,3,10,1,6,14,4,7,13` into empty BST: root 8; 3,10 below; 1,6 under 3; 14 under 10; 4,7 under 6; 13 left of 14.

| Traversal | Order rule | Result |
|---|---|---|
| Preorder | root, left, right | 8 3 1 6 4 7 10 14 13 |
| Inorder | left, root, right | 1 3 4 6 7 8 10 13 14 |
| Postorder | left, right, root | 1 4 7 6 3 13 14 10 8 |
| Level order | breadth-first (queue) | 8 3 10 1 6 14 4 7 13 |

**Reconstruction:**

- Preorder+inorder or postorder+inorder determine the tree uniquely (root first/last; inorder splits subtrees).
- Preorder+postorder alone does **not** (except full trees).
- BST inorder is sorted — fastest validity check.
- Level order = queue; depth-first orders = recursion/stack.

### 2.3 BST operations

**In simple words:** smaller keys live on the left, bigger keys on the right, so each comparison throws away one whole side.

**Property:** left subtree keys < node < right subtree keys (whole subtrees, not just children).

- **Search/insert:** $O(h)$ — $O(\log n)$ balanced, $O(n)$ if sorted insertions degenerate to a chain.
- **Successor:** minimum of right subtree, else nearest ancestor where the node is in its left subtree.
- **Deletion:** leaf → remove; one child → splice up; two children → copy successor key, delete successor node.

**Example:** delete 3: successor 4 replaces it, old 4 leaf removed. Search 7: 8→3→6→7, 4 comparisons.

> [!TIP]
> Root = first inserted key; if its right subtree holds $p$ of keys $1..n$, root $=n-p$.

**GATE asks:** reconstruction, height after insertions, valid insertion/search sequences, successor/predecessor, counting.

**Traps:** height convention; full/complete/perfect mix-ups; parent-only BST check; preorder+postorder assumption.

**Quick check:**

1. A full binary tree has 11 internal (2-child) nodes — how many leaves and total nodes?
2. Minimum height (edges) for 100 nodes?
3. Can `5, 2, 8, 1` be a BST search path for key 1 in some BST containing 1, 2, 5, 8?

<details>
<summary>✅ Quick-check answers</summary>

1. Leaves $=12$, total $=23$.
2. $\lceil\log_2 101\rceil-1 = 7-1 = 6$.
3. **No.** Going left from 5 to 2 means every later key on the path must be $<5$, so 8 can never appear next; the path is invalid.

</details>

---

## 3. 🔴 Heaps and priority queues

**In simple words:** a heap keeps the biggest (or smallest) item on top without fully sorting everything else.

A binary heap is a **complete** tree with the **heap property** (max-heap: parent ≥ children). Only the root is guaranteed extreme — a heap is *not* sorted.

### 3.1 Array storage and index arithmetic

**In simple words:** a heap has no gaps, so it fits in an array and children/parents are found by simple index arithmetic.

Completeness ⇒ level-order array storage, no pointers:

| Indexing | Left child | Right child | Parent |
|---|---|---|---|
| 0-based, node $i$ | $2i+1$ | $2i+2$ | $\lfloor (i-1)/2 \rfloor$ |
| 1-based, node $i$ | $2i$ | $2i+1$ | $\lfloor i/2 \rfloor$ |

Leaves occupy roughly the second half: in 0-based indexing, indices $\lfloor n/2 \rfloor$ to $n-1$ are leaves.

### 3.2 Insert, extract, heapify

**In simple words:** insert at the end and bubble up; remove the root, move the last item up, and let it sink past its larger child.

- **Insert:** append, bubble up — $O(\log n)$.
- **Extract-max:** move last element to root, heapify down swapping with the *larger* child — $O(\log n)$.
- **Peek:** $O(1)$.
- **Arbitrary search:** $\Theta(n)$; a max-heap's minimum is a leaf.

**Trace:** insert 45 into `[50,30,40,10,20]` → append, swap with parent 40 → `[50,30,45,10,20,40]`. Extract-max: 40 to root, swap with larger child 45 → **`[45,30,40,10,20]`**. ✅

### 3.3 Build-heap is $\Theta(n)$, not $\Theta(n \log n)$

**In simple words:** most nodes sit near the bottom and barely move when heapified, so building bottom-up costs only $\Theta(n)$ in total.

Heapify from last internal node to root: most nodes sit near leaves and move little. At most $\lceil n/2^{h+1}\rceil$ nodes have height $h$, each costing $O(h)$:

$$T(n) = \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil O(h) = O\!\left(n \sum_{h=0}^{\infty} \frac{h}{2^{h}}\right) = O(n \cdot 2) = O(n)$$

using $\sum h x^h = x/(1-x)^2$ at $x=\tfrac12$. Building by $n$ insertions is $\Theta(n\log n)$ worst-case (ascending input into max-heap). Heapsort = build $\Theta(n)$ + $n$ extracts, in-place.

**Trace:** build from `[4,10,3,5,1]`: heapify index 1 fine; index 0 swaps 4↔10 → `[10,4,3,5,1]`, then 4↔5 → **`[10,5,3,4,1]`**.

> [!IMPORTANT]
> **Priority queue:** peek $O(1)$, insert/extract/decrease-key $O(\log n)$, build/merge $\Theta(n)$. Hence Dijkstra/Prim heaps and size-$k$ min-heap for "k largest" in $O(n\log k)$.

**GATE asks:** insert/extract arrays, build-heap proof, index arithmetic, second-max location, $d$-ary heaps (children from $di+1$, height $\log_d n$).

**Traps:** swapping with smaller child; build-heap $\Theta(n\log n)$ claim; heap = sorted fallacy; 0/1-based mix-ups.

**Quick check:**

1. In a 0-based heap of 15 elements, which indices are leaves?
2. Cost of finding the minimum in a max-heap?
3. Inserting ascending keys one-by-one into a max-heap: total cost?

<details>
<summary>✅ Quick-check answers</summary>

1. Indices 7–14.
2. $\Theta(n)$ — scan the leaves.
3. Each insert bubbles to the root: $\sum \log i = \Theta(n \log n)$.

</details>

---

## 4. 🟠 Linked lists, stacks and queues

### 4.1 Linked lists: pointer surgery in the right order

**In simple words:** each node points to the next; always save the next address before overwriting it, or the rest of the list is lost.

```c
struct Node { int data; struct Node *next; };
/* insert x at head */
struct Node *t = malloc(sizeof *t);
t->data = x; t->next = head; head = t;
```

**Save before you overwrite.** Reversal needs `prev/cur/next`: save `cur->next`, flip it to `prev`, advance. Losing the only pointer to the rest of the list is the classic GATE bug.

- Insert/delete at a known position: $O(1)$
- Search / index access: $\Theta(n)$
- Tail pointer ⇒ append in $O(1)$
- Circular list with `p` at the *last* node ⇒ queue insert and delete both $O(1)$
- Doubly linked ⇒ delete a given node in $O(1)$

| Operation | Array | Singly linked list |
|---|---|---|
| Access $i$-th | $O(1)$ | $\Theta(n)$ |
| Insert at head | $\Theta(n)$ shift | $O(1)$ |
| Insert at tail | $O(1)$ amortised | $O(1)$ with tail pointer |
| Search | $\Theta(n)$ ($\log n$ if sorted) | $\Theta(n)$ |

### 4.2 Stacks and expression evaluation

**In simple words:** a stack is last-in-first-out; for postfix, push numbers and let each operator pop two, combine them, and push the result.

Stack = LIFO, push/pop/peek $O(1)$: parentheses, DFS, recursion simulation, expressions.

- **Postfix evaluation:** push operands; on an operator pop two (first popped = right operand), apply, push. `5 3 + 2 *` → 8, then **16**.
- **Infix→postfix:** use an operator stack; pop while the top has higher precedence, or equal precedence for left-associative operators.
- `^` is right-associative: `a^b^c = a^(b^c)`.

> [!TIP]
> Pushes $1..n$ in order ⇒ number of valid pop sequences $=C_n$ (Catalan, as BST shapes).

### 4.3 Queues and the circular queue

**In simple words:** a queue is first-in-first-out; the circular version wraps around the array and deliberately wastes one slot.

Queue = FIFO, both ends $O(1)$; BFS/level-order are its signature uses.

Circular array of size $n$, one wasted slot:

- **Empty** iff `front == rear`
- **Full** iff `(rear+1)%n == front`
- **Capacity:** $n-1$
- **Count:** $(rear-front+n)\bmod n$
- An explicit `count` variable allows all $n$ slots to be used.

A two-stack queue (refill S2 by reversing S1 when S2 is empty) is **amortised** $O(1)$ — each element moves once.

**Trace:** size 5, `front=rear=0`. Enqueue 10,20,30 (`rear=3`); dequeue ×2 (`front=2`); enqueue 40,50 (`rear` wraps to 0); enqueue 60 (`rear=1`). Next would give `(1+1)%5=2=front` → **full**, 4 elements (30,40,50,60) $=n-1$.

**GATE asks:** pointer-code output, expression conversion/evaluation, circular-queue states, stack permutations, amortised costs.

**Traps:** overwriting `next` unsaved; operand order for `-`/`/`; wasted-slot assumption; amortised ≠ worst-case.

**Quick check:**

1. Evaluate postfix `4 2 3 * - 5 +`.
2. Array size 8 circular queue (wasted-slot scheme): max elements?
3. Push 1, 2, 3, then pop, push 4, pop all: pop sequence?

<details>
<summary>✅ Quick-check answers</summary>

1. $4-(2\cdot3)+5 = 3$.
2. 7.
3. 3, 4, 2, 1.

</details>

---

## 5. 🟠 Hashing

**In simple words:** hashing computes a key's slot number directly, so lookup is fast on average — as long as the table is not too full.

Hashing maps keys via $h(k)$ for expected $O(1)$ operations. **Load factor** ($n$ keys, $m$ slots):

$$\alpha = \frac{n}{m}$$

$h(k)=k\bmod m$ works best with $m$ prime. Collisions are unavoidable; choose how to resolve them.

### 5.1 Chaining

**In simple words:** when keys collide, chaining simply keeps a small list of them at that slot.

Each slot holds a list of colliding keys; $\alpha$ may exceed 1. Expected cost: $\Theta(1+\alpha)$ unsuccessful, $\approx 1+\alpha/2$ successful. Worst case $\Theta(n)$.

### 5.2 Open addressing: probing

**In simple words:** when your slot is taken, probing tries other slots by a fixed rule until a free one appears.

Keys live in the table, so $\alpha<1$; performance collapses as $\alpha\to1$. Probe $i$ ($i=0,1,\dots$):

| Method | Probe slot |
|---|---|
| Linear probing | $(h(k) + i) \bmod m$ |
| Quadratic probing | $(h(k) + c_1 i + c_2 i^2) \bmod m$ |
| Double hashing | $(h_1(k) + i \cdot h_2(k)) \bmod m$ |

- **Linear probing:** simple and cache-friendly, but suffers **primary clustering** (long occupied runs keep growing).
- **Quadratic probing:** less clustering, but may not visit all slots unless $m$, $c_1$, $c_2$ are chosen well.
- **Double hashing:** best spread; $h_2(k)$ must be coprime to $m$ and never 0.

Expected probes: unsuccessful $\le 1/(1-\alpha)$, successful $\le (1/\alpha)\ln(1/(1-\alpha))$. At $\alpha=0.9$ unsuccessful hits 10 — rehash around $\alpha\approx0.7$.

> [!WARNING]
> Open-addressing deletion needs a **tombstone**, not an empty slot — else probe chains break. Searches skip it; insertions may reuse it.

**Example:** $m=11$, insert 15, 26, 37, 48 (all hash to 4). Linear → slots **4,5,6,7** (cluster). Quadratic ($i^2$) → **4,5,8,2**. Double hashing, $h_2=1+(k\bmod10)$ → **4,0,1,2**. ✅

**GATE asks:** final tables, probe counts, possible insertion orders (a key at $s$ probed through all occupied slots from $h(k)$ to $s$), $\alpha$ bounds, chain lengths.

**Traps:** no wrap-around; $h_2=0$ or sharing a factor with $m$; emptying slot on delete; $\alpha=1$ in open addressing.

**Quick check:**

1. $m=10$, linear probing, insert 25, 35, 45: slots?
2. $\alpha=0.75$: bound on expected unsuccessful probes (open addressing)?
3. Why must $h_2(k) \ne 0$?

<details>
<summary>✅ Quick-check answers</summary>

1. All hash to 5 → slots 5, 6, 7.
2. $1/(1-0.75) = 4$.
3. Otherwise every probe revisits the same slot and insertion never progresses.

</details>

---

## 6. 🟡 AVL trees and graph representation

### 6.1 AVL: a BST that refuses to degenerate

**In simple words:** an AVL tree watches the height difference at every node and rotates whenever one side gets two levels taller.

AVL keeps $\text{BF}=h(\text{left})-h(\text{right})\in\{-1,0,1\}$ everywhere. Insert/delete as BST, walk up; first $|\text{BF}|=2$ node is fixed by rotation (inorder preserved):

| Case | Shape | Fix |
|---|---|---|
| LL | left child left-heavy | single right rotation |
| RR | right child right-heavy | single left rotation |
| LR | left child right-heavy | left-rotate child, then right-rotate node |
| RL | right child left-heavy | right-rotate child, then left-rotate node |

**Example:** insert 30, 10, 20 → node 30 has BF $+2$, left child leans right (LR). Left-rotate at 10, right-rotate at 30 → root **20**, children 10, 30. ✅ One rotation fixes any AVL *insertion*; deletion may cascade. All operations $O(\log n)$ worst-case.

Sparsest AVL tree, height $h$: $N(h)=N(h-1)+N(h-2)+1$, $N(0)=1$, $N(1)=2$ → $1,2,4,7,12,20$ — Fibonacci-like, so height $O(\log n)$.

### 6.2 Graph representation

**In simple words:** a matrix answers "is there an edge?" instantly but costs $\Theta(V^2)$ space; a list stores only the edges that exist.

| | Adjacency matrix | Adjacency list |
|---|---|---|
| Space | $\Theta(V^2)$ | $\Theta(V+E)$ |
| Edge query | $O(1)$ | $\Theta(\deg u)$ |
| Neighbours of $u$ | $\Theta(V)$ | $\Theta(\deg u)$ |
| BFS/DFS | $\Theta(V^2)$ | $\Theta(V+E)$ |

- Undirected graphs: $\sum\deg = 2E$.
- BFS = queue, DFS = stack.
- Sparse graph → list; dense graph or many edge queries → matrix.

**GATE asks:** rotation case/final root, balance factors, min AVL nodes, matrix-vs-list costs, BFS/DFS order.

**Traps:** rotation naming; deletion cascades; $E$ vs $2E$ list entries.

**Quick check:**

1. Insert 10, 20, 30 into an AVL tree: root?
2. Minimum nodes in an AVL tree of height 3 (edges)?
3. Undirected graph, $V=6$, $E=9$: adjacency-list entries total?

<details>
<summary>✅ Quick-check answers</summary>

1. RR case → left rotation → root 20.
2. $N(3)=7$.
3. $2E = 18$ entries (plus 6 list heads).

</details>

---

## 📋 Formula & theorem cheat sheet

| # | Fact | Formula / cost |
|---|---|---|
| 1 | Full binary tree leaves | $n_0 = n_2 + 1$ |
| 2 | Max nodes, height $h$ edges | $2^{h+1}-1$ |
| 3 | Min height for $n$ nodes | $\lceil\log_2(n+1)\rceil - 1$ |
| 4 | BST shapes / stack pop sequences | Catalan $C_n=\frac{1}{n+1}\binom{2n}{n}$ |
| 5 | BST search/insert/delete | $O(h)$; $O(\log n)$ balanced, $O(n)$ worst |
| 6 | Heap children (0-based) | $2i+1$, $2i+2$; parent $\lfloor(i-1)/2\rfloor$ |
| 7 | Heap peek / insert / extract | $O(1)$ / $O(\log n)$ / $O(\log n)$ |
| 8 | Build-heap (bottom-up) | $\Theta(n)$ via $\sum h/2^h = 2$ |
| 9 | Heapsort | $O(n\log n)$, in-place, not stable |
| 10 | Circular queue (size $n$, wasted slot) | capacity $n-1$; full: $(rear+1)\%n = front$ |
| 11 | Queue from two stacks | amortised $O(1)$ per operation |
| 12 | Hash load factor | $\alpha = n/m$; open addressing needs $\alpha<1$ |
| 13 | Expected probes, open addressing | unsuccessful $\le 1/(1-\alpha)$ |
| 14 | Expected search, chaining | $\Theta(1+\alpha)$ unsuccessful |
| 15 | AVL balance / sparsest tree | BF $\in\{-1,0,1\}$; $N(h)=N(h-1)+N(h-2)+1$ |
| 16 | Graph storage | matrix $\Theta(V^2)$; list $\Theta(V+E)$; $\sum \deg = 2E$ |

---

## ✍️ Practice — original questions

> [!NOTE]
> 14 **original** GATE-style questions (MCQ/MSQ/NAT) written for this repo — **not** NPTEL mock or PYQ reproductions. Attempt timed, then open answers. Real PYQs: [topic tests](https://gateoverflow.in/topic-exams), [previous years](https://gateoverflow.in/previous-years). Free NPTEL GATE 2027 mocks (registered learners, Sundays 2–5 pm IST, register by Friday 5 pm, access within 48h): [portal](https://gate.nptel.ac.in/), [mock page](https://gate.nptel.ac.in/exam.html) — behind login, not reproduced here.

#### Q1 (MCQ)

```c
int m[3][4];
int *p = &m[0][0];
```

Which expression equals `m[2][1]`?

- **A.** `p[6]`
- **B.** `p[9]`
- **C.** `*(p+2)+1`
- **D.** `p[2][1]`

<details>
<summary>✅ Answer Q1</summary>

**B.** Offset $=2\times4+1=9$.
</details>

#### Q2 (NAT)

What is the value printed by the second `printf`?

```c
int g(int n) {
    static int s = 1;
    s *= 2;
    if (n == 0) return s;
    return g(n - 1);
}

int main() {
    printf("%d ", g(2));
    printf("%d", g(1));
}
```

Your answer: ______

<details>
<summary>✅ Answer Q2</summary>

**32.** `g(2)`: s goes 2, 4, 8 → prints 8. Static persists: `g(1)`: s goes 16, 32 → prints 32.
</details>

#### Q3 (MSQ)

Which statements are true?

- **A.** `char s[] = "hi"; sizeof(s) == 3`
- **B.** `char *t = "hi"; t[0] = 'H';` is safe
- **C.** For `int a[4]`, `&a + 1` points just past the whole array
- **D.** A function parameter `int a[]` has `sizeof(a)` equal to the array's byte size

<details>
<summary>✅ Answer Q3</summary>

**A, C.** B is undefined behaviour; D's parameter is a pointer.
</details>

#### Q4 (MCQ)

A binary tree has preorder `A B D E C F` and inorder `D B E A F C`. Its postorder is:

- **A.** `D E B F C A`
- **B.** `D B E F C A`
- **C.** `E D B F C A`
- **D.** `D E B C F A`

<details>
<summary>✅ Answer Q4</summary>

**A.** Root A; left B(D,E); right C(F,–). Postorder D E B F C A.
</details>

#### Q5 (NAT)

Keys 40, 20, 60, 10, 30, 50, 70 are inserted into an empty BST. How many comparisons does a successful search for 30 make (counting the comparison at each visited node)?

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**3.** Path 40 → 20 → 30.
</details>

#### Q6 (MCQ)

Max-heap array (0-based): `[90, 70, 80, 40, 60, 50]`. After one extract-max, the array is:

- **A.** `[80, 70, 50, 40, 60]`
- **B.** `[70, 60, 80, 40, 50]`
- **C.** `[80, 60, 70, 40, 50]`
- **D.** `[70, 80, 50, 40, 60]`

<details>
<summary>✅ Answer Q6</summary>

**A.** 50 to root, swap with larger child 80 → `[80,70,50,40,60]`.
</details>

#### Q7 (NAT)

Building a max-heap bottom-up from `[3, 9, 2, 7, 5]`: how many swaps occur in total?

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

**2.** Index 1: no swap. Index 0: 3↔9, then 3↔7 → `[9,7,2,3,5]`.
</details>

#### Q8 (MSQ)

Circular queue in an array of size 6, wasted-slot scheme, `front = 4`, `rear = 3`. Which are true?

- **A.** The queue is full
- **B.** It holds 5 elements
- **C.** It holds 4 elements
- **D.** Next enqueue is allowed

<details>
<summary>✅ Answer Q8</summary>

**A and B.** $(rear+1)\%6 = 4 = front$ → full. Count $= (3-4+6)\%6 = 5 = n-1$. D is false.
</details>

#### Q9 (MCQ)

Postfix form of `a + b * c ^ d - e` (with `^` right-associative, highest precedence) is:

- **A.** `a b c d ^ * + e -`
- **B.** `a b c * d ^ + e -`
- **C.** `a b + c d ^ * e -`
- **D.** `a b c d * ^ + e -`

<details>
<summary>✅ Answer Q9</summary>

**A.** `c^d` first, then `b*(c^d)`, then `a + …`, finally `- e`.
</details>

#### Q10 (NAT)

Hash table $m=13$, $h(k)=k \bmod 13$, linear probing. Insert 27, 40, 53, 14 in order. At which slot does 14 land?

Your answer: ______

<details>
<summary>✅ Answer Q10</summary>

**4.** 27→1, 40→1 taken→2, 53→1,2 taken→3. Then $14 \bmod 13 = 1$, probes 1, 2, 3 are occupied, so 14 lands at slot 4.
</details>

#### Q11 (MSQ)

Which are true?

- **A.** Inorder traversal of a max-heap gives descending order
- **B.** The second-largest key in a max-heap is a child of the root
- **C.** Every AVL tree is a BST
- **D.** Inserting sorted keys into a plain BST gives height $n-1$

<details>
<summary>✅ Answer Q11</summary>

**B, C, D.** A false (heap ≠ sorted); D forms a chain.
</details>

#### Q12 (NAT)

Minimum number of nodes in an AVL tree of height 4 (edges, leaf height 0)?

Your answer: ______

<details>
<summary>✅ Answer Q12</summary>

**12.** $N(0)=1, N(1)=2, N(2)=4, N(3)=7, N(4)=N(3)+N(2)+1=12$.
</details>

#### Q13 (MCQ)

A singly linked list `10 → 20 → 30 → NULL`, `head` points to 10. After the following code, the structure reachable from `head` is:

```c
head->next->next = head;
head = head->next;
```

- **A.** `20 → 30 → NULL`
- **B.** `20 → 30 → 10 → 20 → …` (cycle)
- **C.** `20 → 10 → NULL`
- **D.** `30 → 10 → 20 → NULL`

<details>
<summary>✅ Answer Q13</summary>

**B.** 30's `next` points back to 10 (cycle); `head` moves to 20.
</details>

#### Q14 (NAT)

Open addressing, $\alpha = 0.8$. The standard bound on expected probes for an unsuccessful search is ___.

Your answer: ______

<details>
<summary>✅ Answer Q14</summary>

**5.** $1/(1-\alpha) = 1/0.2 = 5$.
</details>

---

## 🔗 Sources & further study

Original synthesis; sources used for structure/fact-checking.

- 🎓 **NPTEL:**
  - [Programming, Data Structures and Algorithms using C](https://onlinecourses-archive.nptel.ac.in/noc18_cs25/preview)
  - [Programming, Data Structures and Algorithms using Python](https://nptel.ac.in/courses/106106145) (concepts/BST intuition)
- 🎓 **NPTEL GATE:** [portal](https://gate.nptel.ac.in/) · [mock page](https://gate.nptel.ac.in/exam.html) — free Sunday 2–5 pm IST mocks, register by Friday 5 pm, access within 48h
- 📝 **GeeksforGeeks:**
  - [char s[] vs char *s](https://www.geeksforgeeks.org/c/whats-difference-between-char-s-and-char-s-in-c/)
  - [binary heap notes for GATE](https://www.geeksforgeeks.org/dsa/binary-heap-notes-for-gate-exam/)
  - [build-heap complexity](https://www.geeksforgeeks.org/dsa/time-complexity-of-building-a-heap/)
  - [open addressing](https://www.geeksforgeeks.org/hashing-set-3-open-addressing/)
  - [hashing practice problems](https://www.geeksforgeeks.org/dsa/practice-problems-on-hashing/)
  - [AVL tree introduction](https://www.geeksforgeeks.org/dsa/introduction-to-avl-tree/)
  - [last-minute DS notes](https://www.geeksforgeeks.org/dsa/lmns-data-structures/)
- ❓ **PYQs:**
  - [GATE Overflow topic tests](https://gateoverflow.in/topic-exams)
  - [GATE Overflow previous years](https://gateoverflow.in/previous-years)

## ✅ Revision checklist

- [ ] Trace 10 C programs on paper before checking outputs
- [ ] Recite precedence rows and the `*p++` / `(*p)++` / `++*p` distinction
- [ ] Reconstruct trees from traversal pairs in <2 minutes
- [ ] $n_0=n_2+1$, Catalan to $C_4$, height bounds from memory
- [ ] Insert + extract on a heap array; prove build-heap $\Theta(n)$ from $\sum h/2^h$
- [ ] Circular queue: full/empty/count formulas; trace a wrap-around sequence
- [ ] Convert infix ↔ postfix and evaluate postfix, respecting `^` associativity
- [ ] Hashing: linear/quadratic/double probing traces, tombstones, $\alpha$ probe bounds
- [ ] AVL: four rotation cases from balance factors; $N(h)$ recurrence values
- [ ] Graph: matrix vs list space and neighbour/edge-lookup costs
- [ ] PYQ topic tests (C, trees/BST, heaps) done, misses logged
- [ ] Cheat sheet re-read on 3 Jan and once in January

---
[← Back to atlas home](../README.md) · [Subject README](README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
