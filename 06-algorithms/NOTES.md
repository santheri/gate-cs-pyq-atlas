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

---

## 1. 📈 Asymptotic analysis and recurrences 🔴

### 1.1 The five notations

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

**Loop analysis routine:** count iterations of the innermost body. If the loop variable multiplies/divides, iterations are logarithmic; if the inner bound depends on the outer variable, sum the series: $\sum_{i=1}^{n} i = \Theta(n^2)$, $\sum_{i=1}^{n} \log i = \log(n!) = \Theta(n\log n)$, $\sum_{i=0}^{\log n} 2^i = \Theta(n)$.

**Quick-check:** Is $2^{2n} = O(2^n)$? No — ratio $2^n \to \infty$. Is $\log(n!) = \Theta(n\log n)$? Yes (Stirling).

### 1.2 Master theorem

> [!IMPORTANT]
> For $T(n) = aT(n/b) + f(n)$ with $a \ge 1$, $b > 1$, compare $f(n)$ with $n^{\log_b a}$ (the leaf work):
> - **Case 1 (leaf-heavy):** $f(n) = O(n^{\log_b a - \epsilon})$, some $\epsilon>0$ ⇒ $T(n) = \Theta(n^{\log_b a})$.
> - **Case 2 (balanced):** $f(n) = \Theta(n^{\log_b a}\log^k n)$, $k \ge 0$ ⇒ $T(n) = \Theta(n^{\log_b a}\log^{k+1} n)$.
> - **Case 3 (root-heavy):** $f(n) = \Omega(n^{\log_b a + \epsilon})$ **and** regularity $a f(n/b) \le c f(n)$ for some $c<1$ ⇒ $T(n) = \Theta(f(n))$.

The gap matters: if $f(n)$ is bigger than $n^{\log_b a}$ but not polynomially bigger (e.g. $f(n)=n\log n$ vs $n^{\log_b a}=n$ — actually that is Case 2 with $k=1$; a true gap example is $f(n) = n/\log n$ against $n$), the basic theorem is silent — use a recursion tree.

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

> [!IMPORTANT]
> Any algorithm that learns about keys only by comparing them needs $\Omega(n\log n)$ comparisons in the worst case. **Proof sketch:** model it as a binary decision tree — each internal node is one comparison, each leaf is a final ordering. All $n!$ input permutations need distinct leaves, so with height $h$, $2^h \ge n!$, i.e. $h \ge \log_2(n!) = \Theta(n\log n)$ (Stirling, or $n! \ge (n/2)^{n/2}$). Merge sort and heapsort meet the bound, so they are asymptotically optimal **in the comparison model**.

Counting/radix/bucket sort escape the bound by using key *values* (indexing by key, inspecting digits) — they assume a bounded key range or distribution. That assumption is exactly what GATE tests.

### 2.2 Sorting comparison table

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

**Facts GATE probes:** building a heap is $\Theta(n)$ (not $n\log n$ — most nodes are near leaves); heapsort's worst case is still $\Theta(n\log n)$; quicksort worst case hits when pivots are always extreme (sorted input + first/last pivot, or all-equal keys with naive partition); merge sort suits linked lists and external sorting; insertion sort wins on nearly-sorted data.

**Worked example (original).** Quicksort, first element as pivot, on $[7, 3, 9, 1, 5]$: pivot 7 partitions to $[3,1,5]\,7\,[9]$ (order depends on partition scheme — state yours); recurse left with pivot 3 → $[1]\,3\,[5]$. Comparisons here are modest, but on already-sorted $[1,3,5,7,9]$ the same rule peels one element per level: $4+3+2+1 = 10 = \Theta(n^2)$ comparisons. Randomised/median-of-three pivots make this unlikely, not impossible.

**Searching:** binary search $T(n)=T(n/2)+O(1)=\Theta(\log n)$ comparisons; variants (first/last occurrence, insertion point, rotated array) keep $\Theta(\log n)$ — GATE asks for exact comparison counts, so fix your mid/rounding convention before counting. Interpolation search is $O(\log\log n)$ average on uniform data, $O(n)$ worst.

> [!WARNING]
> **Traps:** "stable + in-place + $\Theta(n\log n)$ worst" — none of the standard five gives all three; counting sort is linear only if $k = O(n)$; radix sort must process least-significant digit first with a stable subroutine.

**Quick-check:** Minimum comparisons to sort 5 distinct keys in the worst case? $\lceil\log_2 120\rceil = 7$.

---

## 3. ✂️ Divide and conquer 🟠

