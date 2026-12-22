# Computer Organization and Architecture

📚 **Study notes:** [NOTES.md](NOTES.md) — detailed notes, worked examples, cheat-sheet & original practice set.

**Approximate weightage:** ~8.1 avg (range 5-11) · **Priority:** S · **Sprint slot:** 28 Dec

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

One of the heaviest core subjects and very numerical (NAT-heavy). Cache/memory hierarchy is among the most repeated topics in the whole paper since 2014.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Cache and memory hierarchy** | Digital Logic, OS paging | AMAT, hit/miss rates, mapping (direct/set-associative), tag/index/offset bits, write policies, multilevel cache. | [Topic tests](https://gateoverflow.in/topic-exams) → Cache Memory |
| Must-master | **Instruction pipelining and hazards** | ISA, data dependencies | Speedup, CPI with stalls, branch penalties, forwarding; draw the pipeline diagram. | [Topic tests](https://gateoverflow.in/topic-exams) → Pipelining |
| Must-master | **Instruction set and addressing modes** | Assembly basics, Compiler runtime | Instruction format fields, PC-relative/immediate/indirect addressing, effective address computation. | [Topic tests](https://gateoverflow.in/topic-exams) → Machine Instruction / Addressing Modes |
| High-yield | **ALU, control unit (hardwired/microprogrammed), datapath** | Digital Logic sequential circuits | Control signals, microinstruction fields, datapath delay/clock period. | [Topic tests](https://gateoverflow.in/topic-exams) → Microprogramming / Data Path |
| High-yield | **I/O: interrupts and DMA** | OS processes | Interrupt overhead, DMA transfer time vs programmed I/O, polling calculations. | [Topic tests](https://gateoverflow.in/topic-exams) → Interrupts / DMA |
| Good-to-cover | **Performance: CPI, MIPS, speedup (Amdahl)** | Pipelining | Execution-time comparisons; do not compare clock rates alone. | [Topic tests](https://gateoverflow.in/topic-exams) → Speedup / Clock Frequency |

## Study tracker

- [ ] Cache and memory hierarchy (Must-master) — notes done · PYQs done · error-logged
- [ ] Instruction pipelining and hazards (Must-master) — notes done · PYQs done · error-logged
- [ ] Instruction set and addressing modes (Must-master) — notes done · PYQs done · error-logged
- [ ] ALU, control unit (hardwired/microprogrammed), datapath (High-yield) — notes done · PYQs done · error-logged
- [ ] I/O: interrupts and DMA (High-yield) — notes done · PYQs done · error-logged
- [ ] Performance: CPI, MIPS, speedup (Amdahl) (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- AMAT: local vs global miss rate in multilevel caches.
- Pipeline: structural/data/control hazards need different fixes; count stall cycles, not stages.
- Address bits: offset from block size, index from number of sets — not total cache size.

## Revision checklist

- [ ] Cache formula sheet + 20 numerical PYQs
- [ ] Pipeline timing-diagram drill
- [ ] Virtual calculator speed practice

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
