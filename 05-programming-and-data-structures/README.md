# Programming and Data Structures

📚 **Study notes:** [NOTES.md](NOTES.md) — detailed notes with worked C traces, formulas, original practice questions and a revision checklist for the 23–24 Dec sprint slot.

**Approximate weightage:** ~8.7 avg (range 6-11) · **Priority:** S · **Sprint slot:** 23-24 Dec

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

Historically the biggest core subject. C output questions are the single most repeated topic since 2014; trees/BST/heaps carry most of the rest.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Programming in C: pointers, arrays, strings, static, recursion** | Compiler runtime, Algorithms recursion | 'What does this program print?' with pointer arithmetic, pass-by-value, static variables, operator precedence. | [Topic tests](https://gateoverflow.in/topic-exams) → Programming and DS topic tests (C output sets) |
| Must-master | **Binary trees and BSTs** | Recursion, traversals | Traversal reconstruction, BST insertion/deletion/search cost, height/node counting properties. | [Topic tests](https://gateoverflow.in/topic-exams) → Binary Tree / Binary Search Tree / Tree Traversal |
| Must-master | **Heaps and priority queues** | Sorting, graph algorithms | Build-heap cost, extract/insert traces, heap as array index arithmetic. | [Topic tests](https://gateoverflow.in/topic-exams) → Binary Heap / Priority Queue |
| High-yield | **Linked lists, stacks, queues** | C pointers | Pointer manipulation traces, expression evaluation (infix/postfix), circular queue conditions. | [Topic tests](https://gateoverflow.in/topic-exams) → Linked List / Stack / Queue |
| High-yield | **Hashing basics** | Algorithms hashing | Collision handling, load factor, probing sequences (also tagged under Algorithms). | [Topic tests](https://gateoverflow.in/topic-exams) → Hashing |
| Good-to-cover | **AVL trees, graph representation** | BST, Algorithms traversals | Rotations, balance factors, adjacency matrix/list space and degree queries. | [Topic tests](https://gateoverflow.in/topic-exams) → AVL Tree |

## Study tracker

- [ ] Programming in C: pointers, arrays, strings, static, recursion (Must-master) — notes done · PYQs done · error-logged
- [ ] Binary trees and BSTs (Must-master) — notes done · PYQs done · error-logged
- [ ] Heaps and priority queues (Must-master) — notes done · PYQs done · error-logged
- [ ] Linked lists, stacks, queues (High-yield) — notes done · PYQs done · error-logged
- [ ] Hashing basics (High-yield) — notes done · PYQs done · error-logged
- [ ] AVL trees, graph representation (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- C: array name vs pointer-to-array; post/pre-increment inside expressions.
- Recursion: draw the call tree; static variables persist across calls.
- BST: inorder is sorted; heap order is not sorted order.

## Revision checklist

- [ ] Trace 10 C programs on paper before running mentally
- [ ] Tree property sheet: nodes/height/leaves relations
- [ ] Heap operations drill

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
