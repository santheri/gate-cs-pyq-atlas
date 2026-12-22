# 🛠️ Compiler Design — Detailed Study Notes

`Priority: A` · `Weightage: ~7.1 avg (range 4–10, approx.; risen since 2021)` · `Sprint slot: Wed 30 Dec 2026 (with TOC)` · `Mode: small syllabus, predictable types — parsing every year`

> [!NOTE]
> **How to use these notes (sprint day, 30 Dec):** Compiler Design is **not skippable** — its weightage rose from ~4.4 to ~7.1 marks/paper since 2021 and parsing appears in almost every recent paper. (1) Learn the phases table cold (free marks). (2) Drill FIRST/FOLLOW + LL(1) table on paper until mechanical. (3) Build one full LR(0) item-set collection by hand; the SLR/LALR/CLR distinctions then become one-line facts. (4) Attempt the 12 original questions timed; log misses in the [error log](../error-log/README.md). (5) Finish with PYQs on [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to Compiler Design, full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years), official mocks at [NPTEL GATE](https://gate.nptel.ac.in/) · [exam page](https://gate.nptel.ac.in/exam.html).
>
> Original synthesis for Santheri's GATE CS 2027 (serious) building toward 2028. Weightages are approximate analyst estimates; GATE does not publish subject-wise marks.

## 🗺️ Topic map

| # | Topic | Tier (from README) | Core skill GATE tests | Sprint focus |
|---|---|---|---|---|
| 1 | Parsing: LL(1), LR/SLR/LALR, FIRST/FOLLOW | 🔴 Must-master | Table construction, conflicts, grammar fixes, power ordering | Mechanical drills |
| 2 | Syntax-directed translation | 🔴 Must-master | S- vs L-attributed, inherited/synthesised, evaluation order | Attribute-flow reasoning |
| 3 | Lexical analysis | 🟠 High-yield | Tokenisation, maximal munch, regex → DFA, phases | One-pager + examples |
| 4 | Intermediate code & basic blocks | 🟠 High-yield | Three-address code, leaders, DAG, next-use | Partition + count |
| 5 | Runtime environment & activation records | 🟠 High-yield | Parameter passing, scoping, stack vs heap | Diagram from memory |
| 6 | Data-flow analysis & optimisation | 🟡 Good-to-cover | Liveness, reaching definitions, CSE, constant propagation | Equations + one iteration |

**The pipeline mental model:** characters → **tokens** (regular language, DFA) → **parse tree** (context-free, PDA) → annotated tree (attributes) → intermediate code → optimised code → target code. The lexer/parser split exists because token structure needs only finite memory, while nesting needs a stack — exactly the TOC hierarchy from the morning session.

---

## 1. 🟠 Phases of compilation & lexical analysis

| Phase | Input → Output | Detects / does | Machine / tool |
|---|---|---|---|
| Lexical analysis | characters → tokens | spelling-like errors, strips whitespace/comments | DFA from regexes |
| Syntax analysis (parsing) | tokens → parse tree | grammar structure errors | PDA (LL/LR parser) |
| Semantic analysis | parse tree → annotated tree | type checking, declaration checks | attribute grammar |
| Intermediate code generation | annotated tree → TAC | machine-independent IR | SDT schemes |
| Code optimisation | TAC → better TAC | CSE, constant folding, dead code | data-flow analysis |
| Code generation | TAC → target code | register allocation, instruction selection | — |

**Symbol table** and **error handler** span all phases (not phases themselves). Front end = analysis; back end = synthesis. Compiler = whole program first; interpreter = statement by statement.

### Tokens, patterns, lexemes

- **Token:** a category, e.g. `id`, `num`, `if`, `<=`.
- **Lexeme:** the actual text, e.g. `count`, `42`, `if`.
- **Pattern:** the rule (regex) describing lexemes of a token, e.g. `letter (letter|digit)*` for `id`.

The lexer returns token + attribute value (e.g. pointer into symbol table for `id`, numeric value for `num`) to the parser, one token at a time on demand.

> [!IMPORTANT]
> **Maximal munch (longest match):** the lexer always takes the **longest** prefix matching any pattern; ties are broken by **rule order** (earlier pattern wins — that's how keywords beat identifiers: `if` matches both `if`-keyword and `id` patterns with equal length, keyword rule listed first wins).

**Worked example 1.** Input `x1<=y` with patterns `id = letter(letter|digit)*`, `<=`, `<`, `=`. Tokenisation: `id(x1)`, `<=`, `id(y)` — at position of `<`, longest match is `<=` (2 chars), not `<` then `=`. Input `ifx`: longest match is `id(ifx)` (3 chars), **not** keyword `if` + `id(x)` — maximal munch beats rule order; rule order only breaks equal-length ties. Similarly `a---b` in C lexes as `a -- - b` (greedy), a classic trap.

### Regex → DFA in the lexer

Routes: (a) **Thompson** regex → $\varepsilon$-NFA → subset construction → DFA → minimise; (b) **direct method**: augment with `#`, compute nullable/firstpos/lastpos/followpos; DFA states = position sets. No pattern matches → lexical error: report, skip a character, continue.

**Quick check 1.** Why can't the lexer check balanced parentheses? *Parentheses nesting is context-free, not regular — a DFA has finite memory. That's the parser's job (stack). Conversely the parser never sees characters, only tokens.*

**PYQ pattern:** phases ordering/output, token counting for a code snippet, maximal-munch edge cases. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Lexical Analysis / Compilation Phases.

---

## 2. 🔴 Parsing I: FIRST, FOLLOW, LL(1)

Top-down (LL) parsing builds the tree from the root, producing a **leftmost derivation**, choosing a production using 1 lookahead token. Two grammar defects must be fixed first:

- **Left recursion** $A \to A\alpha \mid \beta$ → rewrite as $A \to \beta A'$, $A' \to \alpha A' \mid \varepsilon$. (Immediate case; general case needs ordering of non-terminals.)
- **Common prefixes** $A \to \alpha\beta_1 \mid \alpha\beta_2$ → **left factor**: $A \to \alpha A'$, $A' \to \beta_1 \mid \beta_2$.

> [!IMPORTANT]
> **FIRST($\alpha$)** = terminals that can begin a string derived from $\alpha$, plus $\varepsilon$ if $\alpha \Rightarrow^* \varepsilon$. Rule: scan symbols left to right; add FIRST of each symbol minus $\varepsilon$; continue past a symbol only if it is **nullable**; if all nullable, add $\varepsilon$.
>
> **FOLLOW($A$)** = terminals that can appear immediately after $A$ in some sentential form, plus `$` (end marker) if $A$ can end a sentence. Rules: `$ \in$ FOLLOW(start); for $B \to \alpha A \beta$: FIRST($\beta$) $-\{\varepsilon\} \subseteq$ FOLLOW($A$); if $\beta$ is empty or nullable: FOLLOW($B$) $\subseteq$ FOLLOW($A$). Iterate to fixpoint. **FOLLOW never contains $\varepsilon$.**

**Worked example 2.** Grammar: $S \to ABd$, $A \to a \mid \varepsilon$, $B \to b \mid \varepsilon$.

| Symbol | FIRST | FOLLOW | Reasoning |
|---|---|---|---|
| $S$ | $\{a, b, d\}$ | $\{\$\}$ | $A,B$ nullable, so $d$ can start $S$ |
| $A$ | $\{a, \varepsilon\}$ | $\{b, d\}$ | FIRST($Bd$) $= \{b, d\}$ since $B$ nullable |
| $B$ | $\{b, \varepsilon\}$ | $\{d\}$ | $d$ follows $B$ directly |

**LL(1) table:** put $A \to \alpha$ in $M[A, a]$ for each $a \in$ FIRST($\alpha$) $-\{\varepsilon\}$; if $\varepsilon \in$ FIRST($\alpha$), also put it in $M[A, b]$ for each $b \in$ FOLLOW($A$). Grammar is **LL(1) iff no cell gets two productions**.

|  | $a$ | $b$ | $d$ | $\$$ |
|---|---|---|---|---|
| $S$ | $S\to ABd$ | $S\to ABd$ | $S\to ABd$ | — |
| $A$ | $A\to a$ | $A\to\varepsilon$ | $A\to\varepsilon$ | — |
| $B$ | — | $B\to b$ | $B\to\varepsilon$ | — |

No conflicts → LL(1). Equivalent pairwise test: for $A \to \alpha \mid \beta$, FIRST($\alpha$) $\cap$ FIRST($\beta$) $= \emptyset$; at most one of $\alpha,\beta$ nullable; if $\beta$ nullable then FIRST($\alpha$) $\cap$ FOLLOW($A$) $= \emptyset$.

> [!CAUTION]
> **Traps:** ambiguous grammars and left-recursive grammars are **never** LL(1) (or LR($k$), for ambiguity). Left factoring fixes common prefixes but does **not** remove ambiguity. Epsilon handling is where conflicts hide: forgetting the FOLLOW-row entries for a nullable production is the standard error. Every LL(1) grammar is an LR(1) grammar (LL(1) $\subseteq$ LR(1)); GATE usually tests this safe direction plus the LR-family ordering below.

**PYQ pattern:** compute FIRST/FOLLOW sets, count filled/conflicting LL(1) cells, test LL(1)-ness after a transformation. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Parsing / First and Follow.

---

## 3. 🔴 Parsing II: LR(0), SLR, LALR, CLR

Bottom-up (LR) parsing shifts tokens onto a stack and **reduces** a handle (RHS of a production) to its LHS, producing a rightmost derivation in reverse. An **LR(0) item** is a production with a dot marking how much of the RHS has been seen: $A \to \alpha \cdot \beta$. **Closure:** if $A \to \alpha \cdot B\beta$ is in a set, add $B \to \cdot \gamma$ for every $B$-production, repeatedly. **Goto($I, X$)** = closure of items $A \to \alpha X \cdot \beta$ for $A \to \alpha \cdot X\beta \in I$. The **canonical collection** = all item sets reachable from closure($S' \to \cdot S$) via goto; each set is a parser state. Augmenting with $S' \to S$ gives a unique accept item $S' \to S\cdot$.

> [!IMPORTANT]
> Number of LR(0) items $= \sum_{\text{productions}} (|\text{RHS}| + 1)$, including the augmented production; an $\varepsilon$-production contributes 1 item ($A \to \cdot$). Favourite NAT — count items, not states, when asked for items.

**Worked example 3.** Grammar $S \to AB$, $A \to a$, $B \to b$. Augmented: $S' \to S$.

| State | Items | Transitions |
|---|---|---|
| $I_0$ | $S'\to\cdot S$, $S\to\cdot AB$, $A\to\cdot a$ | $S\to I_1$, $A\to I_2$, $a\to I_3$ |
| $I_1$ | $S'\to S\cdot$ | accept |
| $I_2$ | $S\to A\cdot B$, $B\to\cdot b$ | $B\to I_4$, $b\to I_5$ |
| $I_3$ | $A\to a\cdot$ | reduce $A\to a$ |
| $I_4$ | $S\to AB\cdot$ | reduce $S\to AB$ |
| $I_5$ | $B\to b\cdot$ | reduce $B\to b$ |

6 states, no state mixes a shift item with a completed item → this grammar is **LR(0)**. Total items $= 2+3+2+2 = 9$ across the grammar (some appear in multiple states).

### The LR family: what changes is only the reduce lookahead

| Parser | Reduce $A \to \alpha\cdot$ on | States | Power |
|---|---|---|---|
| LR(0) | **every** terminal (incl. $\$$) | base | weakest |
| SLR(1) | terminals in **FOLLOW($A$)** | = LR(0) | |
| LALR(1) | exact lookaheads, states with same **core** merged | = LR(0) | |
| CLR(1) / canonical LR(1) | exact lookaheads, no merging | $\ge$ LR(0) | strongest |

$$\text{LR(0)} \subsetneq \text{SLR(1)} \subsetneq \text{LALR(1)} \subsetneq \text{CLR(1)} \qquad \text{states: LR(0)} = \text{SLR} = \text{LALR} \le \text{CLR}$$

**Conflicts:** **shift-reduce** = a state wants both shift (on some terminal) and reduce; **reduce-reduce** = two completed items compete on a lookahead. LR(0) conflicts whenever a completed item shares a state with any other item. SLR resolves it if the shift terminal $\notin$ FOLLOW of the reduce LHS. LALR merging same-core CLR states can introduce **reduce-reduce** conflicts but **never** shift-reduce conflicts (merging only unions reduce lookaheads; shift actions are core-determined). CLR items carry a lookahead: $[A \to \alpha\cdot\beta, a]$; closure propagates lookaheads via FIRST($\beta a$).

> [!WARNING]
> **Traps:** (1) LALR has the **same** number of states as SLR — merging is relative to CLR, not an extra reduction. (2) "Grammar is LR(1)" vs "language is deterministic CFL": LR(1) grammars generate exactly the DCFLs; a DCFL may need a different grammar to be SLR/LALR. (3) Dangling-else grammar is the classic shift-reduce conflict, resolved in practice by preferring shift. (4) Operator-precedence parsing handles ambiguous expression grammars via precedence/associativity declarations — it doesn't make the grammar unambiguous.

**Quick check 2.** A grammar is SLR(1) but its LR(0) table has a conflict. Possible? *Yes — SLR restricts reduces to FOLLOW sets, which can remove the LR(0) conflict without changing states.*

**PYQ pattern:** count item sets / states / conflicts, classify a grammar in the LR hierarchy, compare state counts across parsers. Filter: [topic tests](https://gateoverflow.in/topic-exams) → LR Parser / Parsing.

---

## 4. 🔴 Syntax-directed translation (SDT)

An **SDD** (syntax-directed definition) = CFG + attributes on grammar symbols + semantic rules per production. An **SDT** (translation scheme) embeds semantic **actions** $\{ \dots \}$ inside production RHSs, executed when the parser reaches that point.

- **Synthesised attribute:** computed from children's attributes — flows **up** the parse tree. E.g. $E.val$ in $E \to E_1 + T$ with rule $E.val = E_1.val + T.val$.
- **Inherited attribute:** computed from parent and/or siblings — flows **down/across**. E.g. passing a declared type down to a list of identifiers.

> [!IMPORTANT]
> **S-attributed:** *only* synthesised attributes → evaluable bottom-up during LR parsing (actions at RHS ends). **L-attributed:** each inherited attribute of a symbol depends only on the parent's inherited attributes and attributes of **left** siblings → evaluable in one left-to-right depth-first pass; suits LL parsing (and LR with marker non-terminals). Every S-attributed definition is L-attributed; the converse fails. Inherited attributes can **never** appear in an S-attributed definition.

**Worked example 4 (inherited).** Declarations `int a, b, c`:
$D \to T\,L$, $T \to \text{int} \mid \text{float}$, $L \to L_1, \text{id} \mid \text{id}$, with rules $L.inh = T.type$; $L_1.inh = L.inh$; $\text{addType}(\text{id}.entry, L.inh)$. The type flows down from $T$ into $L$ — inherited, L-attributed (depends on left sibling $T$), not S-attributed.

**Worked example 5 (synthesised / postfix).** $E \to E_1 + T\ \{\text{print}('+')\}$, $E \to T$, $T \to \text{num}\ \{\text{print}(\text{num}.val)\}$. On `3 + 4` the actions print `3 4 +` — postfix falls out of post-order action placement. Moving an action **inside** a production (before the RHS is fully parsed) is what makes schemes L-attributed rather than S-attributed; in bottom-up parsing such mid-rule actions need marker non-terminals $M \to \varepsilon\ \{\text{action}\}$.

**Dependency graphs:** nodes = attribute instances, edges = "must be computed before". Evaluation is possible iff the graph is acyclic; a **parse-tree** evaluation order is a topological order. GATE asks: given rules, classify S/L/neither, or find a valid evaluation order, or compute an attribute value for a given input.

> [!CAUTION]
> **Trap:** an inherited attribute depending on a **right** sibling breaks L-attributedness (even if everything else is fine). Also check the start symbol: it has no parent, so its inherited attributes must be constants/initialised externally.

**PYQ pattern:** classify attribute definitions, evaluation order, output of a translation scheme on an input. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Syntax Directed Translation.

---

## 5. 🟠 Intermediate code & basic blocks

**Three-address code (TAC):** instructions of form $x = y\ \text{op}\ z$, $x = \text{op}\ y$, $x = y$, `goto L`, `if x relop y goto L`, `param x`, `call p, n`, $x = y[i]$, $x[i] = y$, $x = \&y$, $x = {}^*y$. Representations: **quadruples** (op, arg1, arg2, result), **triples** (op, arg1, arg2 — result referenced by instruction index), **indirect triples** (list of pointers to triples; reordering is cheap). Syntax trees/DAGs are the graphical IR: a **DAG** shares common subexpressions as one node.

**Worked example 6.** $a = b * -c + b * -c$: TAC `t1 = -c; t2 = b * t1; t3 = -c; t4 = b * t3; t5 = t2 + t4; a = t5`. The DAG has one node for $-c$ and one for $b * (-c)$ with two parents — common subexpression visible structurally. Backpatching (truelist/falselist) generates jump code for boolean expressions and control flow in one pass without knowing target addresses yet.

**Basic blocks:** maximal straight-line sequences — enter only at the top, exit only at the bottom. **Leaders:** (1) first instruction; (2) any jump target; (3) instruction immediately after a jump. Each leader starts a block ending just before the next leader. Blocks + control-flow edges = **flow graph**.

**Worked example 7.** 
```
1: i = 1
2: if i > 10 goto 6
3: t = t + i
4: i = i + 1
5: goto 2
6: print t
```
Leaders: 1 (first), 2 (target of 5), 6 (target of 2), 3 (after jump at 2)... wait, rule (3): instruction after a jump — after 2 comes 3, after 5 comes 6 (already a leader). Leaders $\{1,2,3,6\}$ → blocks $[1]$, $[2]$, $[3,4,5]$, $[6]$: **4 blocks**. Edges: $1\to2$, $2\to3$, $2\to6$, $3\text{-block}\to2$. **Next-use information** (computed by a backward scan of a block) tells code generation when a variable's register copy can be freed.

**PYQ pattern:** count basic blocks/leaders, TAC instruction counts, DAG node counts, quadruple vs triple questions. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Intermediate Code / Basic Blocks, Three Address Code.

---

## 6. 🟠 Runtime environments & activation records

Each procedure **activation** (one execution) gets an **activation record** (stack frame):

| Field | Purpose |
|---|---|
| Return value slot | value handed back to caller |
| Actual parameters | arguments passed in |
| Control link (dynamic link) | caller's activation record — stack discipline |
| Access link (static link) | activation of lexically enclosing procedure — nested scopes |
| Saved machine status | return address, saved registers |
| Local data | local variables |
| Temporaries | intermediate values |

**Storage allocation:** **static** (fixed address, Fortran-style; no recursion), **stack** (activation records pushed/popped; supports recursion, locals die on return — dangling references if you return a pointer to a local), **heap** (explicit/dynamic lifetime, `malloc`/`new`; needs garbage collection or manual free). Globals/statics live in a static data area; code in text segment.

**Parameter passing:**

| Mechanism | Effect of assignment to formal inside callee |
|---|---|
| Call by value | caller's variable unchanged (copy) |
| Call by reference | caller's variable changed (address passed; aliasing possible) |
| Call by value-result (copy-in/copy-out) | changed on return; differs from reference under aliasing |
| Call by name | argument re-evaluated at each use (thunk); `swap(i, A[i])` behaves surprisingly |

**Scoping:** **static (lexical) scoping** — a name resolves to the nearest enclosing declaration in the program text (C, Java, Python); implemented with access links or a display. **Dynamic scoping** — resolves to the most recent activation on the call stack (old Lisp, shell variables). **Symbol table:** maps names to attributes (type, scope, offset); scoped implementations use a stack of tables or chained hash tables; entries are created in lexical/semantic phases and consulted throughout.

**Worked example 8.** 
```c
int x = 1;
void f() { printf("%d", x); }
void g() { int x = 2; f(); }
```
Static scoping prints **1** ($f$ sees the global $x$ — its lexical environment); dynamic scoping prints **2** ($f$ sees $g$'s $x$, the latest activation). One snippet, two answers — a perennial GATE discriminator. Recursion depth = number of live activation records; each recursive call gets fresh locals because frames are distinct.

**PYQ pattern:** output under scoping/parameter-passing variants, activation-record contents, which allocation supports recursion. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Runtime Environment / Parameter Passing.

---

## 7. 🟡 Optimisation & data-flow analysis

**Local** optimisation works within a basic block (constant folding/propagation, common subexpression elimination via DAG, dead-code elimination, algebraic simplification, strength reduction $x*2 \to x+x$, copy propagation). **Global** optimisation needs facts across blocks — computed by **data-flow analysis**: iterative equations over the flow graph until fixpoint.

> [!IMPORTANT]
> **Reaching definitions** (forward, may-analysis): a definition $d: x = \dots$ reaches a point if some path from $d$ to that point has no redefinition of $x$.
> $$\text{IN}[B] = \bigcup_{P\ \text{pred of}\ B} \text{OUT}[P], \qquad \text{OUT}[B] = \text{gen}[B] \cup (\text{IN}[B] - \text{kill}[B])$$
> gen$[B]$ = definitions in $B$ that reach its end; kill$[B]$ = all other definitions of variables defined in $B$.
>
> **Live variables** (backward, may-analysis): $x$ is live at a point if its current value may be used later before redefinition.
> $$\text{OUT}[B] = \bigcup_{S\ \text{succ of}\ B} \text{IN}[S], \qquad \text{IN}[B] = \text{use}[B] \cup (\text{OUT}[B] - \text{def}[B])$$
> use$[B]$ = variables used in $B$ before any definition in $B$ (upward-exposed uses); def$[B]$ = variables defined in $B$.

**Worked example 9 (liveness).** Blocks: $B_1$: `a = 1; b = 2` → $B_2$: `c = a + b; if c > 0 goto B2` (self-loop) → $B_3$: `print c`.
use/def: $B_1$: use $\emptyset$, def $\{a,b\}$; $B_2$: use $\{a,b,c\}$... careful: in $B_2$, $a,b$ are used before definition (upward-exposed), $c$ is defined then used, so use$[B_2] = \{a,b\}$, def$[B_2] = \{c\}$; $B_3$: use $\{c\}$, def $\emptyset$.
Iterate backwards: OUT$[B_3]=\emptyset$, IN$[B_3]=\{c\}$. OUT$[B_2]=$ IN$[B_2]\cup$ IN$[B_3]$; IN$[B_2] = \{a,b\} \cup (\text{OUT}[B_2]-\{c\})$. Start IN$[B_2]=\emptyset$: OUT$[B_2]=\{c\}$, IN$[B_2]=\{a,b\}$. Next round: OUT$[B_2]=\{a,b,c\}$, IN$[B_2]=\{a,b\}$ — stable. So $a,b$ are live into the loop (needed every iteration), $c$ is live out of $B_2$ toward $B_3$. IN$[B_1] = \emptyset \cup (\{a,b\} - \{a,b\}) = \emptyset$: nothing live at program entry, as expected.

**Also:** available expressions (forward, must, intersection — global CSE); constant propagation. **Register allocation:** colour the liveness interference graph with $k$ registers; spill if uncolourable. Loop opts: code motion, induction-variable elimination.

> [!CAUTION]
> **Trap — direction and meet operator:** reaching definitions and liveness are **may**-analyses (union at joins); available expressions is a **must**-analysis (intersection). Liveness flows **backward** (OUT from successors); reaching definitions **forward** (IN from predecessors). Swapping any of these is the standard wrong option.

**PYQ pattern:** compute IN/OUT sets for a small flow graph, identify live ranges, spot which optimisation applies. Filter: [topic tests](https://gateoverflow.in/topic-exams) → Code Optimization / Register Allocation.

---

## ⚡ Cheat sheet

| Fact | Statement |
|---|---|
| Phases | lexical → syntax → semantic → IR → optimisation → codegen; symbol table spans all |
| Lexer | tokens via regex → DFA; **maximal munch**, ties by rule order (keywords first) |
| FIRST/FOLLOW | nullable-aware scan; FOLLOW(start) $\ni \$$; FOLLOW never has $\varepsilon$ |
| LL(1) | no table cell with 2 productions; left recursion/ambiguity ⇒ never LL(1) |
| Fixes | left recursion: $A\to\beta A', A'\to\alpha A'\mid\varepsilon$; left factoring for prefixes |
| LR items | $\sum (|\text{RHS}|+1)$ incl. augmented; $\varepsilon$-production = 1 item |
| LR hierarchy | LR(0) $\subsetneq$ SLR $\subsetneq$ LALR $\subsetneq$ CLR; states LR(0)=SLR=LALR $\le$ CLR |
| LALR merging | same-core merge; can add reduce-reduce, never shift-reduce conflicts |
| S-attributed | synthesised only; bottom-up (LR) evaluation |
| L-attributed | inherited from parent + left siblings only; one L-to-R pass; S $\subset$ L |
| Basic blocks | leaders = first / jump target / after jump |
| Activation record | params, control link, access link, saved status, locals, temporaries |
| Scoping | static = lexical nesting; dynamic = call stack |
| Reaching defs | forward, union: OUT $=$ gen $\cup$ (IN $-$ kill) |
| Liveness | backward, union: IN $=$ use $\cup$ (OUT $-$ def) |

**🚩 Traps recap:** maximal munch beats keyword rule except on ties · $\varepsilon$ in FIRST ⇒ FOLLOW-row entries in LL(1) table · LALR states = SLR states · ambiguity kills all LR($k$) · inherited-from-right-sibling kills L-attributed · leader rule (3) "after a jump" is the forgotten one · static vs dynamic scoping output · may = union, must = intersection; liveness is backward.

---

## 📝 Original practice questions

> [!NOTE]
> All 12 questions below are **original**, written for this repo in GATE style (MCQ / MSQ / NAT) — not copied from any paper or site. Real PYQs: [GATE Overflow topic tests](https://gateoverflow.in/topic-exams), [previous years](https://gateoverflow.in/previous-years); official mocks: [NPTEL GATE exam page](https://gate.nptel.ac.in/exam.html).

**Q1 (NAT).** Grammar $S \to ABd$, $A \to a \mid \varepsilon$, $B \to b \mid \varepsilon$ (Worked example 2). How many cells of its LL(1) table are filled?

<details><summary>Answer</summary>**8** — $S$ row: $a,b,d$ (3); $A$ row: $a$ plus FOLLOW($A$)$=\{b,d\}$ (3); $B$ row: $b$ plus FOLLOW($B$)$=\{d\}$ (2). Total $3+3+2=8$.</details>

**Q2 (MCQ).** With patterns `id = letter(letter|digit)*`, keyword `do`, and operators, how does maximal munch tokenise `do1`?
(A) keyword `do`, num `1`  (B) `id(do1)`  (C) `id(do)`, num `1`  (D) lexical error

<details><summary>Answer</summary>**(B)** — longest match wins: `id` matches all 3 characters; rule order only breaks equal-length ties.</details>

**Q3 (MSQ).** Which statements about the LR family are true?
(A) Every SLR(1) grammar is LALR(1)  (B) LALR(1) and SLR(1) tables have the same number of states  (C) Merging CLR states to form LALR can create shift-reduce conflicts  (D) Every LR(0) grammar is SLR(1)

<details><summary>Answer</summary>**(A), (B), (D).** (C) is false: merging can create only reduce-reduce conflicts.</details>

**Q4 (NAT).** Grammar: $S \to aSb \mid ab$. Including the augmented production $S' \to S$, how many LR(0) items does the grammar have in total?

<details><summary>Answer</summary>**9** — items $= \sum(|\text{RHS}|+1)$: $S'\to S$ gives 2, $S\to aSb$ gives 4, $S\to ab$ gives 3; total $2+4+3 = 9$.</details>

**Q5 (MCQ).** An SDD has an inherited attribute of a symbol depending on a **right** sibling's synthesised attribute, all other rules L-attributed. The SDD is:
(A) S-attributed  (B) L-attributed  (C) neither S- nor L-attributed  (D) both

<details><summary>Answer</summary>**(C)** — inherited attributes rule out S-attributed; dependence on a right sibling rules out L-attributed.</details>

**Q6 (NAT).** TAC: `1: x = 0` · `2: if x >= 5 goto 6` · `3: x = x + 1` · `4: y = y + x` · `5: goto 2` · `6: print y`. How many basic blocks?

<details><summary>Answer</summary>**4** — leaders $\{1, 2, 3, 6\}$ (first; target of 5; after jump at 2; target of 2), blocks $[1],[2],[3,4,5],[6]$.</details>

**Q7 (MCQ).** Which phase detects use of an undeclared variable?
(A) Lexical analysis  (B) Syntax analysis  (C) Semantic analysis  (D) Code generation

<details><summary>Answer</summary>**(C)** — declaration/type checks are semantic; the lexer and parser accept the token stream and grammar regardless.</details>

**Q8 (MSQ).** Which are true of activation records / allocation?
(A) Stack allocation supports recursion  (B) Returning a pointer to a local variable is safe under stack allocation  (C) Access links support static scoping with nested procedures  (D) Heap allocation requires compile-time-known lifetimes

<details><summary>Answer</summary>**(A) and (C).** (B) creates a dangling reference when the frame is popped; (D) is backwards — heap is for dynamic lifetimes.</details>

**Q9 (MCQ).** In liveness analysis, IN$[B]$ is computed from:
(A) IN of predecessors  (B) OUT$[B]$ via use/def of $B$  (C) gen/kill of $B$  (D) FOLLOW sets

<details><summary>Answer</summary>**(B)** — IN$[B] =$ use$[B] \cup ($OUT$[B] -$ def$[B])$; OUT$[B]$ comes from successors' IN (backward analysis).</details>

**Q10 (NAT).** Grammar $E \to E + T \mid T$, $T \to \text{id}$. After eliminating left recursion, how many productions does the grammar have?

<details><summary>Answer</summary>**4** — $E \to T E'$, $E' \to + T E'$, $E' \to \varepsilon$, $T \to \text{id}$.</details>

**Q11 (MSQ).** Which transformations are valid optimisations (preserve semantics) in general?
(A) Constant folding: `x = 2 + 3` → `x = 5`  (B) Replacing `x = y + 0` by `x = y` for integers  (C) Deleting `x = f()` where `f` has side effects and `x` is dead  (D) Strength reduction: `x * 2` → `x + x` for integers

<details><summary>Answer</summary>**(A), (B), (D).** (C) is invalid: the call's side effects are observable even if `x` is dead.</details>

**Q12 (MCQ).** A grammar is ambiguous. Which parsers can parse it **without** extra disambiguating rules?
(A) LL(1)  (B) SLR(1)  (C) LALR(1)  (D) None of these

<details><summary>Answer</summary>**(D)** — an ambiguous grammar is not LL($k$) or LR($k$) for any $k$; real tools resolve conflicts with precedence declarations or default shift.</details>

---

## ✅ Revision checklist

- [ ] Phases table + symbol-table role reproduced from memory
- [ ] Maximal munch examples: `ifx`, `a---b`, `x1<=y` tokenised correctly with reasons
- [ ] FIRST/FOLLOW drill on 5 grammars, nullable cases included
- [ ] LL(1) table built and conflict-checked; left recursion + left factoring applied
- [ ] LR(0) item-set collection built by hand for one grammar; items counted by formula
- [ ] LR hierarchy + state-count equalities + LALR merging conflict fact stated cold
- [ ] S- vs L-attributed classified from rules; right-sibling trap recognised
- [ ] Basic-block leaders found in a TAC snippet; DAG sharing explained
- [ ] Activation record fields + static/dynamic scoping snippet answered both ways
- [ ] Reaching-definitions and liveness equations + one fixpoint iteration by hand
- [ ] 12 original questions attempted timed; misses error-logged; then PYQs on [topic tests](https://gateoverflow.in/topic-exams)

## 🔗 Sources & further practice

- PYQs (topic-wise): https://gateoverflow.in/topic-exams · full papers: https://gateoverflow.in/previous-years
- NPTEL GATE portal: https://gate.nptel.ac.in/ · exam/mock page: https://gate.nptel.ac.in/exam.html
- NPTEL Compiler Design course outline (IIT Madras): https://archive.nptel.ac.in/content/syllabus_pdf/106106237.pdf
- Compiler Design formula sheet (parsing, SDT, data-flow): https://gate.athash.in/sheets/compiler-design/
- Parsing in GATE: LL(1) and LR conflicts: https://gateguide.co.in/articles/gate-cse-parsing-ll-lr-questions/
- GeeksforGeeks Compiler Design short notes (PDF): https://media.geeksforgeeks.org/wp-content/uploads/20251006150112515643/CD_ShortNotes2025-_compressed.pdf

> Notes are an original synthesis; linked pages are for deeper reading and PYQ practice — no text or questions were copied from them.

---
[← Subject README](README.md) · [← Back to atlas home](../README.md) · [Theory of Computation notes](../07-theory-of-computation/NOTES.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
