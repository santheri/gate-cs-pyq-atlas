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

## 🧠 Important concepts in very simple words

Read this first if the detailed sections feel dense. Every Must-master and High-yield topic from the map above is here in plain words; the proofs, tables and traces are still in §§1–4 below.

### 🤖 DFA: a machine with a few memory boxes

- A **DFA** (deterministic finite automaton) reads symbols one by one and is always in exactly one **state** — think of a state as a small memory box saying "what I have seen so far, in short".
- "Deterministic" just means: from a state, each symbol leads to exactly one next state. No choices, no guessing.
- Example: to check "the number of 0s is a multiple of 3", you only need 3 boxes: remainder 0, 1, or 2. You never need to remember the whole string.

> [!IMPORTANT]
> **Remember this line:** A language is **regular** if some DFA accepts it — finite memory is enough.

### 🎲 NFA and ε-moves: guessing allowed, no extra power

- An **NFA** is like a DFA that may guess: on one symbol it can go to several states, or to none, and it can even move for free without reading anything (an **ε-move**, epsilon = "empty").
- The NFA accepts if **at least one** of its guessed paths ends in an accept state — like trying every route through a maze at once.
- Surprisingly, guessing adds no power here: anything an NFA can do, a DFA can also do, just possibly with many more states.

> [!IMPORTANT]
> **Remember this line:** DFA = NFA = ε-NFA = regular expression. Same languages, different convenience.

### 🔤 Regular expressions: a pattern language

- A **regular expression** (regex) is a short pattern describing a set of strings: `+` means "or", writing symbols side by side means "then", and `*` means "repeat zero or more times".
- Example: `(a+b)*abb` means "any mix of a's and b's, then ending with abb".
- Star binds tightest, then concatenation, then `+` — like multiplication before addition in arithmetic.

> [!IMPORTANT]
> **Remember this line:** To test two regexes for equality, hunt for one separating string that one accepts and the other rejects.

### 🧩 Subset construction: turning guesses into memory

- To convert an NFA into a DFA, make each DFA state remember **the whole set** of NFA states you could currently be in — like tracking every possible position of a guessing player at once.
- A DFA state accepts if its set contains at least one NFA accept state.
- With $n$ NFA states there are at most $2^n$ such sets, so the DFA has at most $2^n$ states.

> [!IMPORTANT]
> **Remember this line:** NFA with $n$ states ⇒ DFA with at most $2^n$ states; only reachable subsets actually appear.

### ✂️ Minimisation and Myhill–Nerode: how much must you remember?

- Two prefixes (beginnings of strings) are **distinguishable** if some ending makes one complete string accepted and the other rejected — the machine must remember them differently.
- **Myhill–Nerode** says: a language is regular exactly when there are only finitely many kinds of prefixes to remember, and that number is exactly the state count of the smallest complete DFA.
- **Minimisation** merges states that behave identically for every possible future input.

> [!IMPORTANT]
> **Remember this line:** Infinitely many distinguishable prefixes ⇒ not regular. "Nth symbol from the end is a" needs $2^n$ states because the last $n$ symbols must be remembered.

### 🎈 Pumping lemma (regular): stretching a loop

- If a DFA has $p$ states and reads $p$ symbols, it visits $p+1$ states, so some state repeats — there is a loop in the path.
- The **pumping lemma** says that loop part ($y$ in $s = xyz$) can be repeated any number of times, or removed, and the string stays in the language.
- Use it only to prove a language is **not** regular: pick a string, and show that whatever legal loop the opponent picks, pumping it leaves the language.

> [!IMPORTANT]
> **Remember this line:** Pumping is necessary, not sufficient — it can only prove non-regularity, and you never get to choose the split.

### 🔒 Closure properties: mixing languages safely

- **Closure** asks: if I combine two languages of a class (union, intersection, complement, …), do I stay inside the class?
- Regular languages are closed under everything standard: union, intersection, complement, difference, concatenation, star, reversal, and more.
- This is a weapon: to show a language is not regular, intersect it with a simple regular language and get a known non-regular language like $\{a^n b^n\}$.

> [!IMPORTANT]
> **Remember this line:** Complement of a regular language = flip accept states of a **complete** DFA. Intersection = run both DFAs side by side (product).

### 📝 CFG: rules for building strings

