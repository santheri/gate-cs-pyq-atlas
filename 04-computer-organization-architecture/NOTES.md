# 🖥️ Computer Organization & Architecture — GATE CS Study Notes

![Subject](https://img.shields.io/badge/GATE_CS-COA-blue) ![Priority](https://img.shields.io/badge/Priority-S-red) ![Sprint](https://img.shields.io/badge/Sprint-Mon_28_Dec_2026-green) ![Weightage](https://img.shields.io/badge/Avg_weightage-~8.1_marks-purple)

> **Sprint slot:** Monday, 28 December 2026, inside the 23 Dec 2026–3 Jan 2027 full-time sprint. Santheri is attempting GATE CS 2027 seriously while aiming mainly for 2028. COA is one of the heaviest, most numerical subjects — every formula here should end up as calculator-speed reflex, reusable next year.

## 📖 How to use these notes

1. **First pass (2 hrs):** cache and pipelining first (the two heaviest topics), then ISA/addressing, then the rest. Redo each worked example with the virtual calculator before reading the answer.
2. **Drill pass (2 hrs):** the original practice set below under a timer, then topic-wise PYQs on [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to Cache Memory, Pipelining, Addressing Modes. Full papers: [GATE Overflow previous years](https://gateoverflow.in/previous-years).
3. **Close the loop:** log misses in the [error log](../error-log/README.md) (C concept, S silly, T time, N never seen); tick notes/PYQs/error-log in [README.md](README.md).
4. **Mocks:** [gate.nptel.ac.in](https://gate.nptel.ac.in/) and [mock exams](https://gate.nptel.ac.in/exam.html) — Sundays 2–5 pm IST, register by Friday 5 pm, 48-hour window. Never reproduce NPTEL mock questions here; record only score and weak topics.

> [!IMPORTANT]
> Original synthesis written for this repo; external sources are linked for deeper reading, never copied. **Syllabus note:** the subject README flags no specific 2027 syllabus trims for COA, so nothing is dropped on that basis — but priority order follows the README tiers exactly. Number representation/IEEE 754 and the virtual-memory interface are covered as supporting topics because cache/pipeline numericals constantly borrow from them; they are not separate README tiers.

## 🗺️ Topic map

| Topic | Tier | PYQ pattern GATE repeats |
|---|---|---|
| Cache & memory hierarchy | 🔴 Must-master | AMAT, hit/miss rates, mapping, tag/index/offset bits, write policies, multilevel cache |
| Instruction pipelining & hazards | 🔴 Must-master | Speedup, CPI with stalls, branch penalties, forwarding; draw the timing diagram |
| Instruction set & addressing modes | 🔴 Must-master | Instruction-format fields, PC-relative/immediate/indirect, effective-address computation |
| ALU, datapath & control unit | 🟠 High-yield | Control signals, microinstruction fields, datapath delay / clock period |
| I/O: interrupts & DMA | 🟠 High-yield | Interrupt overhead, DMA vs programmed I/O, polling calculations |
| Performance: CPI, MIPS, Amdahl | 🟢 Good-to-cover | Execution-time comparisons; never compare clock rates alone |
| Number representation & IEEE 754 | ⚪ Supporting | Two's complement range/overflow, float encoding, exact-integer limits |
| Virtual-memory interface | ⚪ Supporting | Page-table size/levels, TLB effective access time, inclusion with cache |

---

## 1. 🔢 Number representation & IEEE 754 *(Supporting)*

**Two's complement** with $n$ bits represents $-2^{n-1}$ to $2^{n-1}-1$, has a single zero, and negation is "invert and add 1". Sign extension copies the MSB into new high bits. Overflow happens only when adding two same-sign numbers yields the opposite sign (equivalently, carry into MSB ≠ carry out of MSB). Unsigned overflow is just carry-out. GATE trap: the most negative number has no positive counterpart, so negating $-2^{n-1}$ overflows back to itself.

**IEEE 754 single precision:** 1 sign bit, 8 exponent bits (bias 127), 23 fraction bits with an implicit leading 1 for normalised numbers:

> [!IMPORTANT]
> $$\text{value} = (-1)^S \times 1.f \times 2^{E-127} \quad (1 \le E \le 254)$$
> $E = 0, f = 0$: ±0. $E = 0, f \ne 0$: subnormal, value $(-1)^S \times 0.f \times 2^{-126}$. $E = 255, f = 0$: ±∞. $E = 255, f \ne 0$: NaN. Double precision: 1/11/52 bits, bias 1023.

**Worked example (original).** Encode $-13.5$ in single precision. $13.5 = 1101.1_2 = 1.1011_2 \times 2^3$. Sign $S = 1$; stored exponent $E = 3 + 127 = 130 = 10000010_2$; fraction bits $1011$ followed by zeros. Result: `1 10000010 10110000000000000000000`. Decoding runs the same steps backwards — always extract $E$ first and check the special cases before assuming the hidden 1.

Precision facts GATE tests: with 24 effective significand bits, all integers up to $2^{24}$ are exact, but $2^{24}+1$ rounds to $2^{24}$; spacing between consecutive floats doubles at each power of two (one binade $[2^k, 2^{k+1})$ holds exactly $2^{23}$ single-precision numbers). Floating addition is **not associative** because each step rounds. Rounding is to-nearest, ties-to-even.

**Quick-check:** is $0.1$ exactly representable? No — in binary it is a repeating fraction, so it is stored as the nearest float; this is why `0.1 + 0.2 != 0.3` in most languages.

## 2. 🧾 Instruction formats & addressing modes *(Must-master)*

An instruction packs an **opcode** plus operand fields into a fixed (RISC) or variable (CISC) length. With $k$ opcode bits you get at most $2^k$ operations; register fields need $\log_2(\text{registers})$ bits each. **Expanding opcodes** trade operand fields for more opcodes: unused prefixes at one level expand into many codes at the next.

> [!TIP]
> **Worked example (original).** 16-bit instructions, 4-bit register fields. Format A uses 3 register fields (12 bits), leaving 4 opcode bits → 16 codes. Suppose only 14 are used as 3-register instructions; the 2 unused prefixes, with one register field freed (4 bits), give $2 \times 2^4 = 32$ two-register instructions. If 20 of those are used, 12 prefixes remain, freeing another 4 bits → $12 \times 2^4 = 192$ one-register instructions. Count level by level, subtracting what you actually use.

**Addressing modes** — what matters is the effective address (EA) and how many memory accesses the operand needs (excluding instruction fetch, unless the question says include it):

| Mode | EA | Operand memory accesses |
|---|---|---|
| Immediate | operand is in the instruction | 0 |
| Register | operand in register | 0 |
| Direct / absolute | EA = address field | 1 |
| Indirect | EA = Memory[address field] | 2 |
| Register indirect | EA = [R] | 1 |
| Indexed / base+displacement | EA = [R] + displacement | 1 |
| PC-relative | EA = PC$_{\text{next}}$ + signed offset | 1 (branch target) |
| Auto-increment/decrement | EA = [R], then R ±= size | 1 |

**Worked example (original).** Instruction at address 1000, length 4 bytes, PC-relative offset field = −20. PC after fetch = 1004, target = $1004 - 20 = 984$. The trap is using 1000 instead of PC$_{\text{next}}$ — always check whether the architecture (and the question) defines PC as already incremented. Range check: an $n$-bit signed offset reaches $\pm 2^{n-1}$ from PC$_{\text{next}}$ (times the instruction-size scale if offsets are scaled).

**PYQ pattern:** given a small machine description, compute EA, count memory references for an instruction sequence, or find how many instructions of each format fit. **Trap:** "number of memory accesses" sometimes includes instruction fetch and sometimes not — read the wording; indirect addressing through a register vs through memory differs by one access.

## 3. ⚙️ Datapath, ALU & control unit *(High-yield)*

The **datapath** is the hardware that moves and transforms data: register file, ALU, multiplexers, buses, memory interface. The **control unit** emits the signals that steer it each cycle. In a single-cycle design the clock period must cover the longest instruction path; in a multicycle design each step gets its own cycle and simple instructions finish sooner.

> [!NOTE]
> **Clock-period calculation:** $T_{clk} \ge$ sum of delays along the critical path (e.g. memory access + register read + ALU + register write setup). If a question gives stage delays and asks for the fastest clock, add only the components on the longest path for that instruction type — not every component in the machine.

**Hardwired control** implements control as combinational logic/state machine: fast, compact for simple ISAs (RISC), painful to modify. **Microprogrammed control** stores control words in a control memory; each microinstruction drives signals for one micro-step, and a sequencer picks the next microinstruction. **Horizontal** microinstructions give each control signal its own bit (wide words, maximum parallelism, no decoding delay). **Vertical** microinstructions encode mutually exclusive signals into fields of $\lceil \log_2(m+1) \rceil$ bits for $m$ signals in a group (the +1 is "none"), needing decoders but saving control-store width.

**Worked example (original).** A control unit drives 40 signals in 8 groups of 5 mutually exclusive signals each. Horizontal width = 40 bits. Vertical: each group needs $\lceil \log_2 6 \rceil = 3$ bits → $8 \times 3 = 24$ bits (plus sequencing/next-address fields if the question includes them). Control-store size = (number of microinstructions) × (microinstruction width) — keep the two factors separate; GATE loves mixing them.

**Traps:** microinstruction width ≠ control-store size; vertical encoding is only valid within mutually exclusive groups; hardwired ≠ "no control signals". **Quick-check:** why can't two signals that must be active together share a vertical field? Because one field value selects at most one of them per cycle.

## 4. 🚀 Pipelining & hazards *(Must-master)*

Pipelining overlaps instruction stages (classic 5: IF, ID, EX, MEM, WB). It raises **throughput**, not single-instruction latency. Ideal $k$-stage pipeline, $n$ instructions, stage time $t_p$:

> [!IMPORTANT]
> $$T_{pipe} = (k + n - 1)\, t_p \qquad \text{Speedup} = \frac{n \cdot k \cdot t_p}{(k+n-1)\,t_p} \xrightarrow[n \to \infty]{} k$$
> With stalls: $\text{CPI} = \text{ideal CPI} + \text{stall cycles per instruction}$, and $T = IC \times CPI \times T_{clk}$. Clock period $= \max(\text{stage delays}) + \text{latch overhead}$.

**Hazards** — three kinds, three different fixes:

- **Structural:** two instructions need the same hardware (e.g. single memory for IF and MEM). Fix: duplicate hardware (separate I/D caches), or stall.
- **Data:** an instruction needs a value not yet written back. RAW is the real one in in-order pipelines; WAR/WAW appear with out-of-order completion. Fix: **forwarding/bypassing** (route ALU result directly to the next instruction's input), plus a stall when forwarding is impossible — classically load-use: data arrives after MEM, too late for the immediately following EX, costing 1 bubble.
- **Control:** branch target unknown until resolved. Fix: predict (static/dynamic), delay slots, flush wrong-path instructions — penalty = number of instructions fetched down the wrong path.

**Worked example (original).** 5-stage pipeline, 100 instructions, no hazards: cycles $= 5 + 100 - 1 = 104$, vs 500 non-pipelined → speedup $\approx 4.81$. Now suppose 20% of instructions are loads and half of those are followed by a dependent instruction causing 1 stall: extra cycles $= 100 \times 0.2 \times 0.5 \times 1 = 10$, total 114 cycles, effective CPI $= 114/100 = 1.14$. Branch version: 15% branches, penalty 2 cycles when mispredicted, 80% prediction accuracy → stall CPI $= 0.15 \times 0.2 \times 2 = 0.06$.

> [!WARNING]
> Count **stall cycles**, not stages, and draw the timing diagram for any sequence question. "Speedup" comparisons must use the same instruction count; a deeper pipeline with a faster clock can still lose if stalls grow. Frequency of an event × penalty per event = its CPI contribution — this one pattern solves most pipeline NATs.

**PYQ pattern:** given stage delays find clock/speedup; given a code fragment with dependencies and a forwarding rule, count cycles; given branch frequency/penalty, find CPI. **Trap:** forwarding removes most ALU→ALU stalls but not load-use; a stall inserted for one dependency also delays everything behind it.

## 5. 🧠 Cache & memory hierarchy *(Must-master)*

Memory is organised as a hierarchy — registers, L1/L2/L3 cache, main memory, disk — exploiting **temporal locality** (recently used → likely again) and **spatial locality** (nearby addresses → likely soon). Cache is divided into **lines/blocks** of, say, 64 B; main memory into equal-sized blocks. An address splits as:

$$\underbrace{\text{Tag}}_{\text{which block}} \;|\; \underbrace{\text{Index}}_{\text{which set/line}} \;|\; \underbrace{\text{Offset}}_{\text{byte in block}}$$

> [!IMPORTANT]
> Offset bits $= \log_2(\text{block size})$. Number of lines $=$ cache size $/$ block size. For $a$-way set-associative: sets $=$ lines $/ a$, index bits $= \log_2(\text{sets})$, tag $=$ address bits $-$ index $-$ offset. Direct-mapped is 1-way; fully associative has one set (no index bits).

**Worked example (original).** 32-bit addresses, 32 KB cache, 64 B blocks, 4-way associative. Offset $= \log_2 64 = 6$ bits. Lines $= 32\text{KB}/64\text{B} = 512$; sets $= 512/4 = 128$ → index $= 7$ bits. Tag $= 32 - 7 - 6 = 19$ bits. Total cache storage also includes tag + valid/dirty bits per line — if asked for total size, add $512 \times (19 + 2)$ bits to the data array.

**Mapping:** direct (block → exactly one line: line = block number mod lines), fully associative (any line, compare all tags), set-associative (block → one set, any way within). More associativity ⇒ fewer conflict misses, slower/more complex hit path. **Replacement:** LRU, FIFO, random, LFU — simulate carefully on the given reference string; LRU updates recency on hits, FIFO does not.

**Write policies:** write-through (update cache + memory; simple, more traffic, often with a write buffer) vs write-back (update cache only, mark dirty, write back on eviction). On write miss: write-allocate (fetch block first) vs no-write-allocate (write around). The common pairings are write-back + write-allocate and write-through + no-write-allocate.

### AMAT and miss types

> [!IMPORTANT]
> $$\text{AMAT} = \text{hit time} + \text{miss rate} \times \text{miss penalty}$$
> Multilevel: $\text{AMAT} = T_{L1} + MR_{L1}^{local} \times (T_{L2} + MR_{L2}^{local} \times T_{mem})$. **Local** miss rate = misses at that level ÷ accesses reaching that level; **global** = misses ÷ total CPU accesses. Mixing them is the classic trap.

**Worked example (original).** L1 hit 1 cycle, local miss rate 5%; L2 hit 10 cycles, local miss rate 20%; memory 100 cycles. AMAT $= 1 + 0.05 \times (10 + 0.2 \times 100) = 1 + 0.05 \times 30 = 2.5$ cycles. If instead L2's *global* miss rate were 1%, the same computation via globals: $1 + 0.05 \times 10 + 0.01 \times 100 = 2.5$ — same answer, different bookkeeping; check which rate the question hands you.

**Miss classification (3 Cs):** **compulsory** (first access ever — cold), **capacity** (working set exceeds cache, would miss even fully associative), **conflict** (mapping restrictions evict a block that would fit elsewhere). **Inclusion:** inclusive L2 contains everything in L1 (simplifies coherence, wastes space); exclusive keeps blocks in exactly one level; non-inclusive is in between. **Trap:** hit *ratio* questions with instruction + data accesses must weight by access counts, and "average access time" sometimes includes the hit time inside the miss penalty — check the convention stated.

## 6. 🗂️ Virtual-memory interface *(Supporting)*

Virtual memory gives each process a large private address space, translated page-by-page through a **page table**; the **TLB** caches recent translations. This is OS territory, but COA questions borrow its arithmetic: page-table size, levels, and effective access time.

**Worked example (original).** 32-bit virtual addresses, 4 KB pages, 4-byte page-table entries. Pages $= 2^{32}/2^{12} = 2^{20}$; single-level table $= 2^{20} \times 4\text{ B} = 4$ MB per process — hence multilevel tables: split the 20-bit page number as 10+10, outer table $2^{10}$ entries fits one page. Effective access time with TLB hit rate $h$, TLB time $t$, memory time $m$: $\text{EAT} = h(t + m) + (1-h)(t + 2m)$ for a single-level table (miss costs one extra memory access for the PTE). With $h = 0.95$, $t = 1$, $m = 100$: EAT $= 0.95 \times 101 + 0.05 \times 201 = 106$ ns-ish units. Page faults (page not in memory) cost disk time and dominate any average they enter — weight them by fault rate, exactly like cache misses.

**Interface points:** virtually-indexed caches can overlap TLB lookup with cache access; physically-tagged caches avoid synonym problems. **Trap:** offset bits pass through translation unchanged; only the page number is translated.

## 7. 🔌 I/O: interrupts, polling & DMA *(High-yield)*

Three ways to move data: **programmed I/O / polling** (CPU loops checking a status flag — simple, wasteful), **interrupt-driven** (device signals when ready; CPU pays context save/restore + ISR per word/block), **DMA** (a DMA controller moves a whole block between device and memory; CPU only sets up the transfer and takes one completion interrupt).

**DMA modes:** burst (controller holds the bus for the entire block — CPU stalled from memory), cycle stealing (one word per bus cycle, CPU slowed proportionally), transparent (only uses cycles the CPU doesn't need). The CPU slowdown in cycle stealing is the favourite calculation:

> [!TIP]
> **Worked example (original).** Device produces 1 byte every 2 µs; DMA steals one 100 ns bus cycle per byte. Fraction of bus time stolen $= 100\text{ ns} / 2000\text{ ns} = 5\%$ — the CPU runs at ~95% speed (for memory-bound work). If the device instead delivered 4-byte words every 2 µs with the same 100 ns steal per word, slowdown drops to... still 5% per steal event but a quarter as many events per byte: per byte cost $= 25$ ns, i.e. 1.25% of the byte period. Always convert to *steals per second × time per steal*.

**Interrupt overhead pattern:** device interrupts every $T$ seconds, ISR + overhead costs $C$ cycles at clock $f$ → CPU fraction consumed $= C/(fT)$. Polling version: each poll costs $p$ cycles and happens every $T$ seconds — same formula, but polling also adds latency up to $T$. **Traps:** DMA still needs the bus, so "CPU free" ≠ "no slowdown"; interrupt latency (time to start the ISR) ≠ interrupt overhead (total CPU cost); vectored interrupts supply the handler address, non-vectored force the CPU to poll devices to find the source.

## 8. 📈 Performance: CPI, MIPS & Amdahl *(Good-to-cover)*

> [!IMPORTANT]
> $$\text{CPU time} = IC \times CPI \times T_{clk} = \frac{IC \times CPI}{f} \qquad \text{MIPS} = \frac{f}{CPI \times 10^6}$$
> **Amdahl's law:** if fraction $f$ of execution is sped up by factor $s$: $\text{Speedup} = \dfrac{1}{(1-f) + f/s}$, bounded by $1/(1-f)$ no matter how large $s$ grows.

**Worked example (original).** A program runs 100 s; 80% is parallelisable/vectorisable with speedup 10 on that part. New time $= 20 + 80/10 = 28$ s, overall speedup $= 100/28 \approx 3.57$ — not 8. Even infinite speedup on that part caps at $100/20 = 5$. **Trap:** MIPS comparisons across different ISAs are meaningless (different instruction counts for the same work); a higher clock with worse CPI can be slower — always reduce to CPU time for the same program.

---

## 🧮 Formula & theorem cheat-sheet

| Item | Statement |
|---|---|
| Two's complement range | $-2^{n-1}$ to $2^{n-1}-1$; overflow iff same-sign add flips sign |
| IEEE 754 single | $(-1)^S \times 1.f \times 2^{E-127}$; E=0 subnormal/zero, E=255 ∞/NaN |
| Expanding opcode | Unused prefixes × $2^{\text{freed bits}}$ = codes at next level |
| PC-relative target | PC$_{\text{next}}$ + signed offset |
| Vertical microinstruction field | $\lceil \log_2(m+1) \rceil$ bits for $m$ mutually exclusive signals |
| Pipeline time (ideal) | $(k + n - 1)$ cycles for $n$ instructions, $k$ stages |
| CPI with stalls | Ideal CPI + Σ (event frequency × penalty) |
| Cache address split | Offset $=\log_2$ block; index $=\log_2$ sets; tag = rest |
| Sets | Cache size ÷ (block size × associativity) |
| AMAT | Hit time + miss rate × miss penalty (local rates nest) |
| TLB EAT | $h(t+m) + (1-h)(t+2m)$, single-level table |
| DMA slowdown | Steals/sec × time per steal |
| CPU time | $IC \times CPI / f$ |
| Amdahl | Speedup $= 1/((1-f) + f/s) \le 1/(1-f)$ |

## 🎯 Original practice set

> [!NOTE]
> All 13 questions are **original practice** written for this repo in GATE style — not PYQs, not from any mock. PYQs: [topic tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years).

**Q1 (MCQ).** IEEE 754 single precision: sign 0, exponent field 129, fraction 1000…0. Value?
(A) 6.0 (B) 3.0 (C) 12.0 (D) 1.5
<details><summary>Answer</summary>$E-127 = 2$; significand $1.1_2 = 1.5$; value $= 1.5 \times 2^2 =$ <b>(A) 6.0</b>.</details>

**Q2 (MSQ).** 8-bit two's complement. Which additions overflow?
(A) 100 + 50 (B) −100 + −50 (C) 100 + −50 (D) −128 + −1
<details><summary>Answer</summary><b>A, B, D.</b> A: 150 > 127. B: −150 < −128. D: −129 wraps. C mixes signs, never overflows.</details>

**Q3 (NAT).** Instruction at 2000, length 4, PC-relative offset −44 (PC = next instruction). Target address?
<details><summary>Answer</summary>$2004 - 44 =$ <b>1960</b>.</details>

**Q4 (NAT).** 16-bit instructions, 4-bit register fields. 10 three-register instructions used; remaining prefixes expand to two-register format. How many two-register instructions are possible?
<details><summary>Answer</summary>Opcode prefixes total 16, unused 6, each expands by $2^4 = 16$: $6 \times 16 =$ <b>96</b>.</details>

**Q5 (NAT).** 5-stage pipeline, stage delay 2 ns, latch 0.5 ns. Cycles/time for 50 instructions, no hazards (in ns)?
<details><summary>Answer</summary>Clock $= 2.5$ ns; cycles $= 5 + 50 - 1 = 54$; time $= 54 \times 2.5 =$ <b>135 ns</b>.</details>

**Q6 (MCQ).** Ideal CPI 1. Branches 20% of instructions, mispredict rate 25%, penalty 3 cycles. CPI?
(A) 1.05 (B) 1.15 (C) 1.60 (D) 2.20
<details><summary>Answer</summary>Stall CPI $= 0.2 \times 0.25 \times 3 = 0.15$ ⇒ <b>(B) 1.15</b>.</details>

**Q7 (NAT).** 32-bit addresses, 64 KB cache, 32 B blocks, 8-way associative. Tag bits?
<details><summary>Answer</summary>Offset $= 5$; lines $= 64\text{KB}/32 = 2048$; sets $= 2048/8 = 256$ ⇒ index 8; tag $= 32 - 8 - 5 =$ <b>19</b>.</details>

**Q8 (MCQ).** L1 hit 1 cycle, local miss rate 10%; L2 hit 8 cycles, local miss rate 50%; memory 80 cycles. AMAT?
(A) 5.8 (B) 9.0 (C) 4.9 (D) 13.0
<details><summary>Answer</summary>$1 + 0.1 \times (8 + 0.5 \times 80) = 1 + 0.1 \times 48 =$ <b>(A) 5.8</b> cycles.</details>

**Q9 (MCQ).** A block is evicted by a different block mapping to the same set, though other sets are empty. Miss type?
(A) Compulsory (B) Capacity (C) Conflict (D) Coherence
<details><summary>Answer</summary><b>(C) Conflict</b> — mapping restriction, not total size.</details>

**Q10 (NAT).** DMA cycle stealing: device sends 2 bytes every 1 µs; each steal (one per 2-byte word) blocks the bus 50 ns. CPU slowdown %?
<details><summary>Answer</summary>One 50 ns steal per 1000 ns ⇒ <b>5%</b>.</details>

**Q11 (MCQ).** 60% of a program speeds up 4×. Overall speedup?
(A) 2.4 (B) 1.82 (C) 4.0 (D) 1.25
<details><summary>Answer</summary>$1/(0.4 + 0.6/4) = 1/0.55 \approx$ <b>(B) 1.82</b>.</details>

**Q12 (NAT).** Control unit: 6 groups of 7 mutually exclusive signals each, vertical microinstructions, plus a 5-bit next-address field. Microinstruction width?
<details><summary>Answer</summary>Per group $\lceil \log_2 8 \rceil = 3$ bits; $6 \times 3 + 5 =$ <b>23 bits</b>.</details>

**Q13 (NAT).** TLB hit rate 90%, TLB access 2 ns, memory 100 ns, single-level page table. EAT (ns)?
<details><summary>Answer</summary>$0.9 \times 102 + 0.1 \times 202 = 91.8 + 20.2 =$ <b>112 ns</b>.</details>

## ✅ Revision checklist

- [ ] Cache address-split drill: 10 random (cache, block, associativity) combos, tag/index/offset in < 60 s each
- [ ] AMAT with local vs global miss rates — say aloud which rate you were given before computing
- [ ] Pipeline timing diagrams: load-use stall, branch flush, forwarding on/off
- [ ] IEEE 754 encode/decode both directions, including subnormal and ∞/NaN recognition
- [ ] Addressing-mode EA + memory-access counts, PC-relative with PC$_{\text{next}}$ trap
- [ ] DMA/interrupt overhead and Amdahl NATs with the virtual calculator
- [ ] Topic PYQs done on GATE Overflow + misses error-logged with C/S/T/N codes

## 📚 Sources & further reading

- NPTEL — [Computer Architecture and Organization (IIT Kharagpur)](https://nptel.ac.in/courses/106105163)
- NPTEL — [Computer Architecture (IIT Delhi)](https://nptel.ac.in/courses/106102157)
- NPTEL — [Computer Organization and Architecture (IIT Madras)](https://nptel.ac.in/courses/106106166)
- GeeksforGeeks — [Last Minute Notes: Computer Organization](https://www.geeksforgeeks.org/computer-organization-architecture/last-minute-notes-computer-organization/)
- GATE Overflow — [topic-wise PYQ tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years)
- NPTEL GATE portal — [gate.nptel.ac.in](https://gate.nptel.ac.in/) · [mock exams](https://gate.nptel.ac.in/exam.html) (Sundays 2–5 pm IST; register by Friday 5 pm; 48-hour window)

---
[← Atlas home](../README.md) · [COA README](README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
