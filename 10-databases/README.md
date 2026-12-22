# Databases

📚 **Study notes:** [NOTES.md](NOTES.md) — detailed notes, worked examples, cheat-sheet & original practice set.

**Approximate weightage:** ~7.3 avg (range 5-9) · **Priority:** A · **Sprint slot:** 27 Dec

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

SQL/relational algebra is asked every year since 2014. Normalisation and transactions are compact, rule-based, and very scoring once the procedures are drilled.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **SQL and relational algebra / tuple calculus** | Sets, logic | Joins, aggregation with GROUP BY/HAVING, nested/correlated subqueries, NULL semantics, algebra-to-SQL translation. | [Topic tests](https://gateoverflow.in/topic-exams) → SQL / Relational Algebra / Relational Calculus |
| Must-master | **Functional dependencies and normal forms** | Keys, decomposition | Closure, candidate keys, minimal cover, 2NF/3NF/BCNF tests, lossless-join and dependency-preservation checks. | [Topic tests](https://gateoverflow.in/topic-exams) → Database Normalization / Functional Dependency / Candidate Key |
| Must-master | **Transactions and concurrency control** | OS synchronisation, graph theory | Conflict/view serialisability via precedence graphs, 2PL variants, timestamp ordering, recoverability. | [Topic tests](https://gateoverflow.in/topic-exams) → Transaction and Concurrency / Conflict Serializable |
| High-yield | **ER model and relational model, keys, integrity** | Normalisation | ER-to-relational mapping, key constraints, referential integrity actions. | [Topic tests](https://gateoverflow.in/topic-exams) → ER Diagram / Referential Integrity |
| High-yield | **Indexing and B/B+ trees** | Data structures trees, OS file systems | B+ tree insertion/splitting, order calculations, dense/sparse and clustered/unclustered indexes. | [Topic tests](https://gateoverflow.in/topic-exams) → B Tree / Indexing |

## Study tracker

- [ ] SQL and relational algebra / tuple calculus (Must-master) — notes done · PYQs done · error-logged
- [ ] Functional dependencies and normal forms (Must-master) — notes done · PYQs done · error-logged
- [ ] Transactions and concurrency control (Must-master) — notes done · PYQs done · error-logged
- [ ] ER model and relational model, keys, integrity (High-yield) — notes done · PYQs done · error-logged
- [ ] Indexing and B/B+ trees (High-yield) — notes done · PYQs done · error-logged

## Common traps

- SQL NULL: comparisons yield UNKNOWN; COUNT(*) vs COUNT(col); NOT IN with NULLs.
- BCNF decomposition may not preserve dependencies; 3NF synthesis does.
- Serialisability: build the precedence graph; a cycle means not conflict-serialisable.

## Revision checklist

- [ ] Normalisation procedure drill (closure to BCNF)
- [ ] SQL query-writing set with NULL cases
- [ ] Serialisability graph practice

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