Template: divide into subproblems, conquer recursively, combine. Cost is set by (number of subproblems) vs (combine cost) — exactly the Master-theorem comparison. Canonical members: merge sort ($2T(n/2)+\Theta(n)$), binary search ($T(n/2)+O(1)$), quicksort (combine is free, partition costs $\Theta(n)$, split quality decides), Strassen matrix multiplication ($7T(n/2)+\Theta(n^2)=\Theta(n^{\log_2 7})\approx\Theta(n^{2.81})$), closest pair ($\Theta(n\log n)$), Karatsuba ($3T(n/2)+O(n)=\Theta(n^{\log_2 3})$).

**Worked example (original).** A procedure splits an array into 3 parts of size $n/4$ each (discarding a quarter) and merges in $\Theta(n)$: $T(n)=3T(n/4)+\Theta(n)$, $n^{\log_4 3}\approx n^{0.79} \prec n$, Case 3 ⇒ $\Theta(n)$. Moral: discarding data can make the root dominate.

**PYQ pattern:** "algorithm does X recursively, find complexity" — translate prose to a recurrence carefully; watch for subproblems of size $n-1$ disguised as divide-and-conquer.

---

## 4. 🎯 Greedy algorithms 🟠

A greedy algorithm commits to a locally best choice and never revisits it. It is correct only when the problem has the **greedy-choice property** (some optimal solution contains the greedy first choice) plus **optimal substructure**. The standard proof is an **exchange argument**: take an optimal solution, swap its first choice for the greedy one, show it stays feasible and no worse.

### 4.1 Activity selection

Maximise the number of non-overlapping activities: sort by **finish time**, repeatedly take the earliest-finishing activity compatible with the last taken. $\Theta(n\log n)$ with sorting. Sorting by start time or by duration fails — GATE options love those.

**Worked example (original).** Activities $(s,f)$: A(1,4), B(3,5), C(0,6), D(5,7), E(3,9), F(5,9), G(6,10), H(8,11), I(8,12), J(2,14), K(12,16). Earliest finish first: A(→4), D(5–7), H(8–11), K(12–16) = **4 activities**. Note C starts earliest but blocks A and B — start-time greed fails.

### 4.2 Huffman coding / optimal merge pattern

Repeatedly merge the two smallest frequencies (min-heap, $\Theta(n\log n)$); total merge cost equals the weighted external path length $\sum f_i \cdot \text{depth}_i$, which Huffman minimises among prefix codes. The same routine solves "minimum cost to merge files" (optimal merge pattern).

**Worked example (original).** Frequencies A=4, B=7, C=10, D=15, E=20 (total 56). Merges: $4+7=11$; $10+11=21$; $15+20=35$; $21+35=56$. Total cost $= 11+21+35+56 = \mathbf{123}$. One optimal tree: C at depth 2, A and B at depth 3, D and E at depth 2 — check: $10(2)+4(3)+7(3)+15(2)+20(2)=20+12+21+30+40=123$. ✓ Average code length $123/56 \approx 2.20$ bits/symbol.

> [!WARNING]
> **Traps:** Huffman tree shape is not unique when frequencies tie, but the **cost** is; a question asking for a specific code word must fix tie-breaking. Fractional knapsack is greedy (by value/weight ratio); 0/1 knapsack is **not** — that contrast is a favourite MSQ.

### 4.3 MST: Prim and Kruskal (greedy on graphs)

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

**Bellman–Ford facts:** after $k$ full relaxation rounds, distances using at most $k$ edges are correct; a shortest simple path has at most $V-1$ edges, hence $V-1$ rounds; if round $V$ still relaxes something reachable, a negative cycle is reachable. Early exit when a round changes nothing.

**Floyd–Warshall recurrence (DP):**
$$d_{ij}^{(k)} = \min\left(d_{ij}^{(k-1)},\ d_{ik}^{(k-1)} + d_{kj}^{(k-1)}\right)$$
where $k$ ranges over allowed intermediate vertices. In-place update is safe because $d_{ik}, d_{kj}$ do not improve using $k$ as intermediate in the same round. Negative diagonal entry afterwards ⇒ negative cycle.

**PYQ pattern:** distance table after $k$ relaxations; "which vertex is finalised third in Dijkstra"; modified weights (e.g. maximise product → minimise sum of $-\log w$); counting distinct shortest paths.

**Quick-check:** Graph with negative edges but no negative cycle, single source, sparse — Bellman–Ford $O(VE)$ or DAG order if acyclic. All-pairs on 50 vertices — Floyd–Warshall $50^3$ is fine.

---

## 6. 🧩 Dynamic programming 🟠

