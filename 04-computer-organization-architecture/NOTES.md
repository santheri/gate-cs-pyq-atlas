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

## 🧠 Important concepts in very simple words

> Read this first if a topic feels rusty. Each idea is in plain everyday English. The detailed sections after this give the formulas and worked examples.

### 📦 Cache — a small, fast shelf near the CPU

- Main memory (RAM) is big but slow to reach. Cache is a tiny, very fast memory sitting right next to the CPU, holding copies of data the CPU is likely to need again soon.
- Analogy: RAM is a warehouse across town. Cache is the small shelf on your desk. You keep today's files on the desk so you rarely travel to the warehouse.
- A **hit** means the data was on the desk shelf. A **miss** means you had to go to the warehouse, which costs a lot of extra time.

> [!IMPORTANT]
> **Remember this line:** Cache works because programs reuse recent data and nearby data — this is called locality.

### 🏷️ Tag, index and offset — splitting an address into three jobs

- Every memory address is cut into three parts. The **offset** picks the exact byte inside a block (a block is a fixed-size chunk, like one folder). The **index** picks which shelf row (called a set) to look in. The **tag** is a label checked to confirm the folder in that row is really the one you wanted.
- Mini example: in a library, index = which shelf, tag = the book's name label on that shelf, offset = which page inside the book.

> [!IMPORTANT]
> **Remember this line:** Offset bits come from block size, index bits come from number of sets, and tag gets whatever bits are left.

### 🎯 Direct-mapped vs set-associative vs fully associative

- This is about how much choice a block has for where it can sit in cache. Direct-mapped: exactly one fixed slot. Set-associative: one fixed row, but any of a few slots in that row. Fully associative: any slot at all.
- Analogy: direct-mapped is an assigned seat, set-associative is "any seat in row 5", fully associative is "sit anywhere".

| Type | Choice of slot | Main effect |
|---|---|---|
| Direct-mapped (1-way) | 1 fixed slot | Simple and fast, but more clashes |
| Set-associative (e.g. 4-way) | Any of 4 slots in one set | Balanced — the usual GATE case |
| Fully associative | Any slot | Fewest clashes, slowest to search |

> [!IMPORTANT]
> **Remember this line:** More associativity means fewer conflict misses, but a slower and more complex hit check.

### ⏱️ AMAT — average time to get one piece of data

- AMAT means Average Memory Access Time. Most accesses hit fast in cache, a few miss and take long. AMAT mixes both into one honest average.
- Formula in words: hit time, plus (chance of missing × extra time a miss costs).

> [!IMPORTANT]
> **Remember this line:** AMAT = hit time + miss rate × miss penalty. Check whether a miss rate is local (of accesses reaching that level) or global (of all CPU accesses) — mixing them is the classic trap.

### ✍️ Write policies — what happens when the CPU changes data

- **Write-through:** update cache and RAM both, right away. Simple, but lots of traffic to RAM.
- **Write-back:** update only the cache and mark it "dirty" (changed). RAM is updated later, only when that block is pushed out.
- On a write miss, **write-allocate** means "bring the block into cache first, then write", while **no-write-allocate** means "write straight to RAM and skip the cache".

> [!IMPORTANT]
> **Remember this line:** The common pairings are write-back with write-allocate, and write-through with no-write-allocate.

### 🔀 The three kinds of cache miss (3 Cs)

- **Compulsory:** the very first time you ever ask for that block. Nobody could have it ready.
- **Capacity:** your working data is simply bigger than the whole cache, so things keep getting pushed out.
- **Conflict:** the cache has empty space elsewhere, but too many blocks want the same set, so they keep evicting each other.

> [!IMPORTANT]
> **Remember this line:** If other sets are empty but blocks still evict each other, it is a conflict miss, not a capacity miss.

### 🏭 Pipelining — an assembly line for instructions

- Instead of finishing one instruction fully before starting the next, the CPU overlaps them like a factory line: while one instruction is being executed, the next is being decoded, and the next is being fetched.
- Analogy: a laundry pipeline — one load washes, another dries, another folds, all at the same time. One load still takes the same total time, but finished loads come out much more often.

