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


---

## 1. 🔴 Programming in C

### 1.1 Pointers and arrays: one idea, two types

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

C copies every argument. To change the caller's variable, pass its address and dereference (the pointer is still passed by value).

```c
void swap_bad(int x, int y){ int t=x; x=y; y=t; }        /* swaps copies */
void swap_ok(int *x, int *y){ int t=*x; *x=*y; *y=t; }   /* swaps originals */
void bump(int a[]){ a[0] = 99; }   /* array decays: caller sees the change */
```

> [!TIP]
> For every write ask: *"caller's memory or a copy's?"* — especially when `p` was reassigned locally.

### 1.4 `static`, scope and lifetime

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

So `2+3*4 = 14`; `a < b == c` is `(a<b) == c`; `*p++` is `*(p++)` (use value, then move `p`); `(*p)++`/`++*p` increment the pointed-to value. `&&`/`||` **short-circuit** (`p != NULL && *p > 0` is safe). `-7/2 = -3`, `-7%2 = -1` (truncation toward zero); `char` promotes to `int`.

> [!WARNING]
> Modifying a variable twice between sequence points (`i = i++ + ++i;`) is **undefined behaviour**. Function-argument evaluation order is also unspecified — trace only defined, sequenced code.

### 1.6 Recursion: draw the call tree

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

**Quick check:** ① For `int a[5]`, what are `sizeof(a)` and `sizeof(a+0)` on 64-bit? ② `int x=5; int *p=&x; printf("%d", (*p)++); printf("%d", x);` ③ Why does `swap_bad` fail but `bump` succeed?

<details><summary>Answers</summary>

① 20 and 8 (decay). ② Prints `5` then `6`. ③ `swap_bad` receives copies of two ints; `bump` receives a copy of the *address*, so writing through it reaches the caller's array.
</details>

---

## 2. 🔴 Binary trees and BSTs

### 2.1 Definitions and counting properties

**Height** here = edges on the longest root-to-leaf path (leaf 0, empty −1); some GATE questions count nodes — read the statement. **Full:** every node has 0 or 2 children. **Complete:** levels filled left-to-right (heaps). **Perfect:** all leaves at one depth.

> [!IMPORTANT]
> **Leaf theorem:** in a full binary tree, if $n_0$ = leaves and $n_2$ = nodes with two children, then
> $$n_0 = n_2 + 1$$
> Proof: nodes $n=n_0+n_1+n_2$, edges $n-1=n_1+2n_2$; subtract → $n_0=n_2+1$ (any binary tree).

Height $h$ ⇒ at most $2^{h+1}-1$ nodes; $n$ nodes ⇒ height between $\lceil\log_2(n+1)\rceil-1$ and $n-1$. Distinct binary-tree shapes (= BSTs on $n$ distinct keys) = Catalan number:

$$C_n = \frac{1}{n+1}\binom{2n}{n}, \qquad C_0=1,\ C_1=1,\ C_2=2,\ C_3=5,\ C_4=14$$

### 2.2 Traversals and reconstruction

Insert `8,3,10,1,6,14,4,7,13` into empty BST: root 8; 3,10 below; 1,6 under 3; 14 under 10; 4,7 under 6; 13 left of 14.

| Traversal | Order rule | Result |
|---|---|---|
| Preorder | root, left, right | 8 3 1 6 4 7 10 14 13 |
| Inorder | left, root, right | 1 3 4 6 7 8 10 13 14 |
| Postorder | left, right, root | 1 4 7 6 3 13 14 10 8 |
| Level order | breadth-first (queue) | 8 3 10 1 6 14 4 7 13 |

**Reconstruction:** preorder+inorder or postorder+inorder determine the tree uniquely (root first/last; inorder splits subtrees). Preorder+postorder alone does **not** (except full trees). BST inorder is sorted — fastest validity check. Level order = queue; depth-first orders = recursion/stack.

### 2.3 BST operations

**Property:** left subtree keys < node < right subtree keys (whole subtrees, not just children). Search/insert: $O(h)$ — $O(\log n)$ balanced, $O(n)$ if sorted insertions degenerate to a chain. **Successor** = minimum of right subtree, else nearest ancestor where node is in its left subtree. **Deletion:** leaf → remove; one child → splice up; two children → copy successor key, delete successor node.

**Example:** delete 3: successor 4 replaces it, old 4 leaf removed. Search 7: 8→3→6→7, 4 comparisons.

> [!TIP]
> Root = first inserted key; if its right subtree holds $p$ of keys $1..n$, root $=n-p$.