- A **context-free grammar** (CFG) is a set of rewriting rules like $S \to aSb \mid \varepsilon$: start from $S$, keep replacing non-terminals (capital letters, the "to be expanded" symbols) until only terminal symbols (the actual alphabet) remain.
- Example: $S \to aSb \mid \varepsilon$ builds $a^n b^n$ — each step adds one $a$ on the left and one matching $b$ on the right, like nesting brackets.

> [!IMPORTANT]
> **Remember this line:** One non-terminal on the left of every rule — that is what "context-free" means: it can be replaced regardless of its neighbours.

### 🥞 PDA and the stack: one pile of plates

- A **pushdown automaton** (PDA) is a finite machine plus one **stack**: a pile where you can only add (**push**) or remove (**pop**) from the top, like a stack of plates.
- That one stack is exactly the extra memory needed to match pairs: push each $a$, then pop one per $b$, and $\{a^n b^n\}$ becomes easy.
- But one stack can check only one such matching. $\{a^n b^n c^n\}$ needs two matchings at once, so it is not context-free.

> [!IMPORTANT]
> **Remember this line:** CFG = PDA. One stack, one equality checked.

### 🤔 DPDA vs NPDA: here guessing does add power

- A **DPDA** never guesses; an **NPDA** may guess — for example, guessing where the middle of a palindrome is.
- Unlike finite automata, guessing genuinely helps with a stack: $\{ww^R\}$ (even palindromes) needs an NPDA, while $\{a^n b^n\}$ works deterministically.
- Languages accepted by DPDAs are called **DCFLs**, a proper subset of CFLs.

| | DFA vs NFA | DPDA vs NPDA |
|---|---|---|
| Does guessing add power? | No | **Yes** |
| Reason | Subset construction works | Stack contents cannot be tracked as a finite set |

> [!IMPORTANT]
> **Remember this line:** Regular ⊂ DCFL ⊂ CFL, both inclusions strict. "Must guess the middle" is the classic sign of CFL-but-not-DCFL.

### 🌳 Ambiguity: two ways to parse one string

- A grammar is **ambiguous** if some string has two different parse trees (two different ways of grouping it) — like "id + id * id" grouping either way.
- Ambiguity is a property of the **grammar**, not automatically of the language: the same language may have another, unambiguous grammar.
- A language is **inherently ambiguous** only if every grammar for it is ambiguous.

> [!IMPORTANT]
> **Remember this line:** Deciding whether a given CFG is ambiguous is undecidable; an ambiguous grammar is never LL(k) or LR(k).

### 🧱 Normal forms (CNF) and CYK

- **Chomsky Normal Form** tidies every rule into one of two shapes: $A \to BC$ (two non-terminals) or $A \to a$ (one terminal). Every CFL without $\varepsilon$ has such a grammar.
- In CNF, building a string of length $n$ always takes exactly $2n-1$ steps: $n$ steps to produce the terminals and $n-1$ steps to combine them.
- **CYK** is the standard membership test for CFLs using CNF; it runs in $O(n^3)$ time.

> [!IMPORTANT]
> **Remember this line:** CNF derivation of a length-$n$ string = exactly $2n-1$ steps. A favourite NAT.

### 🎈 Pumping lemma (CFL): two linked stretches

- The CFL version splits a long string as $s = uvxyz$, where $v$ and $y$ are pumped together the same number of times, and the window $vxy$ is short.
- Because that window is short, it can touch at most two **adjacent** blocks of a string like $a^p b^p c^p$ — so pumping always breaks at least one block's count. That is how $\{a^n b^n c^n\}$ is shown not context-free.

> [!IMPORTANT]
> **Remember this line:** $|vxy| \le p$ and $|vy| \ge 1$; the window touches at most two adjacent blocks.

### 🚫 CFL closure failures: intersection and complement

- CFLs are closed under union, concatenation, star and reversal — but **not** under intersection or complement.
- Why: $\{a^n b^n c^m\} \cap \{a^m b^n c^n\} = \{a^n b^n c^n\}$, which is not a CFL. Each grammar checks one equality; the intersection demands both.
- But intersecting a CFL with a **regular** language always stays a CFL — run the PDA and DFA together.

> [!IMPORTANT]
> **Remember this line:** CFL ∩ CFL can fail; CFL ∩ Regular always works. DCFLs are closed under complement, CFLs are not.