> [!IMPORTANT]
> **Remember this line:** Pipelining raises throughput (instructions finished per second), not the speed of one single instruction.

### ⚠️ Hazards — reasons the assembly line must pause

- A **hazard** is a situation where the next instruction cannot safely move forward yet, so the pipeline inserts a waiting gap called a stall or bubble.
- **Structural hazard:** two instructions want the same hardware at once. **Data hazard:** an instruction needs a result that is not ready yet. **Control hazard:** a branch (a jump decision) is not known yet, so the CPU does not know what to fetch next.

| Hazard | Simple cause | Usual fix |
|---|---|---|
| Structural | Same hardware needed twice | Duplicate the hardware, or stall |
| Data | Result not ready yet | Forwarding, plus a stall if needed |
| Control | Branch direction unknown | Predict the branch, flush if wrong |

> [!IMPORTANT]
> **Remember this line:** CPI grows by (how often the problem happens × how many cycles it costs) for each kind of stall.

### ➡️ Forwarding — passing the answer hand to hand

- Normally an instruction writes its result into a register (a tiny storage slot inside the CPU), and the next instruction reads it from there. Forwarding skips the wait: the result is passed directly to the next instruction that needs it.
- Analogy: instead of filing a note in a cabinet for your colleague to collect, you hand it straight to them.
- One case forwarding cannot save: **load-use**, where data comes from memory and arrives too late for the very next instruction, costing 1 bubble.

> [!IMPORTANT]
> **Remember this line:** Forwarding removes most ALU-to-ALU stalls, but not the load-use stall.

### 🧾 Instruction format and opcode — how an instruction is packed

- An instruction is a row of bits. The **opcode** part says what to do (add, load, jump). The other parts say which registers or values to use.
- Bits are a budget: giving more bits to registers leaves fewer bits for opcodes, so fewer different operations fit. **Expanding opcodes** is a clever trade — unused opcode patterns are reused to fit extra, rarer instruction types.

> [!IMPORTANT]
> **Remember this line:** With k opcode bits you get at most 2^k operations. Count expanding-opcode levels one by one, subtracting what is already used.

### 📍 Addressing modes — different ways to say where the operand lives

- The **operand** is the value an instruction works on. An addressing mode is the rule for finding it: the value itself may be inside the instruction (immediate), in a register, at a fixed memory address (direct), or at an address stored somewhere else (indirect).
- The final address where the operand actually is, is called the **effective address**.
- **PC-relative** means "jump to a place a certain distance from the next instruction" — like saying "20 steps back from where I will be", not from where I am now.

> [!IMPORTANT]
> **Remember this line:** For PC-relative jumps, always add the offset to PC-next (the address after this instruction), not to the current instruction's address.

### ⚙️ Datapath and control unit — muscles and brain

- The **datapath** is the hardware that actually moves and changes data: registers, the ALU (the calculator part that adds and compares), and the wires and switches between them.
- The **control unit** is the brain that tells the datapath what to do each cycle by sending on/off signals, like a conductor cueing each section of an orchestra.
- The clock must be slow enough for the slowest path through the datapath to finish. That longest path is called the critical path.

> [!IMPORTANT]
> **Remember this line:** Clock period must cover the longest instruction path — add only the delays on that path, not every part in the machine.

### 🎛️ Hardwired vs microprogrammed control

- **Hardwired control** builds the brain out of logic circuits. It is fast, but changing it means redesigning hardware.
- **Microprogrammed control** stores tiny instruction-like rows (microinstructions) in a small memory. Each row switches on a set of control signals for one step. It is slower but easy to change.
- **Horizontal** microinstructions give every signal its own bit (wide rows, everything can switch together). **Vertical** microinstructions pack signals that never switch together into shared coded fields (narrow rows, but needs decoding).

