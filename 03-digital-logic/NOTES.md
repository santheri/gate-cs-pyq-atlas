# 🔌 Digital Logic — Detailed Study Notes

![Priority](https://img.shields.io/badge/priority-A-orange) ![Weightage](https://img.shields.io/badge/avg%20marks-~6.7-blue) ![Sprint](https://img.shields.io/badge/sprint-Mon%2028%20Dec%20%2B%20COA-red) ![Status](https://img.shields.io/badge/GATE-CS%202027%20%2B%202028-green)

> **Sprint slot: Monday, 28 December 2026 (with COA)** · Sprint window 23 Dec 2026–3 Jan 2027 · GATE CS 2027 is a serious attempt, with 2028 as the main aim — so build notes and an error log you can reuse, not just one-day recall.

## 📖 How to use these notes (one sprint day)

1. **First pass (60–75 min):** read §§1–3 and work every example on paper. Number systems + K-maps are the two Must-master rows in the [README](README.md).
2. **Second pass (60 min):** §§4–5. Draw each circuit/table once from memory; do not just recognise it.
3. **Drill (45 min):** the 12 original questions at the end, timed, then [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to Boolean Algebra / K Map, Number Representation, Multiplexer / Decoder / Adder, Flip Flop / Digital Counter.
4. **Close the loop (15 min):** log every miss in the [error log](../error-log/README.md) as concept / silly / time / never-seen. That log is the 2028 asset.
5. **Later:** full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years); free Sunday mocks via [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [exam page](https://gate.nptel.ac.in/exam.html) — Sundays 2–5 pm IST, register by Friday 5 pm / 48 hours ahead (as verified for this atlas; re-check before relying on it). Never reproduce NPTEL questions here.

> [!TIP]
> Digital Logic is small and predictable. The marks come from *speed with exact definitions*: prime vs essential prime implicant, asymmetric 2's-complement range, IEEE-754 reserved exponents, excitation vs characteristic tables.

## 🗺️ Topic map

| Tier (from README) | Topic | § | GATE typically asks |
|---|---|---|---|
| 🔴 Must-master | Boolean algebra & minimisation (K-maps, tabular) | 2–3 | Minimal SOP/POS, prime/essential implicants, don't-cares |
| 🔴 Must-master | Number representation & arithmetic | 1 | 2's-complement range/overflow, IEEE-754 fields, conversions |
| 🟠 High-yield | Combinational: MUX, decoder, adder, comparator | 4 | Implement a function, carry-lookahead delay, gate count |
| 🟠 High-yield | Sequential: flip-flops, counters, shift registers, FSM | 5 | State tables, modulus, ripple vs synchronous timing |
| 🟡 Good-to-cover | Hazards, functional completeness, PLA/ROM | 6 | Static hazard fix, NAND/NOR universality, ROM size |

---

## 🧠 Important concepts in very simple words

> Read this first if a topic feels rusty. Each idea is in plain everyday English. The detailed sections after this give the exact definitions, formulas and worked examples.

### 🔢 Number bases and codes — same value, different writing

- A **base** is just how many digit symbols you use. Binary uses 0 and 1, octal uses 0–7, hex uses 0–9 plus A–F. The value does not change, only how you write it.
- Converting binary to octal or hex is easy grouping: bundle bits in 3s for octal, in 4s for hex, starting from the binary point and moving outward.
- **Gray code** is a special ordering where neighbours differ in only one bit, like changing one switch at a time instead of flipping many at once. That is why K-map rows run 00, 01, 11, 10 and not in normal counting order.

> [!IMPORTANT]
> **Remember this line:** Group bits outward from the binary point — 3 bits per octal digit, 4 bits per hex digit.

### ➖ Two's complement — how computers store negative numbers

- With a fixed number of bits, two's complement gives each bit pattern one meaning, including negatives. To negate a number (flip its sign), flip every bit and add 1.
- The range is lopsided: there is one extra negative number with no positive partner. In 8 bits you get −128 to +127, not −127 to +127.
- Analogy: a clock face — going one step back from 0 wraps you to the far end. That wrap is exactly how the extra negative appears.

> [!IMPORTANT]
> **Remember this line:** In n bits, two's complement range is −2^(n−1) to 2^(n−1)−1, with only one zero. Negating the most negative number overflows back to itself.

### 💥 Overflow — the answer does not fit

- Overflow means the true answer is outside the range your bits can hold, so the stored result has the wrong sign.
- It can only happen when adding two numbers of the same sign. Adding a positive and a negative can never overflow, because the result lies between them.

> [!IMPORTANT]
> **Remember this line:** Same-sign inputs, opposite-sign result means overflow. Equivalently, carry into the sign bit differs from carry out of it.

### 🌊 IEEE-754 floating point — scientific notation in binary

- A float stores a decimal-like number in three parts: a sign bit (positive or negative), an exponent (how big or small, like the power in scientific notation), and a fraction (the detailed digits).
- The leading 1 of the fraction is so predictable that it is not stored — this is the hidden bit. Special exponent patterns are reserved for zero, infinity, NaN (not a number), and tiny denormal numbers near zero.
- Because only a fixed number of fraction bits fit, most decimal fractions like 0.1 cannot be stored exactly and get rounded to the nearest float.

> [!IMPORTANT]
> **Remember this line:** Single precision is 1 sign, 8 exponent (bias 127), 23 fraction bits. Exponent field 0 means zero or denormal, 255 means infinity or NaN — check these before assuming the hidden 1.

### 🧮 Boolean algebra — logic with AND, OR and NOT

- Boolean algebra is maths where values are only 0 (false) and 1 (true). AND needs both inputs true, OR needs at least one true, NOT flips the value.
- A **literal** is a variable or its flipped form, like A or Ā. Simplifying an expression means saying the same logic with fewer literals, which means a cheaper circuit.
- **De Morgan's laws** say flipping a whole AND turns it into an OR of flipped parts, and vice versa — break the bar, change the operator.

> [!IMPORTANT]
> **Remember this line:** Absorption (A + AB = A) and consensus (AB + ĀC + BC = AB + ĀC) are the two simplifications GATE hides inside longer expressions.

### 🗺️ K-maps — simplifying by spotting neighbours

- A Karnaugh map (K-map) is a truth table drawn as a grid so that neighbouring cells differ in only one variable. Grouping neighbouring 1s lets that changing variable drop out of the expression.
- Groups must be rectangles of 1, 2, 4, 8 or 16 cells, and the grid wraps around at the edges — the four corners are actually neighbours.
- Analogy: folding a paper map so far-apart edges touch. Cells that look distant on paper can be next to each other after folding.
- **Don't-cares** are inputs that never happen, so you may treat them as 1 or 0, whichever makes your groups bigger. You never have to cover them.

> [!IMPORTANT]
> **Remember this line:** A group of 2^k cells in an n-variable map gives a term with n−k literals. Bigger group, simpler term.

### ⭐ Prime implicants and essential prime implicants

- An **implicant** is any valid group of 1s. A **prime implicant** is a group that cannot be made any bigger. An **essential prime implicant** is a prime group that is the only one covering some particular 1, so every correct minimal answer must include it.
- Analogy: prime implicants are the largest blankets you can lay over the 1s. An essential one is the only blanket that reaches a particular corner, so you have no choice but to use it.

| Term | Simple meaning |
|---|---|
| Implicant | Any valid group of 1s (plus don't-cares) |
| Prime implicant | A group that cannot grow any larger |
| Essential prime implicant | The only prime group covering some 1 — must be taken |

> [!IMPORTANT]
> **Remember this line:** Take every essential prime implicant first, then cover the remaining 1s with the fewest extra prime implicants. A cyclic map can have zero essential ones.

### ➕ Adders and carry lookahead — not waiting for the carry

- A **full adder** adds three bits (two number bits plus a carry-in) and produces a sum bit and a carry-out. Chaining them gives a ripple-carry adder, where each stage must wait for the previous carry — slow for wide numbers.
- **Carry lookahead** works out all carries in parallel using generate (this bit creates a carry) and propagate (this bit passes a carry through), like checking every link of a chain at once instead of one by one.

> [!IMPORTANT]
> **Remember this line:** Full adder sum is A ⊕ B ⊕ carry-in (odd parity). Lookahead carry is C(next) = G + P·C, with G = A·B and P = A ⊕ B.

### 🔀 Multiplexer and decoder — choosing and pointing

- A **multiplexer (MUX)** is a selector switch: select lines choose which one of many inputs goes to the single output, like a TV remote choosing one channel.
- A **decoder** does the opposite pointing job: it takes a binary number and switches on exactly one of its many outputs — the one matching that number.
- Because a decoder output is 1 for exactly one input combination, adding OR gates after a decoder can build any function of those variables with no simplification at all.

> [!IMPORTANT]
> **Remember this line:** A 2^(n−1)-to-1 MUX can build any n-variable function if the leftover variable and its complement are available as data inputs (each input is 0, 1, x or x̄).

### ⏱️ Latch vs flip-flop — remembering one bit

- Both store one bit. A **latch** is transparent while its enable is on — the output follows the input, like an open door. A **flip-flop** only copies its input at one instant, the clock edge, like a camera shutter taking one snapshot.
- **Setup time** is how long the input must be steady before that snapshot, and **hold time** is how long it must stay steady after. Breaking either can leave the stored bit uncertain.

> [!IMPORTANT]
> **Remember this line:** Latch means level-sensitive, flip-flop means edge-triggered. Clock period must be at least clock-to-Q delay + slowest logic delay + setup time.

### 🎛️ D, T, JK and SR flip-flops — four flavours of memory

- **D** simply copies its input. **T** toggles (flips) when its input is 1 and holds when 0. **JK** can hold, reset, set or toggle depending on its two inputs. **SR** is like JK but forbids both inputs being 1.
- The **characteristic equation** tells you the next stored value from the inputs. The **excitation table** answers the reverse design question: which inputs do I need for the change I want?

| Flip-flop | In simple words |
|---|---|
| D | Copy the input |
| T | Flip if T is 1, else hold |
| JK | 00 hold, 01 reset, 10 set, 11 toggle |
| SR | Like JK, but 11 is forbidden |

> [!IMPORTANT]
> **Remember this line:** Characteristic goes inputs → next state. Excitation goes wanted change → needed inputs. GATE tests both directions.

### 🔢 Counters — flip-flops counting together

- A counter is a group of flip-flops whose combined bits step through a sequence. **Mod-N** means it cycles through N states before repeating, like a clock showing 12 hours.
- In a **ripple counter** each flip-flop clocks the next, so changes ripple through with delay. In a **synchronous counter** all flip-flops share one clock and change together.
- A **ring counter** circulates one hot bit through n flip-flops giving n states. A **Johnson counter** feeds back the flipped last bit, giving 2n states.

> [!IMPORTANT]
> **Remember this line:** Cascaded counters multiply: mod-6 followed by mod-10 gives mod-60, dividing the clock frequency by 60. Always check unused states lead back into the valid cycle (self-starting).

### 🤖 FSM: Moore vs Mealy — machines with memory of where they are

- A finite state machine (FSM) is a circuit that remembers which state it is in and moves between states based on inputs, like a traffic light remembering which colour it is showing.
- In a **Moore** machine the output depends only on the current state. In a **Mealy** machine the output depends on the state and the current input, so it can react one cycle sooner and often needs fewer states.
- Two states are equivalent if they always give the same output and move to equivalent states — equivalent states can be merged to shrink the machine.

> [!IMPORTANT]
> **Remember this line:** Moore outputs sit on states, Mealy outputs sit on transitions. Minimise by grouping states with equal outputs, then splitting groups whose moves land in different groups.

---

## 1. 🔢 Number systems, codes and representation 🔴

**In simple words:** This section is how values are written in binary and related codes, how negative and fractional numbers are stored, and where overflow and rounding traps hide.

### 1.1 Bases and conversion

**In simple words:** Changing base changes only the writing, not the value. Binary groups neatly into octal and hex, and Gray code changes one bit at a time.

A positional number in base $r$ is $\sum d_i r^i$; digits left of the point have non-negative powers, right of it negative powers. Binary↔octal groups bits in 3s, binary↔hex in 4s, always **outward from the binary point**. Decimal→binary: repeated division by 2 for the integer part (remainders read bottom-up), repeated multiplication by 2 for the fraction (integer parts read top-down). A decimal fraction like $0.1$ has no finite binary expansion — the root of floating-point rounding.

**Codes:**

- *BCD* stores each decimal digit in 4 bits (1010–1111 unused — those become don't-cares in K-maps).
- *Excess-3* is BCD + 0011, self-complementing.
- *Gray code* changes one bit between successive values: Gray = binary XOR (binary >> 1); to decode, each binary bit is the XOR of all Gray bits to its left including itself. Gray ordering is exactly why K-map axes run 00, 01, 11, 10.

> [!NOTE]
> **Worked example (original).** Gray word `1011` → binary: $b_3=1$, $b_2=1\oplus0=1$, $b_1=1\oplus1=0$, $b_0=0\oplus1=1$ → `1101` = 13. Check: $13 \oplus 6 = 1101 \oplus 0110 = 1011$. ✓

### 1.2 Signed integers

**In simple words:** Two's complement is the standard way to store negatives. Its range has one extra negative, and overflow only happens when adding same-sign numbers.

| Scheme ($n$ bits) | Range | Zero(s) | Negation |
|---|---|---|---|
| Sign-magnitude | $-(2^{n-1}-1)$ to $+(2^{n-1}-1)$ | two (+0, −0) | flip sign bit |
| 1's complement | $-(2^{n-1}-1)$ to $+(2^{n-1}-1)$ | two | flip all bits |
| **2's complement** | $\mathbf{-2^{n-1}}$ **to** $\mathbf{2^{n-1}-1}$ | one | flip all bits, add 1 |
| Excess-$K$ (biased) | depends on $K$ | one | add/subtract bias |

> [!IMPORTANT]
> **2's-complement range is asymmetric:** $-2^{n-1} \le x \le 2^{n-1}-1$. In 8 bits: −128 to +127. Negating −128 overflows back to −128. Sign extension replicates the MSB; zero extension does not — confusing them is a classic NAT trap.

**Overflow** in 2's-complement addition happens iff the two operands have the same sign and the result's sign differs; equivalently, carry into the sign bit ≠ carry out of it. Adding opposite signs can never overflow. Unsigned overflow is just carry-out = 1.

> [!NOTE]
> **Worked example (original).** 4-bit: `0111 + 0001 = 1000`. As unsigned, 7+1=8 fine. As 2's complement, +7 + +1 = −8 → **overflow** (same-sign inputs, flipped sign). But `1000 + 1111 = 0111` (−8 + −1 = +7) also overflows, while `0111 + 1111 = 0110` (+7 + −1 = +6) does not.

**Fixed point:** an $n$-bit word with $f$ fraction bits represents multiples of $2^{-f}$; shifting right by 1 (arithmetic shift) divides by 2 rounding toward $-\infty$ for negatives — not truncation toward zero.

### 1.3 IEEE-754 floating point

**In simple words:** A float is binary scientific notation — sign, exponent and fraction — with reserved patterns for zero, infinity and NaN, and rounding for values that do not fit exactly.

Single precision (32 bits): 1 sign, 8 exponent (bias 127), 23 fraction. Double: 1 / 11 (bias 1023) / 52. For a **normal** number the significand is $1.f$ — the leading 1 is implicit ("hidden bit"):

$$(-1)^S \times 1.f \times 2^{E-127}, \qquad 1 \le E \le 254$$

| Exponent field $E$ | Fraction $f$ | Meaning |
|---|---|---|
| 0 | 0 | $\pm 0$ (signed zero) |
| 0 | ≠ 0 | Denormal/subnormal: $(-1)^S \times 0.f \times 2^{-126}$ |
| 1–254 | any | Normal |
| 255 | 0 | $\pm\infty$ |
| 255 | ≠ 0 | NaN |

Note the denormal exponent is fixed at $-126$, **not** $-127$, and the implicit bit becomes 0. Smallest positive normal $=2^{-126}$; smallest positive denormal $=2^{-149}$; largest finite $\approx 3.40\times10^{38}$. Background: [Arm learning path on IEEE-754](https://learn.arm.com/learning-paths/servers-and-cloud-computing/multi-accuracy-libamath/floating-point-rep/) and [IIT Delhi floating-point slides](https://www.cse.iitd.ac.in/~rijurekha/col216/chapter3_3.pdf).

> [!NOTE]
> **Worked example (original).** Encode $6.75$: $6.75 = 110.11_2 = 1.1011_2 \times 2^{2}$. Sign 0, $E = 2+127 = 129 = 10000001_2$, fraction `1011` followed by zeros → `0 10000001 1011000…0` = `0x40D80000`. Decode check: $1.1011_2 = 1.6875$, $\times 4 = 6.75$. ✓
> Encode $-13.625$: $1101.101_2 = 1.101101_2 \times 2^3$, sign 1, $E=130$ → `0xC15A0000`.

**Traps:**

- Comparing floats as unsigned integers works only within the same sign.
- $0.1+0.2 \ne 0.3$ exactly.
- Adding a tiny number to a huge one can return the huge one unchanged (absorption) once the gap exceeds $2^{-23}$ relative.
- NaN ≠ NaN.

**PYQ pattern:** "how many distinct values / what is the smallest positive / decode this hex pattern / which statement about denormals is true."

**Quick-check:** What is the bias and reserved exponents in double precision?

*(1023; all-0 and all-1 fields.)*

---

## 2. 🧮 Boolean algebra 🔴

**In simple words:** Boolean algebra is the maths of 0 and 1 with AND, OR and NOT. Simplifying an expression means saying the same logic with fewer parts, which means a cheaper circuit.

**Definitions.** A *literal* is a variable or its complement. A *minterm* of $n$ variables is a product containing every variable once (true for exactly one row); a *maxterm* is the dual sum (false for exactly one row). Canonical SOP = OR of minterms where $F=1$, written $\sum m(\ldots)$; canonical POS = AND of maxterms where $F=0$, $\prod M(\ldots)$. Minterm $m_i$ and maxterm $M_i$ are complements, and the index sets partition $\{0,\dots,2^n-1\}$.

**Laws you must fire instantly:** identity, null, idempotent, complement, involution, commutativity, associativity, distributivity (both forms — $A+BC=(A+B)(A+C)$ is the one people forget), absorption $A+AB=A$, $A(A+B)=A$, and the consensus theorem:

> [!IMPORTANT]
> **Consensus:** $AB + \bar A C + BC = AB + \bar A C$. The term $BC$ is logically redundant — but §6 shows it is exactly the term that removes a static hazard. "Minimal" and "hazard-free" are different objectives.
>
> **De Morgan:** $\overline{A+B}=\bar A\,\bar B$, $\overline{AB}=\bar A+\bar B$ — break the bar, change the operator. Duality: swap AND↔OR and 0↔1 in any theorem to get another theorem.

**XOR/XNOR:** $A\oplus B = A\bar B+\bar A B$ (odd parity); $A\odot B = AB+\bar A\bar B$ (equality). XOR is associative; $A\oplus A=0$, $A\oplus\bar A=1$, $A\oplus B\oplus C$ is 1 iff an odd number of inputs are 1 — parity circuits and full-adder sums in one line.

> [!NOTE]
> **Worked example (original).** Simplify $F = AB + \bar A B + AB\bar C$. First two terms: $B(A+\bar A)=B$. Then $B + AB\bar C = B$ by absorption. So $F=B$ — a 3-term expression hiding a wire. GATE loves asking for the *minimum number of gates/literals*, so always simplify before counting.

**PYQ pattern:** algebraic simplification to a surprising constant/single literal; counting literals; dual/complement of an expression (complement = dual with literals complemented).

**Trap:** $\overline{A\oplus B} = A\odot B$, but complementing only one input of XOR also flips the output: $\bar A\oplus B = \overline{A\oplus B}$.

---

## 3. 🗺️ K-maps and minimisation 🔴

**In simple words:** A K-map draws the truth table as a wrapping grid so neighbouring 1s can be grouped, and each grouping removes a variable from the expression. Prime and essential prime implicants decide which groups you must take.

A Karnaugh map is the truth table folded so that **adjacent cells differ in one variable** (Gray order 00, 01, 11, 10). The map wraps: left↔right edges and top↔bottom edges are adjacent, and the four corners form one group of 4. Diagonal cells are *not* adjacent.

**Grouping rules (SOP):** rectangles of $1,2,4,8,16$ cells containing only 1s and don't-cares; a group of $2^k$ cells in an $n$-variable map gives a product of $n-k$ literals (the variables constant over the group). Bigger group = fewer literals. Overlap is allowed and usually necessary.

**Definitions (the marks live here):**

- **Implicant:** any valid group (product term implying $F$).
- **Prime implicant (PI):** an implicant that cannot be enlarged.
- **Essential PI (EPI):** a PI covering some 1 that *no other PI* covers — it must appear in every minimal cover.
- **Don't-care ($d$):** input that never occurs or whose output is free; use it only if it enlarges a group, never required to cover it, and a PI must contain at least one real 1.

See [GeeksforGeeks on implicant types](https://www.geeksforgeeks.org/engineering-mathematics/various-implicants-in-k-map/) for the vocabulary, then practise counts yourself.

**Procedure:**

1. Mark 1s and don't-cares.
2. Find all PIs.
3. Take every EPI.
4. Cover remaining 1s with fewest/largest extra PIs.
5. Read terms off.

For **POS**, group the 0s instead and read each group as a sum (variable = 0 → uncomplemented in the sum term — the complement of the SOP reading rule), or minimise $\bar F$ as SOP and complement.

> [!NOTE]
> **Worked example A (original) — wrap-around.** $F(A,B,C,D)=\sum m(0,2,5,7,8,10,13,15)$. The four corners $0,2,8,10$ share $B=0,D=0$ → $\bar B\bar D$. The centre block $5,7,13,15$ shares $B=1,D=1$ → $BD$. So $F=\bar B\bar D+BD = \overline{B\oplus D}$ (XNOR). Both groups are PIs and both essential; there are no others.
>
> **Worked example B (original) — cyclic map, no EPIs.** $F(A,B,C)=\sum m(0,1,2,5,6,7)$. Six PIs, each a pair: $\bar A\bar B,\ \bar A\bar C,\ BC,\ AC,\ \bar B C,\ B\bar C$. Every minterm is covered exactly twice, so **zero EPIs** and two minimal covers of 3 terms each. One cover, built systematically: pick $\bar A\bar C(0,2)$ and $BC(6,7)$; minterms 1 and 5 remain, covered by $\bar B C(1,5)$. Minimal SOP: $\bar A\bar C+BC+\bar B C$. The lesson: on cyclic maps, *count* questions (how many PIs/EPIs/minimal covers) are the question.

**Tabular (Quine–McCluskey) method:** list minterms (+ don't-cares) in binary grouped by number of 1s; repeatedly merge terms from adjacent groups differing in one bit (dash that position); unmerged terms are PIs; then a PI chart (rows PIs, columns real minterms) selects EPIs first, then a minimum cover. Same answer as K-map, but mechanical — GATE asks about its steps/complexity rather than full 5-variable runs. Course framing: [NPTEL Digital Systems Design syllabus](https://archive.nptel.ac.in/content/syllabus_pdf/117105080.pdf).

**Traps:**

- Grouping 6 cells (not a power of 2).
- Forgetting corner wrap.
- Calling every group in *your* cover "essential".
- Using a don't-care as a minterm that must be covered.
- POS reading-rule sign flip.

**Quick-check:**

- In a 4-variable map, a group of 8 gives how many literals? *(One.)*
- A function with all 16 minterms minimises to? *(1, zero literals.)*

---

## 4. 🧱 Combinational circuits 🟠

**In simple words:** Combinational circuits have no memory — the output depends only on the inputs right now. Adders, multiplexers and decoders are the building blocks GATE asks you to combine and time.

Output depends only on present inputs — no memory, no clock. Every block below is a truth table worth memorising as behaviour, not gates. Overview: [GeeksforGeeks combinational circuits](https://www.geeksforgeeks.org/digital-logic/what-is-combinational-circuit/).

### 4.1 Adders and carry lookahead

**In simple words:** A full adder adds bits with a carry. Ripple adders wait for carries stage by stage; carry lookahead computes them all in parallel to save time.

Half adder: $S=A\oplus B$, $C=AB$. Full adder: $S=A\oplus B\oplus C_{in}$ (parity), $C_{out}=AB+BC_{in}+AC_{in}$ (majority) $=AB+C_{in}(A\oplus B)$. A full adder = two half adders + OR. An adder–subtractor XORs each $B_i$ with control $M$ and sets $C_0=M$: $M=0$ adds, $M=1$ computes $A+\bar B+1=A-B$.

**Ripple-carry adder:** $n$ full adders chained; worst-case delay grows linearly with $n$ because the MSB waits for the carry to ripple. **Carry-lookahead (CLA)** computes carries in parallel from per-bit generate/propagate:

> [!IMPORTANT]
> $$G_i=A_iB_i, \qquad P_i=A_i\oplus B_i, \qquad C_{i+1}=G_i+P_iC_i$$
> Unrolled: $C_{i+1}=G_i+P_iG_{i-1}+P_iP_{i-1}G_{i-2}+\cdots+P_i\cdots P_0C_0$ — a two-level AND–OR in $G,P,C_0$, so all carries settle after ~2 gate levels (fan-in limits force blocking in practice, typically 4 bits/block).

> [!NOTE]
> **Worked example (original).** $A=1011$, $B=0110$, $C_0=0$. $G = A\cdot B = 0010$, $P=A\oplus B=1101$. $C_1=G_0+P_0C_0=0$; $C_2=G_1+P_1C_1=1$; $C_3=G_2+P_2C_2=0+1\cdot1=1$; $C_4=G_3+P_3C_3=0+1=1$. Sum bits $S_i=P_i\oplus C_i$: $S=1101\oplus0110$… compute per bit: $S_0=1$, $S_1=0\oplus0=0$, $S_2=1\oplus1=0$, $S_3=1\oplus1=0$ → `10001` = 17 = 11+6. ✓

**Timing pattern:** GATE gives gate delays and asks worst-case settling time. Method: longest path (critical path) from any input to the output in question — for ripple, carry path through all stages then final sum XOR; for CLA, $G/P$ level + carry level + sum level. State your delay model assumptions if the question is ambiguous; in MCQs, match the option to the model (e.g. XOR = 2 levels or 1 gate?).

### 4.2 Multiplexers, decoders, encoders

**In simple words:** A multiplexer selects one input to pass through; a decoder switches on exactly one output. Both can build arbitrary logic functions, which is why GATE loves them.

A $2^k$-to-1 **MUX** outputs the data input indexed by $k$ select lines: $Y=\sum_i m_i(S)\,I_i$. Two implementation facts earn marks:

- $2^n$-to-1 MUX implements any $n$-variable function (variables → selects, truth-table column → data).
- $2^{n-1}$-to-1 MUX implements any $n$-variable function if the leftover variable $x$ and $\bar x$ are available: each data input is one of $0,1,x,\bar x$ (residue/cofactor method).

An $n$-to-$2^n$ **decoder** activates exactly one output — it is a minterm generator. Decoder + OR gates implements any set of functions of those variables with *no minimisation* (use NANDs instead if outputs are active-low). An **encoder** is the inverse ($2^n$-to-$n$); a priority encoder resolves multiple active inputs by highest priority. A demultiplexer is a decoder whose enable is the data input.

> [!NOTE]
> **Worked example (original).** Implement $F(A,B,C)=\sum m(1,2,4,7)$ with a 4-to-1 MUX, selects $A,B$. Residues in $C$: $AB=00$: $F=\bar C$? Rows 0,1 give 0,1 → $C$. $AB=01$: rows 2,3 give 1,0 → $\bar C$. $AB=10$: rows 4,5 give 1,0 → $\bar C$. $AB=11$: rows 6,7 give 0,1 → $C$. So $I_0=C, I_1=\bar C, I_2=\bar C, I_3=C$ — indeed $F=A\oplus B\oplus C$ (odd parity). Always sanity-check against a known function.

**Counting pattern:** building a $2^k$-to-1 MUX from 2-to-1 MUXes needs $2^k-1$ of them (tree), depth $k$. Similar trees for wide AND/OR/XOR: $n-1$ two-input gates, depth $\lceil\log_2 n\rceil$ if balanced vs $n-1$ if chained — GATE asks both count *and* delay.

### 4.3 Comparator and parity

**In simple words:** Comparators check equality or which number is bigger, starting from the most significant bit. Parity uses XOR to count whether the number of 1s is odd or even.

1-bit equality is XNOR; $n$-bit equality ANDs all bit XNORs. Magnitude scans from MSB: $A>B$ iff at the most significant differing bit, $A$ has 1 and $B$ has 0. Counting fact: ordered pairs of $n$-bit unsigned numbers with $A>B$ number $(4^n-2^n)/2$ (all pairs minus equal pairs, halved by symmetry). Parity generator/checker = XOR tree; even parity makes total 1s even.

**Traps:**

- MUX select order (which variable is MSB of the index).
- Decoder enable polarity.
- Assuming minimisation is needed with a decoder.
- CLA $P_i$ defined as $A_i+B_i$ in some texts (both work for carry, but $S_i=P_i\oplus C_i$ needs the XOR form).

**Quick-check:** How many 2-to-1 MUXes for a 16-to-1?

*(15.)*

---

## 5. ⏱️ Sequential circuits: latches, flip-flops, counters, FSM 🟠

**In simple words:** Sequential circuits remember the past. Flip-flops store one bit each, counters step through sequences, and state machines move between named states based on inputs.

### 5.1 Latch vs flip-flop

**In simple words:** A latch follows its input while enabled; a flip-flop copies its input only at the clock edge. Setup and hold times say how steady the input must be around that edge.

A **latch** is level-sensitive (transparent while enable is active); a **flip-flop** is edge-triggered (samples at one clock edge). SR latch (NOR form): $S=R=0$ hold, $S=1$ set, $R=1$ reset, $S=R=1$ invalid. D latch copies $D$ while enabled. **Setup time** $t_{su}$: input stable before the edge; **hold time** $t_h$: stable after; violating them risks metastability. Clock period between registers must satisfy:

> [!IMPORTANT]
> $$T_{clk} \ge t_{cq} + t_{logic,max} + t_{su}$$
> (clock-to-Q delay + slowest combinational path + setup). Hold checks are about the *fastest* path: $t_{cq,min}+t_{logic,min} \ge t_h$.

### 5.2 The four flip-flops

**In simple words:** D copies, T toggles, JK does everything, SR forbids one input combo. Characteristic equations predict the next state; excitation tables work backwards for design.

| FF | Characteristic equation $Q^+$ | Behaviour |
|---|---|---|
| D | $Q^+=D$ | copy |
| T | $Q^+=T\oplus Q$ | hold if $T=0$, toggle if $T=1$ |
| JK | $Q^+=J\bar Q+\bar K Q$ | 00 hold, 01 reset, 10 set, 11 toggle |
| SR | $Q^+=S+\bar R Q$, $SR=0$ | like JK but 11 forbidden |

**Excitation table** (design direction — inputs needed for a wanted transition; $X$ = don't-care):

| $Q\to Q^+$ | D | T | J K | S R |
|---|---|---|---|---|
| 0→0 | 0 | 0 | 0 X | 0 X |
| 0→1 | 1 | 1 | 1 X | 1 0 |
| 1→0 | 0 | 1 | X 1 | 0 1 |
| 1→1 | 1 | 0 | X 0 | X 0 |

Conversions:

- Build D from JK with $J=D, K=\bar D$.
- T from JK with $J=K=T$.
- T from D with $D=T\oplus Q$.
- JK from D with $D=J\bar Q+\bar K Q$.

Race-around (level-triggered JK with $J=K=1$ toggling repeatedly during one clock pulse) is cured by edge triggering / master–slave. Reference tables: [flip-flop excitation summary](https://www.giaicuuthegioi.com/visualization/FlipFlopsCounterDesign.html).

### 5.3 Counters and shift registers

**In simple words:** Counters cycle through a fixed number of states. Ripple counters change stage by stage with delay; synchronous counters change all at once. Ring and Johnson counters trade flip-flops for simple patterns.

- **Ripple (asynchronous):** each FF clocked by the previous output; $n$ stages → mod-$2^n$, divide frequency by $2^n$; worst-case settling $n\cdot t_{cq}$, transient wrong states appear.
- **Synchronous binary:** common clock; with T FFs, $T_0=1$, $T_i=Q_0Q_1\cdots Q_{i-1}$ (bit $i$ toggles when all lower bits are 1; for down-count, when all lower bits are 0).
- **Mod-$N$:** needs $\lceil\log_2 N\rceil$ FFs; unused states are don't-cares in design, but check **self-starting** — from an unused state the counter must eventually enter the valid cycle (GATE asks this).
- **Ring counter:** $n$ FFs, $n$ states, one hot bit circulating.
- **Johnson (twisted ring):** feed back $\bar Q_{last}$, $2n$ states.
- Cascaded counters multiply moduli: mod-$N_1$ then mod-$N_2$ → mod-$N_1N_2$, output frequency $f/(N_1N_2)$.

> [!NOTE]
> **Worked example (original).** Design a synchronous mod-5 up-counter (000→001→010→011→100→000) with D FFs $Q_2Q_1Q_0$. Next-state (= D inputs): $D_2$ is 1 only for present 011 → $D_2=\bar Q_2Q_1Q_0$ (plus don't-cares 101,110,111 can enlarge: $D_2=Q_1Q_0+Q_2\bar Q_1\bar Q_0$? Check present 100 → next 000, so $D_2$ must be 0 at 100; the term $Q_2\bar Q_1\bar Q_0$ would wrongly set it — so keep $D_2$ minimal as $\bar Q_2 Q_1 Q_0$ or use don't-care 111: $D_2=Q_1Q_0$ covers 011 and 111(dc) and is 0 at 100 ✓). $D_1$: 1 for present 001,010 → $D_1=\bar Q_2(Q_1\oplus Q_0)$ using dc to simplify. $D_0$: 1 for present 000,010 → $D_0=\bar Q_2\bar Q_0$. Verify 100→ $D=000$ ✓. Moral: always verify the wrap state and one unused state.

### 5.4 FSMs: Moore, Mealy, minimisation

**In simple words:** A state machine remembers where it is and moves on inputs. Moore outputs depend only on state; Mealy outputs also use the current input, so they react sooner.

**Moore:** output depends on state only. **Mealy:** output depends on state + input (can react one cycle earlier, often fewer states). Analysis: from input equations + characteristic equation, build the state table, then the diagram. Design: state diagram → minimise states → assign codes → excitation/K-maps per FF input. **State minimisation:** two states are equivalent if for every input they give the same output and go to equivalent states; use partition refinement (implication table): start grouped by output, repeatedly split groups whose transitions land in different groups, until stable.

> [!NOTE]
> **Worked example (original).** Moore machine, input $x$: states A(out 0), B(out 1), C(out 1), D(out 0). Transitions on $x=0/1$: A→A/B, B→C/A, C→C/A, D→A/B. Initial partition by output: {A,D}, {B,C}. Check A vs D: on 0 both →A; on 1 both →B. Equivalent ✓. B vs C: on 0 both →C; on 1 both →A ✓. So 2 states suffice — this is just "output = previous input was 1, roughly a 1-bit memory." GATE pattern: given table, count states after minimisation, or ask if two named states are equivalent.

**Traps:**

- Excitation vs characteristic direction.
- Counting states of ring/Johnson as $2^n$.
- Ripple counter "modulus" vs number of FFs.
- Mealy output labelled on transitions, Moore on states.
- Unused-state behaviour.

**Quick-check:**

- A 4-bit Johnson counter has how many states? *(8.)*
- Frequency after mod-6 then mod-10 from 60 MHz? *(1 MHz.)*

---

## 6. ⚡ Hazards, completeness, PLA/ROM 🟡

**In simple words:** A hazard is a brief wrong output caused by signals arriving at different times, even though the logic is correct. This section also covers which gate sets can build everything, and how ROM/PLA/PAL store logic.

A **hazard** is a momentary wrong output during a single-input change, caused by unequal path delays — the steady-state function is correct, the timing is not. **Static-1:** output should stay 1 but dips to 0 (typical in two-level SOP/AND–OR). **Static-0:** should stay 0, spikes to 1 (POS/OR–AND). **Dynamic:** multiple transitions instead of one (multi-level circuits).

> [!IMPORTANT]
> In a two-level SOP, a static-1 hazard exists iff two adjacent 1-cells are covered by different product terms with **no common term covering both**. Fix: add the **consensus term** of the two terms. Hazard-free SOP ⟺ every pair of adjacent 1s lies in some common product term. Dual statement for POS/static-0.

> [!NOTE]
> **Worked example (original).** $F=AB+\bar A C$ with $B=C=1$, $A:1\to0$. Initially $AB=1$; finally $\bar AC=1$; but if $AB$ falls before $\bar A$ rises, $F$ dips to 0. Add consensus $BC$: $F=AB+\bar AC+BC$ — $BC=1$ throughout, no dip, same function. Background: [hazards in K-map minimisation](https://vintechnologies.co.in/gate/digital-circuits/ch04.html).

**Functional completeness:** a gate set is complete if it can build NOT, AND, OR (equivalently any function).

- NAND alone ✓
- NOR alone ✓
- {AND, NOT} ✓
- {OR, NOT} ✓
- {XOR, AND} ✓ (with constant 1 available for NOT: $\bar A=A\oplus1$ — check whether constants are allowed in the question!)
- {AND, OR} ✗ (monotone, no complement)
- {XOR, NOT} ✗ (only affine functions)

Two-level realisations: SOP → NAND–NAND, POS → NOR–NOR, gate count = terms + 1 (plus inverters if complemented literals aren't free — read the question).

**ROM vs PLA vs PAL:**

- ROM fixes the AND plane (full decoder): $n$ inputs, $m$ outputs → $2^n \times m$ bits, implements any $m$ functions of $n$ variables.
- PLA programmes both planes (shared product terms across outputs count once).
- PAL programmes only the AND plane.

> [!NOTE]
> **Worked example (original).** ROM multiplying two 4-bit unsigned numbers: 8 input bits → 256 words; product up to $15\times15=225$ needs 8 bits → $256\times8=2048$ bits minimum. Don't-cares don't shrink a ROM — every address exists.

**Traps:** hazard questions assume *single* input change; minimal SOP is usually *not* hazard-free; NAND gate-count questions hinge on whether complemented inputs/inverters are free and whether multi-input gates are allowed.

---

## 📋 Cheat sheet

| Item | Formula / fact |
|---|---|
| 2's-complement range | $-2^{n-1}$ to $2^{n-1}-1$; negate = invert + 1 |
| Overflow (signed add) | same-sign inputs, opposite-sign result; carry-in ≠ carry-out at sign bit |
| IEEE-754 single | 1/8/23, bias 127, $E=0$ zero/denormal ($0.f\times2^{-126}$), $E=255$ ∞/NaN |
| K-map group $2^k$ cells | $n-k$ literals; wrap-around counts; corners = one group |
| PI / EPI | maximal group / only PI covering some 1 |
| Consensus | $AB+\bar AC+BC=AB+\bar AC$; $BC$ removes static-1 hazard |
| Full adder | $S=A\oplus B\oplus C_{in}$, $C_{out}=AB+C_{in}(A\oplus B)$ |
| CLA | $G_i=A_iB_i$, $P_i=A_i\oplus B_i$, $C_{i+1}=G_i+P_iC_i$ |
| MUX implementation | $2^{n-1}$-to-1 MUX + $x,\bar x$ ⇒ any $n$-variable function |
| Decoder | minterm generator; + OR gates, no minimisation |
| FF equations | D: $Q^+=D$ · T: $T\oplus Q$ · JK: $J\bar Q+\bar KQ$ · SR: $S+\bar RQ$ |
| Counters | ripple/sync binary mod-$2^n$; ring $n$; Johnson $2n$; cascade multiplies |
| Clock period | $T\ge t_{cq}+t_{logic}+t_{su}$ |
| ROM size | $2^n \times m$ bits for $n$ inputs, $m$ outputs |
| Complete sets | {NAND}, {NOR}, {AND,NOT}, {OR,NOT}; not {AND,OR}, {XOR,NOT} |

---

## ✍️ Original practice questions

*All 12 questions below are **original**, written for this atlas in GATE style (MCQ/MSQ/NAT). They are not PYQs and not from NPTEL. Attempt timed (~25 min), then open each answer.*

#### Q1 (NAT)

What is the most negative value representable in 6-bit 2's complement?

Your answer: ______

<details>
<summary>✅ Answer Q1</summary>

**−32** ($-2^{5}$).

</details>

#### Q2 (MSQ)

Which statements about 8-bit 2's-complement addition are true?

- **A.** Adding two negative numbers can overflow.
- **B.** Adding a positive and a negative number can overflow.
- **C.** Overflow occurs iff carry into the sign bit differs from carry out.
- **D.** $-128$ has no positive counterpart in range.

<details>
<summary>✅ Answer Q2</summary>

**A, C, D**. Opposite signs never overflow.

</details>

#### Q3 (MCQ)

The IEEE-754 single-precision pattern `0x40D80000` represents:

- **A.** 6.75
- **B.** 13.5
- **C.** 3.375
- **D.** 6.25

<details>
<summary>✅ Answer Q3</summary>

**(A) 6.75**. Sign 0, $E=129\Rightarrow2^2$, $1.1011_2=1.6875$, product 6.75.

</details>

#### Q4 (MCQ)

$F(A,B,C,D)=\sum m(0,2,5,7,8,10,13,15)$ minimises to:

- **A.** $B\oplus D$
- **B.** $\overline{B\oplus D}$
- **C.** $\bar B D+B\bar D$
- **D.** $BD+\bar B\bar D$ is not minimal

<details>
<summary>✅ Answer Q4</summary>

**(B)**. Corners give $\bar B\bar D$, centre gives $BD$; sum is XNOR. Option D is false because that *is* the minimal form.

</details>

#### Q5 (NAT)

For $F(A,B,C)=\sum m(0,1,2,5,6,7)$, how many prime implicants are there, and how many of them are essential? Give both numbers.

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**6 PIs, 0 EPIs** (cyclic map; each minterm covered twice).

</details>

#### Q6 (MCQ)

A 4-to-1 MUX with selects $A,B$ has data inputs $I_0=C, I_1=\bar C, I_2=\bar C, I_3=C$. The output is:

- **A.** $A\oplus B\oplus C$
- **B.** majority(A,B,C)
- **C.** $AB+BC+CA$
- **D.** $\overline{A\oplus B\oplus C}$

<details>
<summary>✅ Answer Q6</summary>

**(A)**, odd parity.

</details>

#### Q7 (NAT)

How many 2-to-1 multiplexers are needed to build a 32-to-1 multiplexer (no other gates)?

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

**31** ($2^5-1$).

</details>

#### Q8 (MCQ)

In a carry-lookahead adder, $P_i$ is defined as $A_i\oplus B_i$ rather than $A_i+B_i$ mainly because:

- **A.** it makes $C_{i+1}$ two-level
- **B.** the sum bit is $S_i=P_i\oplus C_i$
- **C.** it reduces fan-in
- **D.** $G_i$ becomes redundant

<details>
<summary>✅ Answer Q8</summary>

**(B)**. Carry works with either definition; the XOR form doubles as the sum's first XOR.

</details>

#### Q9 (MSQ)

Which are correct excitation requirements?

- **A.** JK, $0\to1$: $J=1,K=X$
- **B.** JK, $1\to1$: $J=X,K=0$
- **C.** T, $1\to0$: $T=0$
- **D.** SR, $0\to0$: $S=0,R=X$

<details>
<summary>✅ Answer Q9</summary>

**A, B, D**. T must be 1 to toggle $1\to0$.

</details>

#### Q10 (NAT)

A counter is made by cascading a mod-6 counter followed by a mod-10 counter, input clock 12 MHz. Output frequency in kHz?

Your answer: ______

<details>
<summary>✅ Answer Q10</summary>

**200 kHz** ($12\text{ MHz}/60$).

</details>

#### Q11 (MCQ)

$F=AB+\bar AC$ is implemented as two-level AND–OR. With $B=C=1$ and $A$ changing, a static hazard can occur. Adding which term removes it without changing $F$?

- **A.** $A$
- **B.** $BC$
- **C.** $\bar B\bar C$
- **D.** $ABC$

<details>
<summary>✅ Answer Q11</summary>

**(B)**, consensus term $BC$.

</details>

#### Q12 (NAT)

A ROM implements a combinational circuit with 5 inputs and 4 outputs. Minimum ROM size in bits?

Your answer: ______

<details>
<summary>✅ Answer Q12</summary>

**128 bits** ($2^5\times4$).

</details>

---

## ✅ Revision checklist

- [ ] Convert between binary/octal/hex/Gray/BCD without hesitation; state 2's-complement range for any $n$
- [ ] Encode/decode an IEEE-754 pattern, including denormal and special cases
- [ ] 15 timed K-map minimisations (SOP + POS, with don't-cares); count PIs/EPIs aloud
- [ ] Implement a function with a $2^{n-1}$-to-1 MUX and with a decoder + ORs
- [ ] Write CLA $G/P/C$ equations and a ripple-vs-CLA delay argument from memory
- [ ] Excitation table from memory; design one mod-$N$ counter and check unused states
- [ ] Minimise a 4-state FSM by partition refinement
- [ ] Spot a static hazard and name the consensus fix; size a ROM
- [ ] Topic PYQs done on [GATE Overflow](https://gateoverflow.in/topic-exams); misses error-logged

## 🔗 Sources & further reading

Original synthesis for this atlas; sources consulted for definitions/framing (not copied):

- [NPTEL Digital Systems Design syllabus (PDF)](https://archive.nptel.ac.in/content/syllabus_pdf/117105080.pdf)
- [GeeksforGeeks — Various implicants in K-map](https://www.geeksforgeeks.org/engineering-mathematics/various-implicants-in-k-map/)
- [GeeksforGeeks — Combinational circuits](https://www.geeksforgeeks.org/digital-logic/what-is-combinational-circuit/)
- [Arm — Floating-point representation (IEEE-754)](https://learn.arm.com/learning-paths/servers-and-cloud-computing/multi-accuracy-libamath/floating-point-rep/)
- [IIT Delhi — Floating point slides (PDF)](https://www.cse.iitd.ac.in/~rijurekha/col216/chapter3_3.pdf)
- [Flip-flop & counter design visualisation](https://www.giaicuuthegioi.com/visualization/FlipFlopsCounterDesign.html)
- [Karnaugh maps & Boolean minimisation (hazards)](https://vintechnologies.co.in/gate/digital-circuits/ch04.html)
- PYQs: [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years)
- Mocks: [NPTEL GATE portal](https://gate.nptel.ac.in/) · [exam page](https://gate.nptel.ac.in/exam.html) (Sunday 2–5 pm IST; register by Friday 5 pm / 48 h ahead — re-verify)

---
[← Subject README](README.md) · [← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