### 🖨️ Turing machine: finite control plus endless tape

- A **Turing machine** (TM) is a finite machine with an unbounded tape it can read, write on, and move along in both directions — like a notebook with endless pages.
- Fancier versions (many tapes, guessing) do not add power for what can be computed at all; they only change speed.
- The **Church–Turing thesis** says: anything computable by any reasonable method is computable by a Turing machine.

> [!IMPORTANT]
> **Remember this line:** TM variants have equal power; simulation costs at most polynomial time.

### ✅ Recursive vs RE: always answering vs maybe looping

- **Recursive (decidable):** a TM always halts and correctly says yes or no. You always get an answer.
- **Recursively enumerable (RE):** a TM says yes for members, but on non-members it may run forever. Silence tells you nothing.
- Analogy: a decidable problem is a shop that always replies; an RE problem may simply never reply when the answer is no.

> [!IMPORTANT]
> **Remember this line:** $L$ is decidable iff both $L$ and its complement are RE — run both recognisers in parallel; one must accept.

### 🛑 Halting problem and $A_{TM}$

- $A_{TM}$ asks: "will this machine accept this input?" A universal TM can simulate the machine and say yes if it accepts, so $A_{TM}$ is RE.
- But no machine can always decide it — the **halting problem** is undecidable, proved by diagonalisation (a machine that does the opposite of what the supposed decider predicts).
- So $A_{TM}$ and $HALT_{TM}$ are RE but not decidable, and their complements are not even RE.

> [!IMPORTANT]
> **Remember this line:** If $L$ is RE but undecidable, its complement is not RE.

### ➡️ Reductions: borrowing hardness

- A **reduction** $A \le_m B$ is a translator: it turns every question about $A$ into a question about $B$ with the same yes/no answer.
- So if $B$ were easy (decidable), $A$ would be easy too. Turning it around: if $A$ is known hard, $B$ must be hard as well.
- Analogy: if every lock of type A can be converted into a lock of type B, then a master key for B would open all A locks.

> [!IMPORTANT]
> **Remember this line:** To prove $B$ hard, reduce a known-hard $A$ **to** $B$. The arrow points from known-hard to new — the reverse proves nothing.

### 🍚 Rice's theorem: language properties are undecidable

- **Rice's theorem** says: any non-trivial property of the **language** a TM recognises is undecidable — emptiness, finiteness, regularity, containing a given string, and so on.
- "Non-trivial" means some machines' languages have the property and some do not.
- It says nothing about properties of the **machine itself**: "has 7 states" or "halts on $\varepsilon$ within 100 steps" can be checked directly.

> [!IMPORTANT]
> **Remember this line:** Same language ⇒ same answer? Then it is a language property and Rice applies. Machine properties are exempt.

### 🗂️ Decidability grid: where answers stop

- For DFAs, every standard question (membership, emptiness, equivalence, universality) is decidable — DFAs can be minimised and compared.
- For CFGs, membership and emptiness are decidable, but equivalence, universality and ambiguity are not.
- For TMs, almost everything interesting is undecidable.

> [!IMPORTANT]
> **Remember this line:** The CFG column breaks at equivalence and universality — a classic MSQ discriminator.

### 🔢 Bonus (good-to-cover): countability and P vs NP

- A set is **countable** if its members can be listed one by one, like counting numbers. All finite descriptions (programs, grammars, regexes) are countable; the set of all languages is not, so most languages cannot be recognised by any machine.
- **P** = problems solvable quickly (polynomial time). **NP** = problems whose "yes" answers can be **checked** quickly given a certificate — like verifying a finished Sudoku versus solving it.
- **NP-complete** problems are the hardest in NP: solve one quickly and every NP problem becomes quick.

> [!IMPORTANT]
> **Remember this line:** NP does not mean "non-polynomial". $P \subseteq NP$, and whether $P = NP$ is open.

---

## 1. 🔴 Regular languages: DFA, NFA, regex

**In simple words:** regular languages are exactly those a machine with only finite memory can check — no counting without limit.

### Definitions

**In simple words:** a DFA is a small set of memory boxes with one fixed move per symbol; an NFA may guess, but guessing adds no power here.

