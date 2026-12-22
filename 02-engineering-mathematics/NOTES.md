# 📐 Engineering Mathematics — Detailed Study Notes

![Priority S](https://img.shields.io/badge/Priority-S-red) ![Sprint](https://img.shields.io/badge/Sprint-31_Dec_2026_+_1_Jan_2027-blue) ![Type](https://img.shields.io/badge/Questions-MCQ_%7C_MSQ_%7C_NAT-green)

> [!IMPORTANT]
> **Sprint slot:** **Thursday 31 Dec 2026 + Friday 1 Jan 2027** in the 23 Dec 2026–3 Jan 2027 full-time sprint (shared with Discrete Maths on 31 Dec and GA on 1 Jan). With Discrete, this completes the official 13-mark mathematics section. Standard types repeat — eigenvalues, Bayes, limits — so learn the types deeply, then stop. Notes are built for reuse toward GATE 2028: error-log every miss.

## How to use these notes

1. **31 Dec:** Linear algebra + probability core (Must-master). Redo each worked example covered, then timed topic PYQs.
2. **1 Jan:** Calculus + distributions table, then a mixed timed set. Memorise the distributions cheat-sheet by writing it from memory twice.
3. **Calculator drill:** NAT arithmetic (exponentials, fractions) is where silly marks leak — practise entering $e^{-2}$, square roots, and fractions fast and accurately.

> [!TIP]
> PYQ practice: [GATE Overflow topic-wise tests](https://gateoverflow.in/topic-exams) (filter: Eigen Value, Conditional Probability / Bayes Theorem, Random Variable / Expectation, Matrix / Rank, Limits / Continuity / Maxima Minima, distributions) and [previous-year papers](https://gateoverflow.in/previous-years). Mocks: [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [exam page](https://gate.nptel.ac.in/exam.html). All practice questions here are **original**, GATE-style — not PYQs, not copied.

## Topic map

| Tier | Topic | Core skill | Typical GATE shape |
|---|---|---|---|
| 🔴 Must-master | Eigenvalues & eigenvectors | Trace/determinant shortcuts, diagonalisation, matrix powers | MCQ/MSQ/NAT |
| 🔴 Must-master | Conditional probability & Bayes | Define events, total probability, posterior | NAT/MCQ |
| 🔴 Must-master | Random variables, expectation, variance | PMF/PDF/CDF conversions, linearity | NAT |
| 🟠 High-yield | Matrices, rank, linear systems | Rank–nullity, consistency vs parameter | MSQ |
| 🟠 High-yield | Limits, continuity, differentiability, maxima/minima | L'Hôpital, endpoints, non-differentiable points | MCQ/NAT |
| 🟠 High-yield | Distributions | Recognise from the story; mean/variance table | NAT |
| 🟡 Good-to-cover | Integration & ODE basics | Symmetry, simple first-order ODEs | MCQ |


---

## 🧠 Important concepts in very simple words

> [!TIP]
> Read this section first if the detailed sections below feel heavy. Each idea here is the same idea explained later, just in everyday words. Then go to the detailed section for the formulas and worked examples.

### 🎯 Eigenvalues and eigenvectors — directions a matrix only stretches

- A matrix (a grid of numbers that moves points around) usually turns an arrow to point in a new direction. An **eigenvector** is a special arrow that does **not** turn — it only gets longer, shorter, or flipped. The **eigenvalue** is simply how much it stretches.
- Mini example: if $Av = 5v$, the arrow $v$ keeps its direction and becomes 5 times as long. If the eigenvalue is $0$, that direction gets squashed flat to nothing.
- Analogy: pushing a rubber sheet — most lines drawn on it tilt, but a few special lines only stretch. Those are the eigenvector directions.

> [!IMPORTANT]
> **Remember this line:** eigenvalues add up to the trace (sum of the diagonal) and multiply to the determinant — check these two before doing any heavy calculation.

### 🔍 Conditional probability and Bayes — updating a guess after seeing a clue

- **Conditional probability** means: "now that I know this clue happened, what is the chance of that?" Knowing the clue shrinks the world you are looking at.
- **Bayes' rule** flips the question around. You may know "if the part came from Machine 2, how often is it defective?" but you want "the part is defective — how likely is Machine 2?" Bayes does that flip, but only after weighing how common each machine was to begin with (that starting share is called the **prior**, meaning "what we believed before the clue").
- Analogy: a medical test can be accurate, yet if the disease is very rare, many positive results are still false alarms. The rarity (prior) matters as much as the test.

| Word | Plain meaning |
|---|---|
| Prior | How likely each cause was before seeing the clue |
| Likelihood | How well each cause explains the clue |
| Posterior | Updated belief after combining prior and clue |

> [!IMPORTANT]
> **Remember this line:** posterior = likelihood × prior, divided by the total chance of the clue — never skip that final division (normalising).

### 🎲 Random variables, expectation and variance — the average and the spread

- A **random variable** is just a number whose value depends on chance, like the number on a die roll or tomorrow's rainfall. **Expectation** (written $E[X]$) is its long-run average if you repeated the experiment many, many times. **Variance** measures how spread out the values are around that average — big variance means wild swings, small variance means predictable.
- Mini example: a fair die averages $3.5$, even though you can never roll $3.5$. The average is a balance point, not a possible result.
- Analogy: expectation is where a seesaw balances; variance tells you how far the weights sit from the middle.

| Type | Values it takes | Chance is given by |
|---|---|---|
| Discrete | Separate values, like 0, 1, 2 heads | A list of probabilities (PMF) |
| Continuous | Any value in a range, like height | Area under a curve (PDF) |

> [!IMPORTANT]
> **Remember this line:** averages always add up, even for dependent quantities — but spreads (variances) only add cleanly when the quantities are independent (one tells you nothing about the other).

### 🧩 Matrices, rank and linear systems — how much real information is there?

- **Rank** counts how many rows of a matrix carry genuinely new information. A row that is just a copy or a multiple of another row adds nothing — like hearing the same rumour twice.
- A system of equations (several equations that must all hold at once) can have no answer, exactly one answer, or endless answers. Which case you are in depends on whether the equations agree with each other and whether there are enough independent equations to pin down every unknown.
- Mini example: $x + y = 2$ and $2x + 2y = 4$ say the same thing twice, so endless pairs $(x, y)$ work. Change the second to $2x + 2y = 5$ and they contradict each other — no answer at all.

> [!IMPORTANT]
> **Remember this line:** compare the rank of $A$ with the rank of $[A \mid b]$ (the matrix with the right-hand side attached) — if they differ, there is no solution, whatever the determinant says.

### 📈 Limits, continuity, differentiability and maxima/minima — zooming in on a graph

- A **limit** asks: "as $x$ gets very close to this point, what value does the function head towards?" It does not care what happens exactly at the point. **Continuous** means the graph has no jump or hole there — you could draw it without lifting your pen. **Differentiable** means the graph is smooth there, with one clear slope and no sharp corner.
- Analogy: $|x|$ (the V-shaped graph) is continuous at $0$ — no break — but it has a sharp corner, so it is not differentiable there. Smooth implies unbroken, but unbroken does not imply smooth.
- For the biggest or smallest value on an interval (a stretch of $x$ values with two ends), check three kinds of places: flat spots, sharp corners, and the two ends themselves.

> [!IMPORTANT]
> **Remember this line:** on a closed interval, always evaluate the endpoints — the maximum very often hides there, not where the derivative is zero.

### 📦 Distributions — ready-made shapes for common chance stories

- A **distribution** is a ready-made recipe that says how likely each outcome is. Instead of deriving everything from scratch, you recognise the story, pick the matching recipe, and read off its average and spread from the table in Section 6.
- Mini examples: counting heads in 10 coin tosses is **binomial** (fixed number of yes/no tries); counting buses arriving in an hour is **Poisson** (rare events in a time window); waiting time for the next bus is **exponential**; a spinner equally likely to stop anywhere is **uniform**; heights clustering around an average form the bell-shaped **normal** curve.
- The exponential distribution is **memoryless**, meaning "having already waited tells you nothing about how much longer" — like a bus service with no timetable memory.

| Story you see | Distribution to pick |
|---|---|
| Fixed tries, success or failure each time | Binomial |
| Count of rare events in an interval | Poisson |
| Waiting time until the next event | Exponential |
| Equally likely anywhere in a range | Uniform |
| Bell curve around an average | Normal |

> [!IMPORTANT]
> **Remember this line:** for Poisson, mean = variance = $\lambda$ — and always check that $\lambda$ matches the time interval the question actually asks about.


---

## 1. Linear algebra: rank and systems 🟠

**In simple words:** rank counts how many equations carry genuinely new information, and that count alone tells you whether a system has no answer, one answer, or endless answers.

**Rank** of a matrix = number of linearly independent rows = number of independent columns = number of non-zero rows after row reduction. Row operations (swap, scale by non-zero, add multiple of one row to another) preserve rank and the solution set of $Ax=b$.

> [!IMPORTANT]
> **Rank–nullity:** for $A$ with $n$ columns, $\text{rank}(A) + \text{nullity}(A) = n$, where nullity = dimension of $\{x : Ax = 0\}$.
>
> **System $Ax=b$** ($n$ unknowns):
> - $\text{rank}(A) \ne \text{rank}([A\mid b])$ → **no solution**
> - $\text{rank}(A) = \text{rank}([A\mid b]) = n$ → **unique solution**
> - $\text{rank}(A) = \text{rank}([A\mid b]) < n$ → **infinitely many**, with $n - \text{rank}$ free parameters

Homogeneous systems ($b=0$) always have the trivial solution; non-trivial solutions exist iff $\text{rank} < n$ (for square $A$: iff $\det A = 0$). Determinant facts:

- $\det(AB)=\det A \det B$
- $\det(kA)=k^n\det A$ for $n\times n$
- $\det(A^T)=\det A$
- Swapping rows flips the sign
- Triangular determinant = product of diagonal entries $A$ invertible $\Leftrightarrow$ $\det A \ne 0$ $\Leftrightarrow$ full rank $\Leftrightarrow$ columns independent.

**Worked example (original).** For which $k$ does $\begin{cases} x + y = 2 \\ 2x + 2y = k \end{cases}$ have solutions? Second row is twice the first on the left, so consistency needs $k = 4$; then rank $=1 < 2$, infinitely many solutions. For $k \ne 4$: no solution. Never a unique solution — the parameter trap in miniature. In bigger systems, row-reduce symbolically and watch where a pivot can vanish; those parameter values are exactly what GATE asks about.

**PYQ pattern:** "for which value(s) of $\lambda$ does the system have no/infinite/unique solution" MSQs. **Trap:** concluding "infinite" from $\det = 0$ alone — $\det=0$ rules out unique, but no-solution is still possible; compare ranks.

**Quick-check:** $A$ is $3\times5$ with rank 2. Nullity $= 5-2 = 3$.

---

## 2. Eigenvalues, eigenvectors, diagonalisation 🔴

**In simple words:** an eigenvector is a direction a matrix only stretches without turning, and the eigenvalue is the stretch factor.

$\lambda$ is an **eigenvalue** of square $A$ if $Av = \lambda v$ for some **non-zero** $v$ (the eigenvector). Eigenvalues are roots of the characteristic polynomial $\det(A - \lambda I) = 0$.

> [!NOTE]
> **The two-second checks** (counting multiplicity):
> $$\sum \lambda_i = \text{tr}(A), \qquad \prod \lambda_i = \det(A)$$
> Triangular/diagonal matrices: eigenvalues are the diagonal entries. $A^k$ has eigenvalues $\lambda^k$; $A^{-1}$ (if it exists) has $1/\lambda$; $A + cI$ has $\lambda + c$; $A^T$ has the same eigenvalues as $A$. Real symmetric $A$: all eigenvalues real, eigenvectors for distinct eigenvalues orthogonal. $\lambda = 0$ is an eigenvalue $\Leftrightarrow$ $A$ singular.

**Worked example (original).** $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$. Trace $7$, determinant $12-2=10$, so $\lambda^2 - 7\lambda + 10 = 0$, giving $\lambda = 5, 2$. Check: $5+2=7$ ✓, $5\cdot2=10$ ✓. Eigenvector for $\lambda=5$: $(A-5I)v=0$ gives $-x + y = 0$, so $v=(1,1)$. For $\lambda=2$: $2x + y = 0$, $v=(1,-2)$. Notice you never expanded a determinant blindly — trace and determinant wrote the quadratic for you. For $2\times2$ this is always the fastest route; for $3\times3$, one eigenvalue is often guessable (try $0, \pm1, \pm2$) or given, and trace/determinant finish the job.

**Diagonalisation:** $A = PDP^{-1}$ with $D$ diagonal iff $A$ has $n$ linearly independent eigenvectors. Distinct eigenvalues guarantee this. A repeated eigenvalue may or may not supply enough eigenvectors — check the eigenspace dimension (geometric multiplicity) against the algebraic multiplicity. Then $A^k = PD^kP^{-1}$ makes matrix powers cheap. **Cayley–Hamilton:** $A$ satisfies its own characteristic polynomial — use it to reduce high powers and to express $A^{-1}$ as a polynomial in $A$.

**Worked example (original).** If $A$ ($3\times3$) has eigenvalues $1, 2, 3$, eigenvalues of $A^2 - 2A + I$ are $1-2+1=0$, $4-4+1=1$, $9-6+1=4$; its determinant is $0\cdot1\cdot4 = 0$, so it is singular. Spectral mapping turns polynomial-of-matrix questions into arithmetic.

**PYQ pattern:** eigenvalues of a transformed matrix, determinant/trace from partial eigenvalue info, diagonalisability MSQs. **Traps:** forgetting multiplicity in trace/determinant; assuming repeated eigenvalue ⇒ not diagonalisable (identity matrix is the counterexample); eigenvector must be non-zero, but $\lambda$ may be zero.

**Quick-check:** Eigenvalues $2, -1, 4$ ⇒ trace $5$, determinant $-8$, $A^{-1}$ eigenvalues $\tfrac12, -1, \tfrac14$.

---

## 3. Calculus: limits, continuity, differentiability, extrema 🟠

**In simple words:** a limit is where the function is heading, continuity means no break in the graph, differentiability means no sharp corner, and extrema hide at flat spots, corners, or endpoints.

Standard limits: $\lim_{x\to0} \frac{\sin x}{x} = 1$, $\lim_{x\to0} \frac{e^x - 1}{x} = 1$, $\lim_{x\to0} \frac{\ln(1+x)}{x} = 1$, $\lim_{x\to\infty} (1 + \tfrac1x)^x = e$. **L'Hôpital:** for $0/0$ or $\infty/\infty$, differentiate numerator and denominator separately (not the quotient rule) — and re-check the form before applying again.

**Continuity** at $a$: limit exists, equals $f(a)$. **Differentiability** implies continuity; converse false ($|x|$ at $0$). Piecewise questions: check left limit, right limit, value; then left derivative vs right derivative.

**Worked example (original).** $\lim_{x\to0} \frac{e^{2x} - 1 - 2x}{x^2}$. L'Hôpital: $\frac{2e^{2x}-2}{2x}$, still $0/0$; again: $\frac{4e^{2x}}{2} \to 2$. (Taylor agrees: $e^{2x} = 1 + 2x + 2x^2 + \cdots$.)

**Maxima/minima on an interval:** candidates are critical points ($f'=0$ or $f'$ undefined) **and endpoints**. Second-derivative test classifies interior critical points but says nothing about endpoints or cusps.

> [!WARNING]
> The classic lost mark: finding $f'=0$ points, declaring the max, and never evaluating the endpoints or the point where $f$ is not differentiable.

**Worked example (original).** Maximise $f(x) = x^3 - 3x$ on $[-2, 2]$. $f' = 3x^2 - 3 = 0$ at $x=\pm1$. Values: $f(-2)=-2$, $f(-1)=2$, $f(1)=-2$, $f(2)=2$. Maximum $2$, attained at both $x=-1$ and the endpoint $x=2$; minimum $-2$ at $x=1$ and $x=-2$.

**Mean value theorem:** if $f$ continuous on $[a,b]$, differentiable on $(a,b)$, some $c$ has $f'(c) = \frac{f(b)-f(a)}{b-a}$. Rolle is the equal-endpoints case. GATE uses these for existence/counting-roots arguments: between two roots of $f$ lies a root of $f'$.

**Integration basics 🟡:** symmetry first — odd function over $[-a,a]$ integrates to $0$, even doubles the half. $\int_0^a f(x)\,dx = \int_0^a f(a-x)\,dx$ (King's property) cracks many definite integrals. Simple ODEs: separable $\frac{dy}{dx} = g(x)h(y)$, and linear first-order via integrating factor $e^{\int P\,dx}$.

**PYQ pattern:** limit NATs, continuity/differentiability of piecewise functions, extrema with endpoints, integral symmetry. **Trap:** applying L'Hôpital to a form that is not indeterminate.

**Quick-check:** $\lim_{x\to0} \frac{\sin 3x}{x} = 3$.

---

## 4. Probability: conditioning and Bayes 🔴

**In simple words:** conditioning means shrinking your world to the cases where the clue happened, and Bayes flips a probability around while respecting how common each cause was to start with.

$P(A \cup B) = P(A) + P(B) - P(A \cap B)$. Conditional: $P(A\mid B) = P(A\cap B)/P(B)$. Independent: $P(A\cap B) = P(A)P(B)$ — independence is about the product rule, not about disjointness (disjoint non-trivial events are strongly *dependent*: one occurring kills the other).

> [!IMPORTANT]
> **Total probability & Bayes.** If $A_1,\dots,A_n$ partition the sample space:
> $$P(B) = \sum_i P(B\mid A_i)P(A_i), \qquad P(A_i \mid B) = \frac{P(B\mid A_i)P(A_i)}{P(B)}$$
> Recipe: name the causes $A_i$ (priors), name the evidence $B$, write every $P(B\mid A_i)$, then normalise. Skipping the normalisation is the #1 Bayes error.

**Worked example (original).** A workshop has two machines: M1 makes 70% of parts with 2% defective; M2 makes 30% with 5% defective. A random part is defective; probability it came from M2? $P(D) = 0.7(0.02) + 0.3(0.05) = 0.014 + 0.015 = 0.029$. Posterior $= 0.015/0.029 \approx 0.517$. Despite making fewer parts, M2 is the likelier source — base rates versus likelihoods, exactly what Bayes balances.

**PYQ pattern:** two/three-cause Bayes NATs, conditional probability with dice/cards/urns (without replacement changes denominators). **Traps:** swapping $P(A\mid B)$ and $P(B\mid A)$; treating "given at least one head" as "given first is head".

**Quick-check:** Two fair coins, given at least one head, P(both heads) $= 1/3$, not $1/2$.

---

## 5. Random variables, expectation, variance 🔴

**In simple words:** expectation is the long-run average value, and variance is how wildly the values swing around that average.

Discrete: PMF $p(x)=P(X=x)$, $\sum p = 1$. Continuous: PDF $f \ge 0$, $\int f = 1$, $P(a\le X\le b) = \int_a^b f$; a single point has probability $0$. CDF $F(x)=P(X\le x)$ works for both; $f = F'$ where smooth.

> [!NOTE]
> $$E[X] = \sum x\,p(x) \ \text{or}\ \int x f(x)\,dx, \qquad \text{Var}(X) = E[X^2] - (E[X])^2$$
> $$E[aX+b] = aE[X]+b, \qquad \text{Var}(aX+b) = a^2\text{Var}(X)$$
> $E[X+Y] = E[X]+E[Y]$ **always** (even dependent). $\text{Var}(X+Y) = \text{Var}X + \text{Var}Y + 2\text{Cov}(X,Y)$; the covariance term vanishes under independence.

**Worked example (original).** $X$ takes values $0,1,2$ with probabilities $0.2, 0.5, 0.3$. $E[X] = 0 + 0.5 + 0.6 = 1.1$. $E[X^2] = 0 + 0.5 + 1.2 = 1.7$. Var $= 1.7 - 1.21 = 0.49$, so SD $= 0.7$.

**Worked example (original).** PDF $f(x) = cx$ on $[0,2]$. Normalise: $\int_0^2 cx\,dx = 2c = 1 \Rightarrow c = \tfrac12$. $E[X] = \int_0^2 x\cdot\tfrac{x}{2}dx = \tfrac{1}{2}\cdot\tfrac{8}{3} = \tfrac43$. $P(X>1) = \int_1^2 \tfrac{x}{2}dx = \tfrac34$.

**Statistics basics:** sample mean $\bar{x}$, median, mode; variance of data $= \overline{x^2} - \bar{x}^2$; correlation coefficient in $[-1,1]$, regression slope $= r\,\sigma_y/\sigma_x$. Covariance zero does not imply independence (except jointly normal).

**PYQ pattern:** find $c$ then a probability/expectation; expectation of a function $E[g(X)]$ (compute directly, don't plug $E[X]$ into $g$ — $E[X^2] \ne (E[X])^2$). **Trap:** Var of a sum of dependent variables; SD scaling ($|a|$, not $a^2$).

**Quick-check:** If Var$(X)=4$, Var$(3X-5) = 36$, SD $=6$.

---

## 6. Distributions 🟠

**In simple words:** a distribution is a ready-made recipe for a familiar chance story — recognise the story, pick the recipe, and read off its average and spread.

Recognise the story:

- Fixed trials with success/failure → **binomial**
- Count of rare events in an interval → **Poisson**
- Waiting time for a Poisson event → **exponential**
- Equally likely over an interval → **uniform**
- Bell curve with $\mu,\sigma$ → **normal**

| Distribution | PMF / PDF | Mean | Variance | Signature |
|---|---|---|---|---|
| Binomial$(n,p)$ | $\binom{n}{k}p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ | $n$ independent trials |
| Poisson$(\lambda)$ | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ | $\lambda$ | mean = variance |
| Uniform$(a,b)$ | $1/(b-a)$ on $[a,b]$ | $(a+b)/2$ | $(b-a)^2/12$ | flat density |
| Exponential$(\lambda)$ | $\lambda e^{-\lambda x}$, $x\ge0$ | $1/\lambda$ | $1/\lambda^2$ | memoryless |
| Normal$(\mu,\sigma^2)$ | bell curve | $\mu$ | $\sigma^2$ | 68–95–99.7 rule |

> [!IMPORTANT]
> **Memoryless (exponential):** $P(X > s+t \mid X > s) = P(X > t)$. Elapsed waiting gives no information. **Normal:** standardise $Z = (X-\mu)/\sigma$; $P(|Z|<1)\approx0.683$, $P(|Z|<2)\approx0.954$, $P(|Z|<3)\approx0.997$; symmetry gives $P(X>\mu)=0.5$.

**Worked example (original).** Calls arrive as Poisson with mean 2 per minute. P(no calls in a minute) $= e^{-2} \approx 0.135$. P(at least one) $= 1 - e^{-2} \approx 0.865$. If instead waiting time between calls is exponential with mean $0.5$ min ($\lambda=2$), P(wait $>1$ min given already waited $0.5$) $= P(\text{wait} > 0.5) = e^{-1} \approx 0.368$ by memorylessness.

**Worked example (original).** $X \sim$ Binomial$(10, 0.3)$: mean $3$, variance $10(0.3)(0.7)=2.1$. $P(X=0) = 0.7^{10} \approx 0.028$. "At least one success" is almost always $1 - P(0)$ — compute the complement.

**PYQ pattern:** plug into the table, one complement trick, memoryless twist, normal symmetry. **Traps:** Poisson $\lambda$ must match the interval asked (rate per hour vs per 10 minutes); exponential parameter conventions ($\lambda$ rate vs mean $1/\lambda$ — read the question's definition).

**Quick-check:** Uniform$(0,6)$: mean $3$, variance $36/12=3$, $P(X>4)=1/3$.

---

## ⚡ Cheat sheet

| Fact | Formula / test |
|---|---|
| Rank–nullity | rank + nullity = number of columns |
| System $Ax=b$ | ranks differ → none; equal $=n$ → unique; equal $<n$ → infinite |
| Eigen checks | $\sum\lambda = \text{tr}A$; $\prod\lambda = \det A$; triangular ⇒ diagonal |
| Spectral mapping | $A^k$: $\lambda^k$; $A^{-1}$: $1/\lambda$; $A+cI$: $\lambda+c$ |
| Diagonalisable | $n$ independent eigenvectors; distinct $\lambda$ ⇒ yes |
| Limits | $\sin x/x$, $(e^x-1)/x$, $\ln(1+x)/x \to 1$; L'Hôpital only $0/0$, $\infty/\infty$ |
| Extrema | critical points **+ endpoints + non-differentiable points** |
| Bayes | posterior $=$ likelihood × prior $/$ total probability |
| Expectation | linear always; Var$(X)=E[X^2]-(E X)^2$; Var$(aX+b)=a^2$Var$X$ |
| Binomial / Poisson | mean $np$, var $np(1-p)$ / mean $=$ var $=\lambda$ |
| Uniform / Exponential | mean $(a+b)/2$, var $(b-a)^2/12$ / mean $1/\lambda$, memoryless |
| Normal | $Z=(X-\mu)/\sigma$; 68–95–99.7 |

---

## 🎯 Original practice set (15 questions)

> [!NOTE]
> All questions below are **original**, written for this repo in GATE style. They are not PYQs. Timed: ≈2 min each.

#### Q1 (MCQ)
A $3\times3$ matrix has eigenvalues $2, -1, 3$.

Its trace and determinant are:

- **A.** 4 and $-6$
- **B.** 4 and 6
- **C.** 6 and $-6$
- **D.** $-4$ and $-6$

<details>
<summary>✅ Answer Q1</summary>

**A.** Sum $2-1+3=4$; product $2\cdot(-1)\cdot3=-6$.

</details>

#### Q2 (NAT)
$A$ is $4\times7$ with rank 3.

Nullity of $A$ is:

Your answer: ______

<details>
<summary>✅ Answer Q2</summary>

**4.** Nullity $=$ columns $-$ rank $=7-3$.

</details>

#### Q3 (MSQ)
For square $A$, which are equivalent to "$A$ is invertible"?

- **A.** $\det A \ne 0$
- **B.** $0$ is not an eigenvalue
- **C.** $Ax=0$ has a non-trivial solution
- **D.** rank$(A)=n$

<details>
<summary>✅ Answer Q3</summary>

**A, B, D.** C is the opposite: invertible means only the trivial solution.

</details>

#### Q4 (MCQ)
Eigenvalues of the matrix below are:

$$\begin{pmatrix}5&2&0\\0&-1&7\\0&0&3\end{pmatrix}$$

- **A.** 5, 2, 7
- **B.** 5, $-1$, 3
- **C.** 5, 3, 0
- **D.** cannot tell without expansion

<details>
<summary>✅ Answer Q4</summary>

**B.** Upper triangular ⇒ eigenvalues are diagonal entries.

</details>

#### Q5 (NAT)
Evaluate the limit:

$$\lim_{x\to0} \dfrac{\sin 5x}{2x}$$

Your answer: ______

<details>
<summary>✅ Answer Q5</summary>

**2.5.** $\frac{\sin 5x}{2x} = \frac52\cdot\frac{\sin 5x}{5x} \to \frac52$.

</details>

#### Q6 (MCQ)
$f(x)=|x-1|$ on $[0,3]$.

Maximum and minimum values are:

- **A.** 2 and 0
- **B.** 1 and 0
- **C.** 2 and 1
- **D.** 3 and 0

<details>
<summary>✅ Answer Q6</summary>

**A.** $f(0)=1$, $f(1)=0$ (cusp, minimum), $f(3)=2$ (endpoint maximum).

</details>

#### Q7 (NAT)
Evaluate the integral:

$$\int_{-2}^{2} x^3\,dx$$

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

**0.** Odd integrand over symmetric interval.

</details>

#### Q8 (MCQ)
Bag I (chosen with prob. 0.6) has 10% red balls; Bag II (prob. 0.4) has 30% red.

A red ball is drawn. P(it came from Bag II) is nearest:

- **A.** 0.40
- **B.** 0.50
- **C.** 0.67
- **D.** 0.75

<details>
<summary>✅ Answer Q8</summary>

**C.** $P(R)=0.6(0.1)+0.4(0.3)=0.06+0.12=0.18$; posterior $=0.12/0.18=2/3\approx0.67$.

</details>

#### Q9 (NAT)
$X$ takes $1,2,3$ with probabilities $0.5,0.3,0.2$.

$E[X]$ is:

Your answer: ______

<details>
<summary>✅ Answer Q9</summary>

**1.7.** $1(0.5)+2(0.3)+3(0.2)=0.5+0.6+0.6$.

</details>

#### Q10 (MCQ)
If Var$(X)=9$, then Var$(2X+7)$ equals:

- **A.** 18
- **B.** 25
- **C.** 36
- **D.** 43

<details>
<summary>✅ Answer Q10</summary>

**C.** Var$(2X+7)=4\cdot9=36$; the $+7$ does nothing.

</details>

#### Q11 (NAT)
$X\sim$ Binomial$(8, 0.5)$.

$P(X=8)$ is (as a decimal):

Your answer: ______

<details>
<summary>✅ Answer Q11</summary>

**0.00390625.** $(0.5)^8 = 1/256 \approx 0.0039$.

</details>

#### Q12 (MSQ)
$X\sim$ Poisson$(4)$.

Which are true?

- **A.** $E[X]=4$
- **B.** Var$(X)=4$
- **C.** $P(X=0)=e^{-4}$
- **D.** $P(X<0)>0$

<details>
<summary>✅ Answer Q12</summary>

**A, B, C.** Poisson mean = variance $=\lambda$; $P(0)=e^{-\lambda}$; support is non-negative integers.

</details>

#### Q13 (MCQ)
Waiting time is exponential with mean 10 min.

Given 6 min already waited, P(waiting at least 10 more min) equals:

- **A.** $e^{-1.6}$
- **B.** $e^{-1}$
- **C.** $e^{-0.6}$
- **D.** $0.4$

<details>
<summary>✅ Answer Q13</summary>

**B.** Memoryless: $P(\text{extra} \ge 10) = e^{-10/10}=e^{-1}$.

</details>

#### Q14 (NAT)
$X\sim$ Uniform$(2,8)$.

$P(X>5)$ is:

Your answer: ______

<details>
<summary>✅ Answer Q14</summary>

**0.5.** Length above 5 is 3 out of total length 6.

</details>

#### Q15 (MSQ)
$X\sim$ Normal$(50, 25)$ (mean 50, variance 25).

Which are true?

- **A.** $P(X>50)=0.5$
- **B.** SD is 25
- **C.** $P(45<X<55)\approx0.683$
- **D.** $P(X=50)=0.5$

<details>
<summary>✅ Answer Q15</summary>

**A, C.** SD $=\sqrt{25}=5$, so $45$–$55$ is $\mu\pm\sigma$ ≈ 68.3%. Continuous: $P(X=50)=0$.

</details>

---

## Revision checklist

- [ ] Write the distributions table (mean/variance) from memory, twice, on different days
- [ ] 10 eigenvalue + 10 Bayes PYQs timed; check trace/determinant before expanding
- [ ] Rank/system parameter questions: always compare rank$(A)$ vs rank$([A\mid b])$
- [ ] Extrema drill: endpoints + cusps every time
- [ ] Calculator drill for NAT arithmetic ($e^{-x}$, fractions, roots)
- [ ] Topic PYQs via [GATE Overflow topic tests](https://gateoverflow.in/topic-exams); error-log every miss

## Sources and further reading

Original synthesis for this repo; concepts cross-checked against the references below. No text copied.

- GeeksforGeeks, Eigenvalues and Eigenvectors: https://www.geeksforgeeks.org/engineering-mathematics/eigen-values/
- GeeksforGeeks, Bayes's Theorem for Conditional Probability: https://www.geeksforgeeks.org/maths/bayess-theorem-for-conditional-probability/
- GeeksforGeeks, GATE CS Notes (syllabus structure): https://www.geeksforgeeks.org/gate/gate-cs-notes-gq/
- PYQs: https://gateoverflow.in/topic-exams · https://gateoverflow.in/previous-years
- NPTEL GATE portal / mocks: https://gate.nptel.ac.in/ · https://gate.nptel.ac.in/exam.html

---
[← Back to subject README](README.md) · [← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
