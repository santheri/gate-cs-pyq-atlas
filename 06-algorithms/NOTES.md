# 🧮 Algorithms — Detailed Study Notes

![GATE CS](https://img.shields.io/badge/GATE-CS%202027%20%2B%202028-blue) ![Priority](https://img.shields.io/badge/priority-S-red) ![Sprint](https://img.shields.io/badge/sprint-Fri%2025%20Dec-orange) ![Weightage](https://img.shields.io/badge/approx.%20weightage-8.6%20marks-green)

> **Sprint slot: Friday 25 December 2026** (Day 3 of the 23 Dec 2026–3 Jan 2027 full-time sprint). Algorithms is joint-heaviest in recent papers (~8.6 average, analyst estimate — GATE publishes no subject split). Treat 2027 seriously; every trace and error-log entry here compounds into 2028.

## 🎯 How to use these notes (one day)

1. **Morning (learn):** Must-master sections 1 and 5 first — asymptotic analysis/recurrences and graph algorithms carry the subject. Then sorting, greedy, DP.
2. **Afternoon (PYQs):** timed topic tests on [GATE Overflow topic-wise PYQs](https://gateoverflow.in/topic-exams) (filter: Algorithms → topic), full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years). Mark guesses with `?`.
3. **Evening (repair):** redo every wrong trace by hand, log it in the [error log](../error-log/README.md) (`C` concept, `S` silly, `T` time, `N` never seen), then attempt the original practice set at the end without peeking.
4. **Mocks:** [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [mock exams](https://gate.nptel.ac.in/exam.html) — free Sunday 2–5 pm IST mocks for registered learners; register by Friday 5 pm, 48-hour access. Never reproduce NPTEL mock questions; use them only as timed practice.

> [!TIP]
> Algorithms marks are mostly **trace marks**: given a graph/array/recurrence, simulate exactly. Speed comes from a fixed routine per algorithm (distance table, edge list, DP table), not from re-deriving theory in the exam hall.

## 🗺️ Topic map

| Topic | Tier | PYQ pattern GATE repeats |
|---|---|---|
| Graph algorithms: BFS/DFS, MST (Prim/Kruskal), shortest paths (Dijkstra/Bellman–Ford) | 🔴 Must-master | Trace on a given graph; MST uniqueness/cut property; negative-edge cases; complexity variants |
| Asymptotic complexity and recurrences | 🔴 Must-master | Master theorem cases, recursion-tree bounds, growth-rate comparison, loop analysis |
| Sorting and searching | 🟠 High-yield | Quicksort/mergesort/heapsort traces and worst cases; binary-search variants; lower bound |
| Greedy: Huffman coding, activity selection | 🟠 High-yield | Optimal merge pattern / Huffman cost; exchange-argument intuition |
| DP basics: LCS, matrix chain, knapsack | 🟠 High-yield | Table filling; optimal-substructure recognition; number of DP states |
| Hashing analysis, P/NP basics | 🟡 Good-to-cover | Expected probes, load factor; NP-completeness definitions/reductions at statement level |

```mermaid
flowchart LR
    A[Asymptotics + recurrences] --> B[Divide and conquer]
    B --> C[Sorting]
    A --> D[Greedy]
    A --> E[Dynamic programming]
    D --> F[MST + Dijkstra]
    E --> G[Floyd-Warshall]
    H[BFS / DFS] --> F
    H --> I[Topological sort]
```

## 🧠 Important concepts in very simple words

Read this first if a topic feels rusty. Each idea is said plainly, then the detailed section below gives the exact rules, formulas and traces.

### 📈 Big-O and friends: how fast does the work grow?
- These notations describe how running time grows when the input gets big, ignoring exact seconds and small constant factors.
- $O$ is a ceiling ("at most this fast-growing"), $\Omega$ is a floor ("at least this"), and $\Theta$ means both — the growth is pinned down exactly. Little-$o$ and little-$\omega$ are the strict versions.
- Analogy: saying a trip takes "at most 2 hours" ($O$), "at least 1 hour" ($\Omega$), or "about 1.5 hours either way" ($\Theta$).
- **Remember this line:** $2^{2n}$ is **not** $O(2^n)$ — the ratio $2^n$ keeps growing, so no constant can cover it.

### 🪜 The growth ladder: which function wins eventually?
- For large $n$: $1 \prec \log\log n \prec \log n \prec \sqrt n \prec n \prec n\log n \prec n^2 \prec n^3 \prec 2^n \prec n! \prec n^n$.
- Logarithms grow painfully slowly; exponentials explode. Any fixed power $n^k$ eventually loses to any exponential $c^n$ with $c>1$.
- To compare strange functions, take logarithms of both sides and compare those instead.
- **Remember this line:** rewrite $a^{\log n}$ as a power of $n$ first — e.g. $2^{\log_2 n \cdot \log_2\log_2 n} = n^{\log_2\log_2 n}$, whose exponent itself keeps growing.

### 🔁 Recurrence: the cost written in terms of smaller costs
- A **recurrence** says: total work = work for the smaller subproblems + work done at this level. Example: $T(n) = 2T(n/2) + n$ means "solve two halves, then spend $n$ combining".
- A **recursion tree** draws this out level by level so you can add up the work per level.
- **Remember this line:** subtractive recurrences like $T(n)=T(n-1)+n$ are solved by unrolling into a sum, not by the Master theorem.

### 👑 Master theorem: a ready-made answer for divide-and-conquer costs
- For $T(n) = aT(n/b) + f(n)$, compare the combining work $f(n)$ with the leaf work $n^{\log_b a}$ (the total work at the bottom of the tree).
- If leaves dominate, the answer is the leaf work. If the root dominates (and a regularity check passes), the answer is $f(n)$. If they match, you gain an extra $\log n$ factor.
- Analogy: is the cost mostly in the many small jobs at the bottom, the one big job at the top, or spread evenly over all levels?
- **Remember this line:** the gap must be *polynomial* (a power of $n$); a mere $\log n$ difference is the balanced case, not root-heavy.

### ✂️ Divide and conquer: split, solve the pieces, combine
- Break the problem into smaller copies of itself, solve each, then stitch the answers together. Merge sort, binary search and Strassen's matrix multiplication all follow this pattern.
- The total cost is decided by two things: how many pieces you make, and how expensive the stitching is.
- **Remember this line:** if the pieces shrink by subtracting (size $n-1$) instead of dividing, it is usually not divide and conquer at all.

### 🔀 Sorting: the rules of the game
- **Stable** means equal items keep their original order. **In-place** means almost no extra memory is used. No standard comparison sort is stable, in-place, *and* $\Theta(n\log n)$ in the worst case all at once.
- Merge sort is always $\Theta(n\log n)$ and stable but needs $\Theta(n)$ extra space. Heapsort is in-place and always $\Theta(n\log n)$ but not stable. Quicksort is fast on average but $\Theta(n^2)$ when pivots keep coming out extreme.
- **Remember this line:** building a heap is $\Theta(n)$, and counting/radix sort are only "linear" when the key range/digits are small.

### 🚧 The sorting lower bound: why comparisons cannot beat $n\log n$
- If an algorithm learns about keys only by comparing pairs, each comparison gives one yes/no bit. There are $n!$ possible orders to tell apart, so it needs at least $\log_2(n!) = \Theta(n\log n)$ comparisons in the worst case.
- Counting sort escapes this because it does not compare — it uses the key values themselves as addresses.
- **Remember this line:** the $\Omega(n\log n)$ bound applies to comparison sorts only; it says nothing about counting or radix sort.

### 🔎 Binary search: halve the haystack every step
- On a sorted array, check the middle element; if your target is smaller, throw away the right half, and vice versa. Each step halves what is left, so it takes $\Theta(\log n)$ comparisons.
- Analogy: finding a word in a dictionary by opening it in the middle again and again.
- **Remember this line:** variants (first/last occurrence, insertion point) stay $\Theta(\log n)$ — GATE asks for exact comparison counts, so fix your rounding rule first.

### 🎯 Greedy: take the best-looking choice now, never look back
- A greedy algorithm commits to the locally best choice at each step. It is correct only when some optimal solution can be shown to contain that first choice (the **greedy-choice property**).
- The usual proof is an **exchange argument**: take an optimal solution, swap its first choice for the greedy one, and show nothing gets worse.
- **Remember this line:** fractional knapsack is greedy (take by value-per-weight); 0/1 knapsack is not — that contrast is a favourite trap.

### 🗓️ Activity selection: finish early, fit more in
- To fit the most non-overlapping activities, always pick the compatible activity that **finishes earliest**. It leaves the most room for everything after it.
- Sorting by start time or by shortest duration sounds reasonable but fails.
- **Remember this line:** earliest finish time is the rule; an activity that starts earliest can still block two others.

### 🌲 Huffman coding: frequent symbols get short codes
- Repeatedly merge the two least frequent symbols into a group whose frequency is their sum. Rare symbols end up deep in the tree (long codes), frequent ones stay shallow (short codes).
- The total merge cost equals $\sum f_i \cdot \text{depth}_i$, the weighted external path length, and Huffman makes it as small as possible.
- Analogy: putting the books you use daily on the nearest shelf.
- **Remember this line:** when frequencies tie, the tree shape may differ but the total cost is the same.

### 🕸️ BFS and DFS: exploring a graph level by level or depth first
- **BFS** (breadth-first search) uses a queue and explores in widening rings, so it finds shortest paths in unweighted graphs.
- **DFS** (depth-first search) uses a stack/recursion and dives down one path as far as it can before backtracking; it gives finish times, cycle detection and topological order.
- **Remember this line:** in BFS, mark a vertex visited when you *enqueue* it, not when you dequeue it, or it can enter the queue twice.

### 🧭 Topological sort: an order that respects every arrow
- For a directed acyclic graph (a **DAG**: arrows, no cycles), a topological order lists vertices so every arrow points forward — like course prerequisites before the course.
- Kahn's method repeatedly removes a vertex with indegree 0 (nothing pointing into it). If it gets stuck with vertices left, the graph has a cycle.
- **Remember this line:** topological order exists only for DAGs, and it is usually not unique.

### 🌉 MST, Prim and Kruskal: cheapest network that connects everything
- A **minimum spanning tree (MST)** connects all vertices with the smallest total edge weight and no cycles.
- **Cut property:** the cheapest edge crossing any split of the vertices is safe to take. **Cycle property:** the heaviest edge on any cycle is never needed.
- **Prim** grows one tree by adding the cheapest edge leaving it; **Kruskal** sorts all edges and adds each one that joins two different trees.

| | Prim | Kruskal |
|---|---|---|
| Grows | One tree | A forest that merges |
| Main tool | Priority queue on vertices | Sorted edges + union–find |
| Feels like | Expanding a frontier | Picking cheap bridges that do not form a loop |

- **Remember this line:** if all edge weights are distinct, the MST is unique.

### 🛣️ Dijkstra: finalise the nearest unfinished vertex
- Keep a tentative distance for every vertex. Repeatedly take the unfinalised vertex with the smallest tentative distance, declare it final, and relax its outgoing edges (update neighbours if going through it is shorter).
- Analogy: ripples spreading from the source — the closest shore is reached first, for good.
- **Remember this line:** Dijkstra needs non-negative edge weights; one negative edge can make a "final" distance wrong.

### 🔄 Bellman–Ford and Floyd–Warshall: when edges can be negative
- **Bellman–Ford** relaxes *all* edges $V-1$ times. After $k$ rounds, distances using at most $k$ edges are correct; if round $V$ still improves something, a negative cycle is reachable.
- **Floyd–Warshall** answers all pairs at once in $O(V^3)$: it gradually allows more vertices to be used as intermediate stops.
- **Remember this line:** single source + negative edges → Bellman–Ford; all pairs on a modest graph → Floyd–Warshall; DAG → relax in topological order in $O(V+E)$.

### 🧩 Dynamic programming: solve each small piece once, write it down
- DP works when a problem is built from smaller versions of itself (**optimal substructure**) and the same small pieces keep reappearing (**overlapping subproblems**).
- Instead of recomputing, store each answer in a table. The exam skill is naming the **state** (what the table indices mean) and the **transition** (how a cell is built from earlier cells).
- Analogy: instead of re-adding a long bill from scratch each time, keep a running total on paper.
- **Remember this line:** total time = number of states × cost per transition.

### 🔤 LCS: the longest sequence hidden in both strings
- A **subsequence** keeps the order of characters but may skip some. LCS asks for the longest sequence that is a subsequence of both strings.
- If the next characters match, take them and move diagonally; otherwise, skip a character from one string or the other, whichever gives more.
- **Remember this line:** LCS is $\Theta(mn)$ in time; the table's bottom-right cell is the answer.

### 🎒 0/1 knapsack: take it whole or leave it
- Each item is either fully in the bag or fully out — no fractions. For each item you compare "skip it" vs "take it and use the best packing of the remaining space".
- Its $\Theta(nW)$ time is **pseudo-polynomial**: polynomial in the capacity value $W$, but exponential in the number of bits needed to write $W$ down.
- **Remember this line:** greedy by value-per-weight can fail badly here; that is exactly why DP is needed.

### 🧮 Matrix chain: brackets change the bill, not the answer
- Matrix multiplication gives the same result however you bracket it, but the number of scalar multiplications can differ hugely.
- DP tries every possible last split point $k$ for each chain segment and keeps the cheapest.
- **Remember this line:** $\Theta(n^3)$ time, and the number of bracketings is the Catalan number $C_{n-1}$.

> [!TIP]
> If you can say each "Remember this line" out loud without looking, you are ready for the detailed sections and the timed practice at the end.

---

## 1. 📈 Asymptotic analysis and recurrences 🔴

### 1.1 The five notations

**In simple words:** $O$ is a ceiling, $\Omega$ is a floor, and $\Theta$ means the growth rate is pinned down from both sides.

For eventually positive functions, with constants $c, c_1, c_2 > 0$ and some $n_0$:

| Notation | Meaning | Formal shape (for all $n \ge n_0$) | Analogy |
|---|---|---|---|
| $f = O(g)$ | upper bound | $f(n) \le c\,g(n)$ | $f \le g$ |
| $f = \Omega(g)$ | lower bound | $f(n) \ge c\,g(n)$ | $f \ge g$ |
| $f = \Theta(g)$ | tight bound | $c_1 g(n) \le f(n) \le c_2 g(n)$ | $f = g$ |
| $f = o(g)$ | strictly smaller | $\lim f/g = 0$ | $f < g$ |
| $f = \omega(g)$ | strictly larger | $\lim f/g = \infty$ | $f > g$ |

> [!IMPORTANT]
> **Growth ladder** (memorise; GATE loves ordering five functions):
> $$1 \prec \log\log n \prec \log n \prec \sqrt{n} \prec n \prec n\log n \prec n^2 \prec n^3 \prec 2^n \prec n! \prec n^n$$
> Useful comparisons: $\log n = o(n^\epsilon)$ for any $\epsilon>0$; $n^k = o(c^n)$ for $c>1$; $(\log n)^k = o(n^\epsilon)$. Compare $n^{\log n}$ vs $2^{\sqrt n}$ by taking logs: $(\log n)^2$ vs $\sqrt n$ — the latter wins, so $n^{\log n} = o(2^{\sqrt n})$.

**Worked example (original).** Order $f_1 = n^{1.5}$, $f_2 = n\log^2 n$, $f_3 = 2^{\log_2 n \cdot \log_2\log_2 n}$. Note $f_3 = n^{\log_2\log_2 n}$, an exponent that itself grows, so eventually $f_3$ beats any fixed power: $f_2 \prec f_1 \prec f_3$. Trick: rewrite $a^{\log n}$ forms as powers of $n$ first.

**Loop analysis routine:** count iterations of the innermost body.

- If the loop variable multiplies/divides, iterations are logarithmic.
- If the inner bound depends on the outer variable, sum the series:
  - $\sum_{i=1}^{n} i = \Theta(n^2)$
  - $\sum_{i=1}^{n} \log i = \log(n!) = \Theta(n\log n)$
  - $\sum_{i=0}^{\log n} 2^i = \Theta(n)$

**Quick-check:**

1. Graph with negative edges but no negative cycle, single source, sparse — which algorithm?
2. All-pairs shortest paths on 50 vertices — which algorithm?

<details>
<summary>✅ Quick-check answers</summary>

1. Bellman–Ford $O(VE)$, or relaxation in topological order if the graph is acyclic.
2. Floyd–Warshall — $50^3$ operations is fine.

</details>

<details>
<summary>✅ Quick-check answer</summary>

$\lceil\log_2 120\rceil = 7$.

</details>

1. Is $2^{2n} = O(2^n)$?
2. Is $\log(n!) = \Theta(n\log n)$?

<details>
<summary>✅ Quick-check answers</summary>

1. No — ratio $2^n \to \infty$.
2. Yes (Stirling).

</details>

### 1.2 Master theorem

**In simple words:** compare the combining work with the total leaf work — whichever dominates (or their tie) gives the answer.

> [!IMPORTANT]
> For $T(n) = aT(n/b) + f(n)$ with $a \ge 1$, $b > 1$, compare $f(n)$ with $n^{\log_b a}$ (the leaf work):
> - **Case 1 (leaf-heavy):** $f(n) = O(n^{\log_b a - \epsilon})$, some $\epsilon>0$ ⇒ $T(n) = \Theta(n^{\log_b a})$.
> - **Case 2 (balanced):** $f(n) = \Theta(n^{\log_b a}\log^k n)$, $k \ge 0$ ⇒ $T(n) = \Theta(n^{\log_b a}\log^{k+1} n)$.
> - **Case 3 (root-heavy):** $f(n) = \Omega(n^{\log_b a + \epsilon})$ **and** regularity $a f(n/b) \le c f(n)$ for some $c<1$ ⇒ $T(n) = \Theta(f(n))$.

The gap matters: the difference between $f(n)$ and $n^{\log_b a}$ must be **polynomial** (a power of $n$) for Cases 1 and 3.

- $f(n)=n\log n$ against $n^{\log_b a}=n$ differs only by a log factor — that is Case 2 with $k=1$, not Case 3.
- A true gap example is $f(n) = n/\log n$ against $n$: smaller, but not polynomially smaller. There the basic theorem is silent — use a recursion tree.

**Worked examples (original).**

| Recurrence | $n^{\log_b a}$ | Case | Answer |
|---|---|---|---|
| $T(n)=4T(n/2)+n$ | $n^2$ | 1 ($n$ polynomially smaller) | $\Theta(n^2)$ |
| $T(n)=2T(n/2)+n\log n$ | $n$ | 2, $k=1$ | $\Theta(n\log^2 n)$ |
| $T(n)=T(n/2)+1$ | $n^0=1$ | 2, $k=0$ | $\Theta(\log n)$ (binary search) |
| $T(n)=3T(n/2)+n^2$ | $n^{\log_2 3}\approx n^{1.58}$ | 3 (regularity: $3(n/2)^2=\tfrac34 n^2$) | $\Theta(n^2)$ |
| $T(n)=2T(n/2)+\sqrt n$ | $n$ | 1 | $\Theta(n)$ |

**Non-Master recurrences:** subtractive forms $T(n)=T(n-1)+n \Rightarrow \Theta(n^2)$; $T(n)=2T(n-1)+1 \Rightarrow \Theta(2^n)$; unequal splits $T(n)=T(n/3)+T(2n/3)+n \Rightarrow \Theta(n\log n)$ by recursion tree (each level costs $n$, height $\Theta(\log n)$). Akra–Bazzi generalises Master for unequal splits — know it exists; GATE rarely needs more than the tree argument.

> [!WARNING]
> **Traps:** (i) forgetting the polynomial-gap $\epsilon$ — $f(n)=n\log n$ vs $n$ is Case 2, not Case 3; (ii) applying Master to $T(n)=2T(n-2)+n$ (subtractive — invalid); (iii) $\log_b a$ arithmetic: $a=8,b=2 \Rightarrow 3$; $a=2,b=4 \Rightarrow \tfrac12$.

**PYQ pattern:** one direct Master application + one "which of these is $\Theta(\cdot)$" MSQ + one loop-counting NAT. Drill: 15 recurrence PYQs in one sitting.

---

## 2. 🔀 Sorting, searching and the lower bound 🟠

### 2.1 Why comparison sorting cannot beat $\Omega(n\log n)$

**In simple words:** each comparison gives one yes/no bit, and telling apart $n!$ orders needs at least $\log_2(n!)$ such bits.

> [!IMPORTANT]
> Any algorithm that learns about keys only by comparing them needs $\Omega(n\log n)$ comparisons in the worst case. **Proof sketch:** model it as a binary decision tree — each internal node is one comparison, each leaf is a final ordering. All $n!$ input permutations need distinct leaves, so with height $h$, $2^h \ge n!$, i.e. $h \ge \log_2(n!) = \Theta(n\log n)$ (Stirling, or $n! \ge (n/2)^{n/2}$). Merge sort and heapsort meet the bound, so they are asymptotically optimal **in the comparison model**.

Counting/radix/bucket sort escape the bound by using key *values* (indexing by key, inspecting digits) — they assume a bounded key range or distribution. That assumption is exactly what GATE tests.

### 2.2 Sorting comparison table

**In simple words:** no standard comparison sort is simultaneously stable, in-place and $\Theta(n\log n)$ in the worst case — every sort trades something away.

| Algorithm | Best | Average | Worst | Extra space | Stable? | In-place? |
|---|---|---|---|---|---|---|
| Insertion | $\Theta(n)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | ✅ | ✅ |
| Selection | $\Theta(n^2)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | ❌ (usual form) | ✅ |
| Bubble (flagged) | $\Theta(n)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | ✅ | ✅ |
| Merge | $\Theta(n\log n)$ | $\Theta(n\log n)$ | $\Theta(n\log n)$ | $\Theta(n)$ | ✅ | ❌ |
| Quick (random pivot) | $\Theta(n\log n)$ | $\Theta(n\log n)$ expected | $\Theta(n^2)$ | $O(\log n)$ stack avg | ❌ | ✅ |
| Heap | $\Theta(n\log n)$ | $\Theta(n\log n)$ | $\Theta(n\log n)$ | $O(1)$ | ❌ | ✅ |
| Counting ($k$ = range) | $\Theta(n+k)$ | $\Theta(n+k)$ | $\Theta(n+k)$ | $\Theta(n+k)$ | ✅ | ❌ |
| Radix ($d$ digits) | $\Theta(d(n+k))$ | same | same | $\Theta(n+k)$ | ✅ (needs stable digit sort) | ❌ |

**Facts GATE probes:**

- Building a heap is $\Theta(n)$ (not $n\log n$ — most nodes are near leaves).
- Heapsort's worst case is still $\Theta(n\log n)$.
- Quicksort's worst case hits when pivots are always extreme (sorted input + first/last pivot, or all-equal keys with naive partition).
- Merge sort suits linked lists and external sorting.
- Insertion sort wins on nearly-sorted data.

**Worked example (original).** Quicksort, first element as pivot, on $[7, 3, 9, 1, 5]$: pivot 7 partitions to $[3,1,5]\,7\,[9]$ (order depends on partition scheme — state yours); recurse left with pivot 3 → $[1]\,3\,[5]$. Comparisons here are modest, but on already-sorted $[1,3,5,7,9]$ the same rule peels one element per level: $4+3+2+1 = 10 = \Theta(n^2)$ comparisons. Randomised/median-of-three pivots make this unlikely, not impossible.

**Searching:** binary search $T(n)=T(n/2)+O(1)=\Theta(\log n)$ comparisons; variants (first/last occurrence, insertion point, rotated array) keep $\Theta(\log n)$ — GATE asks for exact comparison counts, so fix your mid/rounding convention before counting. Interpolation search is $O(\log\log n)$ average on uniform data, $O(n)$ worst.

> [!WARNING]
> **Traps:** "stable + in-place + $\Theta(n\log n)$ worst" — none of the standard five gives all three; counting sort is linear only if $k = O(n)$; radix sort must process least-significant digit first with a stable subroutine.

**Quick-check:** Minimum comparisons to sort 5 distinct keys in the worst case? $\lceil\log_2 120\rceil = 7$.

---

## 3. ✂️ Divide and conquer 🟠

**In simple words:** split the problem into smaller copies, solve each, then combine — the cost depends on how many pieces and how pricey the combining is.

Template: divide into subproblems, conquer recursively, combine. Cost is set by (number of subproblems) vs (combine cost) — exactly the Master-theorem comparison.

Canonical members:

- **Merge sort:** $2T(n/2)+\Theta(n)$
- **Binary search:** $T(n/2)+O(1)$
- **Quicksort:** combine is free, partition costs $\Theta(n)$, split quality decides
- **Strassen matrix multiplication:** $7T(n/2)+\Theta(n^2)=\Theta(n^{\log_2 7})\approx\Theta(n^{2.81})$
- **Closest pair:** $\Theta(n\log n)$
- **Karatsuba:** $3T(n/2)+O(n)=\Theta(n^{\log_2 3})$

**Worked example (original).** A procedure splits an array into 3 parts of size $n/4$ each (discarding a quarter) and merges in $\Theta(n)$: $T(n)=3T(n/4)+\Theta(n)$, $n^{\log_4 3}\approx n^{0.79} \prec n$, Case 3 ⇒ $\Theta(n)$. Moral: discarding data can make the root dominate.

**PYQ pattern:** "algorithm does X recursively, find complexity" — translate prose to a recurrence carefully; watch for subproblems of size $n-1$ disguised as divide-and-conquer.

---

## 4. 🎯 Greedy algorithms 🟠

**In simple words:** take the best-looking choice now and never revisit it — correct only when that choice is provably safe.

A greedy algorithm commits to a locally best choice and never revisits it. It is correct only when the problem has the **greedy-choice property** (some optimal solution contains the greedy first choice) plus **optimal substructure**. The standard proof is an **exchange argument**: take an optimal solution, swap its first choice for the greedy one, show it stays feasible and no worse.

### 4.1 Activity selection

**In simple words:** to fit in the most activities, always take the compatible one that finishes earliest.

Maximise the number of non-overlapping activities: sort by **finish time**, repeatedly take the earliest-finishing activity compatible with the last taken. $\Theta(n\log n)$ with sorting. Sorting by start time or by duration fails — GATE options love those.

**Worked example (original).** Activities $(s,f)$: A(1,4), B(3,5), C(0,6), D(5,7), E(3,9), F(5,9), G(6,10), H(8,11), I(8,12), J(2,14), K(12,16). Earliest finish first: A(→4), D(5–7), H(8–11), K(12–16) = **4 activities**. Note C starts earliest but blocks A and B — start-time greed fails.

### 4.2 Huffman coding / optimal merge pattern

**In simple words:** repeatedly merge the two rarest symbols, so frequent symbols end up with the shortest codes.

Repeatedly merge the two smallest frequencies (min-heap, $\Theta(n\log n)$); total merge cost equals the weighted external path length $\sum f_i \cdot \text{depth}_i$, which Huffman minimises among prefix codes. The same routine solves "minimum cost to merge files" (optimal merge pattern).

**Worked example (original).** Frequencies A=4, B=7, C=10, D=15, E=20 (total 56). Merges: $4+7=11$; $10+11=21$; $15+20=35$; $21+35=56$. Total cost $= 11+21+35+56 = \mathbf{123}$. One optimal tree: C at depth 2, A and B at depth 3, D and E at depth 2 — check: $10(2)+4(3)+7(3)+15(2)+20(2)=20+12+21+30+40=123$. ✓ Average code length $123/56 \approx 2.20$ bits/symbol.

> [!WARNING]
> **Traps:** Huffman tree shape is not unique when frequencies tie, but the **cost** is; a question asking for a specific code word must fix tie-breaking. Fractional knapsack is greedy (by value/weight ratio); 0/1 knapsack is **not** — that contrast is a favourite MSQ.

### 4.3 MST: Prim and Kruskal (greedy on graphs)

**In simple words:** the cheapest edge across any cut is always safe to take; Prim and Kruskal are two disciplined ways of collecting such edges.

> [!IMPORTANT]
> **Cut property:** for any cut of the graph, a minimum-weight edge crossing the cut belongs to some MST. **Cycle property:** a maximum-weight edge on any cycle belongs to no MST (if unique). Both Prim and Kruskal are just disciplined ways of adding cut-safe edges. If all edge weights are distinct, the MST is **unique**.

| | Prim | Kruskal |
|---|---|---|
| Growth | one tree, add cheapest edge leaving it | forest, add cheapest edge joining two trees |
| Data structure | priority queue on vertices | sort edges + union–find |
| Complexity | $O((V+E)\log V)$ binary heap; $O(V^2)$ array (dense) | $O(E\log E)$ |
| Needs | connected graph (else forest per component) | works component-wise naturally |

**Worked example (original).** Edges: B–C 1, A–B 2, D–E 2, C–D 3, B–D 4, A–C 5, C–E 6, B–E 7. Kruskal in order: B–C (1) ✓, A–B (2) ✓, D–E (2) ✓, C–D (3) joins {A,B,C}–{D,E} ✓ — 4 edges, done. MST weight $=1+2+2+3=\mathbf{8}$. Prim from A: add A–B (2), then B–C (1), then C–D (3), then D–E (2) — same tree, weight 8. B–D (4) is rejected by Kruskal because it closes cycle B–C–D–B, and indeed it is that cycle's heaviest edge.

**PYQ pattern:** "second-best MST", "is edge $e$ in every/some/no MST", MST weight after one edge weight changes, Prim with a specific start vertex and tie rule. Always list edges sorted before tracing Kruskal.

---

## 5. 🕸️ Graph traversals and shortest paths 🔴

### 5.1 BFS, DFS, topological sort

**In simple words:** BFS explores in widening rings with a queue; DFS dives down one path first with a stack.

| | BFS | DFS |
|---|---|---|
| Structure | queue | stack / recursion |
| Gives | shortest paths in **unweighted** graphs; level order | finish times, cycle detection, SCC (Kosaraju/Tarjan), topological order |
| Complexity | $O(V+E)$ adjacency list | $O(V+E)$ |
| Edge types (directed) | tree/cross | tree, back (⇒ cycle), forward, cross |

**Topological sort** (DAG only): Kahn's algorithm (repeatedly remove indegree-0 vertices, queue) or reverse DFS finish order. If Kahn stalls with vertices left, there is a cycle. Number of topological orders is a counting question — branch only on genuine choices.

**Worked example (original).** Edges: A→B, A→C, B→D, C→D, D→E, B→E. Indegrees: A0, B1, C1, D2, E2. Kahn: take A → B, C become free → take B (D:1, E:1), take C (D:0), take D (E:0), take E. Order A, B, C, D, E. (A, C, B, D, E is also valid — B/C order is a free choice.)

> [!WARNING]
> BFS/DFS **order depends on adjacency-list order** — if a PYQ expects one sequence, the neighbour order is given or implied; if not, only properties (levels, distances, parent relations) are well-defined. Mark visited **when enqueuing** in BFS, not when dequeuing, or vertices enter twice.

### 5.2 Shortest paths: pick the right tool

**In simple words:** non-negative edges allow Dijkstra's greedy finalisation; negative edges force Bellman–Ford, Floyd–Warshall, or topological relaxation.

| Algorithm | Problem | Negative edges? | Complexity | Idea |
|---|---|---|---|---|
| BFS | single-source, unweighted | n/a | $O(V+E)$ | level expansion |
| Dijkstra | single-source | ❌ | $O((V+E)\log V)$ heap; $O(V^2)$ array | greedily finalise smallest tentative distance |
| Bellman–Ford | single-source | ✅ (detects negative cycles) | $O(VE)$ | relax all edges $V-1$ times |
| Floyd–Warshall | all-pairs | ✅ (no negative cycle) | $O(V^3)$ | DP over allowed intermediate vertices |
| DAG shortest path | single-source in DAG | ✅ | $O(V+E)$ | relax in topological order |

Relaxation is the common move: if $dist[u] + w(u,v) < dist[v]$, update $dist[v]$.

**Dijkstra worked example (original).** S→A 2, S→B 5, A→B 1, A→C 4, B→C 1, B→D 6, C→D 3. Finalise S(0): A=2, B=5. Finalise A(2): B=min(5,3)=3, C=6. Finalise B(3): C=min(6,4)=4, D=9. Finalise C(4): D=min(9,7)=7. Finalise D(7). Distances: A2, B3, C4, D7.

**Why Dijkstra fails with negative edges (original).** S→A 2, S→B 3, B→A −2. True distance to A is $3-2=1$, but Dijkstra finalises A at 2 before processing B. The greedy invariant "smallest tentative distance is final" needs non-negative weights. Bellman–Ford handles this graph fine.

**Bellman–Ford facts:**

- After $k$ full relaxation rounds, distances using at most $k$ edges are correct.
- A shortest simple path has at most $V-1$ edges, hence $V-1$ rounds.
- If round $V$ still relaxes something reachable, a negative cycle is reachable.
- Early exit when a round changes nothing.

**Floyd–Warshall recurrence (DP):**
$$d_{ij}^{(k)} = \min\left(d_{ij}^{(k-1)},\ d_{ik}^{(k-1)} + d_{kj}^{(k-1)}\right)$$
where $k$ ranges over allowed intermediate vertices. In-place update is safe because $d_{ik}, d_{kj}$ do not improve using $k$ as intermediate in the same round. Negative diagonal entry afterwards ⇒ negative cycle.

**PYQ pattern:** distance table after $k$ relaxations; "which vertex is finalised third in Dijkstra"; modified weights (e.g. maximise product → minimise sum of $-\log w$); counting distinct shortest paths.

**Quick-check:** Graph with negative edges but no negative cycle, single source, sparse — Bellman–Ford $O(VE)$ or DAG order if acyclic. All-pairs on 50 vertices — Floyd–Warshall $50^3$ is fine.

---

## 6. 🧩 Dynamic programming 🟠

**In simple words:** when the same small subproblems keep reappearing, solve each once, store the answer, and reuse it.

DP = optimal substructure + overlapping subproblems + stored answers (memoisation top-down, tabulation bottom-up). The exam skill is writing the **state** and **transition**, then counting states × transition cost.

### 6.1 Longest common subsequence (LCS)

**In simple words:** match characters in order, skipping freely; the table records the best length for every pair of prefixes.

$$L[i][j] = \begin{cases} L[i-1][j-1]+1 & X[i]=Y[j] \\ \max(L[i-1][j],\, L[i][j-1]) & \text{otherwise} \end{cases}$$
Time/space $\Theta(mn)$; space can drop to $\Theta(\min(m,n))$ if only the length is needed.

**Worked example (original).** $X=$ MORNING, $Y=$ MOON. Match M, O; the second O of $Y$ has no later O in $X$ after position 2 (…R, N, I, N, G); N matches. LCS = "MON", length **3**. Filling the table row by row, the bottom-right cell is 3 — verify by tracing back diagonal moves.

### 6.2 0/1 knapsack

**In simple words:** for each item, compare skipping it with taking it whole — fractions are not allowed, so greedy can fail.

$K[i][w] = \max(K[i-1][w],\ v_i + K[i-1][w-w_i])$ — skip or take item $i$. $\Theta(nW)$ time: **pseudo-polynomial** (polynomial in the numeric value $W$, exponential in its bit-length) — a classic statement-level trap.

**Worked example (original).** Items (weight, value): (6,30), (5,20), (5,20); capacity 10. Greedy by value/weight ratio takes (6,30) first (ratio 5), then nothing fits in the remaining 4 — total 30. The optimum takes both (5,20) items — total **40**. That gap is exactly why 0/1 knapsack needs DP while fractional knapsack is greedy.

### 6.3 Matrix chain multiplication

**In simple words:** bracketing never changes the final matrix, but it can change the multiplication bill enormously; DP tries every last split.

For matrices with dimensions $p_0 \times p_1, \dots, p_{n-1} \times p_n$:
$$m[i][j] = \min_{i \le k < j} \left( m[i][k] + m[k+1][j] + p_{i-1}p_kp_j \right)$$
$\Theta(n^3)$ time, $\Theta(n^2)$ space; number of parenthesations is the Catalan number $C_{n-1}$.

**Worked example (original).** A: 10×30, B: 30×5, C: 5×60. $(AB)C$: $10\cdot30\cdot5 + 10\cdot5\cdot60 = 1500+3000=4500$. $A(BC)$: $30\cdot5\cdot60 + 10\cdot30\cdot60 = 9000+18000=27000$. Optimal: **4500** scalar multiplications.

> [!TIP]
> DP recognition checklist: "minimum/maximum over choices", subproblem described by a few indices, same subproblem reached many ways. If subproblems never overlap, it is divide and conquer; if a local choice is provably safe, it is greedy.

---

## 7. 🗄️ Hashing, union–find, P/NP 🟡

**In simple words:** hashing is fast on average, union–find tracks groups almost for free, and P/NP is about solving vs merely checking an answer.

### 7.1 Hashing

- Load factor $\alpha = n/m$ ($n$ keys, $m$ slots).
- **Chaining:** expected search $\Theta(1+\alpha)$ under simple uniform hashing; worst case $\Theta(n)$.
- **Open addressing** (linear/quadratic probing, double hashing): needs $\alpha<1$; expected probes grow sharply as $\alpha\to1$ (roughly $\tfrac12(1+\tfrac{1}{1-\alpha})$ successful for linear probing under uniform-hashing assumptions — know the shape, not just the formula).
- Deletion in open addressing needs tombstones.
- GATE asks: probe sequence for given keys/hash function, expected comparisons, clustering statements (primary clustering in linear probing).

### 7.2 Union–find (disjoint sets)

- Union by rank/size + path compression ⇒ amortised $\Theta(\alpha(n))$ per operation, where $\alpha$ is the inverse Ackermann function (≤ 4 in practice).
- This is what makes Kruskal fast.
- GATE asks for the tree shape after a sequence of unions with a stated rule.

### 7.3 P/NP at statement level

- **P** = solvable in polynomial time.
- **NP** = solution verifiable in polynomial time.
- **NP-complete** = in NP, and every NP problem reduces to it in polynomial time.
- **NP-hard** = at least as hard as NP-complete problems; may not be in NP.
- $P \subseteq NP$; whether equality holds is open.
- To prove $X$ NP-hard, reduce a known NP-complete problem **to** $X$ (direction matters — favourite trap).
- Examples: SAT, 3-SAT, clique, vertex cover, Hamiltonian cycle, subset sum (weakly NP-complete — pseudo-polynomial DP exists, cf. knapsack).

---

## 📋 Formula / theorem cheat-sheet

| Item | Result |
|---|---|
| Master theorem | Compare $f(n)$ vs $n^{\log_b a}$; polynomial gap $\epsilon$; Case 2 adds a $\log$ factor |
| $\log_2(n!)$ | $\Theta(n\log n)$ ⇒ comparison-sort lower bound $\Omega(n\log n)$ |
| Heap build / heapsort | $\Theta(n)$ / $\Theta(n\log n)$ worst |
| Activity selection | Sort by finish time, $\Theta(n\log n)$ |
| Huffman cost | Sum of merge costs $=\sum f_i\cdot depth_i$, $\Theta(n\log n)$ |
| Cut / cycle property | Lightest edge across a cut ∈ some MST; heaviest on a cycle ∉ any MST (unique) |
| Prim / Kruskal | $O((V+E)\log V)$ / $O(E\log E)$ |
| BFS / DFS / topo sort | $O(V+E)$ each (adjacency list) |
| Dijkstra / Bellman–Ford / Floyd–Warshall | $O((V+E)\log V)$ / $O(VE)$ / $O(V^3)$ |
| LCS / knapsack / matrix chain | $\Theta(mn)$ / $\Theta(nW)$ pseudo-poly / $\Theta(n^3)$ |
| Chaining expected search | $\Theta(1+\alpha)$, $\alpha=n/m$ |
| Union–find amortised | $\Theta(\alpha(n))$ with rank + path compression |
| Catalan parenthesations | $C_{n-1}=\frac{1}{n}\binom{2n-2}{n-1}$ for $n$ matrices |

---

## ✍️ Original practice (GATE-style, not PYQs)

> [!NOTE]
> These 12 questions are **original practice written for this repo** in GATE style (MCQ/MSQ/NAT). They are not reproductions of GATE PYQs or NPTEL mock questions. Real PYQs: [topic-wise tests](https://gateoverflow.in/topic-exams) · [previous-year papers](https://gateoverflow.in/previous-years). Time yourself: ~2 minutes each.

#### Q1 (MCQ)

$T(n) = 8T(n/2) + n^2\log n$. Then $T(n)$ is:

- **A.** $\Theta(n^2\log n)$
- **B.** $\Theta(n^3)$
- **C.** $\Theta(n^3\log n)$
- **D.** $\Theta(n^2\log^2 n)$

<details>
<summary>✅ Answer Q1</summary>

**B.** $n^{\log_2 8}=n^3$; $f(n)=n^2\log n = O(n^{3-\epsilon})$ (take $\epsilon=\tfrac12$; $\log n = o(n^{1/2})$), Case 1 ⇒ $\Theta(n^3)$.
</details>

#### Q2 (NAT)

A loop runs:

```c
for (i = 1; i <= n; i *= 2)
    for (j = 1; j <= i; j++)
        count++;
```

For $n=64$, the final value of `count` is ______.

Your answer: ______

<details>
<summary>✅ Answer Q2</summary>

**127.** Inner counts: $1+2+4+8+16+32+64=127$. In general $\Theta(n)$, not $\Theta(n\log n)$ — geometric series dominated by last term.
</details>

#### Q3 (MSQ)

Which statements are true?

- **A.** Every comparison sort needs $\Omega(n\log n)$ comparisons in the worst case.
- **B.** Counting sort contradicts (A).
- **C.** Heapsort is stable.
- **D.** Building a binary heap from $n$ keys takes $\Theta(n)$ time.

<details>
<summary>✅ Answer Q3</summary>

**A and D.** Counting sort is not comparison-based (uses key values). Heapsort is not stable in standard form.
</details>

#### Q4 (MCQ)

Quicksort with last-element pivot on a strictly decreasing array of $n$ distinct keys takes:

- **A.** $\Theta(n\log n)$
- **B.** $\Theta(n)$
- **C.** $\Theta(n^2)$
- **D.** $\Theta(n\sqrt n)$

<details>
<summary>✅ Answer Q4</summary>

**C.** Pivot is always the minimum; partitions are $(0, n-1)$ every time.
</details>

#### Q5 (NAT)

Huffman coding with frequencies 2, 3, 7, 9, 13. The minimum weighted external path length (total merge cost) is ______.

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**72.** Merges: $2+3=5$ (list 5,7,9,13); $5+7=12$ (9,12,13); $9+12=21$ (13,21); $13+21=34$. Total $=5+12+21+34=\mathbf{72}$.
</details>

#### Q6 (MCQ)

In an undirected graph with all distinct edge weights, edge $e$ is the maximum-weight edge on some cycle. Then $e$:

- **A.** is in every MST
- **B.** is in some but not every MST
- **C.** is in no MST
- **D.** cannot be determined

<details>
<summary>✅ Answer Q6</summary>

**C.** Cycle property: the heaviest edge on any cycle (unique weights) belongs to no MST — swapping it for any other cycle edge keeps a spanning tree of smaller weight.
</details>

#### Q7 (NAT)

Undirected edges with weights:

- P–Q 4
- P–R 2
- R–Q 1
- Q–S 5
- R–S 8
- S–T 3
- Q–T 7

The MST weight is ______.

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

**11.** Kruskal: R–Q 1, P–R 2, S–T 3, P–Q 4 forms cycle (skip), Q–S 5 ✓. Total $1+2+3+5=11$.
</details>

#### Q8 (MSQ)

Which algorithms correctly find single-source shortest paths in a directed graph with negative edges but no negative cycle?

- **A.** Dijkstra with binary heap
- **B.** Bellman–Ford
- **C.** BFS
- **D.** Relaxation in topological order, if the graph is a DAG

<details>
<summary>✅ Answer Q8</summary>

**B and D.** Dijkstra's finalisation invariant fails; BFS assumes unit weights.
</details>

#### Q9 (NAT)

LCS length of $X=$ "ABCAB" and $Y=$ "BACB" is ______.

Your answer: ______

<details>
<summary>✅ Answer Q9</summary>

**3.** E.g. "ACB" (X: A_C_B; Y: _A C B) or "BCB". Length 4 would require a common subsequence using all of $Y$ in order inside $X$ — B before A before C before B does not fit.
</details>

#### Q10 (MCQ)

0/1 knapsack DP runs in $\Theta(nW)$ where $W$ is capacity. This is best described as:

- **A.** polynomial
- **B.** pseudo-polynomial
- **C.** exponential in $n$
- **D.** $\Theta(n\log W)$

<details>
<summary>✅ Answer Q10</summary>

**B.** Polynomial in the value $W$, exponential in the input size $\log W$.
</details>

#### Q11 (NAT)

Matrices A 5×10, B 10×3, C 3×12. Minimum scalar multiplications to compute ABC is ______.

Your answer: ______

<details>
<summary>✅ Answer Q11</summary>

**330.** $(AB)C$: $5\cdot10\cdot3+5\cdot3\cdot12=150+180=330$. $A(BC)$: $10\cdot3\cdot12+5\cdot10\cdot12=360+600=960$.
</details>

#### Q12 (MSQ)

A hash table uses chaining, $m$ slots, $n$ keys, $\alpha=n/m$. Under simple uniform hashing:

- **A.** Expected unsuccessful search is $\Theta(1+\alpha)$.
- **B.** Worst-case search can be $\Theta(n)$.
- **C.** Doubling $m$ halves $\alpha$.
- **D.** Search is always $O(1)$.

<details>
<summary>✅ Answer Q12</summary>

**A, B, C.** (D) confuses expected with worst case.
</details>

---

## ✅ Revision checklist

- [ ] Growth ladder + five notations from memory; order any five functions by taking logs
- [ ] Master theorem: all three cases + gap/regularity traps; 15 recurrence PYQs timed
- [ ] Sorting table (best/avg/worst/space/stable) reproduced blank-page; lower-bound proof in 4 lines
- [ ] One trace each: quicksort partition, Huffman merges, activity selection
- [ ] One trace each: Prim, Kruskal, Dijkstra, Bellman–Ford round, Floyd–Warshall $k$-step
- [ ] BFS/DFS/Kahn on the same graph; state neighbour-order assumption
- [ ] DP tables: LCS, knapsack, matrix chain — state, transition, complexity said aloud
- [ ] Hashing $\alpha$ + union–find $\alpha(n)$ (don't confuse the two alphas!)
- [ ] Error log updated; every `?` guess resolved or re-drilled

## 📚 Sources and further reading

Original synthesis for this repo; consult these for depth (no text copied):

- NPTEL, *Design and Analysis of Algorithms* (Prof. Madhavan Mukund, CMI): https://nptel.ac.in/courses/106106131 — asymptotic complexity, sorting/search, graphs, divide-and-conquer/greedy/DP, heaps and disjoint sets, intractability.
- GeeksforGeeks, Master Theorem for divide-and-conquer recurrences: https://www.geeksforgeeks.org/dsa/advanced-master-theorem-for-divide-and-conquer-recurrences/
- GeeksforGeeks, Recurrence Relations notes for GATE: https://www.geeksforgeeks.org/dsa/recurrence-relations-notes-for-gate-exam/
- GeeksforGeeks, Dijkstra's shortest path algorithm: https://www.geeksforgeeks.org/dsa/dijkstras-shortest-path-algorithm-greedy-algo-7/
- Stanford CS161 lecture notes, comparison-sort lower bound and linear-time sorting: http://web.stanford.edu/class/archive/cs/cs161/cs161.1168/lecture7.pdf
- PYQ practice: https://gateoverflow.in/topic-exams · https://gateoverflow.in/previous-years
- NPTEL GATE portal and mocks: https://gate.nptel.ac.in/ · https://gate.nptel.ac.in/exam.html (free Sunday 2–5 pm IST mocks for registered learners; register by Friday 5 pm; 48-hour access)

---
[← Atlas home](../README.md) · [Algorithms README](README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