A **DFA** is a 5-tuple $M = (Q, \Sigma, \delta, q_0, F)$: finite states $Q$, alphabet $\Sigma$, a **total deterministic** transition function $\delta : Q \times \Sigma \to Q$, start state $q_0$, accept states $F \subseteq Q$. It accepts $w$ if following $\delta$ from $q_0$ over $w$ ends in $F$. A language is **regular** if some DFA accepts it.

An **NFA** allows $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to 2^Q$ — many, zero, or $\varepsilon$-moves. It accepts if *at least one* path accepts. A **regular expression** is built from $\emptyset, \varepsilon$, single symbols, union ($+$ or $\mid$), concatenation, and Kleene star ($^*$).

> [!IMPORTANT]
> **Kleene's theorem:** DFA $\equiv$ NFA $\equiv$ $\varepsilon$-NFA $\equiv$ regular expression $\equiv$ regular grammar (right-linear). All describe exactly the regular languages. Nondeterminism adds **no power** for finite automata — it only adds convenience (and possibly exponential succinctness: an $n$-state NFA may need up to $2^n$ DFA states).

### Subset construction (NFA → DFA)

**In simple words:** track every state the guessing NFA could be in, all at once, as a single DFA state.

Each DFA state is the set of NFA states reachable after reading the input, closed under $\varepsilon$-moves ($\varepsilon$-closure). Start state $= \varepsilon\text{-closure}(\{q_0\})$; a DFA state accepts iff it contains any NFA accept state.

**Worked example 1.** NFA for "strings over $\{a,b\}$ ending in $ab$": states $q_0$ (start, loop on $a,b$; on $a$ may also go to $q_1$), $q_1 \xrightarrow{b} q_2$ (accept). Subset construction — check the transitions:

- From $\{q_0\}$: on $a \to \{q_0,q_1\}$; on $b \to \{q_0\}$.
- From $\{q_0,q_1\}$: on $a \to \{q_0,q_1\}$; on $b \to \{q_0,q_2\}$.
- From $\{q_0,q_2\}$: on $a \to \{q_0,q_1\}$; on $b \to \{q_0\}$.

So only 3 states are reachable ($\{q_0\}$, $\{q_0,q_1\}$, $\{q_0,q_2\}$) and $\{q_0,q_2\}$ accepts. This is already minimal: the DFA remembers "longest suffix of input that is a prefix of $ab$" ($\varepsilon$, $a$, $ab$) — the classic **suffix-tracking** pattern for "ends with / contains" languages.

### Myhill–Nerode and minimisation

**In simple words:** count how many genuinely different beginnings the machine must tell apart — that count is the smallest DFA's size.

Call prefixes $x, y$ **distinguishable** for $L$ if some suffix $z$ separates them: exactly one of $xz, yz$ is in $L$. Write $x \equiv_L y$ if no suffix separates them.

> [!IMPORTANT]
> **Myhill–Nerode theorem:** $L$ is regular iff $\equiv_L$ has **finitely many** equivalence classes, and that number equals the number of states in the **minimal complete DFA** for $L$ (unique up to renaming). Two uses:

- *Lower bound / exact count* — exhibit pairwise distinguishable prefixes.
- *Non-regularity* — exhibit infinitely many distinguishable prefixes.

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

**In simple words:** a regex is a compact pattern; star first, then joining, then "or".

Precedence: star $>$ concatenation $>$ union. $(a+b)^*abb$ = strings ending in $abb$. Identities: $(r^*)^* = r^*$, $(\varepsilon + r)^* = r^*$, $r^* = \varepsilon + rr^*$, $(a^*b^*)^* = (a+b)^*$. GATE asks: language of a regex (test membership of given strings), equivalence of two regexes (find a separating string), and counting strings of length $\le k$ accepted (enumerate or use the DFA as a recurrence).

**Quick check 1:**

- Is $(a^*b^*)^*$ equal to $(a+b)^*$?
  - *Answer: yes — any string splits into blocks of $a$s and $b$s.*
- Is $a^*b^*$ equal to $(a+b)^*$?
  - *Answer: no — $ba$ separates them.*

### Pumping lemma (regular)

**In simple words:** a long accepted string must contain a loop you can stretch or remove — use that only to prove a language is not regular.