**GATE asks:** reconstruction, height after insertions, valid insertion/search sequences, successor/predecessor, counting.

**Traps:** height convention; full/complete/perfect mix-ups; parent-only BST check; preorder+postorder assumption.

**Quick check:** ① A full binary tree has 11 internal (2-child) nodes — how many leaves and total nodes? ② Minimum height (edges) for 100 nodes? ③ Can `5, 2, 8, 1` be a BST search path for key 1 in some BST containing 1,2,5,8?

<details><summary>Answers</summary>

① Leaves $=12$, total $=23$. ② $\lceil\log_2 101\rceil-1 = 7-1 = 6$. ③ Yes: 5 → left to 2 → (8 is impossible after going left of 5, since keys there are < 5) — so **no**, the path is invalid.
</details>

---

## 3. 🔴 Heaps and priority queues

A binary heap is a **complete** tree with the **heap property** (max-heap: parent ≥ children). Only the root is guaranteed extreme — a heap is *not* sorted.

### 3.1 Array storage and index arithmetic

Completeness ⇒ level-order array storage, no pointers:

| Indexing | Left child | Right child | Parent |
|---|---|---|---|
| 0-based, node $i$ | $2i+1$ | $2i+2$ | $\lfloor (i-1)/2 \rfloor$ |
| 1-based, node $i$ | $2i$ | $2i+1$ | $\lfloor i/2 \rfloor$ |

Leaves occupy roughly the second half: in 0-based indexing, indices $\lfloor n/2 \rfloor$ to $n-1$ are leaves.

### 3.2 Insert, extract, heapify

**Insert:** append, bubble up — $O(\log n)$. **Extract-max:** move last element to root, heapify down swapping with the *larger* child — $O(\log n)$. **Peek:** $O(1)$. Arbitrary search: $\Theta(n)$; max-heap minimum is a leaf.

**Trace:** insert 45 into `[50,30,40,10,20]` → append, swap with parent 40 → `[50,30,45,10,20,40]`. Extract-max: 40 to root, swap with larger child 45 → **`[45,30,40,10,20]`**. ✅

### 3.3 Build-heap is $\Theta(n)$, not $\Theta(n \log n)$

Heapify from last internal node to root: most nodes sit near leaves and move little. At most $\lceil n/2^{h+1}\rceil$ nodes have height $h$, each costing $O(h)$:

$$T(n) = \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil O(h) = O\!\left(n \sum_{h=0}^{\infty} \frac{h}{2^{h}}\right) = O(n \cdot 2) = O(n)$$

using $\sum h x^h = x/(1-x)^2$ at $x=\tfrac12$. Building by $n$ insertions is $\Theta(n\log n)$ worst-case (ascending input into max-heap). Heapsort = build $\Theta(n)$ + $n$ extracts, in-place.

**Trace:** build from `[4,10,3,5,1]`: heapify index 1 fine; index 0 swaps 4↔10 → `[10,4,3,5,1]`, then 4↔5 → **`[10,5,3,4,1]`**.

> [!IMPORTANT]
> **Priority queue:** peek $O(1)$, insert/extract/decrease-key $O(\log n)$, build/merge $\Theta(n)$. Hence Dijkstra/Prim heaps and size-$k$ min-heap for "k largest" in $O(n\log k)$.

**GATE asks:** insert/extract arrays, build-heap proof, index arithmetic, second-max location, $d$-ary heaps (children from $di+1$, height $\log_d n$).

**Traps:** swapping with smaller child; build-heap $\Theta(n\log n)$ claim; heap = sorted fallacy; 0/1-based mix-ups.

**Quick check:** ① In a 0-based heap of 15 elements, which indices are leaves? ② Cost of finding the minimum in a max-heap? ③ Inserting ascending keys one-by-one into a max-heap: total cost?

<details><summary>Answers</summary>

① Indices 7–14. ② $\Theta(n)$ — scan the leaves. ③ Each insert bubbles to the root: $\sum \log i = \Theta(n \log n)$.
</details>

---

## 4. 🟠 Linked lists, stacks and queues

### 4.1 Linked lists: pointer surgery in the right order

```c
struct Node { int data; struct Node *next; };
/* insert x at head */
struct Node *t = malloc(sizeof *t);
t->data = x; t->next = head; head = t;
```

