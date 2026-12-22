# Theory of Computation

**Approximate weightage:** ~7.4 avg (range 5-11) · **Priority:** A · **Sprint slot:** 30 Dec (with Compiler)

📖 **Study notes:** [NOTES.md](NOTES.md) — detailed notes with worked examples, cheat sheet and original practice questions.

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

Regular languages/finite automata and language-class properties are among the most frequent chapters in the paper. MSQ-heavy: learn closure properties and counterexamples cold.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Regular expressions and finite automata (DFA/NFA)** | Discrete logic, Digital sequential circuits | DFA construction/minimisation, NFA-to-DFA subset construction, language of a given automaton, state-count questions. | [Topic tests](https://gateoverflow.in/topic-exams) → Finite Automata / Regular Expression / Minimal State Automata |
| Must-master | **Regular and context-free languages: closure, pumping lemma** | CFG/PDA | Decide regularity/CFL-ness, closure under operations, pumping-lemma proof direction. | [Topic tests](https://gateoverflow.in/topic-exams) → Regular Language / Context Free Language / Closure Property |
| Must-master | **Context-free grammars and pushdown automata** | Compiler parsing | Ambiguity, DPDA vs NPDA power, grammar-to-language identification. | [Topic tests](https://gateoverflow.in/topic-exams) → Context Free Grammar / Pushdown Automata |
| High-yield | **Turing machines, decidability, recursive vs RE languages** | Logic, reductions | Classify problems (decidable/RE/not RE), Rice's theorem usage, reduction direction. | [Topic tests](https://gateoverflow.in/topic-exams) → Decidability / Recursive and Recursively Enumerable Languages / Turing Machine |
| Good-to-cover | **Countability, P/NP statement basics** | Discrete sets, Algorithms | Countable vs uncountable sets, language-class hierarchy statements. | [Topic tests](https://gateoverflow.in/topic-exams) → Countable Uncountable Set |

## Study tracker

- [ ] Regular expressions and finite automata (DFA/NFA) (Must-master) — notes done · PYQs done · error-logged
- [ ] Regular and context-free languages: closure, pumping lemma (Must-master) — notes done · PYQs done · error-logged
- [ ] Context-free grammars and pushdown automata (Must-master) — notes done · PYQs done · error-logged
- [ ] Turing machines, decidability, recursive vs RE languages (High-yield) — notes done · PYQs done · error-logged
- [ ] Countability, P/NP statement basics (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- Pumping lemma proves non-regularity only; satisfying it does not prove regularity.
- Closure: CFLs are not closed under intersection/complement; regular languages are closed under everything standard.
- Reduction direction: to prove B hard, reduce known-hard A to B.

## Revision checklist

- [ ] Closure-properties table from memory
- [ ] DFA minimisation drill
- [ ] Language-classification MSQ set

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
