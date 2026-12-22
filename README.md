# GATE CS PYQ Atlas

![GATE CS](https://img.shields.io/badge/GATE-CS%202027%20%2B%202028-blue) ![PYQ years](https://img.shields.io/badge/PYQs-2012--2026-green) ![Subjects](https://img.shields.io/badge/subjects-12-orange) ![Status](https://img.shields.io/badge/sprint-23%20Dec--3%20Jan-red)

**One repo for a serious GATE CS 2027 attempt that compounds into GATE 2028:** every subject ranked by ~15 years of previous-year questions, with topic tiers, PYQ practice links, trackers, traps, and an error log.

> **Day 1 is tonight, Tue 22 Dec 2026 (9:30 pm):** 15-question GA + Discrete diagnostic. Full-time sprint **23 Dec 2026 - 3 Jan 2027**, study starts **9:00 am daily**. Work resumes 4 Jan (11:00-20:30), so January is morning revision + night study + weekend mocks.

<details>
<summary><b>How to use this repo (daily loop)</b></summary>

1. **Learn (9:00-12:00):** open today's subject folder, study Must-master topics first.
2. **PYQs (14:00-17:00):** topic tests on [GATE Overflow](https://gateoverflow.in/topic-exams), timed, mark guesses with `?`.
3. **Weak areas (18:00-20:00):** repair only what the PYQs exposed.
4. **Error log + revise (21:00-22:30):** update the [error log](error-log/README.md) with `score, rusty: 9C, 11S` format and tick the subject tracker.
5. **Weekly:** one [mock](mocks/README.md) + same-day analysis. Full paper on **2 Jan**; official IIT Madras mock once in January for the exam interface and virtual calculator.

Cut depth, not subjects: the top two topics of every subject beat three subjects done perfectly.
</details>

## Subjects at a glance

Weightages are **approximate analyst estimates** (average marks per paper, mainly 2021-2026 tagging; GATE publishes no subject split). The paper is flat: every core subject is worth roughly 7-9 marks, so none is safely skippable.

| Subject | Approx. weightage | Priority | Sprint slot |
|---|---|---|---|
| [General Aptitude](00-general-aptitude/README.md) | 15 marks fixed | S | Daily + 1 Jan |
| [Discrete Mathematics](01-discrete-mathematics/README.md) | ~7.3 avg (range 3-13) | S | 22 Dec diagnostic + 31 Dec |
| [Engineering Mathematics (Linear Algebra, Calculus, Probability)](02-engineering-mathematics/README.md) | ~7.4 avg tagged (LA ~2.7 + Probability ~3.2 + Calculus ~1.5) | S | 31 Dec + 1 Jan |
| [Digital Logic](03-digital-logic/README.md) | ~6.7 avg (range 5-8) | A | 28 Dec (with COA) |
| [Computer Organization and Architecture](04-computer-organization-architecture/README.md) | ~8.1 avg (range 5-11) | S | 28 Dec |
| [Programming and Data Structures](05-programming-and-data-structures/README.md) | ~8.7 avg (range 6-11) | S | 23-24 Dec |
| [Algorithms](06-algorithms/README.md) | ~8.6 avg (range 6-11) | S | 25 Dec |
| [Theory of Computation](07-theory-of-computation/README.md) | ~7.4 avg (range 5-11) | A | 30 Dec (with Compiler) |
| [Compiler Design](08-compiler-design/README.md) | ~7.1 avg (range 4-10) | A | 30 Dec (with TOC) |
| [Operating Systems](09-operating-systems/README.md) | ~8.1 avg (range 6-10) | S | 26 Dec |
| [Databases](10-databases/README.md) | ~7.3 avg (range 5-9) | A | 27 Dec |
| [Computer Networks](11-computer-networks/README.md) | ~8.3 avg (range 6-10) | S | 29 Dec |

## 12-day sprint map (23 Dec 2026 - 3 Jan 2027)

| Day | Date | Focus |
|---|---|---|
| 1 | Wed 23 Dec | [Programming & DS I](05-programming-and-data-structures/README.md): C, recursion, arrays, linked lists, stacks, queues |
| 2 | Thu 24 Dec | [Data Structures II](05-programming-and-data-structures/README.md): trees, BST, heaps, hashing |
| 3 | Fri 25 Dec | [Algorithms](06-algorithms/README.md): complexity, sorting, greedy, DP basics, graph algorithms |
| 4 | Sat 26 Dec | [Operating Systems](09-operating-systems/README.md): scheduling, synchronisation, deadlock, paging |
| 5 | Sun 27 Dec | [Databases](10-databases/README.md): SQL, relational algebra, normalisation, transactions |
| 6 | Mon 28 Dec | [COA](04-computer-organization-architecture/README.md) + [Digital Logic](03-digital-logic/README.md): cache, pipelining, K-maps, sequential circuits |
| 7 | Tue 29 Dec | [Computer Networks](11-computer-networks/README.md): subnetting/CIDR, sliding window, routing, TCP |
| 8 | Wed 30 Dec | [TOC](07-theory-of-computation/README.md) + [Compiler Design](08-compiler-design/README.md): automata, languages, parsing, SDT |
| 9 | Thu 31 Dec | [Discrete Maths](01-discrete-mathematics/README.md) + [Engineering Maths](02-engineering-mathematics/README.md): logic, counting, graphs, linear algebra, probability |
| 10 | Fri 1 Jan | [General Aptitude](00-general-aptitude/README.md) + Maths PYQ marathon + weakest topics |
| 11 | Sat 2 Jan | [Full mock](mocks/README.md): previous-year paper, 3 hours + analysis |
| 12 | Sun 3 Jan | Short-notes revision, weak-topic PYQs, January plan, early night |

## Subject dependency flow

```mermaid
flowchart LR
    DM[Discrete Maths] --> AL[Algorithms]
    DM --> TOC[Theory of Computation]
    PDS[Programming & DS] --> AL
    PDS --> OS[Operating Systems]
    DL[Digital Logic] --> COA[COA]
    COA --> OS
    TOC --> CD[Compiler Design]
    AL --> CN[Computer Networks]
    DB[Databases] --> MOCK[Full Mocks]
    OS --> MOCK
    CN --> MOCK
    GA[General Aptitude] --> MOCK
```

## Progress tracker

| Subject | Notes | PYQs | Revised |
|---|---|---|---|
| [General Aptitude](00-general-aptitude/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Discrete Mathematics](01-discrete-mathematics/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Engineering Mathematics (Linear Algebra, Calculus, Probability)](02-engineering-mathematics/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Digital Logic](03-digital-logic/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Computer Organization and Architecture](04-computer-organization-architecture/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Programming and Data Structures](05-programming-and-data-structures/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Algorithms](06-algorithms/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Theory of Computation](07-theory-of-computation/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Compiler Design](08-compiler-design/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Operating Systems](09-operating-systems/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Databases](10-databases/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Computer Networks](11-computer-networks/README.md) | - [ ] Notes | - [ ] PYQs | - [ ] Revised |
| [Mocks](mocks/README.md) | - [ ] 2 Jan full paper | - [ ] Official mock | - [ ] Weekly from Jan |
| [Error log](error-log/README.md) | - [ ] Day 1 entered | - [ ] Updated daily | - [ ] Repeat spots reviewed |

<details>
<summary><b>Method: how topics were ranked</b></summary>

- **Window:** roughly the last 15 years of GATE CS papers (about 2012-2026), with extra weight on 2021-2026 because MSQs (from 2021) and the current syllabus match the 2027 paper best.
- **Sources:** [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and [previous-year papers](https://gateoverflow.in/previous-years) for practice; subject/topic weightage from independent tagging analyses of official papers: [2014-2026 subject & topic weightage](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) and [2021-2026 topic frequency](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis); syllabus sections from the [GATE 2027 CS syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027) (IIT Madras, 10 sections + GA; 15 GA + 13 Engineering Mathematics + 72 core marks).
- **Tiers:** Must-master = asked almost every year or carries the subject's marks; High-yield = frequent and scoring; Good-to-cover = occasional or low marks per hour.
- **Caveats:** GATE does not publish subject-wise marks, so every weightage here is an analyst estimate and single papers swing several marks. The 2027 syllabus trimmed some Computer Networks protocol names and COA secondary storage, so a small share of old PYQs is now low priority. PYQ question text is not reproduced here; links go to GATE Overflow, where each topic test names the subject/topic filter to apply.
</details>

<details>
<summary><b>Rules that keep this repo useful for 2028</b></summary>

- Short notes only: one page per topic, written for future-you.
- Every wrong or guessed PYQ gets an error-log entry the same day.
- A topic that appears in the error log 3+ times becomes a Must-master drill.
- Mock scores go in [mocks](mocks/README.md) with the top 3 weak topics, never just the score.
</details>
