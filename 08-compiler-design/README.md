# Compiler Design

**Approximate weightage:** ~7.1 avg (range 4-10) · **Priority:** A · **Sprint slot:** 30 Dec (with TOC)

📖 **Study notes:** [NOTES.md](NOTES.md) — detailed notes with worked examples, cheat sheet and original practice questions.

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

No longer skippable: it rose from ~4.4 to ~7.1 marks per paper since 2021, and parsing is asked in almost every recent year. Small syllabus, predictable types.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Parsing: LL(1), LR/SLR/LALR, FIRST/FOLLOW** | TOC CFG | Parsing-table construction, conflict detection, grammar transformations (left recursion, left factoring), parser power ordering. | [Topic tests](https://gateoverflow.in/topic-exams) → Parsing / LR Parser / First and Follow |
| Must-master | **Syntax-directed translation** | Parsing, attributes | Synthesised/inherited attributes, S-attributed vs L-attributed, translation schemes evaluation order. | [Topic tests](https://gateoverflow.in/topic-exams) → Syntax Directed Translation |
| High-yield | **Lexical analysis** | TOC finite automata | Tokenisation, longest-match rule, regex-to-DFA in the lexer, phases of compilation. | [Topic tests](https://gateoverflow.in/topic-exams) → Lexical Analysis / Compilation Phases |
| High-yield | **Intermediate code and basic blocks** | SDT, control flow | Three-address code, basic-block partitioning, DAG construction, next-use information. | [Topic tests](https://gateoverflow.in/topic-exams) → Intermediate Code / Basic Blocks, Three Address Code |
| High-yield | **Runtime environment and activation records** | C programming, OS memory | Parameter passing, static/dynamic scoping, symbol table role, heap vs stack allocation. | [Topic tests](https://gateoverflow.in/topic-exams) → Runtime Environment / Parameter Passing |
| Good-to-cover | **Data-flow analysis and optimisation** | Basic blocks | Liveness, constant propagation, common subexpression elimination, register allocation idea. | [Topic tests](https://gateoverflow.in/topic-exams) → Code Optimization / Register Allocation |

## Study tracker

- [ ] Parsing: LL(1), LR/SLR/LALR, FIRST/FOLLOW (Must-master) — notes done · PYQs done · error-logged
- [ ] Syntax-directed translation (Must-master) — notes done · PYQs done · error-logged
- [ ] Lexical analysis (High-yield) — notes done · PYQs done · error-logged
- [ ] Intermediate code and basic blocks (High-yield) — notes done · PYQs done · error-logged
- [ ] Runtime environment and activation records (High-yield) — notes done · PYQs done · error-logged
- [ ] Data-flow analysis and optimisation (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- SLR vs LALR vs canonical LR: power increases, table size changes; LALR merges states with same core.
- FIRST/FOLLOW: epsilon handling decides LL(1) conflicts.
- Inherited attributes cannot appear in S-attributed definitions.

## Revision checklist

- [ ] FIRST/FOLLOW drill on 5 grammars
- [ ] LR item-set construction practice
- [ ] Phases-of-compiler one-pager

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