> [!IMPORTANT]
> If $L$ is regular, there is a pumping length $p \ge 1$ such that every $s \in L$ with $|s| \ge p$ splits as $s = xyz$ with $|xy| \le p$, $|y| \ge 1$, and $xy^iz \in L$ for **all** $i \ge 0$. Reason: a $p$-state DFA reading $p$ symbols visits $p+1$ states, so a state repeats — $y$ is the loop.

**How to use it (adversarial game):** opponent picks $p$ → **you** pick $s \in L$, $|s| \ge p$, with a boring first block → opponent picks *any* legal split → **you** pick $i$ (often $i=0$, pump down) to leave $L$. You must defeat *every* legal split.

**Worked example 3.** $L = \{a^n b^n : n \ge 0\}$ is not regular. Take $s = a^p b^p$. Since $|xy| \le p$, $y$ consists only of $a$s, $y = a^k$, $k \ge 1$. Pump down ($i=0$): $a^{p-k}b^p \notin L$. ∎ Same template kills $\{a^n b^{2n}\}$, $\{ww\}$, palindromes, $\{a^{n^2}\}$ (choose $s = a^{p^2}$; pumping up adds $\le p$ symbols, but the next square needs $2p+1$ more).

> [!CAUTION]
> **Trap — direction.** The pumping lemma is **necessary, not sufficient**: it can only prove *non*-regularity. A language can satisfy the pumping condition and still be non-regular. To prove regularity, build a DFA/NFA/regex or use closure. Also you never choose the split — assuming a convenient $y$ is the most common way to "prove" false statements in MSQ options.

### Closure properties of regular languages

**In simple words:** combining regular languages in any standard way stays regular — use this to expose a hidden hard part.

Regular languages are closed under **everything standard**: union, intersection, complement, difference, concatenation, Kleene star, reversal, homomorphism, inverse homomorphism, quotient. Proofs to know in one line: complement = flip accept states of a *complete* DFA; intersection = product construction ($|Q_1| \cdot |Q_2|$ states); union via NFA $\varepsilon$-branching or product; reversal via NFA with arrows flipped.

**Worked example 4 (closure as a weapon).** Show $L = \{a^n b^n c^m : n,m \ge 0\}$ is not regular: if it were, $L \cap a^*b^*c^0$... more precisely $L \cap \{a^*b^*\}$ $= \{a^n b^n\}$ would be regular by closure under intersection — contradiction. Intersecting with a simple regular language to isolate the hard part is the fastest non-regularity proof in exam conditions.

