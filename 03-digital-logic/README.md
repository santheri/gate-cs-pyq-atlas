# Digital Logic

📖 **Detailed study notes: [NOTES.md](NOTES.md)** — concepts, worked examples, cheat sheet and original practice questions for the Mon 28 Dec sprint slot (with COA).

**Approximate weightage:** ~6.7 avg (range 5-8) · **Priority:** A · **Sprint slot:** 28 Dec (with COA)

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

A compact, predictable subject: Boolean minimisation and number representation appear almost every year and feed directly into COA.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Boolean algebra and minimisation (K-maps, tabular method)** | Combinational circuits | SOP/POS minimisation, prime implicants, essential prime implicants, don't-cares. | [Topic tests](https://gateoverflow.in/topic-exams) → Boolean Algebra / K Map / Min Sum of Products Form |
| Must-master | **Number representation and arithmetic** | COA ALU, floating point | 2's complement ranges, overflow, IEEE-754 fields, fixed/floating point conversions. | [Topic tests](https://gateoverflow.in/topic-exams) → Number Representation / IEEE Representation |
| High-yield | **Combinational circuits: MUX, decoder, adder** | Boolean algebra | Implementing functions with MUX/decoder, carry-lookahead delay, gate-count minimisation. | [Topic tests](https://gateoverflow.in/topic-exams) → Multiplexer / Decoder / Adder |
| High-yield | **Sequential circuits: flip-flops, counters, shift registers** | Finite automata (TOC) | State tables, counter sequences/modulus, ripple vs synchronous timing. | [Topic tests](https://gateoverflow.in/topic-exams) → Flip Flop / Digital Counter |
| Good-to-cover | **Hazards, functional completeness, PLA/ROM basics** | Boolean algebra | Static hazards and fixes, NAND/NOR universality, ROM size for a function. | [Topic tests](https://gateoverflow.in/topic-exams) → Nand Gates / Canonical Normal Form |

## Study tracker

- [ ] Boolean algebra and minimisation (K-maps, tabular method) (Must-master) — notes done · PYQs done · error-logged
- [ ] Number representation and arithmetic (Must-master) — notes done · PYQs done · error-logged
- [ ] Combinational circuits: MUX, decoder, adder (High-yield) — notes done · PYQs done · error-logged
- [ ] Sequential circuits: flip-flops, counters, shift registers (High-yield) — notes done · PYQs done · error-logged
- [ ] Hazards, functional completeness, PLA/ROM basics (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- K-map grouping across edges/corners; prime implicant vs essential prime implicant.
- 2's complement: range is asymmetric (-2^(n-1) to 2^(n-1)-1).
- IEEE-754: bias, implicit leading 1, denormals and special values.

## Revision checklist

- [ ] K-map drill: 15 minimisations timed
- [ ] Number-system conversion speed drill
- [ ] Flip-flop excitation table from memory

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
