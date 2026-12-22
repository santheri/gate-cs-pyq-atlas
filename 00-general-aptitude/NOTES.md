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

## 1. Percentages, ratio, profit/loss, mixtures 🔴

Percentage change $= \frac{\text{change}}{\text{original}} \times 100$ — always divide by the **original**, the single most common GA slip. Successive changes multiply: $+a\%$ then $+b\%$ gives factor $(1+\tfrac{a}{100})(1+\tfrac{b}{100})$, i.e. net $a + b + \frac{ab}{100}$ percent (signs included). So $+20\%$ then $-20\%$ nets $20 - 20 - 4 = -4\%$, not zero.

> [!NOTE]
> **Speed tricks:** $x\%$ of $y$ = $y\%$ of $x$ (pick the easier). Convert common percents to fractions: $12.5\% = 1/8$, $16\tfrac23\% = 1/6$, $37.5\% = 3/8$, $62.5\% = 5/8$. If A is $r\%$ more than B, B is $\frac{r}{100+r}\times100\%$ less than A.

**Ratio:** $a:b = 3:5$ means $a=3k$, $b=5k$ — introduce $k$ and let equations do the work. Chain ratios through a common term (LCM). **Profit/loss** is always on cost price unless stated: SP $=$ CP $\times (1 \pm \frac{\%}{100})$. Marked price with discount: SP $=$ MP $\times (1 - \frac{d}{100})$; successive discounts multiply like successive percents.

**Mixtures/alligation:** mixing quantities $q_1, q_2$ with values $v_1, v_2$ gives mean $\frac{q_1v_1+q_2v_2}{q_1+q_2}$; inversely, $\frac{q_1}{q_2} = \frac{v_2 - \text{mean}}{\text{mean} - v_1}$ (cross differences).

**Worked example (original).** A price rises 25%, then falls 20%. Net factor $1.25 \times 0.80 = 1.00$ — back to start. (Check with formula: $25 - 20 - \frac{25\cdot20}{100} = 0$ ✓.)

**Worked example (original).** Mix 30%-acid and 50%-acid solutions to get 40 litres of 42% acid. Ratio $= (50-42):(42-30) = 8:12 = 2:3$, so 16 L of the first, 24 L of the second.

**Trap:** "percent of what?" — re-read the base every time, especially in DI.

## 2. Time, speed, distance, work 🔴

$\text{speed} = \text{distance}/\text{time}$. Convert once, early: km/h $\times \frac{5}{18}$ = m/s; m/s $\times \frac{18}{5}$ = km/h. **Relative speed:** same direction subtract, opposite add. Train crossing a pole: distance = train length; crossing a platform: length + platform. Boats: downstream $=$ boat $+$ stream, upstream $=$ boat $-$ stream.

**Average speed** over equal distances is the harmonic mean $\frac{2ab}{a+b}$, never the arithmetic mean. Over equal times it is the arithmetic mean.

**Work:** if A finishes in $a$ days, rate $= 1/a$ per day; combined rate $= 1/a + 1/b$; time $= \frac{ab}{a+b}$. Pipes filling/emptying: sign the rates. Efficiency ratios invert time ratios.

**Worked example (original).** A does a job in 12 days, B in 18. Together: rate $\frac1{12}+\frac1{18}=\frac{5}{36}$, time $= 36/5 = 7.2$ days. If they work together 4 days then A leaves, done $= 4\cdot\frac5{36}=\frac59$; remaining $\frac49$ at B's rate $\frac1{18}$ takes $8$ days.

**Worked example (original).** Go 60 km at 30 km/h, return at 60 km/h. Times 2 h + 1 h; average $= 120/3 = 40$ km/h $= \frac{2\cdot30\cdot60}{90}$ ✓, not 45.

**Trap:** units (minutes vs hours) and "average speed" arithmetic-mean bait.

## 3. Averages, series, sequences 🟠

Average $=$ total/count; a new member shifts the total, work with totals not averages. Weighted average as in mixtures. AP: $a_n = a + (n-1)d$, sum $= \frac{n}{2}(2a + (n-1)d)$. GP: $a_n = ar^{n-1}$, sum $= a\frac{r^n-1}{r-1}$; infinite GP ($|r|<1$): $\frac{a}{1-r}$.

**Series pattern hunting (in order):** differences, second differences, ratios, $\times k \pm c$ alternation, squares/cubes $\pm$ small, interleaved subsequences, prime/composite patterns. Check two candidate rules against all terms before committing.

**Worked example (original).** $3, 7, 13, 21, 31, \dots$ Differences $4,6,8,10$ increase by 2, so next difference 12 → next term $43$. (Formula $n^2+n+1$ also fits.)

**Worked example (original).** Average of 5 numbers is 18; one number 30 is replaced by 12. Total drops by 18, new average $= 18 - 18/5 = 14.4$.

## 4. Data interpretation 🔴

Read title, axes, units, and footnotes before computing anything. Two questions usually share one dataset — extract the needed numbers once, in a small table. Estimate first: if options are far apart, rounding is faster and safer than exact division. Percentage questions in DI almost always hinge on choosing the right base (this year vs last year, part vs total). Pie chart: $1\% = 3.6°$; convert angles to percents by dividing by 3.6.

**Trap:** options that are true readings of the chart but answer a different question (growth vs value, share vs count).

## 5. Logical reasoning 🟠