**Save before you overwrite.** Reversal needs `prev/cur/next`: save `cur->next`, flip it to `prev`, advance. Losing the only pointer to the rest of the list is the classic GATE bug. Insert/delete at known position $O(1)$; search/index access $\Theta(n)$; tail pointer ⇒ append $O(1)$; circular list with `p` at the *last* node ⇒ queue insert/delete both $O(1)$; doubly linked ⇒ delete given node $O(1)$.

| Operation | Array | Singly linked list |
|---|---|---|
| Access $i$-th | $O(1)$ | $\Theta(n)$ |
| Insert at head | $\Theta(n)$ shift | $O(1)$ |
| Insert at tail | $O(1)$ amortised | $O(1)$ with tail pointer |
| Search | $\Theta(n)$ ($\log n$ if sorted) | $\Theta(n)$ |

### 4.2 Stacks and expression evaluation

Stack = LIFO, push/pop/peek $O(1)$: parentheses, DFS, recursion simulation, expressions. **Postfix:** push operands; on an operator pop two (first popped = right operand), apply, push. `5 3 + 2 *` → 8, then **16**. **Infix→postfix:** operator stack; pop while top has higher precedence, or equal for left-associative operators; `^` is right-associative (`a^b^c = a^(b^c)`).

> [!TIP]
> Pushes $1..n$ in order ⇒ number of valid pop sequences $=C_n$ (Catalan, as BST shapes).

### 4.3 Queues and the circular queue

Queue = FIFO, both ends $O(1)$; BFS/level-order are its signature uses. Circular array size $n$, one wasted slot: **empty** iff `front == rear`; **full** iff `(rear+1)%n == front`; capacity $n-1$; count $=(rear-front+n)\bmod n$. An explicit `count` allows all $n$ slots. Two-stack queue (refill S2 by reversing S1 when empty) is **amortised** $O(1)$ — each element moves once.

**Trace:** size 5, `front=rear=0`. Enqueue 10,20,30 (`rear=3`); dequeue ×2 (`front=2`); enqueue 40,50 (`rear` wraps to 0); enqueue 60 (`rear=1`). Next would give `(1+1)%5=2=front` → **full**, 4 elements (30,40,50,60) $=n-1$.

**GATE asks:** pointer-code output, expression conversion/evaluation, circular-queue states, stack permutations, amortised costs.

**Traps:** overwriting `next` unsaved; operand order for `-`/`/`; wasted-slot assumption; amortised ≠ worst-case.

**Quick check:** ① Evaluate postfix `4 2 3 * - 5 +`. ② Array size 8 circular queue (wasted-slot scheme): max elements? ③ Push 1,2,3 then pop, push 4, pop all: pop sequence?

<details><summary>Answers</summary>

① $4-(2\cdot3)+5 = 3$. ② 7. ③ 3, 4, 2, 1.
</details>

---

## 5. 🟠 Hashing

Hashing maps keys via $h(k)$ for expected $O(1)$ operations. **Load factor** ($n$ keys, $m$ slots):

$$\alpha = \frac{n}{m}$$

$h(k)=k\bmod m$ works best with $m$ prime. Collisions are unavoidable; choose how to resolve them.

### 5.1 Chaining

Each slot holds a list of colliding keys; $\alpha$ may exceed 1. Expected cost: $\Theta(1+\alpha)$ unsuccessful, $\approx 1+\alpha/2$ successful. Worst case $\Theta(n)$.

### 5.2 Open addressing: probing

Keys live in the table, so $\alpha<1$; performance collapses as $\alpha\to1$. Probe $i$ ($i=0,1,\dots$):

| Method | Probe slot | Notes |
|---|---|---|
| Linear probing | $(h(k) + i) \bmod m$ | Simple, cache-friendly; suffers **primary clustering** (long occupied runs grow) |
| Quadratic probing | $(h(k) + c_1 i + c_2 i^2) \bmod m$ | Less clustering; may not visit all slots unless $m$, $c_1$, $c_2$ chosen well |
| Double hashing | $(h_1(k) + i \cdot h_2(k)) \bmod m$ | Best spread; need $h_2(k)$ coprime to $m$ and never 0 |

Expected probes: unsuccessful $\le 1/(1-\alpha)$, successful $\le (1/\alpha)\ln(1/(1-\alpha))$. At $\alpha=0.9$ unsuccessful hits 10 — rehash around $\alpha\approx0.7$.

> [!WARNING]
> Open-addressing deletion needs a **tombstone**, not an empty slot — else probe chains break. Searches skip it; insertions may reuse it.

**Example:** $m=11$, insert 15, 26, 37, 48 (all hash to 4). Linear → slots **4,5,6,7** (cluster). Quadratic ($i^2$) → **4,5,8,2**. Double hashing, $h_2=1+(k\bmod10)$ → **4,0,1,2**. ✅