> [!IMPORTANT]
> **Remember this line:** A vertical field for m mutually exclusive signals needs ceil(log2(m+1)) bits — the +1 is for "none of them".

### 🔌 Polling, interrupts and DMA — three ways to talk to devices

- **Polling:** the CPU keeps asking "are you ready yet?" in a loop. Simple, but wastes CPU time.
- **Interrupt:** the device taps the CPU on the shoulder when ready. The CPU pauses, handles it, then resumes. Each tap has a handling cost.
- **DMA** (Direct Memory Access): a helper chip moves a whole block of data between device and memory by itself. The CPU only gives the order at the start and gets one "done" tap at the end.

| Method | Who moves the data | CPU cost |
|---|---|---|
| Polling | CPU, checking again and again | Highest — busy waiting |
| Interrupt | CPU, one piece per tap | Medium — cost per interrupt |
| DMA | DMA controller chip | Lowest — setup plus one completion interrupt |

> [!IMPORTANT]
> **Remember this line:** DMA still uses the shared bus (the common road to memory), so "CPU is free" does not mean "no slowdown" — cycle stealing slows the CPU by steals per second × time per steal.

---

## 1. 🔢 Number representation & IEEE 754 *(Supporting)*

**In simple words:** This is how a computer stores whole numbers (including negatives) and decimal numbers using only 0s and 1s, and where the limits and rounding surprises are.

**Two's complement** with $n$ bits represents $-2^{n-1}$ to $2^{n-1}-1$, has a single zero, and negation is "invert and add 1". Sign extension copies the MSB into new high bits. Overflow happens only when adding two same-sign numbers yields the opposite sign (equivalently, carry into MSB ≠ carry out of MSB). Unsigned overflow is just carry-out. GATE trap: the most negative number has no positive counterpart, so negating $-2^{n-1}$ overflows back to itself.

**IEEE 754 single precision:** 1 sign bit, 8 exponent bits (bias 127), 23 fraction bits with an implicit leading 1 for normalised numbers:

> [!IMPORTANT]
> $$\text{value} = (-1)^S \times 1.f \times 2^{E-127} \quad (1 \le E \le 254)$$
> $E = 0, f = 0$: ±0. $E = 0, f \ne 0$: subnormal, value $(-1)^S \times 0.f \times 2^{-126}$. $E = 255, f = 0$: ±∞. $E = 255, f \ne 0$: NaN. Double precision: 1/11/52 bits, bias 1023.

**Worked example (original).** Encode $-13.5$ in single precision. $13.5 = 1101.1_2 = 1.1011_2 \times 2^3$. Sign $S = 1$; stored exponent $E = 3 + 127 = 130 = 10000010_2$; fraction bits $1011$ followed by zeros. Result: `1 10000010 10110000000000000000000`. Decoding runs the same steps backwards — always extract $E$ first and check the special cases before assuming the hidden 1.

Precision facts GATE tests: with 24 effective significand bits, all integers up to $2^{24}$ are exact, but $2^{24}+1$ rounds to $2^{24}$; spacing between consecutive floats doubles at each power of two (one binade $[2^k, 2^{k+1})$ holds exactly $2^{23}$ single-precision numbers). Floating addition is **not associative** because each step rounds. Rounding is to-nearest, ties-to-even.

**Quick-check:** is $0.1$ exactly representable?

No — in binary it is a repeating fraction, so it is stored as the nearest float; this is why `0.1 + 0.2 != 0.3` in most languages.

## 2. 🧾 Instruction formats & addressing modes *(Must-master)*

**In simple words:** An instruction is a packed row of bits saying what to do and where the values are. This section is about how those bits are divided, and the different rules for finding the operand's real address.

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

**PYQ pattern:** given a small machine description, compute EA, count memory references for an instruction sequence, or find how many instructions of each format fit.

**Trap:** "number of memory accesses" sometimes includes instruction fetch and sometimes not — read the wording; indirect addressing through a register vs through memory differs by one access.

## 3. ⚙️ Datapath, ALU & control unit *(High-yield)*