DP = optimal substructure + overlapping subproblems + stored answers (memoisation top-down, tabulation bottom-up). The exam skill is writing the **state** and **transition**, then counting states × transition cost.

### 6.1 Longest common subsequence (LCS)

$$L[i][j] = \begin{cases} L[i-1][j-1]+1 & X[i]=Y[j] \\ \max(L[i-1][j],\, L[i][j-1]) & \text{otherwise} \end{cases}$$
Time/space $\Theta(mn)$; space can drop to $\Theta(\min(m,n))$ if only the length is needed.

**Worked example (original).** $X=$ MORNING, $Y=$ MOON. Match M, O; the second O of $Y$ has no later O in $X$ after position 2 (…R, N, I, N, G); N matches. LCS = "MON", length **3**. Filling the table row by row, the bottom-right cell is 3 — verify by tracing back diagonal moves.

### 6.2 0/1 knapsack

$K[i][w] = \max(K[i-1][w],\ v_i + K[i-1][w-w_i])$ — skip or take item $i$. $\Theta(nW)$ time: **pseudo-polynomial** (polynomial in the numeric value $W$, exponential in its bit-length) — a classic statement-level trap.

**Worked example (original).** Items (weight, value): (6,30), (5,20), (5,20); capacity 10. Greedy by value/weight ratio takes (6,30) first (ratio 5), then nothing fits in the remaining 4 — total 30. The optimum takes both (5,20) items — total **40**. That gap is exactly why 0/1 knapsack needs DP while fractional knapsack is greedy.

### 6.3 Matrix chain multiplication

For matrices with dimensions $p_0 \times p_1, \dots, p_{n-1} \times p_n$:
$$m[i][j] = \min_{i \le k < j} \left( m[i][k] + m[k+1][j] + p_{i-1}p_kp_j \right)$$
$\Theta(n^3)$ time, $\Theta(n^2)$ space; number of parenthesations is the Catalan number $C_{n-1}$.

**Worked example (original).** A: 10×30, B: 30×5, C: 5×60. $(AB)C$: $10\cdot30\cdot5 + 10\cdot5\cdot60 = 1500+3000=4500$. $A(BC)$: $30\cdot5\cdot60 + 10\cdot30\cdot60 = 9000+18000=27000$. Optimal: **4500** scalar multiplications.

> [!TIP]
> DP recognition checklist: "minimum/maximum over choices", subproblem described by a few indices, same subproblem reached many ways. If subproblems never overlap, it is divide and conquer; if a local choice is provably safe, it is greedy.

---

## 7. 🗄️ Hashing, union–find, P/NP 🟡

**Hashing.** Load factor $\alpha = n/m$ ($n$ keys, $m$ slots). Chaining: expected search $\Theta(1+\alpha)$ under simple uniform hashing; worst $\Theta(n)$. Open addressing (linear/quadratic probing, double hashing): needs $\alpha<1$; expected probes grow sharply as $\alpha\to1$ (roughly $\tfrac12(1+\tfrac{1}{1-\alpha})$ successful for linear probing under uniform-hashing assumptions — know the shape, not just the formula). Deletion in open addressing needs tombstones. GATE asks: probe sequence for given keys/hash function, expected comparisons, clustering statements (primary clustering in linear probing).

**Union–find (disjoint sets).** Union by rank/size + path compression ⇒ amortised $\Theta(\alpha(n))$ per operation, $\alpha$ the inverse Ackermann function (≤ 4 in practice). This is what makes Kruskal fast; GATE asks for tree shape after a sequence of unions with a stated rule.

**P/NP at statement level.** P = solvable in polynomial time; NP = solution verifiable in polynomial time; NP-complete = in NP and every NP problem reduces to it in polynomial time; NP-hard = at least as hard, may not be in NP. $P \subseteq NP$; whether equality holds is open. Reductions: to prove $X$ NP-hard, reduce a known NP-complete problem **to** $X$ (direction matters — favourite trap). Examples: SAT, 3-SAT, clique, vertex cover, Hamiltonian cycle, subset sum (weakly NP-complete — pseudo-polynomial DP exists, cf. knapsack).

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

**Q1 (MCQ).** $T(n) = 8T(n/2) + n^2\log n$. Then $T(n)$ is:
(A) $\Theta(n^2\log n)$ (B) $\Theta(n^3)$ (C) $\Theta(n^3\log n)$ (D) $\Theta(n^2\log^2 n)$

<details><summary>Answer</summary>

**(B).** $n^{\log_2 8}=n^3$; $f(n)=n^2\log n = O(n^{3-\epsilon})$ (take $\epsilon=\tfrac12$; $\log n = o(n^{1/2})$), Case 1 ⇒ $\Theta(n^3)$.
</details>

