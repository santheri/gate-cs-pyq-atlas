# 🧮 Theory of Computation — Detailed Study Notes

`Priority: A` · `Weightage: ~7.4 avg (range 5–11, approx.)` · `Sprint slot: Wed 30 Dec 2026 (with Compiler Design)` · `Mode: MSQ-heavy — closure + counterexamples`

> [!NOTE]
> **How to use these notes (sprint day, 30 Dec):** (1) Skim the topic map and hierarchy table (10 min). (2) Work every **worked example** with pen before reading its solution. (3) Memorise the closure table and decidability grid — they convert directly into MSQ marks. (4) Attempt the 12 original questions timed, then log every miss in the [error log](../error-log/README.md) as C/S/T/N. (5) Finish with topic-wise PYQs on [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to Theory of Computation, and full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years). Official mock portal: [NPTEL GATE](https://gate.nptel.ac.in/) · [NPTEL GATE exam page](https://gate.nptel.ac.in/exam.html).
>
> These notes are an original synthesis for Santheri's GATE CS 2027 attempt (serious) building toward 2028. Weightages are approximate analyst estimates, not official — GATE does not publish subject-wise marks.

## 🗺️ Topic map

| # | Topic | Tier (from README) | Core skill GATE tests | Sprint focus |
|---|---|---|---|---|
| 1 | Regular expressions & finite automata (DFA/NFA) | 🔴 Must-master | Construction, minimisation, subset construction, state counts | Build + minimise fast, by hand |
| 2 | Regular & context-free languages: closure, pumping lemma | 🔴 Must-master | Classify a language; closure MSQs; proof direction | Closure table cold |
| 3 | Context-free grammars & pushdown automata | 🔴 Must-master | Ambiguity, DPDA vs NPDA, grammar → language | Recognise standard CFLs |
| 4 | Turing machines, decidability, recursive vs RE | 🟠 High-yield | Classify problems; Rice; reduction direction | Decidability grid cold |
| 5 | Countability, P/NP basics | 🟡 Good-to-cover | Countable vs uncountable; hierarchy statements | One-pass facts |

**The one-sentence mental model:** each machine class is defined by *what it can remember* — finite states only (regular), one stack (CFL), an unbounded tape (RE). Almost every classification question is that sentence applied carefully: *can this be remembered with finite memory? with one stack? at all?*

---

## 1. 🔴 Regular languages: DFA, NFA, regex

### Definitions

A **DFA** is a 5-tuple $M = (Q, \Sigma, \delta, q_0, F)$: finite states $Q$, alphabet $\Sigma$, a **total deterministic** transition function $\delta : Q \times \Sigma \to Q$, start state $q_0$, accept states $F \subseteq Q$. It accepts $w$ if following $\delta$ from $q_0$ over $w$ ends in $F$. A language is **regular** if some DFA accepts it.

An **NFA** allows $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to 2^Q$ — many, zero, or $\varepsilon$-moves. It accepts if *at least one* path accepts. A **regular expression** is built from $\emptyset, \varepsilon$, single symbols, union ($+$ or $\mid$), concatenation, and Kleene star ($^*$).

> [!IMPORTANT]
> **Kleene's theorem:** DFA $\equiv$ NFA $\equiv$ $\varepsilon$-NFA $\equiv$ regular expression $\equiv$ regular grammar (right-linear). All describe exactly the regular languages. Nondeterminism adds **no power** for finite automata — it only adds convenience (and possibly exponential succinctness: an $n$-state NFA may need up to $2^n$ DFA states).

### Subset construction (NFA → DFA)

Each DFA state is the set of NFA states reachable after reading the input, closed under $\varepsilon$-moves ($\varepsilon$-closure). Start state $= \varepsilon\text{-closure}(\{q_0\})$; a DFA state accepts iff it contains any NFA accept state.

**Worked example 1.** NFA for "strings over $\{a,b\}$ ending in $ab$": states $q_0$ (start, loop on $a,b$; on $a$ may also go to $q_1$), $q_1 \xrightarrow{b} q_2$ (accept). Subset construction gives reachable DFA states $\{q_0\}$, $\{q_0,q_1\}$, $\{q_0,q_2\}$, $\{q_0,q_1,q_2\}$ — check: from $\{q_0\}$ on $a \to \{q_0,q_1\}$, on $b \to \{q_0\}$; from $\{q_0,q_1\}$ on $a \to \{q_0,q_1\}$, on $b \to \{q_0,q_2\}$; from $\{q_0,q_2\}$ on $a \to \{q_0,q_1\}$, on $b \to \{q_0\}$. So only 3 states are reachable and $\{q_0,q_2\}$ accepts. This is already minimal: the DFA remembers "longest suffix of input that is a prefix of $ab$" ($\varepsilon$, $a$, $ab$) — the classic **suffix-tracking** pattern for "ends with / contains" languages.

### Myhill–Nerode and minimisation

Call prefixes $x, y$ **distinguishable** for $L$ if some suffix $z$ separates them: exactly one of $xz, yz$ is in $L$. Write $x \equiv_L y$ if no suffix separates them.

> [!IMPORTANT]
> **Myhill–Nerode theorem:** $L$ is regular iff $\equiv_L$ has **finitely many** equivalence classes, and that number equals the number of states in the **minimal complete DFA** for $L$ (unique up to renaming). Two uses: (a) *lower bound / exact count* — exhibit pairwise distinguishable prefixes; (b) *non-regularity* — exhibit infinitely many.

**Worked example 2.** $L = \{w \in \{0,1\}^* : \#_0(w) \bmod 3 = 0\}$ (any number of 1s). Prefixes are classified purely by $\#_0 \bmod 3$, giving 3 classes; representatives $\varepsilon, 0, 00$ are pairwise distinguishable (e.g. $\varepsilon$ vs $0$ separated by suffix $\varepsilon$; $0$ vs $00$ separated by $0$). Minimal DFA: 3 states in a cycle on $0$, self-loops on $1$, start = accept. **Modulo counting is always regular** — finite memory suffices. Contrast: $\#_0(w) = \#_1(w)$ needs unbounded memory → not regular.

**Minimisation algorithm (partition refinement / Moore):** (1) delete unreachable states; (2) start with blocks $\{F, Q \setminus F\}$; (3) repeatedly split a block when two states in it move on some symbol to different blocks; (4) stop when stable — each block is one minimal state. Table-filling is the same idea pairwise: mark (accept, non-accept) pairs, propagate backwards.

> [!WARNING]
> **Trap — complete vs incomplete DFA.** Myhill–Nerode counts the minimal **complete** DFA (every state has a move on every symbol, trap state included). If a question's diagram omits the dead state, its count is one less. Read whether the question says "complete DFA" / "minimal DFA" and whether a trap state is drawn. Also: never skip deleting unreachable states before minimising — they inflate the count.

**State-count patterns worth memorising** (complete minimal DFA, alphabet size $\ge 2$ unless stated):

| Language | Min. states | Why |
|---|---|---|
| Length exactly $n$ | $n+2$ | count $0..n$, plus trap |
| Length at least $n$ | $n+1$ | count $0..n$, then stay |
| $n$-th symbol from the **end** is $a$ | $2^n$ | must remember last $n$ symbols |
| $\#_a \bmod m = r$ | $m$ | residue classes |
| Ends with a fixed string of length $k$ | $k+1$ | longest matched prefix (KMP-style) |
| Finite language, longest string length $n$ | $\le n+2$ | every finite language is regular |

### Regular expressions: reading and counting

Precedence: star $>$ concatenation $>$ union. $(a+b)^*abb$ = strings ending in $abb$. Identities: $(r^*)^* = r^*$, $(\varepsilon + r)^* = r^*$, $r^* = \varepsilon + rr^*$, $(a^*b^*)^* = (a+b)^*$. GATE asks: language of a regex (test membership of given strings), equivalence of two regexes (find a separating string), and counting strings of length $\le k$ accepted (enumerate or use the DFA as a recurrence).

**Quick check 1.** Is $(a^*b^*)^*$ equal to $(a+b)^*$? *Yes — any string splits into blocks of $a$s and $b$s.* Is $a^*b^*$ equal? *No — $ba$ separates them.*

### Pumping lemma (regular)

> [!IMPORTANT]
> If $L$ is regular, there is a pumping length $p \ge 1$ such that every $s \in L$ with $|s| \ge p$ splits as $s = xyz$ with $|xy| \le p$, $|y| \ge 1$, and $xy^iz \in L$ for **all** $i \ge 0$. Reason: a $p$-state DFA reading $p$ symbols visits $p+1$ states, so a state repeats — $y$ is the loop.

**How to use it (adversarial game):** opponent picks $p$ → **you** pick $s \in L$, $|s| \ge p$, with a boring first block → opponent picks *any* legal split → **you** pick $i$ (often $i=0$, pump down) to leave $L$. You must defeat *every* legal split.

**Worked example 3.** $L = \{a^n b^n : n \ge 0\}$ is not regular. Take $s = a^p b^p$. Since $|xy| \le p$, $y$ consists only of $a$s, $y = a^k$, $k \ge 1$. Pump down ($i=0$): $a^{p-k}b^p \notin L$. ∎ Same template kills $\{a^n b^{2n}\}$, $\{ww\}$, palindromes, $\{a^{n^2}\}$ (choose $s = a^{p^2}$; pumping up adds $\le p$ symbols, but the next square needs $2p+1$ more).

> [!CAUTION]
> **Trap — direction.** The pumping lemma is **necessary, not sufficient**: it can only prove *non*-regularity. A language can satisfy the pumping condition and still be non-regular. To prove regularity, build a DFA/NFA/regex or use closure. Also you never choose the split — assuming a convenient $y$ is the most common way to "prove" false statements in MSQ options.

### Closure properties of regular languages

Regular languages are closed under **everything standard**: union, intersection, complement, difference, concatenation, Kleene star, reversal, homomorphism, inverse homomorphism, quotient. Proofs to know in one line: complement = flip accept states of a *complete* DFA; intersection = product construction ($|Q_1| \cdot |Q_2|$ states); union via NFA $\varepsilon$-branching or product; reversal via NFA with arrows flipped.

**Worked example 4 (closure as a weapon).** Show $L = \{a^n b^n c^m : n,m \ge 0\}$ is not regular: if it were, $L \cap a^*b^*c^0$... more precisely $L \cap \{a^*b^*\}$ $= \{a^n b^n\}$ would be regular by closure under intersection — contradiction. Intersecting with a simple regular language to isolate the hard part is the fastest non-regularity proof in exam conditions.

**PYQ pattern:** DFA construction/minimisation and state counts (NAT), "which regex / which strings" (MCQ), language classification and closure (MSQ — the heaviest style). Filter: [topic tests](https://gateoverflow.in/topic-exams) → Finite Automata / Regular Expression / Minimal State Automata / Regular Language / Closure Property.

---

## 2. 🔴 Context-free languages: CFG and PDA

### Definitions

A **CFG** is $(V, \Sigma, P, S)$: non-terminals $V$, terminals $\Sigma$, productions $P$ of form $A \to \alpha$ ($A \in V$), start symbol $S$. $L(G)$ = terminal strings derivable from $S$. A **PDA** is an NFA plus one **stack**: transitions can push/pop based on top-of-stack. Acceptance by final state $\equiv$ acceptance by empty stack.

> [!IMPORTANT]
> **CFG $\equiv$ PDA** (both define the CFLs). But unlike finite automata, **nondeterminism matters here**: NPDA is strictly stronger than DPDA. Deterministic CFLs (DCFL) are a proper subset of CFLs. Every regular language is a DCFL; every DCFL is a CFL; both inclusions are strict.

**Standard examples — know their class cold:**

| Language | Class | Reason / machine |
|---|---|---|
| $\{a^n b^n\}$ | DCFL (not regular) | push $a$s, pop on $b$s |
| $\{a^n b^n c^m\}$, $\{a^m b^n c^n\}$ | DCFL | stack handles one equality |
| $\{ww^R\}$ (even palindromes) | CFL, **not** DCFL | must guess the middle |
| Palindromes $\{w : w = w^R\}$ | CFL, not DCFL | guess middle |
| $\{a^n b^n c^n\}$ | **not CFL** | one stack can't check two equalities |
| $\{ww\}$ | not CFL (not even... it is context-sensitive) | copying needs more |
| $\{a^i b^j c^k : i = j \text{ or } j = k\}$ | CFL, inherently ambiguous | guess which equality |
| Balanced parentheses | DCFL | stack = nesting depth + type |

### Ambiguity

A grammar is **ambiguous** if some string has two distinct parse trees (equivalently two leftmost derivations). A language is **inherently ambiguous** if *every* grammar for it is ambiguous (classic: $\{a^i b^j c^k : i=j \text{ or } j=k\}$).

**Worked example 5.** $E \to E + E \mid E * E \mid \text{id}$ is ambiguous: $\text{id} + \text{id} * \text{id}$ parses two ways. Fix by stratification (precedence + associativity): $E \to E + T \mid T$; $T \to T * F \mid F$; $F \to \text{id}$. Note: ambiguity is a property of the **grammar**, not automatically of the language — the expression language has an unambiguous grammar. Also: an ambiguous grammar is never LL($k$) or LR($k$) for any $k$ (bridges to Compiler Design). Deciding whether a given CFG is ambiguous is **undecidable**.

### Normal forms and membership

**Chomsky Normal Form (CNF):** every production is $A \to BC$ or $A \to a$ (plus possibly $S \to \varepsilon$). Every CFL not containing $\varepsilon$ has a CNF grammar. Conversion: new start symbol → remove $\varepsilon$-productions → remove unit productions → break long RHSs → replace terminals in mixed RHSs. **Greibach Normal Form:** $A \to a\alpha$ (terminal first).

> [!IMPORTANT]
> In CNF, deriving a string of length $n \ge 1$ takes exactly $2n - 1$ steps ($n$ terminal productions $+$ $n-1$ binary productions). This is a favourite NAT. Membership for CFLs is decidable in $O(n^3)$ by **CYK** (needs CNF).

### Pumping lemma (CFL)

> [!IMPORTANT]
> If $L$ is a CFL, there is $p$ such that every $s \in L$, $|s| \ge p$, splits as $s = uvxyz$ with $|vxy| \le p$, $|vy| \ge 1$, and $uv^ixy^iz \in L$ for all $i \ge 0$. Key consequence: the window $vxy$ touches at most two **adjacent** blocks of a block-structured string.

**Worked example 6.** $\{a^n b^n c^n\}$ is not a CFL. Take $s = a^p b^p c^p$. The window $vxy$ (length $\le p$) cannot touch all three blocks. Cases: it lies in one block → pumping breaks that block's count alone; it straddles two adjacent blocks → pumping changes those two counts but not the third (and if $v$ or $y$ itself straddles a boundary, pumping creates out-of-order symbols like $ba$). Every case leaves $L$. ∎

### Closure properties of CFLs

| Operation | Regular | DCFL | CFL | Recursive | RE |
|---|:---:|:---:|:---:|:---:|:---:|
| Union | ✅ | ❌ | ✅ | ✅ | ✅ |
| Intersection | ✅ | ❌ | ❌ | ✅ | ✅ |
| Intersection with regular | ✅ | ✅ | ✅ | ✅ | ✅ |
| Complement | ✅ | ✅ | ❌ | ✅ | ❌ |
| Concatenation / Kleene star | ✅ | ❌ | ✅ | ✅ | ✅ |
| Reversal | ✅ | ❌ | ✅ | ✅ | ✅ |
| Homomorphism | ✅ | ❌ | ✅ | ❌ | ✅ |
| Inverse homomorphism | ✅ | ✅ | ✅ | ✅ | ✅ |

> [!CAUTION]
> **Trap — the two CFL failures.** CFLs are **not** closed under intersection or complement. Counterexample: $\{a^n b^n c^m\} \cap \{a^m b^n c^n\} = \{a^n b^n c^n\}$, not a CFL. Complement failure follows: closure under union + complement would give intersection by De Morgan. But **CFL ∩ Regular is always a CFL** (product of PDA with DFA) — heavily tested. DCFLs *are* closed under complement (determinism lets you flip accept states, with care for $\varepsilon$-loops) but not union/intersection.

**PYQ pattern:** grammar → language identification, ambiguity statements, DPDA vs NPDA power, closure MSQs mixing regular/CFL/DCFL. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Context Free Grammar / Pushdown Automata / Context Free Language.

---

## 3. 🟠 Turing machines, decidability, recursive vs RE

### Definitions

A **Turing machine** has finite control plus an unbounded tape it can read/write and move on. Variants (multi-tape, nondeterministic, two-way infinite tape) all have the **same power** for recognition/decidability; simulation costs at most polynomial time. The **Church–Turing thesis** identifies "computable" with "TM-computable".

- **Recursive (decidable):** some TM **always halts**, accepting exactly $L$. 
- **Recursively enumerable (RE / recognisable / semi-decidable):** some TM accepts exactly $L$ but may **loop** on non-members.
- **co-RE:** complement is RE.

> [!IMPORTANT]
> $$L \text{ decidable} \iff L \in \text{RE} \;\textbf{and}\; \overline{L} \in \text{RE}$$
> Run both recognisers in parallel (dovetailing); one must accept. Corollary: if $L$ is RE but undecidable, $\overline{L}$ is **not** RE.

**The canonical example:** $A_{TM} = \{\langle M, w \rangle : M \text{ accepts } w\}$ is RE (universal TM simulates $M$ on $w$) but **undecidable** (diagonalisation). Its complement is not RE. The **halting problem** $HALT_{TM} = \{\langle M,w\rangle : M \text{ halts on } w\}$ is likewise RE-but-undecidable. There are countably many TMs but uncountably many languages, so most languages are not even RE.

### Reductions

A **mapping reduction** $A \le_m B$ is a computable $f$ with $x \in A \iff f(x) \in B$.

> [!IMPORTANT]
> If $A \le_m B$ and $A$ is undecidable, then $B$ is undecidable. Equivalently: if $B$ is decidable, so is $A$. **To prove $B$ hard, reduce a known-hard $A$ TO $B$** — the arrow points from known-hard to new. Reducing $B$ to $A$ proves nothing about $B$'s hardness. (Same direction discipline as NP-completeness reductions in Algorithms.)

**Worked example 7.** $E_{TM} = \{\langle M \rangle : L(M) = \emptyset\}$ is undecidable: reduce $A_{TM}$ to it — given $\langle M, w\rangle$, build $M'$ that ignores its input, simulates $M$ on $w$, and accepts if $M$ accepts. Then $L(M') = \Sigma^*$ if $M$ accepts $w$, else $\emptyset$. A decider for $E_{TM}$ would decide $A_{TM}$. ∎ Note $E_{TM}$ is not RE either (its complement $NE_{TM}$ is RE by dovetailing over all inputs), while $E_{TM}$ itself is co-RE.

### Rice's theorem

> [!IMPORTANT]
> **Rice's theorem:** every **non-trivial** property of the **language** $L(M)$ recognised by a TM is undecidable. Non-trivial = some TM's language has it, some doesn't. So undecidable: $L(M) = \emptyset$? finite? regular? $= \Sigma^*$? contains $01$? $L(M_1) = L(M_2)$?
>
> Rice says **nothing** about properties of the **machine**: "M has 7 states", "M halts on $\varepsilon$ within 100 steps", "M never moves left" are syntactic/bounded — decidable by inspection or bounded simulation. Test: if two machines with the same language must get the same answer, it's a language property and Rice bites.

### Decidability grid (memorise)

| Question about $L$ | Regular (DFA) | CFL (CFG/PDA) | RE (TM) |
|---|---|---|---|
| Membership $w \in L$? | ✅ decidable | ✅ decidable (CYK) | ❌ RE only |
| Emptiness $L = \emptyset$? | ✅ | ✅ | ❌ (co-RE) |
| Finiteness? | ✅ | ✅ | ❌ |
| Equivalence $L_1 = L_2$? | ✅ | ❌ **undecidable** | ❌ |
| Universality $L = \Sigma^*$? | ✅ | ❌ | ❌ |
| Ambiguity of grammar? | — | ❌ undecidable | — |

Regular questions are all decidable because DFAs can be minimised and compared. The CFG column breaks at equivalence/universality — a classic MSQ discriminator. Post's Correspondence Problem (PCP) is undecidable and is the standard reduction source for CFG problems.

**PYQ pattern:** classify a problem (decidable / RE-not-recursive / not RE), Rice applicability, reduction-direction statements. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Decidability / Recursive and Recursively Enumerable Languages / Turing Machine.

---

## 4. 🟡 Countability and P/NP basics

**Countable** = finite or in bijection with $\mathbb{N}$. Countable: $\mathbb{N}, \mathbb{Z}, \mathbb{Q}$, finite subsets of $\mathbb{N}$, all strings $\Sigma^*$, all TMs/CFGs/regexes (finite descriptions!), all regular/CFL/RE languages. **Uncountable:** $\mathbb{R}$, $2^{\mathbb{N}}$ (power set, by Cantor diagonalisation), the set of **all** languages over $\Sigma$. Hence non-RE languages exist in overwhelming majority.

**P** = decidable in polynomial time by a deterministic TM. **NP** = verifiable in polynomial time (equivalently, decidable in polynomial time by a nondeterministic TM): a "yes" instance has a polynomial-size certificate checkable in polynomial time. Facts: $P \subseteq NP$; whether $P = NP$ is open; **NP-complete** problems (SAT — Cook–Levin — 3-SAT, clique, vertex cover, Hamiltonian cycle, subset sum) are in NP and every NP problem poly-time reduces to them; if any NP-complete problem is in P then $P = NP$. **NP-hard** = at least as hard as NP-complete (need not be in NP; e.g. halting problem). Reduction direction again: to prove $B$ NP-hard, reduce a known NP-complete $A$ to $B$ in polynomial time.

> [!WARNING]
> **Trap:** "NP = non-polynomial" is false; NP problems have exponential brute force but poly-time *verification*. Also $P \subseteq NP \subseteq PSPACE \subseteq$ decidable $\subseteq$ RE. A problem in NP is always decidable.

### 🌈 Language hierarchy (the master table)

| Class | Machine | Grammar | Closed under complement? | Example separating it from below |
|---|---|---|---|---|
| Regular | DFA/NFA | Type-3 (right-linear) | ✅ | — |
| DCFL | DPDA | deterministic CFG | ✅ | $\{a^n b^n\}$ |
| CFL | NPDA | Type-2 (CFG) | ❌ | $\{ww^R\}$ |
| Context-sensitive | Linear-bounded automaton | Type-1 | ✅ | $\{a^n b^n c^n\}$ |
| Recursive (decidable) | TM, always halts | — | ✅ | halting-bounded variants |
| RE | TM | Type-0 | ❌ | $A_{TM}$ |
| Non-RE | none | — | — | $\overline{A_{TM}}$ |

$$\text{Regular} \subsetneq \text{DCFL} \subsetneq \text{CFL} \subsetneq \text{CSL} \subsetneq \text{Recursive} \subsetneq \text{RE} \subsetneq \text{All languages}$$

---

## ⚡ Cheat sheet

| Fact | Statement |
|---|---|
| Kleene | DFA = NFA = $\varepsilon$-NFA = regex = regular grammar |
| NFA → DFA | subset construction, $\le 2^n$ states |
| Myhill–Nerode | regular $\iff$ finitely many $\equiv_L$ classes $=$ min. complete DFA states |
| Pumping (regular) | $s=xyz$, $\lvert xy\rvert \le p$, $\lvert y\rvert \ge 1$, $xy^iz \in L\ \forall i$ — non-regularity only |
| Pumping (CFL) | $s=uvxyz$, $\lvert vxy\rvert \le p$, $\lvert vy\rvert \ge 1$, $uv^ixy^iz \in L\ \forall i$ |
| CFG = PDA | NPDA $>$ DPDA; DCFL $\subsetneq$ CFL |
| CNF derivation | length-$n$ string: exactly $2n-1$ steps; CYK $O(n^3)$ |
| CFL closure fails | intersection, complement; but CFL $\cap$ Regular $=$ CFL |
| Decidable | $L$ and $\overline{L}$ both RE |
| $A_{TM}$, $HALT_{TM}$ | RE, undecidable; complements not RE |
| Rice | non-trivial property of $L(M)$ ⇒ undecidable; machine properties exempt |
| Reduction | $A \le_m B$, $A$ undecidable ⇒ $B$ undecidable |
| Countability | TMs/CFGs/$\Sigma^*$ countable; all languages, $\mathbb{R}$ uncountable |
| P vs NP | $P \subseteq NP$; NP-complete: in NP + NP-hard; SAT first (Cook–Levin) |

**🚩 Traps recap:** pumping proves non-membership only · you don't choose the split · complete-DFA trap state in state counts · CFL ∩ CFL and complement fail, CFL ∩ Regular works · ambiguity is grammar-level, undecidability is language-level · Rice needs a *language* property · reduction arrow points known-hard → new · NP ≠ "non-polynomial".

---

## 📝 Original practice questions

> [!NOTE]
> All 12 questions below are **original**, written for this repo in GATE style (MCQ / MSQ / NAT). They are not copied from any paper or site. For real PYQs use [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) and [previous years](https://gateoverflow.in/previous-years); for official mocks use [NPTEL GATE](https://gate.nptel.ac.in/exam.html).

**Q1 (NAT).** Over $\Sigma = \{a,b\}$, what is the number of states in the minimal complete DFA for strings whose **third symbol from the end** is $a$ (strings of length $< 3$ rejected)?

<details><summary>Answer</summary>**8** $= 2^3$: the DFA must remember the last 3 symbols; all $2^3$ memories are pairwise distinguishable.</details>

**Q2 (MCQ).** Which language over $\{a,b\}$ is regular?
(A) $\{a^n b^n : n \ge 0\}$  (B) $\{w : \#_a(w) \bmod 5 = \#_b(w) \bmod 5\}$  (C) $\{ww^R : w \in \{a,b\}^*\}$  (D) $\{a^{n^2} : n \ge 0\}$

<details><summary>Answer</summary>**(B)** — track $(\#_a - \#_b) \bmod 5$ in 5 states. (A), (C) need unbounded memory/stack-guessing; (D) fails pumping (gaps between squares grow).</details>

**Q3 (MSQ).** Let $L_1, L_2$ be CFLs and $R$ regular. Which are **always** CFLs?
(A) $L_1 \cap L_2$  (B) $L_1 \cap R$  (C) $\overline{L_1}$  (D) $L_1 L_2$ (concatenation)

<details><summary>Answer</summary>**(B) and (D).** CFL ∩ Regular is CFL (PDA×DFA product); CFLs are closed under concatenation. Intersection and complement fail in general.</details>

**Q4 (MCQ).** A language $L$ satisfies the regular pumping condition. What follows?
(A) $L$ is regular  (B) $L$ is a CFL  (C) Nothing about regularity  (D) $L$ is finite

<details><summary>Answer</summary>**(C)** — pumping is necessary, not sufficient; non-regular languages can satisfy it.</details>

**Q5 (NAT).** A CNF grammar derives a string of length 9. How many derivation steps are used?

<details><summary>Answer</summary>**17** $= 2 \cdot 9 - 1$ (9 terminal + 8 binary productions).</details>

**Q6 (MSQ).** Which languages are deterministic CFLs?
(A) $\{a^n b^n : n \ge 0\}$  (B) $\{ww^R\}$  (C) Balanced parentheses over two bracket types  (D) $\{a^n b^{2n} : n \ge 0\}$

<details><summary>Answer</summary>**(A), (C), (D).** (B) needs guessing the middle → NPDA only. (D): push two symbols per $a$ (or pop one per two $b$s) deterministically.</details>

**Q7 (MCQ).** Which problem is decidable?
(A) Given CFG $G$, is $L(G) = \Sigma^*$?  (B) Given DFA $M$, is $L(M) = \Sigma^*$?  (C) Given TM $M$, is $L(M)$ regular?  (D) Given CFG $G$, is $G$ ambiguous?

<details><summary>Answer</summary>**(B)** only. (A) and (D) are classic undecidable CFG problems; (C) is undecidable by Rice (regularity is a non-trivial language property).</details>

**Q8 (MSQ).** For which properties does Rice's theorem directly give undecidability for a TM $M$?
(A) $L(M)$ is finite  (B) $M$ has an even number of states  (C) $L(M)$ contains $\varepsilon$  (D) $M$ halts on $\varepsilon$ within 50 steps

<details><summary>Answer</summary>**(A) and (C)** — non-trivial properties of $L(M)$. (B) is syntactic; (D) is bounded simulation. Both decidable.</details>

**Q9 (MCQ).** If $A \le_m B$ and $B$ is decidable, then:
(A) $A$ is undecidable  (B) $A$ is decidable  (C) $B$ is RE-complete  (D) nothing follows

<details><summary>Answer</summary>**(B)** — decide $A$ by computing $f(x)$ and running $B$'s decider.</details>

**Q10 (NAT).** An NFA has 6 states. In the worst case, how many states can the subset-construction DFA have (before removing unreachable states)?

<details><summary>Answer</summary>**64** $= 2^6$ (every subset of NFA states).</details>

**Q11 (MSQ).** Which sets are countable?
(A) All regular expressions over $\{a,b\}$  (B) All languages over $\{a,b\}$  (C) $\mathbb{Q}$  (D) All Turing machines

<details><summary>Answer</summary>**(A), (C), (D).** Finite descriptions over a finite alphabet are countable. (B) is $2^{\Sigma^*}$, uncountable by Cantor.</details>

**Q12 (MCQ).** $L$ is RE and $\overline{L}$ is RE. Then $L$ is:
(A) regular  (B) a CFL  (C) decidable  (D) NP-complete

<details><summary>Answer</summary>**(C)** — dovetail both recognisers; exactly one accepts, so $L$ is decidable. No stronger class follows.</details>

---

## ✅ Revision checklist

- [ ] Closure table (regular / DCFL / CFL / recursive / RE) reproduced from memory
- [ ] DFA minimisation drill: partition refinement on a 6–8 state DFA, trap state handled
- [ ] Subset construction by hand, including $\varepsilon$-closures
- [ ] Pumping game stated correctly (who chooses $p$, $s$, split, $i$) for both lemmas
- [ ] Standard languages classified: $\{a^n b^n\}$, $\{ww^R\}$, $\{ww\}$, $\{a^n b^n c^n\}$, modulo counting
- [ ] Ambiguity vs inherent ambiguity; CNF $2n-1$ steps; CYK $O(n^3)$
- [ ] Decidability grid (DFA / CFG / TM) from memory, incl. CFG equivalence failure
- [ ] Rice: two conditions + two non-examples; reduction direction stated without hesitation
- [ ] Hierarchy chain + one separating example per inclusion
- [ ] 12 original questions attempted timed; misses error-logged; then PYQs on [topic tests](https://gateoverflow.in/topic-exams)

## 🔗 Sources & further practice

- PYQs (topic-wise): https://gateoverflow.in/topic-exams · full papers: https://gateoverflow.in/previous-years
- NPTEL GATE portal: https://gate.nptel.ac.in/ · exam/mock page: https://gate.nptel.ac.in/exam.html
- Regular languages, Myhill–Nerode, minimisation: https://gate.athash.in/notes/theory-of-computation/regular-languages/
- Pumping lemmas & closure properties: https://gate.athash.in/notes/theory-of-computation/pumping-lemma/
- Turing machines & decidability: https://www.gateshala.com/toc/undecidability · https://careercraftlabs.org/read/gate-toc-ch03
- DFA minimisation walkthrough: https://www.cslearningportal.com/tutorials/theory-of-computation/dfa-minimization-in-toc

> Notes are an original synthesis; linked pages are for deeper reading and PYQ practice — no text or questions were copied from them.

---
[← Subject README](README.md) · [← Back to atlas home](../README.md) · [Compiler Design notes](../08-compiler-design/NOTES.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
