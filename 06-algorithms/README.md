# Algorithms

**Approximate weightage:** ~8.6 avg (range 6-11) · **Priority:** S · **Sprint slot:** 25 Dec

> 📖 **Detailed study notes:** [NOTES.md](NOTES.md) — explanations, worked examples, cheat-sheet and original practice for the sprint day.

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

Joint-heaviest core subject in recent papers. Graph algorithms have appeared in every recent year; complexity analysis is the other pillar.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Graph algorithms: BFS/DFS, MST (Prim/Kruskal), shortest paths (Dijkstra/Bellman-Ford)** | Discrete graph theory, heaps, DSU | Trace the algorithm on a given graph, MST uniqueness/cut property, negative-edge cases, complexity variants. | [Topic tests](https://gateoverflow.in/topic-exams) → Graph Search / Minimum Spanning Tree / Shortest Path |
| Must-master | **Asymptotic complexity and recurrences** | Discrete recurrences, C recursion | Master theorem cases, recursion-tree bounds, comparing growth rates, loop analysis. | [Topic tests](https://gateoverflow.in/topic-exams) → Asymptotic Notations / Time Complexity / Recurrence Relation |
| High-yield | **Sorting and searching** | Heaps, divide and conquer | Quicksort/mergesort/heapsort traces and worst cases, binary search variants, lower bounds. | [Topic tests](https://gateoverflow.in/topic-exams) → Sorting / Quick Sort / Merge Sort / Binary Search |
| High-yield | **Greedy: Huffman coding, activity selection** | Graph MST (greedy proof idea) | Optimal merge pattern/Huffman cost, exchange-argument intuition. | [Topic tests](https://gateoverflow.in/topic-exams) → Huffman Code / Greedy Algorithms |
| High-yield | **Dynamic programming basics: LCS, matrix chain, knapsack idea** | Recurrences | Table filling, optimal substructure recognition, complexity of DP states. | [Topic tests](https://gateoverflow.in/topic-exams) → Dynamic Programming / Longest Common Subsequence / Matrix Chain Ordering |
| Good-to-cover | **Hashing analysis, P/NP basics** | Probability, TOC decidability | Expected probes, load factor; NP-completeness definitions and reductions at statement level. | [Topic tests](https://gateoverflow.in/topic-exams) → Hashing / P NP NPC NPH |

## Study tracker

- [ ] Graph algorithms: BFS/DFS, MST (Prim/Kruskal), shortest paths (Dijkstra/Bellman-Ford) (Must-master) — notes done · PYQs done · error-logged
- [ ] Asymptotic complexity and recurrences (Must-master) — notes done · PYQs done · error-logged
- [ ] Sorting and searching (High-yield) — notes done · PYQs done · error-logged
- [ ] Greedy: Huffman coding, activity selection (High-yield) — notes done · PYQs done · error-logged
- [ ] Dynamic programming basics: LCS, matrix chain, knapsack idea (High-yield) — notes done · PYQs done · error-logged
- [ ] Hashing analysis, P/NP basics (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- Dijkstra fails with negative edges; Bellman-Ford handles them but not negative cycles reachable to target.
- Master theorem: compare f(n) with n^(log_b a) including the polynomial-gap condition.
- MST: unique weights imply unique MST; equal weights need care.

## Revision checklist

- [ ] Graph algorithm trace drill (one of each)
- [ ] Complexity comparison ladder from memory
- [ ] Recurrence solving: 15 PYQs

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
