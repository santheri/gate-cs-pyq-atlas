# 🧩 Discrete Mathematics — Detailed Study Notes

![Priority S](https://img.shields.io/badge/Priority-S-red) ![Sprint](https://img.shields.io/badge/Sprint-31_Dec_2026-blue) ![Diagnostic](https://img.shields.io/badge/Day_1-22_Dec_Diagnostic-purple) ![Type](https://img.shields.io/badge/Questions-MCQ_%7C_MSQ_%7C_NAT-green)

> [!IMPORTANT]
> **Sprint slot:** Day-1 diagnostic on the night of **22 Dec 2026** (GA + Discrete), then the main Discrete block on **Thursday 31 Dec 2026** in the 23 Dec 2026–3 Jan 2027 full-time sprint. GATE 2027 is a serious attempt; these notes are also built to be reused for GATE 2028, so error-log every miss instead of just reading solutions.

## How to use these notes

1. **Tonight (22 Dec):** Do the diagnostic first, closed-book. Then read only the sections matching your misses and code each error `C` concept, `S` silly, `T` time, `N` never seen.
2. **31 Dec:** Read Must-master sections actively — cover each worked example, redo it, then do topic PYQs timed. Judge every MSQ option independently; one false clause kills the option.
3. **After 3 days:** Redo wrong questions from memory. If you still miss, the concept is not learnt yet, however familiar the solution looks.

> [!TIP]
> PYQ practice: [GATE Overflow topic-wise tests](https://gateoverflow.in/topic-exams) (filter: Graph Theory, Set Theory / Functions, Combinatory, Algebra) and [previous-year papers](https://gateoverflow.in/previous-years). Official-pattern mocks: [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [exam page](https://gate.nptel.ac.in/exam.html). All practice questions in this file are **original**, written in GATE style — they are not PYQs and not copied from any site.

## Topic map

| Tier | Topic | Core skill | Typical GATE shape |
|---|---|---|---|
| 🔴 Must-master | Graph theory | Degree counting, trees, bipartite test, Euler/Hamilton, colouring, matching, planarity | MSQ statement-checks, NAT counts |
| 🔴 Must-master | Sets, relations, functions, posets, lattices | Equivalence vs partial order, Hasse diagrams, counting functions | MSQ, NAT |
| 🔴 Must-master | Combinatorics | Inclusion–exclusion, stars and bars, pigeonhole, derangements | NAT exact counts |
| 🟠 High-yield | Propositional & first-order logic | Equivalences, quantifier negation/order, validity | MCQ/MSQ |
| 🟠 High-yield | Groups & algebraic structures | Order, subgroups, cyclic groups | MSQ |
| 🟡 Good-to-cover | Recurrences & generating functions | Characteristic roots, coefficient extraction | NAT, overlaps Algorithms |

## 🧠 Important concepts in very simple words

Read this first if the detailed sections feel dense. Each idea below is the same concept explained later, just in everyday language.

### ➡️ Implication ($p \rightarrow q$)
- "If $p$, then $q$" is a promise. The promise is broken in only one case: $p$ happens but $q$ does not. If $p$ never happens, the promise was never tested, so it counts as true.
- Analogy: "If it rains, I will bring an umbrella" — you only lied if it rained and you brought no umbrella.

> [!IMPORTANT]
> **Remember this line:** $p \rightarrow q$ is false only for true $\rightarrow$ false, and it equals $\neg p \vee q$ and its contrapositive $\neg q \rightarrow \neg p$ — never its converse $q \rightarrow p$.

### 🔢 Quantifiers ($\forall$ and $\exists$)
- $\forall$ means "for every", $\exists$ means "there is at least one". The order matters: "every student has a favourite subject" is very different from "there is one subject that is every student's favourite".
- To negate (say "not"), flip every quantifier and negate the inside statement.

> [!IMPORTANT]
> **Remember this line:** $\neg\forall x\,P(x) \equiv \exists x\,\neg P(x)$; mixed quantifiers do not commute — $\forall x\exists y$ lets $y$ depend on $x$, $\exists y\forall x$ needs one $y$ for all.

### 🤝 Equivalence relation vs partial order
- An **equivalence relation** groups things that are "the same in some way", like students in the same class — it splits the set into separate groups (classes).
- A **partial order** ranks things where some pairs simply cannot be compared, like tasks where some must come before others but unrelated tasks have no order.

| | Equivalence | Partial order |
|---|---|---|
| Properties | reflexive, symmetric, transitive | reflexive, antisymmetric, transitive |
| Picture | separate groups | a ranking diagram (Hasse) |

> [!IMPORTANT]
> **Remember this line:** Symmetric + transitive does **not** force reflexive — an element related to nothing breaks reflexivity. GATE loves this trap.

### 🧮 Counting relations and functions
- Counting usually means: for each choice point, multiply the number of options. A relation on $n$ elements has $n^2$ pairs, each in or out, so $2^{n^2}$ relations.
- A **function** gives every input exactly one output, like a vending machine button always giving one item. **Injective** = no two inputs share an output; **surjective (onto)** = every output is used at least once.

> [!IMPORTANT]
> **Remember this line:** Functions $m \to n$: total $n^m$, injective $P(n,m)$, onto by inclusion–exclusion. For equal finite sizes, injective $\Leftrightarrow$ surjective.

### 🏔️ Posets and lattices
- A **poset** is a set with a partial ranking; its **Hasse diagram** draws only the immediate "just above" links, larger elements higher.
- A **lattice** is a poset where any two elements have a clear best common upper bound (join) and best common lower bound (meet) — like lcm and gcd for divisors.

> [!IMPORTANT]
> **Remember this line:** Minimal $\ne$ minimum: minimal means nothing is below it; minimum means it is below *everything* (and there can be only one).

### 🔀 Permutations vs combinations
- **Permutation**: order matters, like arranging people in a queue. **Combination**: order does not matter, like choosing a team.
- Ask first: "If I swap two chosen items, is it a new outcome?" Yes → permutation; no → combination.

> [!IMPORTANT]
> **Remember this line:** $\binom{n}{r} = n!/(r!(n-r)!)$; identical repeated items mean divide by the factorials of the repeat counts.

### ⭐ Stars and bars
- This counts ways to split $n$ identical candies among $k$ children, where a child may get zero. Picture candies (stars) separated by dividers (bars); choosing where the bars go gives the count.
- If everyone must get at least one, give one each first, then split the rest.

> [!IMPORTANT]
> **Remember this line:** $x_1+\cdots+x_k=n$ with $x_i \ge 0$ has $\binom{n+k-1}{k-1}$ solutions; upper bounds need inclusion–exclusion on top.

### 🕊️ Pigeonhole principle
- If you put more pigeons than holes, some hole gets at least two pigeons. It sounds too simple, but it proves guarantees.
- Analogy: with 13 people, two must share a birth month — there are only 12 months.

> [!IMPORTANT]
> **Remember this line:** To guarantee a property, answer = (largest selection that still fails) + 1. Think worst case first.

### 🧩 Inclusion–exclusion and derangements
- **Inclusion–exclusion** counts "at least one of these" without double-counting: add the groups, subtract the overlaps counted twice, add back triple overlaps, and so on.
- A **derangement** is a shuffle where nobody gets their own item back, like a Secret Santa where nobody draws their own name.

> [!IMPORTANT]
> **Remember this line:** Derangements: $D(n) = n!\sum_{k=0}^{n} (-1)^k/k!$, values $0,1,2,9,44$ for $n=1..5$.

### 🤲 Handshaking lemma and trees
- In a graph (dots joined by lines), every edge contributes 2 to the total degree (degree = number of lines touching a dot), one at each end.
- A **tree** is a connected graph with no cycles — exactly enough edges to connect everything, none spare, like a road network with only one route between any two towns.

> [!IMPORTANT]
> **Remember this line:** $\sum \deg(v) = 2|E|$, so the number of odd-degree vertices is always even. A tree on $n$ vertices has $n-1$ edges and at least two leaves.

### 🎨 Bipartite graphs and colouring
- A graph is **bipartite** if its vertices split into two groups with every edge going between groups — like students and clubs, edges only between a student and a club.
- **Colouring** assigns colours so neighbours always differ; the chromatic number $\chi$ is the fewest colours needed.

> [!IMPORTANT]
> **Remember this line:** Bipartite $\Leftrightarrow$ no odd cycle $\Leftrightarrow$ 2-colourable. An odd cycle needs 3 colours.

### 🚶 Euler vs Hamilton
- **Euler** is about edges: can you walk using every road exactly once? **Hamilton** is about vertices: can you visit every town exactly once?
- Euler has a simple degree test; Hamilton has no simple test, only sufficient conditions like Dirac's.

> [!IMPORTANT]
> **Remember this line:** Euler circuit needs every vertex even; Euler trail needs exactly two odd vertices. Euler = edges, Hamilton = vertices.

### 🗺️ Planarity and matching
- A **planar** graph can be drawn on paper with no edges crossing, like a map. Euler's formula $V-E+F=2$ links vertices, edges and faces (regions, including the outside).
- A **matching** pairs up vertices with no vertex used twice, like pairing dance partners.

> [!IMPORTANT]
> **Remember this line:** Simple planar: $E \le 3V-6$ (triangle-free: $E \le 2V-4$) — this kills $K_5$ and $K_{3,3}$. In bipartite graphs, max matching = min vertex cover (König).

### 👥 Groups, order and Lagrange
- A **group** is a set with an operation that behaves nicely: you can combine elements, there is a "do nothing" identity, and every element can be undone (inverse).
- The **order** of an element is how many times you must apply it to get back to identity, like turning a dial until it returns to start. A **cyclic** group is generated by repeatedly applying one element.

> [!IMPORTANT]
> **Remember this line:** In $\mathbb{Z}_n$, $\text{ord}(a) = n/\gcd(a,n)$ and there are $\varphi(n)$ generators. Lagrange: subgroup order always divides group order.


---

## 1. Propositional and first-order logic 🟠

**In simple words:** logic is careful true/false reasoning — especially what "if…then" really promises, and how "for every" and "there exists" change meaning when their order changes.

A **proposition** is true or false, never both. Connectives: $\neg$ not, $\wedge$ and, $\vee$ or (inclusive), $\rightarrow$ implies, $\leftrightarrow$ iff. The single most tested fact: $p \rightarrow q$ is false **only** when $p$ is true and $q$ is false. A false hypothesis makes the implication vacuously true.

> [!NOTE]
> **Equivalences to know cold**
> $$p \rightarrow q \equiv \neg p \vee q \equiv \neg q \rightarrow \neg p \quad\text{(contrapositive)}$$
> $$\neg(p \wedge q) \equiv \neg p \vee \neg q, \qquad \neg(p \vee q) \equiv \neg p \wedge \neg q \quad\text{(De Morgan)}$$
> $$p \vee (p \wedge q) \equiv p, \qquad p \wedge (p \vee q) \equiv p \quad\text{(absorption)}$$
> $$p \leftrightarrow q \equiv (p \rightarrow q) \wedge (q \rightarrow p)$$

The **converse** $q \rightarrow p$ and **inverse** $\neg p \rightarrow \neg q$ are equivalent to each other, but **not** to $p \rightarrow q$. GATE loves offering the converse dressed as the contrapositive. A **tautology** is true under every assignment; a **contradiction** under none; anything else is a contingency. To test a claimed equivalence quickly, hunt for one separating assignment instead of building the full truth table — one counterexample settles it.

**Validity of arguments.** An argument is valid if the conclusion is true in every row where all premises are true.

Valid forms:

- **Modus ponens:** $p$, $p\rightarrow q$ ⊢ $q$
- **Modus tollens:** $\neg q$, $p\rightarrow q$ ⊢ $\neg p$

Classic fallacies:

- **Affirming the consequent:** $q$, $p\rightarrow q$ ⊢ $p$
- **Denying the antecedent:** $\neg p$, $p\rightarrow q$ ⊢ $\neg q$

### Quantifiers

$\forall x\, P(x)$: every $x$ in the domain satisfies $P$. $\exists x\, P(x)$: at least one does. Negation flips the quantifier and negates inside:

> [!IMPORTANT]
> $$\neg \forall x\, P(x) \equiv \exists x\, \neg P(x), \qquad \neg \exists x\, P(x) \equiv \forall x\, \neg P(x)$$
> $$\neg \forall x \exists y\, P(x,y) \equiv \exists x \forall y\, \neg P(x,y)$$

**Order matters.** $\forall x \exists y\, (y > x)$ over integers is true (each $x$ gets its own bigger $y$), but $\exists y \forall x\, (y > x)$ is false (no single integer beats all). Same-type quantifiers commute; mixed ones do not. Translating English: "Every student solved some problem" is $\forall x \exists y$; "Some problem was solved by every student" is $\exists y \forall x$ — the second is much stronger.

**Worked example (original).** Negate: "For every real $x$ there is a real $y$ such that $x + y > 0$ and $xy < 0$." Push negation inward, flipping each quantifier: "There exists a real $x$ such that for all real $y$, $x + y \le 0$ **or** $xy \ge 0$." Note $\neg(A \wedge B) = \neg A \vee \neg B$, and strict inequalities become non-strict. Missing either flip is the standard trap.

**PYQ pattern:** tautology checks, quantifier-negation MSQs, English-to-logic translation. **Trap:** $\forall x (P(x) \rightarrow Q(x))$ is not $\forall x P(x) \rightarrow \forall x Q(x)$ in general — actually the former implies the latter, not conversely. Also $\exists x (P(x) \wedge Q(x))$ vs $\exists x P(x) \wedge \exists x Q(x)$: the first is stronger.

**Quick-check:** Is $\neg(p \rightarrow q) \equiv p \wedge \neg q$?

*Answer: yes — an implication fails exactly when the hypothesis holds and the conclusion does not.*

---

## 2. Sets, relations, functions, posets, lattices 🔴

**In simple words:** relations describe how elements are linked, functions map inputs to outputs, and posets/lattices describe rankings where not everything is comparable.

For $|A| = n$: power set $|\mathcal{P}(A)| = 2^n$. Inclusion–exclusion for three sets:

$$|A \cup B \cup C| = |A|+|B|+|C| - |A\cap B|-|B\cap C|-|A\cap C| + |A\cap B\cap C|$$

### Relations

A relation $R$ on $A$ is a subset of $A \times A$. Properties: **reflexive** ($(a,a)\in R$ for all $a$), **symmetric** ($(a,b)\in R \Rightarrow (b,a)\in R$), **antisymmetric** ($(a,b),(b,a)\in R \Rightarrow a=b$), **transitive** ($(a,b),(b,c)\in R \Rightarrow (a,c)\in R$).

> [!NOTE]
> **Counting relations on an $n$-element set**
> | Type | Count | Why |
> |---|---|---|
> | All | $2^{n^2}$ | each of $n^2$ pairs in/out |
> | Reflexive | $2^{n^2-n}$ | diagonal forced in |
> | Symmetric | $2^{n(n+1)/2}$ | diagonal + upper triangle decide |
> | Antisymmetric | $2^n \cdot 3^{n(n-1)/2}$ | per off-diagonal pair: neither, forward, or backward |

An **equivalence relation** is reflexive + symmetric + transitive; it partitions the set into disjoint **equivalence classes**. A **partial order** is reflexive + antisymmetric + transitive. Note symmetric and antisymmetric can coexist (only diagonal pairs, e.g. equality); neither implies the negation of the other. Also, symmetric + transitive does **not** force reflexive: an element related to nothing breaks reflexivity while keeping the other two — a favourite MSQ trap.

**Worked example (original).** On $\{1,\dots,10\}$ define $aRb$ iff $a-b$ is divisible by $3$. This is an equivalence relation with classes $\{1,4,7,10\}, \{2,5,8\}, \{3,6,9\}$ — three classes, sizes $4,3,3$. Number of equivalence relations on $n$ labelled elements is the Bell number ($1,2,5,15,52$ for $n=1..5$); with exactly $k$ classes it is the Stirling number $S(n,k)$.

### Functions

For $f: A \to B$ with $|A|=m$, $|B|=n$: total functions $n^m$; injective $P(n,m) = n!/(n-m)!$ (zero if $m>n$); surjective by inclusion–exclusion:

> [!IMPORTANT]
> $$\text{onto} = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n-k)^m = n!\, S(m,n)$$

**Worked example (original).** Onto functions from a 4-set to a 3-set: $3^4 - \binom31 2^4 + \binom32 1^4 = 81 - 48 + 3 = 36$. Bijective functions between two $n$-sets: $n!$. Composition: if $g \circ f$ is injective then $f$ is injective ($g$ need not be); if $g \circ f$ is surjective then $g$ is surjective ($f$ need not be). For finite sets of equal size, injective $\Leftrightarrow$ surjective $\Leftrightarrow$ bijective — this fails for infinite sets ($f(x)=2x$ on $\mathbb{N}$ is injective, not surjective).

### Posets and lattices

A **poset** is a set with a partial order; draw it as a **Hasse diagram** (cover relations only, larger elements higher). Minimal $\ne$ minimum: a minimum is below everything; a minimal element merely has nothing below it, and there may be several. Same for maximal/maximum. A **lattice** is a poset where every pair has a least upper bound (join $\vee$) and greatest lower bound (meet $\wedge$). Subsets under $\subseteq$ form a lattice (join = union, meet = intersection); divisors under divisibility form a lattice (join = lcm, meet = gcd). A lattice is **bounded** if it has top and bottom, **complemented** if every element has a complement, **distributive** if meet/join distribute over each other (subset and divisor lattices are; the diamond $M_3$ and pentagon $N_5$ are the classic non-distributive shapes).

**PYQ pattern:** classify a given relation (MSQ), count functions of a type (NAT), read properties off a Hasse diagram, decide if a poset is a lattice. **Trap:** checking transitivity only on obvious triples; always test chains through a middle element, and check reflexivity for *every* element including isolated ones.

**Quick-check:** How many symmetric relations on 3 elements?

*Answer: $2^{3\cdot4/2} = 64$.*

---

## 3. Combinatorics and counting 🔴

**In simple words:** counting is mostly deciding three things — does order matter, can items repeat, and are items identical — then multiplying the choices.

Order matters → permutations $P(n,r) = n!/(n-r)!$. Order does not → combinations $\binom{n}{r} = n!/(r!(n-r)!)$. Repeated letters: arrangements of a word with counts $n_1, n_2, \dots$ total $n!/(n_1! n_2! \cdots)$. Circular arrangements of $n$ distinct people: $(n-1)!$; necklaces that flip: $(n-1)!/2$.

> [!NOTE]
> **Stars and bars:** non-negative integer solutions of $x_1+\cdots+x_k = n$ number $\binom{n+k-1}{k-1}$. If each $x_i \ge 1$, substitute $y_i = x_i - 1$ first: $\binom{n-1}{k-1}$. Upper bounds need inclusion–exclusion on top.

**Pigeonhole principle:** $n+1$ items in $n$ boxes force a shared box; generalised, $kn+1$ items force some box with at least $k+1$. To *guarantee* a property, think worst case first: the answer is (largest failing selection) + 1.

**Worked example (original).** A drawer has 6 red, 5 blue, 4 green socks. Minimum draws to guarantee a matching pair: worst case draws one of each colour (3 socks, no pair), so the 4th sock must match something → answer **4**. To guarantee 3 of one colour: worst case $2+2+2=6$, so **7**.

**Inclusion–exclusion** counts "at least one of" / "none of" properties. **Derangements** (no element in its original place): $D(n) = n!\sum_{k=0}^{n} (-1)^k/k!$, values $0,1,2,9,44$ for $n=1..5$, with recurrence $D(n) = (n-1)(D(n-1)+D(n-2))$.

**Worked example (original).** Integers from 1 to 100 divisible by 3 or 5: $\lfloor100/3\rfloor + \lfloor100/5\rfloor - \lfloor100/15\rfloor = 33 + 20 - 6 = 47$. Divisible by neither: $100 - 47 = 53$.

**Binomial theorem** $(x+y)^n = \sum \binom{n}{k} x^{n-k} y^k$; setting $x=y=1$ gives $\sum \binom{n}{k} = 2^n$, and $x=1, y=-1$ gives equal even/odd sums $2^{n-1}$. Catalan numbers $C_n = \frac{1}{n+1}\binom{2n}{n}$ ($1,1,2,5,14,42$) count balanced bracketings, binary tree shapes, triangulations.

**PYQ pattern:** NAT counts where the setup (identical vs distinct, order, repetition, bounds) is the whole question. **Traps:** treating identical items as distinct; forgetting the "at least one" subtraction; stars-and-bars when variables have upper bounds; circular vs linear seating.

**Quick-check:** How many solutions of $x+y+z = 10$ in non-negative integers?

*Answer: $\binom{12}{2} = 66$.*

---

## 4. Graph theory 🔴

**In simple words:** a graph is dots and lines; most questions ask about degrees, cycles, colouring, routes, or whether it can be drawn without crossings.

A simple graph $G=(V,E)$ has no loops or multi-edges. $|E(K_n)| = n(n-1)/2$; $|E(K_{m,n})| = mn$.

> [!IMPORTANT]
> **Handshaking lemma:** $\sum_{v} \deg(v) = 2|E|$. Hence the number of odd-degree vertices is always **even** — an instant impossibility test for degree sequences.

### Trees and connectivity

A **tree** is connected and acyclic; equivalently connected with $n-1$ edges, or acyclic with $n-1$ edges, or a unique path between every pair. A tree on $n \ge 2$ vertices has at least two leaves. Removing an edge disconnects a tree; adding any edge creates exactly one cycle. A connected graph has a spanning tree; a graph with $c$ components and $n$ vertices has at least $n-c$ edges. Labelled trees on $n$ vertices: $n^{n-2}$ (Cayley). A **cut vertex** / **bridge** is one whose removal increases components; trees have every internal vertex a cut vertex and every edge a bridge.

### Bipartite, colouring, matching

**Bipartite** $\Leftrightarrow$ no odd cycle $\Leftrightarrow$ 2-colourable. Chromatic number $\chi$: $\chi(K_n)=n$, $\chi(\text{even cycle})=2$, $\chi(\text{odd cycle})=3$, $\chi(\text{tree})=2$ (if it has an edge), planar graphs $\chi \le 4$, and always $\chi \le \Delta + 1$. A **matching** is a set of edges sharing no vertex; a **vertex cover** touches every edge. In bipartite graphs, König's theorem: max matching size = min vertex cover size. Hall's condition characterises when a matching saturating one side exists.

### Euler vs Hamilton

> [!WARNING]
> **Euler = edges, Hamilton = vertices.** An Euler circuit (every edge exactly once, back to start) exists in a connected graph iff **every vertex has even degree**; an Euler trail (not closed) iff exactly **two** vertices have odd degree. A Hamiltonian cycle visits every vertex exactly once; there is no simple criterion — Dirac's condition ($\deg(v) \ge n/2$ for all $v$, $n\ge3$) is sufficient, not necessary.

### Planarity

Connected planar graph: $V - E + F = 2$ (count the outer face). Simple planar, $V\ge3$: $E \le 3V-6$; triangle-free: $E \le 2V-4$. So $K_5$ ($E=10 > 9$) and $K_{3,3}$ ($E=9 > 8$, bipartite so triangle-free bound applies) are non-planar; Kuratowski: non-planar iff it contains a subdivision of $K_5$ or $K_{3,3}$.

**Worked example (original).** A connected planar simple graph has 12 vertices each of degree 3. Then $E = 12\cdot3/2 = 18$, and $F = 2 - V + E = 2 - 12 + 18 = 8$ faces. Check plausibility: $18 \le 3(12)-6 = 30$ ✓.

**Worked example (original).** Can a simple graph have degree sequence $4,4,3,3,2$? Sum $=16$, so $E=8$; odd-degree count is 2 (even ✓). But the two degree-4 vertices each connect to all others, forcing the degree-2 vertex to have degree at least 2 from them alone — possible only if it connects to exactly those two; then remaining degrees work out. It is graphic. Moral: parity is necessary, not sufficient — sanity-check the extremes.

**PYQ pattern:** degree/edge/vertex counting NATs, "which statements are true" MSQs mixing tree/bipartite/Euler/planar facts, matching size from a diagram. **Traps:** applying $E \le 3V-6$ to non-simple or disconnected graphs; assuming Dirac failing means non-Hamiltonian; forgetting isolated vertices in Euler conditions (ignore them — only edges matter, but the non-trivial part must be connected).

**Quick-check:** What is $\chi$ of a wheel with a 5-cycle rim plus hub?

*Answer: the rim needs 3 colours, and the hub, adjacent to all rim vertices, needs a 4th → $\chi = 4$.*

---

## 5. Algebraic structures and groups 🟠

**In simple words:** a group is a set with a well-behaved operation — combine, do-nothing element, and undo — like clock arithmetic.

A **group** is a set with an associative binary operation, an identity, and inverses for all elements; add commutativity for **abelian**. A **monoid** drops inverses; a **semigroup** drops identity too. $(\mathbb{Z}_n, +)$ is a cyclic abelian group; $(\mathbb{Z}_n^*, \times)$ (units mod $n$) is a group of order $\varphi(n)$.

> [!NOTE]
> **Order of an element** $a$: smallest $k>0$ with $a^k = e$. In $\mathbb{Z}_n$ under addition, $\text{ord}(a) = n/\gcd(a,n)$; generators of $\mathbb{Z}_n$ number $\varphi(n)$. **Lagrange:** subgroup order divides group order — so a group of prime order is cyclic and has no proper non-trivial subgroups.

**Worked example (original).** In $\mathbb{Z}_{12}$, element $8$ has order $12/\gcd(8,12) = 12/4 = 3$ (indeed $8, 4, 0$). Generators: elements coprime to 12, i.e. $1,5,7,11$ — $\varphi(12)=4$ of them. A **homomorphism** preserves the operation, $\phi(ab)=\phi(a)\phi(b)$; it maps identity to identity and inverses to inverses. Cosets of a subgroup partition the group into equal-sized blocks — that is Lagrange's proof idea and a common MSQ.

**PYQ pattern:** order/generator computations, "which of these is a group/subgroup" MSQs. **Trap:** $(\mathbb{Z}_n, \times)$ is not a group for $n>1$ (0 has no inverse; non-units don't either). Matrix groups: invertible matrices under multiplication form a group, all matrices under multiplication do not.

**Quick-check:** What orders can subgroups of a group of order 10 have?

*Answer: $1,2,5,10$ only (Lagrange).*

---

## 6. Recurrences and generating functions 🟡

**In simple words:** a recurrence defines each term from earlier terms; we solve it to get a direct formula for the $n$-th term.

Linear homogeneous recurrence with constant coefficients: solve the characteristic equation. Distinct roots $r_1, r_2$: $a_n = A r_1^n + B r_2^n$. Repeated root $r$: $a_n = (A + Bn) r^n$. Non-homogeneous: particular solution mirrors the forcing term (multiply by $n$ if it collides with a root).

**Worked example (original).** $a_n = 5a_{n-1} - 6a_{n-2}$, $a_0=1$, $a_1=4$. Characteristic $r^2 -5r +6 = (r-2)(r-3)$, so $a_n = A2^n + B3^n$. From initials: $A+B=1$, $2A+3B=4$ → $B=2$, $A=-1$. Hence $a_n = 2\cdot3^n - 2^n$; check $a_2 = 18-4=14$ and recurrence gives $5(4)-6(1)=14$ ✓.

**Generating functions:** $1/(1-x) = \sum x^n$, $1/(1-x)^2 = \sum (n+1)x^n$, $1/(1-ax) = \sum a^n x^n$. Coefficient extraction usually reduces to recognising one of these after partial fractions. This overlaps Algorithms analysis (Master theorem territory), so learn it once, use twice.

**Trap:** initial conditions must match the index you solved for; verify with one extra term, as above.

---

## ⚡ Cheat sheet

| Fact | Formula / test |
|---|---|
| Implication | $p\rightarrow q \equiv \neg p \vee q$; false only T→F |
| Quantifier negation | flip $\forall/\exists$, negate inside |
| Relations on $n$ set | $2^{n^2}$; reflexive $2^{n^2-n}$; symmetric $2^{n(n+1)/2}$ |
| Functions $m\to n$ | $n^m$; injective $P(n,m)$; onto $\sum (-1)^k\binom{n}{k}(n-k)^m$ |
| Equivalence / partial order | R+S+T / R+antisym+T |
| Stars and bars | $x_1+\cdots+x_k=n$, $x_i\ge0$: $\binom{n+k-1}{k-1}$ |
| Derangements | $D(n)=n!\sum (-1)^k/k!$; $0,1,2,9,44$ |
| Handshaking | $\sum\deg = 2\lvert E\rvert$; odd-degree count even |
| Tree | connected, $n-1$ edges, ≥2 leaves, labelled $n^{n-2}$ |
| Bipartite | no odd cycle $\Leftrightarrow$ $\chi \le 2$ |
| Euler circuit / trail | connected + 0 odd / exactly 2 odd |
| Planar | $V-E+F=2$; $E\le3V-6$; triangle-free $E\le2V-4$ |
| König (bipartite) | max matching = min vertex cover |
| Group | ord in $\mathbb{Z}_n$: $n/\gcd(a,n)$; generators $\varphi(n)$; Lagrange divides |
| Recurrence | characteristic roots; repeated root adds factor $n$ |

---

## 🎯 Original practice set (15 questions)

> [!NOTE]
> All questions below are **original**, written for this repo in GATE style. They are not PYQs. Try them timed (≈2 min each), then open each answer.

#### Q1 (MCQ)

Which is logically equivalent to $\neg(p \rightarrow q)$?

- **A.** $\neg p \rightarrow \neg q$
- **B.** $p \wedge \neg q$
- **C.** $\neg p \vee q$
- **D.** $q \rightarrow p$

<details>
<summary>✅ Answer Q1</summary>

**B.** $\neg(p\rightarrow q) \equiv \neg(\neg p \vee q) \equiv p \wedge \neg q$.

</details>

#### Q2 (MSQ)

Over the integers, which statements are true?

- **A.** $\forall x \exists y\ (y > x)$
- **B.** $\exists y \forall x\ (y > x)$
- **C.** $\forall x \exists y\ (x + y = 0)$
- **D.** $\exists y \forall x\ (x + y = x)$

<details>
<summary>✅ Answer Q2</summary>

**A, C, D.** A: take $y=x+1$. B: no largest integer. C: $y=-x$. D: $y=0$ works for all $x$.

</details>

#### Q3 (NAT)

Number of onto functions from a 4-element set to a 3-element set is:

Your answer: ______

<details>
<summary>✅ Answer Q3</summary>

**36.** $3^4 - 3\cdot2^4 + 3\cdot1^4 = 81-48+3$.

</details>

#### Q4 (MCQ)

A relation on $\{1,2,3\}$ is $\{(1,1),(2,2),(1,2),(2,1)\}$. It is:

- **A.** reflexive, symmetric, transitive
- **B.** symmetric and transitive but not reflexive
- **C.** reflexive and transitive but not symmetric
- **D.** an equivalence relation

<details>
<summary>✅ Answer Q4</summary>

**B.** Symmetric ✓, transitive ✓ (check chains through 1, 2), but $(3,3)$ missing so not reflexive — the classic trap.

</details>

#### Q5 (NAT)

Integers from 1 to 200 divisible by 4 or 6 number:

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**67.** $\lfloor200/4\rfloor+\lfloor200/6\rfloor-\lfloor200/12\rfloor = 50+33-16$.

</details>

#### Q6 (MCQ)

Non-negative integer solutions of $x+y+z+w = 7$ number:

- **A.** 84
- **B.** 120
- **C.** 210
- **D.** 330

<details>
<summary>✅ Answer Q6</summary>

**B.** $\binom{7+4-1}{3}=\binom{10}{3}=120$.

</details>

#### Q7 (MSQ)

For a tree on $n \ge 2$ vertices, which are always true?

- **A.** It has $n-1$ edges
- **B.** It is bipartite
- **C.** It has a Hamiltonian cycle
- **D.** It has at least two leaves

<details>
<summary>✅ Answer Q7</summary>

**A, B, D.** A tree has no cycle at all, so no Hamiltonian cycle (for $n\ge2$; a cycle needs a cycle).

</details>

#### Q8 (NAT)

A connected planar simple graph has 10 vertices and 15 edges. Its number of faces is:

Your answer: ______

<details>
<summary>✅ Answer Q8</summary>

**7.** $F = 2 - V + E = 2-10+15$.

</details>

#### Q9 (MCQ)

A connected graph has exactly two vertices of odd degree. Then it has:

- **A.** an Euler circuit
- **B.** an Euler trail that is not a circuit
- **C.** no Euler trail
- **D.** a Hamiltonian cycle necessarily

<details>
<summary>✅ Answer Q9</summary>

**B.** Exactly two odd vertices → open Euler trail between them; Hamiltonicity is not guaranteed.

</details>

#### Q10 (MSQ)

Which graphs are bipartite?

- **A.** $C_6$
- **B.** $C_7$
- **C.** $K_{3,4}$
- **D.** $K_4$

<details>
<summary>✅ Answer Q10</summary>

**A, C.** Even cycle and complete bipartite are bipartite; $C_7$ and $K_4$ contain odd cycles.

</details>

#### Q11 (NAT)

In $\mathbb{Z}_{18}$ under addition, the order of element $12$ is:

Your answer: ______

<details>
<summary>✅ Answer Q11</summary>

**3.** $18/\gcd(12,18)=18/6=3$.

</details>

#### Q12 (MCQ)

A drawer holds 4 red, 4 blue and 4 green gloves. Minimum draws to guarantee three gloves of the same colour:

- **A.** 5
- **B.** 6
- **C.** 7
- **D.** 9

<details>
<summary>✅ Answer Q12</summary>

**C.** Worst case $2+2+2=6$ with no colour reaching three; the 7th forces it.

</details>

#### Q13 (NAT)

If $a_n = 4a_{n-1} - 4a_{n-2}$ with $a_0 = 1$, $a_1 = 4$, then $a_4$ is:

Your answer: ______

<details>
<summary>✅ Answer Q13</summary>

**80.** Characteristic $(r-2)^2$, so $a_n=(A+Bn)2^n$; $A=1$, $(1+B)\cdot2=4\Rightarrow B=1$; $a_4=(1+4)\cdot16=80$. Cross-check by iterating: $a_2=12$, $a_3=32$, $a_4=4(32)-4(12)=80$ ✓.

</details>

#### Q14 (MSQ)

In the poset of divisors of 30 under divisibility, which are true?

- **A.** 1 is the minimum
- **B.** 30 is the maximum
- **C.** 6 and 10 have join 30
- **D.** 6 and 10 have meet 2

<details>
<summary>✅ Answer Q14</summary>

**A, B, C, D.** Join = lcm$(6,10)=30$; meet = gcd$(6,10)=2$; 1 divides all, all divide 30.

</details>

#### Q15 (MCQ)

The chromatic number of a wheel graph whose rim is $C_6$ (plus a hub joined to all rim vertices) is:

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 6

<details>
<summary>✅ Answer Q15</summary>

**B.** Even rim is 2-colourable; hub needs a third colour. (Odd rim would need 4.)

</details>

---

## Revision checklist

- [ ] Re-derive (don't reread) relation/function counts and stars-and-bars variants
- [ ] One-page sheet: graph theorems (handshaking, tree, bipartite, Euler, planar, König)
- [ ] Redo every wrong Day-1 Discrete question after 3 days, then again after a week
- [ ] MSQ drill: judge each option independently, hunt counterexamples
- [ ] Timed topic PYQs: Graph Theory, Combinatory, Set Theory/Functions, Algebra via [GATE Overflow topic tests](https://gateoverflow.in/topic-exams)
- [ ] Error-log every miss with C/S/T/N code

## Sources and further reading

Original synthesis for this repo; concepts cross-checked against the references below. No text copied.

- NPTEL Discrete Mathematics course outline (logic, relations, graph theory coverage): https://archive.nptel.ac.in/content/syllabus_pdf/106108227.pdf
- NPTEL Graph Theory course: https://nptel.ac.in/courses/111106102
- GeeksforGeeks, Equivalence Relations: https://www.geeksforgeeks.org/maths/equivalence-relations/
- GeeksforGeeks, GATE CS Notes (syllabus structure): https://www.geeksforgeeks.org/gate/gate-cs-notes-gq/
- PYQs (topic-wise): https://gateoverflow.in/topic-exams
- Previous-year papers: https://gateoverflow.in/previous-years
- NPTEL GATE portal: https://gate.nptel.ac.in/
- Mocks / exam page: https://gate.nptel.ac.in/exam.html

---
[← Back to subject README](README.md) · [← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