**PYQ pattern:** DFA construction/minimisation and state counts (NAT), "which regex / which strings" (MCQ), language classification and closure (MSQ — the heaviest style). Filter: [topic tests](https://gateoverflow.in/topic-exams) → Finite Automata / Regular Expression / Minimal State Automata / Regular Language / Closure Property.

---

## 2. 🔴 Context-free languages: CFG and PDA

**In simple words:** add one stack of memory and you can match pairs like brackets — that is the jump from regular to context-free.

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

**In simple words:** one string, two different parse trees — a fault of the grammar, not necessarily of the language.

A grammar is **ambiguous** if some string has two distinct parse trees (equivalently two leftmost derivations). A language is **inherently ambiguous** if *every* grammar for it is ambiguous (classic: $\{a^i b^j c^k : i=j \text{ or } j=k\}$).

**Worked example 5.** The grammar below is ambiguous, because `id + id * id` parses two ways:

```text
E -> E + E | E * E | id
```

Fix it by stratification (precedence + associativity):

```text
E -> E + T | T
T -> T * F | F
F -> id
``` Note: ambiguity is a property of the **grammar**, not automatically of the language — the expression language has an unambiguous grammar. Also: an ambiguous grammar is never LL($k$) or LR($k$) for any $k$ (bridges to Compiler Design). Deciding whether a given CFG is ambiguous is **undecidable**.

### Normal forms and membership

**In simple words:** tidy every rule into two simple shapes, and derivations get a fixed length you can compute.

**Chomsky Normal Form (CNF):** every production is $A \to BC$ or $A \to a$ (plus possibly $S \to \varepsilon$). Every CFL not containing $\varepsilon$ has a CNF grammar. Conversion: new start symbol → remove $\varepsilon$-productions → remove unit productions → break long RHSs → replace terminals in mixed RHSs. **Greibach Normal Form:** $A \to a\alpha$ (terminal first).

> [!IMPORTANT]
> In CNF, deriving a string of length $n \ge 1$ takes exactly $2n - 1$ steps ($n$ terminal productions $+$ $n-1$ binary productions). This is a favourite NAT. Membership for CFLs is decidable in $O(n^3)$ by **CYK** (needs CNF).

### Pumping lemma (CFL)

**In simple words:** two linked stretches can be pumped together, but the short window can touch at most two neighbouring blocks.

> [!IMPORTANT]
> If $L$ is a CFL, there is $p$ such that every $s \in L$, $|s| \ge p$, splits as $s = uvxyz$ with $|vxy| \le p$, $|vy| \ge 1$, and $uv^ixy^iz \in L$ for all $i \ge 0$. Key consequence: the window $vxy$ touches at most two **adjacent** blocks of a block-structured string.

**Worked example 6.** $\{a^n b^n c^n\}$ is not a CFL. Take $s = a^p b^p c^p$. The window $vxy$ (length $\le p$) cannot touch all three blocks. Cases: it lies in one block → pumping breaks that block's count alone; it straddles two adjacent blocks → pumping changes those two counts but not the third (and if $v$ or $y$ itself straddles a boundary, pumping creates out-of-order symbols like $ba$). Every case leaves $L$. ∎

### Closure properties of CFLs

**In simple words:** CFLs survive union and concatenation, but intersection and complement can demand two stack-checks at once.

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

**In simple words:** give the machine an endless tape and some questions become answerable only sometimes — it may loop forever on "no".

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

**In simple words:** translate one problem into another; hardness flows along the arrow from the known-hard problem to the new one.

A **mapping reduction** $A \le_m B$ is a computable $f$ with $x \in A \iff f(x) \in B$.

> [!IMPORTANT]
> If $A \le_m B$ and $A$ is undecidable, then $B$ is undecidable. Equivalently: if $B$ is decidable, so is $A$. **To prove $B$ hard, reduce a known-hard $A$ TO $B$** — the arrow points from known-hard to new. Reducing $B$ to $A$ proves nothing about $B$'s hardness. (Same direction discipline as NP-completeness reductions in Algorithms.)

**Worked example 7.** $E_{TM} = \{\langle M \rangle : L(M) = \emptyset\}$ is undecidable: reduce $A_{TM}$ to it — given $\langle M, w\rangle$, build $M'$ that ignores its input, simulates $M$ on $w$, and accepts if $M$ accepts. Then $L(M') = \Sigma^*$ if $M$ accepts $w$, else $\emptyset$. A decider for $E_{TM}$ would decide $A_{TM}$. ∎ Note $E_{TM}$ is not RE either (its complement $NE_{TM}$ is RE by dovetailing over all inputs), while $E_{TM}$ itself is co-RE.

### Rice's theorem

**In simple words:** any interesting question about what language a TM recognises is undecidable; questions about the machine's wiring are fine.

> [!IMPORTANT]
> **Rice's theorem:** every **non-trivial** property of the **language** $L(M)$ recognised by a TM is undecidable. Non-trivial = some TM's language has it, some doesn't. So undecidable: $L(M) = \emptyset$? finite? regular? $= \Sigma^*$? contains $01$? $L(M_1) = L(M_2)$?
>
> Rice says **nothing** about properties of the **machine**: "M has 7 states", "M halts on $\varepsilon$ within 100 steps", "M never moves left" are syntactic/bounded — decidable by inspection or bounded simulation. Test: if two machines with the same language must get the same answer, it's a language property and Rice bites.

### Decidability grid (memorise)

**In simple words:** DFAs answer everything, CFGs break at equivalence, TMs break almost everywhere.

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

**In simple words:** there are more languages than machines, and NP means "quick to check", not "slow to solve".

**Countable** = finite or in bijection with $\mathbb{N}$.

- Countable: $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, finite subsets of $\mathbb{N}$, all strings $\Sigma^*$, all TMs/CFGs/regexes (finite descriptions!), and all regular/CFL/RE languages.
- **Uncountable:** $\mathbb{R}$, $2^{\mathbb{N}}$ (power set, by Cantor diagonalisation), and the set of **all** languages over $\Sigma$.

Hence non-RE languages exist in overwhelming majority.