**GATE asks:** final tables, probe counts, possible insertion orders (a key at $s$ probed through all occupied slots from $h(k)$ to $s$), $\alpha$ bounds, chain lengths.

**Traps:** no wrap-around; $h_2=0$ or sharing a factor with $m$; emptying slot on delete; $\alpha=1$ in open addressing.

**Quick check:** ① $m=10$, linear probing, insert 25, 35, 45: slots? ② $\alpha=0.75$: bound on expected unsuccessful probes (open addressing)? ③ Why must $h_2(k) \ne 0$?

<details><summary>Answers</summary>

① All hash to 5 → slots 5, 6, 7. ② $1/(1-0.75) = 4$. ③ Otherwise every probe revisits the same slot and insertion never progresses.
</details>

---

## 6. 🟡 AVL trees and graph representation

### 6.1 AVL: a BST that refuses to degenerate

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

**Matrix:** $\Theta(V^2)$ space, edge query $O(1)$, neighbours $\Theta(V)$. **List:** $\Theta(V+E)$, neighbours $\Theta(\deg u)$, edge query $\Theta(\deg u)$. Undirected: $\sum\deg = 2E$. BFS = queue, DFS = stack; both $\Theta(V+E)$ with lists, $\Theta(V^2)$ with matrix. Sparse → list; dense/edge queries → matrix.

**GATE asks:** rotation case/final root, balance factors, min AVL nodes, matrix-vs-list costs, BFS/DFS order.

**Traps:** rotation naming; deletion cascades; $E$ vs $2E$ list entries.

**Quick check:** ① Insert 10, 20, 30 into an AVL tree: root? ② Minimum nodes in an AVL tree of height 3 (edges)? ③ Undirected graph, $V=6$, $E=9$: adjacency-list entries total?

<details><summary>Answers</summary>

① RR case → left rotation → root 20. ② $N(3)=7$. ③ $2E = 18$ entries (plus 6 list heads).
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

**Q1 (MCQ).** `int m[3][4]; int *p = &m[0][0];` Which expression equals `m[2][1]`?
A) `p[6]`  B) `p[9]`  C) `*(p+2)+1`  D) `p[2][1]`

<details><summary>Answer Q1</summary>

**B.** Offset $=2\times4+1=9$.
</details>

**Q2 (NAT).** Output of the second `printf` value?

```c
int g(int n){ static int s = 1; s *= 2; if (n == 0) return s; return g(n-1); }
int main(){ printf("%d ", g(2)); printf("%d", g(1)); }
```

<details><summary>Answer Q2</summary>

**32.** `g(2)`: s goes 2, 4, 8 → prints 8. Static persists: `g(1)`: s goes 16, 32 → prints 32.
</details>

**Q3 (MSQ).** Which statements are true?
A) `char s[] = "hi"; sizeof(s) == 3`
B) `char *t = "hi"; t[0] = 'H';` is safe
C) For `int a[4]`, `&a + 1` points just past the whole array
D) A function parameter `int a[]` has `sizeof(a)` equal to the array's byte size

<details><summary>Answer Q3</summary>

**A, C.** B is undefined behaviour; D's parameter is a pointer.
</details>

**Q4 (MCQ).** A binary tree has preorder `A B D E C F` and inorder `D B E A F C`. Its postorder is:
A) `D E B F C A`  B) `D B E F C A`  C) `E D B F C A`  D) `D E B C F A`

<details><summary>Answer Q4</summary>

**A.** Root A; left B(D,E); right C(F,–). Postorder D E B F C A.
</details>

**Q5 (NAT).** Keys 40, 20, 60, 10, 30, 50, 70 are inserted into an empty BST. How many comparisons does a successful search for 30 make (counting the comparison at each visited node)?

<details><summary>Answer Q5</summary>

**3.** Path 40 → 20 → 30.
</details>

**Q6 (MCQ).** Max-heap array (0-based): `[90, 70, 80, 40, 60, 50]`. After one extract-max, the array is:
A) `[80, 70, 50, 40, 60]`  B) `[70, 60, 80, 40, 50]`
C) `[80, 60, 70, 40, 50]`  D) `[70, 80, 50, 40, 60]`

<details><summary>Answer Q6</summary>

**A.** 50 to root, swap with larger child 80 → `[80,70,50,40,60]`.
</details>

**Q7 (NAT).** Building a max-heap bottom-up from `[3, 9, 2, 7, 5]`: how many swaps occur in total?