**In simple words:** The datapath is the muscles that move and calculate data; the control unit is the brain sending it on/off signals each cycle. This section covers how fast the clock can run and two ways to build that brain.

The **datapath** is the hardware that moves and transforms data: register file, ALU, multiplexers, buses, memory interface. The **control unit** emits the signals that steer it each cycle. In a single-cycle design the clock period must cover the longest instruction path; in a multicycle design each step gets its own cycle and simple instructions finish sooner.

> [!NOTE]
> **Clock-period calculation:** $T_{clk} \ge$ sum of delays along the critical path (e.g. memory access + register read + ALU + register write setup). If a question gives stage delays and asks for the fastest clock, add only the components on the longest path for that instruction type — not every component in the machine.

**Hardwired control** implements control as combinational logic/state machine: fast, compact for simple ISAs (RISC), painful to modify. **Microprogrammed control** stores control words in a control memory; each microinstruction drives signals for one micro-step, and a sequencer picks the next microinstruction. **Horizontal** microinstructions give each control signal its own bit (wide words, maximum parallelism, no decoding delay). **Vertical** microinstructions encode mutually exclusive signals into fields of $\lceil \log_2(m+1) \rceil$ bits for $m$ signals in a group (the +1 is "none"), needing decoders but saving control-store width.

**Worked example (original).** A control unit drives 40 signals in 8 groups of 5 mutually exclusive signals each. Horizontal width = 40 bits. Vertical: each group needs $\lceil \log_2 6 \rceil = 3$ bits → $8 \times 3 = 24$ bits (plus sequencing/next-address fields if the question includes them). Control-store size = (number of microinstructions) × (microinstruction width) — keep the two factors separate; GATE loves mixing them.

**Traps:**

- Microinstruction width ≠ control-store size.
- Vertical encoding is only valid within mutually exclusive groups.
- Hardwired ≠ "no control signals".

**Quick-check:** why can't two signals that must be active together share a vertical field?

Because one field value selects at most one of them per cycle.

## 4. 🚀 Pipelining & hazards *(Must-master)*

**In simple words:** Pipelining overlaps instructions like a factory assembly line so more finish per second. Hazards are the reasons the line sometimes has to pause, and each pause adds to the average cycles per instruction.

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

**PYQ pattern:** given stage delays find clock/speedup; given a code fragment with dependencies and a forwarding rule, count cycles; given branch frequency/penalty, find CPI.

**Trap:** forwarding removes most ALU→ALU stalls but not load-use; a stall inserted for one dependency also delays everything behind it.

## 5. 🧠 Cache & memory hierarchy *(Must-master)*

**In simple words:** Cache is a small fast shelf of recently used data next to the CPU, so most memory accesses avoid the slow trip to RAM. This section is about how addresses map onto that shelf and how to compute the average access time.

Memory is organised as a hierarchy — registers, L1/L2/L3 cache, main memory, disk — exploiting **temporal locality** (recently used → likely again) and **spatial locality** (nearby addresses → likely soon). Cache is divided into **lines/blocks** of, say, 64 B; main memory into equal-sized blocks. An address splits as:

$$\underbrace{\text{Tag}}_{\text{which block}} \;|\; \underbrace{\text{Index}}_{\text{which set/line}} \;|\; \underbrace{\text{Offset}}_{\text{byte in block}}$$

> [!IMPORTANT]
> Offset bits $= \log_2(\text{block size})$. Number of lines $=$ cache size $/$ block size. For $a$-way set-associative: sets $=$ lines $/ a$, index bits $= \log_2(\text{sets})$, tag $=$ address bits $-$ index $-$ offset. Direct-mapped is 1-way; fully associative has one set (no index bits).

**Worked example (original).** 32-bit addresses, 32 KB cache, 64 B blocks, 4-way associative. Offset $= \log_2 64 = 6$ bits. Lines $= 32\text{KB}/64\text{B} = 512$; sets $= 512/4 = 128$ → index $= 7$ bits. Tag $= 32 - 7 - 6 = 19$ bits. Total cache storage also includes tag + valid/dirty bits per line — if asked for total size, add $512 \times (19 + 2)$ bits to the data array.