- **P** = decidable in polynomial time by a deterministic TM.
- **NP** = verifiable in polynomial time (equivalently, decidable in polynomial time by a nondeterministic TM): a "yes" instance has a polynomial-size certificate checkable in polynomial time.
- Facts: $P \subseteq NP$; whether $P = NP$ is open.
- **NP-complete** problems (SAT — Cook–Levin — 3-SAT, clique, vertex cover, Hamiltonian cycle, subset sum) are in NP and every NP problem poly-time reduces to them; if any NP-complete problem is in P then $P = NP$.
- **NP-hard** = at least as hard as NP-complete (need not be in NP; e.g. halting problem).
- Reduction direction again: to prove $B$ NP-hard, reduce a known NP-complete $A$ to $B$ in polynomial time.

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

**Regular languages**

- Kleene: DFA = NFA = $\varepsilon$-NFA = regex = regular grammar
- NFA → DFA: subset construction, at most $2^n$ states
- Myhill–Nerode: regular $\iff$ finitely many $\equiv_L$ classes $=$ minimum complete-DFA states
- Pumping (regular): $s=xyz$, $|xy| \le p$, $|y| \ge 1$, $xy^iz \in L$ for all $i$ — proves non-regularity only

**Context-free languages**

- Pumping (CFL): $s=uvxyz$, $|vxy| \le p$, $|vy| \ge 1$, $uv^ixy^iz \in L$ for all $i$
- CFG = PDA; NPDA is stronger than DPDA; DCFL $\subsetneq$ CFL
- CNF derivation: a length-$n$ string takes exactly $2n-1$ steps; CYK is $O(n^3)$
- CFL closure fails for intersection and complement; but CFL $\cap$ Regular $=$ CFL

**Decidability**

- Decidable $\iff$ $L$ and $\overline{L}$ are both RE
- $A_{TM}$ and $HALT_{TM}$: RE and undecidable; their complements are not RE
- Rice: a non-trivial property of $L(M)$ ⇒ undecidable; machine properties are exempt
- Reduction: $A \le_m B$ and $A$ undecidable ⇒ $B$ undecidable

**Countability and complexity**

- Countability: TMs, CFGs and $\Sigma^*$ are countable; all languages and $\mathbb{R}$ are uncountable
- P vs NP: $P \subseteq NP$; NP-complete = in NP and NP-hard; SAT was first (Cook–Levin)

**🚩 Traps recap:**

- Pumping proves non-membership only.
- You do not choose the split.
- The complete-DFA trap state counts in state counts.
- CFL ∩ CFL and CFL complement can fail; CFL ∩ Regular works.
- Ambiguity is grammar-level; undecidability is language-level.
- Rice needs a *language* property.
- The reduction arrow points from known-hard to new.
- NP does not mean "non-polynomial".

---

## 📝 Original practice questions