**Q2 (NAT).** A loop runs `for (i=1; i<=n; i*=2) for (j=1; j<=i; j++) count++;`. For $n=64$, the final value of `count` is ______.

<details><summary>Answer</summary>

**127.** Inner counts: $1+2+4+8+16+32+64=127$. In general $\Theta(n)$, not $\Theta(n\log n)$ — geometric series dominated by last term.
</details>

**Q3 (MSQ).** Which statements are true?
(A) Every comparison sort needs $\Omega(n\log n)$ comparisons in the worst case.
(B) Counting sort contradicts (A).
(C) Heapsort is stable.
(D) Building a binary heap from $n$ keys takes $\Theta(n)$ time.

<details><summary>Answer</summary>

**(A) and (D).** Counting sort is not comparison-based (uses key values). Heapsort is not stable in standard form.
</details>

**Q4 (MCQ).** Quicksort with last-element pivot on a strictly decreasing array of $n$ distinct keys takes:
(A) $\Theta(n\log n)$ (B) $\Theta(n)$ (C) $\Theta(n^2)$ (D) $\Theta(n\sqrt n)$

<details><summary>Answer</summary>

**(C).** Pivot is always the minimum; partitions are $(0, n-1)$ every time.
</details>

**Q5 (NAT).** Huffman coding with frequencies 2, 3, 7, 9, 13. The minimum weighted external path length (total merge cost) is ______.

<details><summary>Answer</summary>

**72.** Merges: $2+3=5$ (list 5,7,9,13); $5+7=12$ (9,12,13); $9+12=21$ (13,21); $13+21=34$. Total $=5+12+21+34=\mathbf{72}$.
</details>

**Q6 (MCQ).** In an undirected graph with all distinct edge weights, edge $e$ is the maximum-weight edge on some cycle. Then $e$:
(A) is in every MST (B) is in some but not every MST (C) is in no MST (D) cannot be determined

<details><summary>Answer</summary>

**(C).** Cycle property: the heaviest edge on any cycle (unique weights) belongs to no MST — swapping it for any other cycle edge keeps a spanning tree of smaller weight.
</details>

**Q7 (NAT).** Undirected edges with weights: P–Q 4, P–R 2, R–Q 1, Q–S 5, R–S 8, S–T 3, Q–T 7. The MST weight is ______.

<details><summary>Answer</summary>

**11.** Kruskal: R–Q 1, P–R 2, S–T 3, P–Q 4 forms cycle (skip), Q–S 5 ✓. Total $1+2+3+5=11$.
</details>

**Q8 (MSQ).** Which algorithms correctly find single-source shortest paths in a directed graph with negative edges but no negative cycle?
(A) Dijkstra with binary heap (B) Bellman–Ford (C) BFS (D) Relaxation in topological order, if the graph is a DAG

<details><summary>Answer</summary>

**(B) and (D).** Dijkstra's finalisation invariant fails; BFS assumes unit weights.
</details>

**Q9 (NAT).** LCS length of $X=$ "ABCAB" and $Y=$ "BACB" is ______.

<details><summary>Answer</summary>

**3.** E.g. "ACB" (X: A_C_B; Y: _A C B) or "BCB". Length 4 would require a common subsequence using all of $Y$ in order inside $X$ — B before A before C before B does not fit.
</details>

**Q10 (MCQ).** 0/1 knapsack DP runs in $\Theta(nW)$ where $W$ is capacity. This is best described as:
(A) polynomial (B) pseudo-polynomial (C) exponential in $n$ (D) $\Theta(n\log W)$

<details><summary>Answer</summary>

**(B).** Polynomial in the value $W$, exponential in the input size $\log W$.
</details>

**Q11 (NAT).** Matrices A 5×10, B 10×3, C 3×12. Minimum scalar multiplications to compute ABC is ______.

<details><summary>Answer</summary>

**330.** $(AB)C$: $5\cdot10\cdot3+5\cdot3\cdot12=150+180=330$. $A(BC)$: $10\cdot3\cdot12+5\cdot10\cdot12=360+600=960$.
</details>

**Q12 (MSQ).** A hash table uses chaining, $m$ slots, $n$ keys, $\alpha=n/m$. Under simple uniform hashing:
(A) Expected unsuccessful search is $\Theta(1+\alpha)$.
(B) Worst-case search can be $\Theta(n)$.
(C) Doubling $m$ halves $\alpha$.
(D) Search is always $O(1)$.

<details><summary>Answer</summary>

**(A), (B), (C).** (D) confuses expected with worst case.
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