**Mapping:**

- Direct: block → exactly one line (line = block number mod lines).
- Fully associative: any line, compare all tags.
- Set-associative: block → one set, any way within.

More associativity ⇒ fewer conflict misses, slower/more complex hit path. **Replacement:** LRU, FIFO, random, LFU — simulate carefully on the given reference string; LRU updates recency on hits, FIFO does not.

**Write policies:**

- Write-through: update cache + memory; simple, more traffic, often with a write buffer.
- Write-back: update cache only, mark dirty, write back on eviction.
- On write miss: write-allocate (fetch block first) vs no-write-allocate (write around).
- The common pairings are write-back + write-allocate and write-through + no-write-allocate.

### AMAT and miss types

**In simple words:** AMAT is the honest average time for one memory access, mixing fast hits and slow misses. Miss types explain *why* a miss happened.

> [!IMPORTANT]
> $$\text{AMAT} = \text{hit time} + \text{miss rate} \times \text{miss penalty}$$
> Multilevel: $\text{AMAT} = T_{L1} + MR_{L1}^{local} \times (T_{L2} + MR_{L2}^{local} \times T_{mem})$. **Local** miss rate = misses at that level ÷ accesses reaching that level; **global** = misses ÷ total CPU accesses. Mixing them is the classic trap.

**Worked example (original).** L1 hit 1 cycle, local miss rate 5%; L2 hit 10 cycles, local miss rate 20%; memory 100 cycles. AMAT $= 1 + 0.05 \times (10 + 0.2 \times 100) = 1 + 0.05 \times 30 = 2.5$ cycles. If instead L2's *global* miss rate were 1%, the same computation via globals: $1 + 0.05 \times 10 + 0.01 \times 100 = 2.5$ — same answer, different bookkeeping; check which rate the question hands you.

**Miss classification (3 Cs):**

- **Compulsory:** first access ever — cold.
- **Capacity:** working set exceeds cache, would miss even fully associative.
- **Conflict:** mapping restrictions evict a block that would fit elsewhere.

**Inclusion:** inclusive L2 contains everything in L1 (simplifies coherence, wastes space); exclusive keeps blocks in exactly one level; non-inclusive is in between.

**Trap:** hit *ratio* questions with instruction + data accesses must weight by access counts, and "average access time" sometimes includes the hit time inside the miss penalty — check the convention stated.

## 6. 🗂️ Virtual-memory interface *(Supporting)*

**In simple words:** Each program gets its own large pretend address space, translated page by page into real memory. The TLB is a small cache of recent translations so this lookup is usually fast.

Virtual memory gives each process a large private address space, translated page-by-page through a **page table**; the **TLB** caches recent translations. This is OS territory, but COA questions borrow its arithmetic: page-table size, levels, and effective access time.

**Worked example (original).** 32-bit virtual addresses, 4 KB pages, 4-byte page-table entries. Pages $= 2^{32}/2^{12} = 2^{20}$; single-level table $= 2^{20} \times 4\text{ B} = 4$ MB per process — hence multilevel tables: split the 20-bit page number as 10+10, outer table $2^{10}$ entries fits one page. Effective access time with TLB hit rate $h$, TLB time $t$, memory time $m$: $\text{EAT} = h(t + m) + (1-h)(t + 2m)$ for a single-level table (miss costs one extra memory access for the PTE). With $h = 0.95$, $t = 1$, $m = 100$: EAT $= 0.95 \times 101 + 0.05 \times 201 = 106$ ns-ish units. Page faults (page not in memory) cost disk time and dominate any average they enter — weight them by fault rate, exactly like cache misses.

**Interface points:** virtually-indexed caches can overlap TLB lookup with cache access; physically-tagged caches avoid synonym problems.

**Trap:** offset bits pass through translation unchanged; only the page number is translated.

## 7. 🔌 I/O: interrupts, polling & DMA *(High-yield)*

