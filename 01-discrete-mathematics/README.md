# Discrete Mathematics

**Approximate weightage:** ~7.3 avg (range 3-13) · **Priority:** S · **Sprint slot:** 22 Dec diagnostic + 31 Dec

> 📚 **Detailed study notes:** [NOTES.md](NOTES.md) — concepts, worked examples, cheat sheet and original practice questions.

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

Part of the official 13-mark Engineering Mathematics section, and its ideas (graphs, counting, logic) also appear inside Algorithms and TOC questions. MSQ-heavy: exact statements matter.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Graph theory: connectivity, trees, matching, colouring, planarity** | Algorithms graph traversals | Counting edges/vertices from degree conditions, tree properties, bipartite/colouring tests, Euler/Hamilton conditions. | [Topic tests](https://gateoverflow.in/topic-exams) → Graph Theory (filter under Engineering Mathematics) |
| Must-master | **Sets, relations, functions, posets, lattices** | Logic | Equivalence relations, partial orders, Hasse diagrams, injective/surjective counting, lattice properties. | [Topic tests](https://gateoverflow.in/topic-exams) → Set Theory / Functions |
| Must-master | **Combinatorics and counting** | Probability, pigeonhole | Inclusion-exclusion, stars and bars, derangements, pigeonhole bounds; NAT answers need exact counts. | [Topic tests](https://gateoverflow.in/topic-exams) → Combinatory |
| High-yield | **Propositional and first-order logic** | Set theory | Tautologies, quantifier negation, validity of arguments, translating English to logic. | [Topic tests](https://gateoverflow.in/topic-exams) → Algebra / logic topics under Engineering Mathematics |
| High-yield | **Groups, monoids, algebraic structures** | Relations, functions | Order of elements, subgroups, cyclic groups, homomorphism basics; statement-checking MSQs. | [Topic tests](https://gateoverflow.in/topic-exams) → Algebra |
| Good-to-cover | **Recurrences and generating functions** | Algorithms complexity | Solving recurrences, coefficient extraction; overlaps Algorithms analysis. | [Topic tests](https://gateoverflow.in/topic-exams) → Recurrence Relation |

## Study tracker

- [ ] Graph theory: connectivity, trees, matching, colouring, planarity (Must-master) — notes done · PYQs done · error-logged
- [ ] Sets, relations, functions, posets, lattices (Must-master) — notes done · PYQs done · error-logged
- [ ] Combinatorics and counting (Must-master) — notes done · PYQs done · error-logged
- [ ] Propositional and first-order logic (High-yield) — notes done · PYQs done · error-logged
- [ ] Groups, monoids, algebraic structures (High-yield) — notes done · PYQs done · error-logged
- [ ] Recurrences and generating functions (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- Confusing necessary vs sufficient conditions in graph theorems (e.g. Euler conditions).
- Counting functions: injective = P(n,r) style, surjective needs inclusion-exclusion.
- Quantifier order: 'for all x exists y' is not 'exists y for all x'.

## Revision checklist

- [ ] One-page sheet: graph theorems + counting formulas
- [ ] Redo every wrong Day-1 Discrete question after 3 days
- [ ] MSQ drill: judge each option independently

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