> [!NOTE]
> All 12 questions below are **original**, written for this repo in GATE style (MCQ / MSQ / NAT). They are not copied from any paper or site. For real PYQs use [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) and [previous years](https://gateoverflow.in/previous-years); for official mocks use [NPTEL GATE](https://gate.nptel.ac.in/exam.html).

#### Q1 (NAT)

Over $\Sigma = \{a,b\}$, what is the number of states in the minimal complete DFA for strings whose **third symbol from the end** is $a$ (strings of length $< 3$ are rejected)?

Your answer: ______

<details>
<summary>✅ Answer Q1</summary>

**8**

$2^3 = 8$: the DFA must remember the last 3 symbols, and all $2^3$ memories are pairwise distinguishable.

</details>

#### Q2 (MCQ)

Which language over $\{a,b\}$ is regular?

- **A.** $\{a^n b^n : n \ge 0\}$
- **B.** $\{w : \#_a(w) \bmod 5 = \#_b(w) \bmod 5\}$
- **C.** $\{ww^R : w \in \{a,b\}^*\}$
- **D.** $\{a^{n^2} : n \ge 0\}$

<details>
<summary>✅ Answer Q2</summary>

**B**

Track $(\#_a - \#_b) \bmod 5$ in 5 states. Options A and C need unbounded memory or stack-guessing; D fails the pumping lemma because the gaps between squares grow.

</details>

#### Q3 (MSQ)

Let $L_1$ and $L_2$ be CFLs and $R$ be regular. Which of the following are **always** CFLs?

- **A.** $L_1 \cap L_2$
- **B.** $L_1 \cap R$
- **C.** $\overline{L_1}$
- **D.** $L_1 L_2$ (concatenation)

<details>
<summary>✅ Answer Q3</summary>

**B and D**

CFL ∩ Regular is a CFL (PDA × DFA product), and CFLs are closed under concatenation. Intersection of two CFLs and complement fail in general.

</details>

#### Q4 (MCQ)

A language $L$ satisfies the regular pumping condition. What follows?

- **A.** $L$ is regular.
- **B.** $L$ is a CFL.
- **C.** Nothing about regularity follows.
- **D.** $L$ is finite.

<details>
<summary>✅ Answer Q4</summary>

**C**

The pumping condition is necessary, not sufficient: non-regular languages can satisfy it, so nothing about regularity follows.

</details>

#### Q5 (NAT)

A CNF grammar derives a string of length 9. How many derivation steps are used?

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**17**

$2 \cdot 9 - 1 = 17$ (9 terminal productions + 8 binary productions).

</details>

#### Q6 (MSQ)

Which of the following languages are deterministic CFLs?

- **A.** $\{a^n b^n : n \ge 0\}$
- **B.** $\{ww^R\}$
- **C.** Balanced parentheses over two bracket types
- **D.** $\{a^n b^{2n} : n \ge 0\}$

<details>
<summary>✅ Answer Q6</summary>

**A, C and D**

Option B needs guessing the middle, so it needs an NPDA. For D, push two symbols per $a$ (or pop one per two $b$s) deterministically.

</details>

#### Q7 (MCQ)

Which problem is decidable?

- **A.** Given a CFG $G$, is $L(G) = \Sigma^*$?
- **B.** Given a DFA $M$, is $L(M) = \Sigma^*$?
- **C.** Given a TM $M$, is $L(M)$ regular?
- **D.** Given a CFG $G$, is $G$ ambiguous?

<details>
<summary>✅ Answer Q7</summary>

**B**

Only B is decidable. A and D are classic undecidable CFG problems; C is undecidable by Rice's theorem, since regularity is a non-trivial language property.

</details>

#### Q8 (MSQ)

For which properties does Rice's theorem directly give undecidability for a TM $M$?

- **A.** $L(M)$ is finite.
- **B.** $M$ has an even number of states.
- **C.** $L(M)$ contains $\varepsilon$.
- **D.** $M$ halts on $\varepsilon$ within 50 steps.

<details>
<summary>✅ Answer Q8</summary>

**A and C**

A and C are non-trivial properties of $L(M)$. B is syntactic, and D is decidable by bounded simulation.

</details>

#### Q9 (MCQ)

If $A \le_m B$ and $B$ is decidable, then:

- **A.** $A$ is undecidable.
- **B.** $A$ is decidable.
- **C.** $B$ is RE-complete.
- **D.** Nothing follows.

<details>
<summary>✅ Answer Q9</summary>

**B**

Decide $A$ by computing $f(x)$ and running $B$'s decider on it.

</details>

#### Q10 (NAT)

An NFA has 6 states. In the worst case, how many states can the subset-construction DFA have (before removing unreachable states)?

Your answer: ______

<details>
<summary>✅ Answer Q10</summary>

**64**

$2^6 = 64$: one DFA state for every subset of NFA states.

</details>

#### Q11 (MSQ)

Which of the following sets are countable?

- **A.** All regular expressions over $\{a,b\}$
- **B.** All languages over $\{a,b\}$
- **C.** $\mathbb{Q}$
- **D.** All Turing machines

<details>
<summary>✅ Answer Q11</summary>

**A, C and D**

Finite descriptions over a finite alphabet are countable. Option B is $2^{\Sigma^*}$, uncountable by Cantor diagonalisation.

</details>

#### Q12 (MCQ)

$L$ is RE and $\overline{L}$ is RE. Then $L$ is:

- **A.** Regular.
- **B.** A CFL.
- **C.** Decidable.
- **D.** NP-complete.

<details>
<summary>✅ Answer Q12</summary>

**C**

Dovetail both recognisers; exactly one accepts, so $L$ is decidable. No stronger class follows.

</details>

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