**In simple words:** Devices like disks and keyboards are slow, so the CPU needs a way to exchange data with them without wasting all its time waiting. Polling, interrupts and DMA are three answers, from most wasteful to most hands-off.

Three ways to move data:

- **Programmed I/O / polling:** CPU loops checking a status flag — simple, wasteful.
- **Interrupt-driven:** device signals when ready; CPU pays context save/restore + ISR per word/block.
- **DMA:** a DMA controller moves a whole block between device and memory; CPU only sets up the transfer and takes one completion interrupt.

**DMA modes:**

- Burst: controller holds the bus for the entire block — CPU stalled from memory.
- Cycle stealing: one word per bus cycle, CPU slowed proportionally.
- Transparent: only uses cycles the CPU doesn't need.

The CPU slowdown in cycle stealing is the favourite calculation:

> [!TIP]
> **Worked example (original).** Device produces 1 byte every 2 µs; DMA steals one 100 ns bus cycle per byte. Fraction of bus time stolen $= 100\text{ ns} / 2000\text{ ns} = 5\%$ — the CPU runs at ~95% speed (for memory-bound work). If the device instead delivered 4-byte words every 2 µs with the same 100 ns steal per word, slowdown drops to... still 5% per steal event but a quarter as many events per byte: per byte cost $= 25$ ns, i.e. 1.25% of the byte period. Always convert to *steals per second × time per steal*.

**Interrupt overhead pattern:** device interrupts every $T$ seconds, ISR + overhead costs $C$ cycles at clock $f$ → CPU fraction consumed $= C/(fT)$. Polling version: each poll costs $p$ cycles and happens every $T$ seconds — same formula, but polling also adds latency up to $T$.

**Traps:**

- DMA still needs the bus, so "CPU free" ≠ "no slowdown".
- Interrupt latency (time to start the ISR) ≠ interrupt overhead (total CPU cost).
- Vectored interrupts supply the handler address; non-vectored force the CPU to poll devices to find the source.

## 8. 📈 Performance: CPI, MIPS & Amdahl *(Good-to-cover)*

**In simple words:** Real speed is total time to finish the same program. Clock rate alone can mislead, and speeding up only part of a program has a hard ceiling — that ceiling is Amdahl's law.

> [!IMPORTANT]
> $$\text{CPU time} = IC \times CPI \times T_{clk} = \frac{IC \times CPI}{f} \qquad \text{MIPS} = \frac{f}{CPI \times 10^6}$$
> **Amdahl's law:** if fraction $f$ of execution is sped up by factor $s$: $\text{Speedup} = \dfrac{1}{(1-f) + f/s}$, bounded by $1/(1-f)$ no matter how large $s$ grows.

**Worked example (original).** A program runs 100 s; 80% is parallelisable/vectorisable with speedup 10 on that part. New time $= 20 + 80/10 = 28$ s, overall speedup $= 100/28 \approx 3.57$ — not 8. Even infinite speedup on that part caps at $100/20 = 5$.

**Trap:** MIPS comparisons across different ISAs are meaningless (different instruction counts for the same work); a higher clock with worse CPI can be slower — always reduce to CPU time for the same program.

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

#### Q1 (MCQ)

IEEE 754 single precision: sign 0, exponent field 129, fraction 1000…0. Value?

- **A.** 6.0
- **B.** 3.0
- **C.** 12.0
- **D.** 1.5

<details>
<summary>✅ Answer Q1</summary>

$E-127 = 2$; significand $1.1_2 = 1.5$; value $= 1.5 \times 2^2 =$ **(A) 6.0**.

</details>

#### Q2 (MSQ)

8-bit two's complement. Which additions overflow?

- **A.** 100 + 50
- **B.** −100 + −50
- **C.** 100 + −50
- **D.** −128 + −1

<details>
<summary>✅ Answer Q2</summary>

**A, B, D.** A: 150 > 127. B: −150 < −128. D: −129 wraps. C mixes signs, never overflows.