<details><summary>Answer Q7</summary>

**2.** Index 1: no swap. Index 0: 3↔9, then 3↔7 → `[9,7,2,3,5]`.
</details>

**Q8 (MSQ).** Circular queue in an array of size 6, wasted-slot scheme, `front = 4`, `rear = 3`. Which are true?
A) The queue is full  B) It holds 5 elements  C) It holds 4 elements  D) Next enqueue is allowed

<details><summary>Answer Q8</summary>

**A and B.** $(rear+1)\%6 = 4 = front$ → full. Count $= (3-4+6)\%6 = 5 = n-1$. D is false.
</details>

**Q9 (MCQ).** Postfix form of `a + b * c ^ d - e` (with `^` right-associative, highest precedence) is:
A) `a b c d ^ * + e -`  B) `a b c * d ^ + e -`
C) `a b + c d ^ * e -`  D) `a b c d * ^ + e -`

<details><summary>Answer Q9</summary>

**A.** `c^d` first, then `b*(c^d)`, then `a + …`, finally `- e`.
</details>

**Q10 (NAT).** Hash table $m=13$, $h(k)=k \bmod 13$, linear probing. Insert 27, 40, 53, 14 in order. At which slot does 14 land?

<details><summary>Answer Q10</summary>

**4.** 27→1, 40→1 taken→2, 53→1,2 taken→3. Then $14 \bmod 13 = 1$, probes 1, 2, 3 are occupied, so 14 lands at slot 4.
</details>

**Q11 (MSQ).** Which are true?
A) Inorder traversal of a max-heap gives descending order
B) The second-largest key in a max-heap is a child of the root
C) Every AVL tree is a BST
D) Inserting sorted keys into a plain BST gives height $n-1$

<details><summary>Answer Q11</summary>

**B, C, D.** A false (heap ≠ sorted); D forms a chain.
</details>

**Q12 (NAT).** Minimum number of nodes in an AVL tree of height 4 (edges, leaf height 0)?

<details><summary>Answer Q12</summary>

**12.** $N(0)=1, N(1)=2, N(2)=4, N(3)=7, N(4)=N(3)+N(2)+1=12$.
</details>

**Q13 (MCQ).** A singly linked list `10 → 20 → 30 → NULL`, `head` points to 10. After `head->next->next = head; head = head->next;` the structure reachable from `head` is:
A) `20 → 30 → NULL`  B) `20 → 30 → 10 → 20 → …` (cycle)
C) `20 → 10 → NULL`  D) `30 → 10 → 20 → NULL`

<details><summary>Answer Q13</summary>

**B.** 30's `next` points back to 10 (cycle); `head` moves to 20.
</details>

**Q14 (NAT).** Open addressing, $\alpha = 0.8$. The standard bound on expected probes for an unsuccessful search is ___.

<details><summary>Answer Q14</summary>

**5.** $1/(1-\alpha) = 1/0.2 = 5$.
</details>

---

## 🔗 Sources & further study

Original synthesis; sources used for structure/fact-checking.

- 🎓 **NPTEL:** [Programming, Data Structures and Algorithms using C](https://onlinecourses-archive.nptel.ac.in/noc18_cs25/preview) · [using Python](https://nptel.ac.in/courses/106106145) (concepts/BST intuition)
- 🎓 **NPTEL GATE:** [portal](https://gate.nptel.ac.in/) · [mock page](https://gate.nptel.ac.in/exam.html) — free Sunday 2–5 pm IST mocks, register by Friday 5 pm, access within 48h
- 📝 **GeeksforGeeks:** [char s[] vs char *s](https://www.geeksforgeeks.org/c/whats-difference-between-char-s-and-char-s-in-c/) · [binary heap notes for GATE](https://www.geeksforgeeks.org/dsa/binary-heap-notes-for-gate-exam/) · [build-heap complexity](https://www.geeksforgeeks.org/dsa/time-complexity-of-building-a-heap/) · [open addressing](https://www.geeksforgeeks.org/hashing-set-3-open-addressing/) · [hashing practice problems](https://www.geeksforgeeks.org/dsa/practice-problems-on-hashing/) · [AVL tree introduction](https://www.geeksforgeeks.org/dsa/introduction-to-avl-tree/) · [last-minute DS notes](https://www.geeksforgeeks.org/dsa/lmns-data-structures/)
- ❓ **PYQs:** [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) · [GATE Overflow previous years](https://gateoverflow.in/previous-years)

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