**Seating/ordering:** draw the grid, place fixed clues first, propagate; keep "possible" sets rather than guessing. **Syllogisms:** draw Venn regions; "all A are B" does not give "all B are A"; "some" means at least one. A conclusion must hold in *every* diagram consistent with the statements — one counterexample diagram kills it. **Statement sufficiency:** test each statement alone before combining. **Analogy:** name the relation in words ("tool : user", "part : whole") then match direction.

**Worked example (original).** All poets are dreamers; some dreamers are painters. Must some poets be painters? No — the painter-dreamers could be entirely non-poets. Venn counterexample settles it in seconds.

## 6. English: grammar, vocabulary, reading 🟠

**Grammar hotspots:** subject–verb agreement (ignore intervening phrases: "the list of items *is*…"), tense consistency, articles (a/an by sound; "the" for specific/unique), prepositions in fixed phrases, pronoun case, parallel structure in lists, modifiers next to what they modify, "each/everyone" singular, "neither…nor" agrees with the nearer subject.

**Vocabulary in context:** use the sentence's logic (contrast words like *however*, cause words like *because*) to predict the needed meaning/polarity before looking at options; eliminate options with wrong polarity first. Idioms are tested in context, not as dictionary recall.

**Reading comprehension:** read the question stems first, then the passage with a purpose. Correct options are paraphrases supported by the text; wrong ones are (i) true in real life but not stated, (ii) stated but not answering the question, (iii) too extreme (*always, never, only*), (iv) reversed cause/effect. Inference = must be true given the passage, not merely plausible.

**Narrative sequencing:** find the opener (no dangling pronoun/reference), then follow pronoun and connector chains.

**Worked example (original).** "The committee, despite its many disagreements, ___ reached a decision." Options: *have / has / are / were*. Subject is "committee" (singular collective here, and "its" confirms) → **has**.

## 7. Spatial aptitude 🟡

Paper folding/cutting: track holes through folds in reverse — each unfold mirrors the holes across the fold line; count multiplies by 2 per fold (minus overlaps on the fold). Rotation: mark one distinctive corner/feature and follow it; mirroring flips left–right, not top–bottom. Cube nets: opposite faces are separated by one square in a straight run; check each option's adjacency against that. Counting figures: count systematically by size (smallest first) to avoid double-counting.

**Speed trick:** eliminate options by a single feature (one hole position, one face adjacency) instead of visualising the whole figure.

## 8. GA probability and counting 🟡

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

**Q1.** A salary increases by 10%, then decreases by 10%. Net change:
(A) 0%  (B) 1% decrease  (C) 1% increase  (D) 2% decrease

**Q2.** If A is 25% more than B, then B is what percent less than A?
(A) 25%  (B) 20%  (C) 16.67%  (D) 30%

**Q3.** A train 200 m long crosses a 300 m platform at 72 km/h. Time taken:
(A) 15 s  (B) 20 s  (C) 25 s  (D) 30 s

**Q4.** A and B together finish a job in 6 days; A alone takes 10 days. B alone takes:
(A) 12 days  (B) 15 days  (C) 16 days  (D) 20 days

**Q5.** Next term: 2, 6, 12, 20, 30, ?
(A) 40  (B) 42  (C) 44  (D) 36

**Q6.** Average of first 20 natural numbers:
(A) 10  (B) 10.5  (C) 11  (D) 9.5

**Q7.** In a pie chart, a sector angle of 108° represents what percent?
(A) 25%  (B) 30%  (C) 33%  (D) 36%

**Q8.** Choose the correct sentence:
(A) The list of names are on the table.  (B) The list of names is on the table.  (C) The list of names were on the table.  (D) The list of names have been on the table.

**Q9.** "The plan was ___ by delays, yet the team finished on time." Best word:
(A) helped  (B) hampered  (C) praised  (D) funded

**Q10.** All engineers are graduates. Some graduates are musicians. Which must be true?
(A) Some engineers are musicians  (B) All musicians are graduates  (C) Some graduates are engineers  (D) No engineer is a musician

**Q11.** Two dice are rolled. Probability the sum is 9:
(A) 1/9  (B) 1/8  (C) 5/36  (D) 1/6

**Q12.** A shopkeeper marks an item 40% above cost and gives 25% discount. Profit percent:
(A) 15%  (B) 10%  (C) 5%  (D) 0%

<details>
<summary><strong>Answer key with explanations</strong></summary>

1. **B.** $1.1 \times 0.9 = 0.99$ → 1% decrease.
2. **B.** $\frac{25}{125}\times100 = 20\%$.
3. **C.** Distance $200+300=500$ m; speed $72\times5/18=20$ m/s; time $25$ s.
4. **B.** B's rate $= \frac16-\frac1{10}=\frac1{15}$ → 15 days.
5. **B.** Differences 4, 6, 8, 10, next 12 → 42. (Also $n(n+1)$.)
6. **B.** Sum $=210$; average $210/20=10.5$ (or $(1+20)/2$).
7. **B.** $108/3.6 = 30\%$.
8. **B.** Subject "list" is singular.
9. **B.** "Yet" signals contrast: delays hindered (*hampered*) but they finished.
10. **C.** Engineers sit inside graduates, so those graduates are engineers. A, B, D are not forced.
11. **A.** Favourable: (3,6),(4,5),(5,4),(6,3) = 4 of 36 = 1/9.
12. **C.** $1.40 \times 0.75 = 1.05$ → 5% profit.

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