</details>

#### Q3 (NAT)

Instruction at 2000, length 4, PC-relative offset −44 (PC = next instruction). Target address?

Your answer: ______

<details>
<summary>✅ Answer Q3</summary>

$2004 - 44 =$ **1960**.

</details>

#### Q4 (NAT)

16-bit instructions, 4-bit register fields. 10 three-register instructions used; remaining prefixes expand to two-register format. How many two-register instructions are possible?

Your answer: ______

<details>
<summary>✅ Answer Q4</summary>

Opcode prefixes total 16, unused 6, each expands by $2^4 = 16$: $6 \times 16 =$ **96**.

</details>

#### Q5 (NAT)

5-stage pipeline, stage delay 2 ns, latch 0.5 ns. Cycles/time for 50 instructions, no hazards (in ns)?

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

Clock $= 2.5$ ns; cycles $= 5 + 50 - 1 = 54$; time $= 54 \times 2.5 =$ **135 ns**.

</details>

#### Q6 (MCQ)

Ideal CPI 1. Branches 20% of instructions, mispredict rate 25%, penalty 3 cycles. CPI?

- **A.** 1.05
- **B.** 1.15
- **C.** 1.60
- **D.** 2.20

<details>
<summary>✅ Answer Q6</summary>

Stall CPI $= 0.2 \times 0.25 \times 3 = 0.15$ ⇒ **(B) 1.15**.

</details>

#### Q7 (NAT)

32-bit addresses, 64 KB cache, 32 B blocks, 8-way associative. Tag bits?

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

Offset $= 5$; lines $= 64\text{KB}/32 = 2048$; sets $= 2048/8 = 256$ ⇒ index 8; tag $= 32 - 8 - 5 =$ **19**.

</details>

#### Q8 (MCQ)

L1 hit 1 cycle, local miss rate 10%; L2 hit 8 cycles, local miss rate 50%; memory 80 cycles. AMAT?

- **A.** 5.8
- **B.** 9.0
- **C.** 4.9
- **D.** 13.0

<details>
<summary>✅ Answer Q8</summary>

$1 + 0.1 \times (8 + 0.5 \times 80) = 1 + 0.1 \times 48 =$ **(A) 5.8** cycles.

</details>

#### Q9 (MCQ)

A block is evicted by a different block mapping to the same set, though other sets are empty. Miss type?

- **A.** Compulsory
- **B.** Capacity
- **C.** Conflict
- **D.** Coherence

<details>
<summary>✅ Answer Q9</summary>

**(C) Conflict** — mapping restriction, not total size.

</details>

#### Q10 (NAT)

DMA cycle stealing: device sends 2 bytes every 1 µs; each steal (one per 2-byte word) blocks the bus 50 ns. CPU slowdown %?

Your answer: ______

<details>
<summary>✅ Answer Q10</summary>

One 50 ns steal per 1000 ns ⇒ **5%**.

</details>

#### Q11 (MCQ)

60% of a program speeds up 4×. Overall speedup?

- **A.** 2.4
- **B.** 1.82
- **C.** 4.0
- **D.** 1.25

<details>
<summary>✅ Answer Q11</summary>

$1/(0.4 + 0.6/4) = 1/0.55 \approx$ **(B) 1.82**.

</details>

#### Q12 (NAT)

Control unit: 6 groups of 7 mutually exclusive signals each, vertical microinstructions, plus a 5-bit next-address field. Microinstruction width?

Your answer: ______

<details>
<summary>✅ Answer Q12</summary>

Per group $\lceil \log_2 8 \rceil = 3$ bits; $6 \times 3 + 5 =$ **23 bits**.

</details>

#### Q13 (NAT)

TLB hit rate 90%, TLB access 2 ns, memory 100 ns, single-level page table. EAT (ns)?

Your answer: ______

<details>
<summary>✅ Answer Q13</summary>

$0.9 \times 102 + 0.1 \times 202 = 91.8 + 20.2 =$ **112 ns**.

</details>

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
