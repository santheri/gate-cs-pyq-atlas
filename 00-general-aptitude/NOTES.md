# 🎯 General Aptitude — Detailed Study Notes

![Priority S](https://img.shields.io/badge/Priority-S-red) ![Marks](https://img.shields.io/badge/Marks-15_fixed-brightgreen) ![Sprint](https://img.shields.io/badge/Sprint-Daily_+_1_Jan_2027-blue)

> [!IMPORTANT]
> **Sprint slot:** a short GA set **daily** through the 23 Dec 2026–3 Jan 2027 sprint, with the main block on **Friday 1 Jan 2027**; GA is also half of the Day-1 diagnostic on the night of **22 Dec 2026**. GA is 10 questions, 15 marks, every year — the cheapest marks per hour in the paper. Speed and accuracy beat depth here.

## How to use these notes

Do one timed 10-question set daily; never spend over ~3 minutes on a single 2-mark GA question while core NATs wait. Log silly arithmetic slips separately (`S` code) — in GA, silliness is the main opponent. All practice questions below are **original**, GATE-style. PYQs: [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years). Mocks: [NPTEL GATE portal](https://gate.nptel.ac.in/) · [exam page](https://gate.nptel.ac.in/exam.html).

## Topic map

| Tier | Topic | Core skill |
|---|---|---|
| 🔴 Must-master | Percentages, ratio, profit/loss, mixtures | Successive change, alligation |
| 🔴 Must-master | Time, speed, distance, work | Relative speed, combined rates, units |
| 🔴 Must-master | Data interpretation | Read charts/tables, two linked questions |
| 🟠 High-yield | Series, sequences, averages | Pattern spotting, AP/GP sums |
| 🟠 High-yield | Logical reasoning | Seating/ordering tables, syllogisms, Venn |
| 🟠 High-yield | English grammar, vocabulary, reading | Elimination, inference discipline |
| 🟡 Good-to-cover | Spatial aptitude | Folding, rotation, mirroring, nets |
| 🟡 Good-to-cover | GA probability/counting | Dice/cards, simple permutations |


---

## 🧠 Important concepts in very simple words

> [!TIP]
> Read this section first if the detailed sections below feel heavy. Each idea here is the same idea explained later, just in everyday words. Then go to the detailed section for the formulas and worked examples.

### 💯 Percentages, ratio, profit/loss and mixtures — always ask "percent of what?"

- A **percentage** is just a fraction out of 100, and every percentage is a percentage **of something**. Most GA mistakes happen because that "something" quietly changes. A price that rises 20% and then falls 20% does not return to the start, because the fall is 20% of the new, bigger price.
- A **ratio** like $3:5$ means "for every 3 of this, there are 5 of that" — the real amounts are $3k$ and $5k$ for some common multiplier $k$. **Profit percent** is always counted on the cost price (what the seller paid), not the selling price, unless the question says otherwise.
- **Mixtures:** when you blend two liquids of different strengths, the final strength sits between the two, closer to whichever liquid you poured more of.

> [!IMPORTANT]
> **Remember this line:** successive percentage changes multiply — $+20\%$ then $-20\%$ is $1.2 \times 0.8 = 0.96$, a net 4% loss, never zero.

### 🚆 Time, speed, distance and work — rates are what add up

- **Speed** is distance covered per unit time. When two things move towards each other, their speeds add; when one chases the other in the same direction, only the difference matters.
- **Work** questions are the same idea in disguise: if A alone needs 12 days, A does $\frac{1}{12}$ of the job per day. That daily fraction is A's **rate**, and rates are what you add when people work together — never add the days themselves.
- Analogy: two taps filling one tank — you add how fast each tap pours, not how long each would take alone.

| Situation | What to add or subtract |
|---|---|
| Moving towards each other | Add the speeds |
| Chasing in the same direction | Subtract the speeds |
| Working together | Add the rates ($1/\text{days}$ each) |
| Pipe emptying while another fills | Subtract the emptying rate |

> [!IMPORTANT]
> **Remember this line:** average speed over equal distances is $\frac{2ab}{a+b}$, not $\frac{a+b}{2}$ — the slow leg eats more time, so it drags the average down.

### 📊 Data interpretation — read the chart before touching the numbers

- **Data interpretation** (DI) questions give you a chart or table and ask questions about it. The maths is usually easy; the trap is reading the wrong number, the wrong year, or the wrong base for a percentage.
- Read the title, the axis labels, and the units first. Then estimate: if the options are far apart, rough rounding gets you the answer faster and more safely than exact division.
- Mini example: in a pie chart the full circle is 100%, so each percent is $3.6°$ — a $108°$ slice is $108 / 3.6 = 30\%$.

> [!IMPORTANT]
> **Remember this line:** in DI, decide the base of every percentage (this year vs last year, part vs total) before calculating — that choice is the whole question.

### 🔢 Series, sequences and averages — find the rule, then test it on every term

- A **series** question shows numbers in a row and asks for the next one. There is always a rule; your job is to spot it. Look first at the gaps between neighbouring terms, then at how those gaps themselves change, then at ratios (each term divided by the previous one).
- An **average** is the total shared equally. When a member joins, leaves, or is replaced, do not wrestle with the average directly — rebuild the total, adjust it, and divide again.
- Mini example: $3, 7, 13, 21, 31$ has gaps $4, 6, 8, 10$ growing by 2, so the next gap is 12 and the next term is 43.

> [!IMPORTANT]
> **Remember this line:** a pattern is only believable if it explains **every** given term, not just the first two or three.

### 🧠 Logical reasoning — it must hold in every possible picture

- **Logical reasoning** questions ask what **must** be true, not what could be true. "All poets are dreamers" puts every poet inside the dreamer circle, but says nothing about dreamers who are not poets — the arrow does not reverse.
- Draw it. For seating and ordering, a small grid beats holding clues in your head. For "all / some / none" statements, draw overlapping circles (a **Venn diagram**) and try to build one picture where the conclusion fails — if you can, the conclusion is not forced.
- Mini example: all engineers are graduates, so at least those graduates are engineers — but nothing forces any engineer to be a musician just because some graduates are.

> [!IMPORTANT]
> **Remember this line:** one counterexample picture kills a "must be true" option — hunt for it before you commit.

### 📖 English grammar, vocabulary and reading — meaning first, options second

- **Grammar** questions usually test one small thing: does the verb match its real subject? Ignore the words stuffed in between — in "the list of names is…", the subject is "list" (singular), not "names".
- **Vocabulary** in context: read the sentence, predict the meaning and the mood (positive or negative) of the missing word, and only then look at the options. Contrast words like *however* and *yet* flip the mood; cause words like *because* keep it.
- **Reading comprehension:** the correct option is a rewording of something the passage actually supports. Options that are true in real life but never stated, or that use extreme words like *always* and *never*, are almost always traps.

> [!IMPORTANT]
> **Remember this line:** predict your own answer from the sentence or passage first, then match it to the options — do not let the options think for you.


---

## 1. Percentages, ratio, profit/loss, mixtures 🔴

**In simple words:** every percentage is a percentage of something — name that base first, and remember that successive changes multiply rather than add.

Percentage change $= \frac{\text{change}}{\text{original}} \times 100$ — always divide by the **original**, the single most common GA slip. Successive changes multiply: $+a\%$ then $+b\%$ gives factor $(1+\tfrac{a}{100})(1+\tfrac{b}{100})$, i.e. net $a + b + \frac{ab}{100}$ percent (signs included). So $+20\%$ then $-20\%$ nets $20 - 20 - 4 = -4\%$, not zero.

> [!NOTE]
> **Speed tricks:** $x\%$ of $y$ = $y\%$ of $x$ (pick the easier). Convert common percents to fractions: $12.5\% = 1/8$, $16\tfrac23\% = 1/6$, $37.5\% = 3/8$, $62.5\% = 5/8$. If A is $r\%$ more than B, B is $\frac{r}{100+r}\times100\%$ less than A.

**Ratio:** $a:b = 3:5$ means $a=3k$, $b=5k$ — introduce $k$ and let equations do the work. Chain ratios through a common term (LCM). **Profit/loss** is always on cost price unless stated: SP $=$ CP $\times (1 \pm \frac{\%}{100})$. Marked price with discount: SP $=$ MP $\times (1 - \frac{d}{100})$; successive discounts multiply like successive percents.

**Mixtures/alligation:** mixing quantities $q_1, q_2$ with values $v_1, v_2$ gives mean $\frac{q_1v_1+q_2v_2}{q_1+q_2}$; inversely, $\frac{q_1}{q_2} = \frac{v_2 - \text{mean}}{\text{mean} - v_1}$ (cross differences).

**Worked example (original).** A price rises 25%, then falls 20%. Net factor $1.25 \times 0.80 = 1.00$ — back to start. (Check with formula: $25 - 20 - \frac{25\cdot20}{100} = 0$ ✓.)

**Worked example (original).** Mix 30%-acid and 50%-acid solutions to get 40 litres of 42% acid. Ratio $= (50-42):(42-30) = 8:12 = 2:3$, so 16 L of the first, 24 L of the second.

**Trap:** "percent of what?" — re-read the base every time, especially in DI.

## 2. Time, speed, distance, work 🔴

**In simple words:** speeds and work-rates are what add up when things move or work together; times and days never add directly.

$\text{speed} = \text{distance}/\text{time}$. Convert once, early: km/h $\times \frac{5}{18}$ = m/s; m/s $\times \frac{18}{5}$ = km/h. **Relative speed:** same direction subtract, opposite add. Train crossing a pole: distance = train length; crossing a platform: length + platform. Boats: downstream $=$ boat $+$ stream, upstream $=$ boat $-$ stream.

**Average speed** over equal distances is the harmonic mean $\frac{2ab}{a+b}$, never the arithmetic mean. Over equal times it is the arithmetic mean.

**Work:** if A finishes in $a$ days, rate $= 1/a$ per day; combined rate $= 1/a + 1/b$; time $= \frac{ab}{a+b}$. Pipes filling/emptying: sign the rates. Efficiency ratios invert time ratios.

**Worked example (original).** A does a job in 12 days, B in 18. Together: rate $\frac1{12}+\frac1{18}=\frac{5}{36}$, time $= 36/5 = 7.2$ days. If they work together 4 days then A leaves, done $= 4\cdot\frac5{36}=\frac59$; remaining $\frac49$ at B's rate $\frac1{18}$ takes $8$ days.

**Worked example (original).** Go 60 km at 30 km/h, return at 60 km/h. Times 2 h + 1 h; average $= 120/3 = 40$ km/h $= \frac{2\cdot30\cdot60}{90}$ ✓, not 45.

**Trap:** units (minutes vs hours) and "average speed" arithmetic-mean bait.

## 3. Averages, series, sequences 🟠

**In simple words:** work with totals instead of averages, and test any series pattern against every given term before trusting it.

Average $=$ total/count; a new member shifts the total, work with totals not averages. Weighted average as in mixtures. AP: $a_n = a + (n-1)d$, sum $= \frac{n}{2}(2a + (n-1)d)$. GP: $a_n = ar^{n-1}$, sum $= a\frac{r^n-1}{r-1}$; infinite GP ($|r|<1$): $\frac{a}{1-r}$.

**Series pattern hunting (in order):** differences, second differences, ratios, $\times k \pm c$ alternation, squares/cubes $\pm$ small, interleaved subsequences, prime/composite patterns. Check two candidate rules against all terms before committing.

**Worked example (original).** $3, 7, 13, 21, 31, \dots$ Differences $4,6,8,10$ increase by 2, so next difference 12 → next term $43$. (Formula $n^2+n+1$ also fits.)

**Worked example (original).** Average of 5 numbers is 18; one number 30 is replaced by 12. Total drops by 18, new average $= 18 - 18/5 = 14.4$.

## 4. Data interpretation 🔴

**In simple words:** read the title, axes, and units first, estimate when options are far apart, and pin down the base of every percentage.

Read title, axes, units, and footnotes before computing anything. Two questions usually share one dataset — extract the needed numbers once, in a small table. Estimate first: if options are far apart, rounding is faster and safer than exact division. Percentage questions in DI almost always hinge on choosing the right base (this year vs last year, part vs total). Pie chart: $1\% = 3.6°$; convert angles to percents by dividing by 3.6.

**Trap:** options that are true readings of the chart but answer a different question (growth vs value, share vs count).

## 5. Logical reasoning 🟠

**In simple words:** a conclusion counts only if it holds in every picture consistent with the statements — one counterexample diagram kills it.

**Seating/ordering:** draw the grid, place fixed clues first, propagate; keep "possible" sets rather than guessing. **Syllogisms:** draw Venn regions; "all A are B" does not give "all B are A"; "some" means at least one. A conclusion must hold in *every* diagram consistent with the statements — one counterexample diagram kills it. **Statement sufficiency:** test each statement alone before combining. **Analogy:** name the relation in words ("tool : user", "part : whole") then match direction.

**Worked example (original).** All poets are dreamers; some dreamers are painters. Must some poets be painters? No — the painter-dreamers could be entirely non-poets. Venn counterexample settles it in seconds.

## 6. English: grammar, vocabulary, reading 🟠

**In simple words:** find the real subject for grammar, predict the missing word's meaning and mood for vocabulary, and pick only what the passage actually supports for reading.

**Grammar hotspots:**

- Subject–verb agreement (ignore intervening phrases: "the list of items *is*…")
- Tense consistency
- Articles (a/an by sound; "the" for specific/unique)
- Prepositions in fixed phrases
- Pronoun case
- Parallel structure in lists
- Modifiers next to what they modify
- "Each/everyone" is singular
- "Neither…nor" agrees with the nearer subject

**Vocabulary in context:** use the sentence's logic (contrast words like *however*, cause words like *because*) to predict the needed meaning/polarity before looking at options; eliminate options with wrong polarity first. Idioms are tested in context, not as dictionary recall.

**Reading comprehension:** read the question stems first, then the passage with a purpose. Correct options are paraphrases supported by the text; wrong ones are (i) true in real life but not stated, (ii) stated but not answering the question, (iii) too extreme (*always, never, only*), (iv) reversed cause/effect. Inference = must be true given the passage, not merely plausible.

**Narrative sequencing:** find the opener (no dangling pronoun/reference), then follow pronoun and connector chains.

**Worked example (original).** "The committee, despite its many disagreements, ___ reached a decision."

Options:

- *have*
- *has*
- *are*
- *were*

Subject is "committee" (singular collective here, and "its" confirms) → **has**.

## 7. Spatial aptitude 🟡

**In simple words:** follow one distinctive feature — a hole, a corner, a face — through the fold or rotation instead of trying to picture the whole figure at once.

- **Paper folding/cutting:** track holes through folds in reverse — each unfold mirrors the holes across the fold line; count multiplies by 2 per fold (minus overlaps on the fold).
- **Rotation:** mark one distinctive corner/feature and follow it; mirroring flips left–right, not top–bottom.
- **Cube nets:** opposite faces are separated by one square in a straight run; check each option's adjacency against that.
- **Counting figures:** count systematically by size (smallest first) to avoid double-counting.

**Speed trick:** eliminate options by a single feature (one hole position, one face adjacency) instead of visualising the whole figure.

## 8. GA probability and counting 🟡

**In simple words:** probability here is favourable outcomes divided by total outcomes, and "at least one" is almost always easier as one minus "none".

$P = \frac{\text{favourable}}{\text{total}}$ for equally likely outcomes. Dice sums: total 36 outcomes; sum $s$ counts follow $1,2,3,4,5,6,5,4,3,2,1$ for $s=2..12$. Cards: 52 total, 4 suits, 13 ranks, 12 face cards. "At least one" → complement. Simple permutations $\binom{n}{r}$ / $P(n,r)$ as in Discrete notes.

> [!WARNING]
> **Time discipline:** GA rewards the first 90 seconds per question. If a 2-mark question is not cracking, mark it, move on, return with leftover time. Negative marking punishes blind guessing; eliminate to two options before guessing.

---

## ⚡ Cheat sheet

| Fact | Formula / trick |
|---|---|
| Successive % | net $a+b+ab/100$ (signed) |
| A is $r\%$ more than B | B is $\frac{r}{100+r}\cdot100\%$ less than A |
| Alligation | $q_1/q_2 = (v_2-\text{mean})/(\text{mean}-v_1)$ |
| Speed conversion | km/h $\times 5/18$ = m/s |
| Average speed (equal distance) | $2ab/(a+b)$ |
| Work together | time $= ab/(a+b)$; rates add |
| AP / GP sum | $\frac n2(2a+(n-1)d)$ / $a\frac{r^n-1}{r-1}$ |
| Pie chart | $\% = \text{angle}/3.6$ |
| At least one | $1 - P(\text{none})$ |

---

## 🎯 Original practice set (12 MCQs)

> [!NOTE]
> All questions are **original**, written for this repo in GATE style — not PYQs. Target: 15 minutes.

#### Q1 (MCQ)
A salary increases by 10%, then decreases by 10%.

Net change:

- **A.** 0%
- **B.** 1% decrease
- **C.** 1% increase
- **D.** 2% decrease

<details>
<summary>✅ Answer Q1</summary>

**B.** $1.1 \times 0.9 = 0.99$ → 1% decrease.

</details>

#### Q2 (MCQ)
If A is 25% more than B, then B is what percent less than A?

- **A.** 25%
- **B.** 20%
- **C.** 16.67%
- **D.** 30%

<details>
<summary>✅ Answer Q2</summary>

**B.** $\frac{25}{125}\times100 = 20\%$.

</details>

#### Q3 (MCQ)
A train 200 m long crosses a 300 m platform at 72 km/h.

Time taken:

- **A.** 15 s
- **B.** 20 s
- **C.** 25 s
- **D.** 30 s

<details>
<summary>✅ Answer Q3</summary>

**C.** Distance $200+300=500$ m; speed $72\times5/18=20$ m/s; time $25$ s.

</details>

#### Q4 (MCQ)
A and B together finish a job in 6 days; A alone takes 10 days.

B alone takes:

- **A.** 12 days
- **B.** 15 days
- **C.** 16 days
- **D.** 20 days

<details>
<summary>✅ Answer Q4</summary>

**B.** B's rate $= \frac16-\frac1{10}=\frac1{15}$ → 15 days.

</details>

#### Q5 (MCQ)
Next term:

$$2,\ 6,\ 12,\ 20,\ 30,\ ?$$

- **A.** 40
- **B.** 42
- **C.** 44
- **D.** 36

<details>
<summary>✅ Answer Q5</summary>

**B.** Differences 4, 6, 8, 10, next 12 → 42. (Also $n(n+1)$.)

</details>

#### Q6 (MCQ)
Average of first 20 natural numbers:

- **A.** 10
- **B.** 10.5
- **C.** 11
- **D.** 9.5

<details>
<summary>✅ Answer Q6</summary>

**B.** Sum $=210$; average $210/20=10.5$ (or $(1+20)/2$).

</details>

#### Q7 (MCQ)
In a pie chart, a sector angle of 108° represents what percent?

- **A.** 25%
- **B.** 30%
- **C.** 33%
- **D.** 36%

<details>
<summary>✅ Answer Q7</summary>

**B.** $108/3.6 = 30\%$.

</details>

#### Q8 (MCQ)
Choose the correct sentence:

- **A.** The list of names are on the table.
- **B.** The list of names is on the table.
- **C.** The list of names were on the table.
- **D.** The list of names have been on the table.

<details>
<summary>✅ Answer Q8</summary>

**B.** Subject "list" is singular.

</details>

#### Q9 (MCQ)
"The plan was ___ by delays, yet the team finished on time."

Best word:

- **A.** helped
- **B.** hampered
- **C.** praised
- **D.** funded

<details>
<summary>✅ Answer Q9</summary>

**B.** "Yet" signals contrast: delays hindered (*hampered*) but they finished.

</details>

#### Q10 (MCQ)
All engineers are graduates. Some graduates are musicians.

Which must be true?

- **A.** Some engineers are musicians
- **B.** All musicians are graduates
- **C.** Some graduates are engineers
- **D.** No engineer is a musician

<details>
<summary>✅ Answer Q10</summary>

**C.** Engineers sit inside graduates, so those graduates are engineers. A, B, D are not forced.

</details>

#### Q11 (MCQ)
Two dice are rolled.

Probability the sum is 9:

- **A.** 1/9
- **B.** 1/8
- **C.** 5/36
- **D.** 1/6

<details>
<summary>✅ Answer Q11</summary>

**A.** Favourable: (3,6), (4,5), (5,4), (6,3) = 4 of 36 = 1/9.

</details>

#### Q12 (MCQ)
A shopkeeper marks an item 40% above cost and gives 25% discount.

Profit percent:

- **A.** 15%
- **B.** 10%
- **C.** 5%
- **D.** 0%

<details>
<summary>✅ Answer Q12</summary>

**C.** $1.40 \times 0.75 = 1.05$ → 5% profit.

</details>

---

## Revision checklist

- [ ] One timed 10-question GA set daily; review every `S` (silly) error same day
- [ ] Formula sheet from memory: successive %, alligation, work, average speed
- [ ] Two DI sets with estimation-first approach
- [ ] Grammar/vocab elimination drill; one RC passage with stem-first reading
- [ ] A few spatial questions so the format is never new
- [ ] Topic PYQs via [GATE Overflow topic tests](https://gateoverflow.in/topic-exams)

## Sources and further reading

Original synthesis for this repo; syllabus structure cross-checked below. No text copied.

- GeeksforGeeks, GATE CS Notes (GA syllabus structure): https://www.geeksforgeeks.org/gate/gate-cs-notes-gq/
- GATE 2026 GA syllabus (official, IIT Guwahati): https://gate2026.iitg.ac.in/doc/GATE2026_Syllabus/GA_2026_Syllabus.pdf
- PYQs: https://gateoverflow.in/topic-exams · https://gateoverflow.in/previous-years
- NPTEL GATE portal / mocks: https://gate.nptel.ac.in/ · https://gate.nptel.ac.in/exam.html

---
[← Back to subject README](README.md) · [← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
