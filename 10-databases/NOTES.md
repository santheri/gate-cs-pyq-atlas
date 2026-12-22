# 🗄️ Databases — GATE CS Study Notes

![Subject](https://img.shields.io/badge/GATE_CS-Databases-blue) ![Priority](https://img.shields.io/badge/Priority-A-orange) ![Sprint](https://img.shields.io/badge/Sprint-Sun_27_Dec_2026-green) ![Weightage](https://img.shields.io/badge/Avg_weightage-~7.3_marks-purple)

> **Sprint slot:** Sunday, 27 December 2026, inside the 23 Dec 2026–3 Jan 2027 full-time sprint. Santheri is attempting GATE CS 2027 seriously while aiming mainly for 2028, so every procedure below is written to be reusable next year: drill it now, error-log it, and it compounds.

## 📖 How to use these notes

1. **First pass (90 min):** read the topic map, then each Must-master section. Redo every worked example on paper before reading its solution line.
2. **Drill pass (90 min):** do the original practice set at the end under a timer, then topic-wise PYQs on [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to SQL / Relational Algebra, Normalization, and Transactions. Full papers: [GATE Overflow previous years](https://gateoverflow.in/previous-years).
3. **Close the loop:** log every miss in the [error log](../error-log/README.md) with a code (C concept, S silly, T time, N never seen). A topic is "done" only when notes + PYQs + error log are all ticked in [README.md](README.md).
4. **Mocks:** NPTEL's GATE portal is at [gate.nptel.ac.in](https://gate.nptel.ac.in/) and its mock exams at [gate.nptel.ac.in/exam.html](https://gate.nptel.ac.in/exam.html) — held Sundays 2–5 pm IST, register by Friday 5 pm, window open 48 hours. Never reproduce NPTEL mock questions in this repo; only record your score and weak topics.

> [!IMPORTANT]
> These notes are an original synthesis written for this repo. External sources are linked for deeper reading in the Sources section; no text is copied from them.

## 🗺️ Topic map

| Topic | Tier | PYQ pattern GATE repeats |
|---|---|---|
| SQL + relational algebra / tuple calculus | 🔴 Must-master | Joins, GROUP BY/HAVING, nested & correlated subqueries, NULL semantics, algebra↔SQL translation — asked every year since 2014 |
| Functional dependencies & normal forms | 🔴 Must-master | Closure, candidate keys, minimal cover, 2NF/3NF/BCNF tests, lossless join & dependency preservation |
| Transactions & concurrency control | 🔴 Must-master | Conflict/view serialisability via precedence graphs, 2PL variants, timestamp ordering, recoverability |
| ER model, relational model, keys, integrity | 🟠 High-yield | ER→relational mapping table counts, key constraints, referential-integrity actions |
| Indexing & B/B+ trees | 🟠 High-yield | B+ insertion/splitting, order calculations, dense/sparse, clustered/unclustered |


## 🧠 Important concepts in very simple words

Read this first if the detailed sections feel dense. Each idea is explained like a daily-life story, then the one line GATE loves to test is highlighted.

### 🔗 SQL joins
- A join matches rows from two tables using a common value, like matching students to their department using a department id.
- An inner join keeps only matches. A left join keeps every left row, filling missing right-side values with NULL, meaning “no value”.
> [!IMPORTANT]
> **Remember this line:** If a key appears $m$ times on one side and $n$ times on the other, the join produces $m \times n$ rows for that key.

### 🧺 GROUP BY and HAVING
- `GROUP BY` puts rows into buckets, such as one bucket per department. Aggregates like `COUNT` and `AVG` then summarise each bucket.
- `WHERE` filters single rows before bucketing; `HAVING` filters whole buckets after summarising.
> [!IMPORTANT]
> **Remember this line:** Aggregates cannot go in `WHERE`; use `HAVING` for conditions on groups.

### 🪆 Subqueries, correlated subqueries and EXISTS
- A subquery is a question inside another question, like “show employees paid more than the average”.
- It is correlated when the inner question uses the current outer row, such as “more than the average of *this employee's* department”. `EXISTS` only asks, “did the inner question find at least one row?”
> [!IMPORTANT]
> **Remember this line:** “For all” problems are usually written as double `NOT EXISTS`: no required item is missing.

### 🕳️ NULL and three-valued logic
- NULL means unknown or missing, not zero and not an empty text value.
- Comparing anything with NULL gives UNKNOWN, and `WHERE` keeps only rows that are clearly TRUE.

| Expression | Result |
|---|---|
| `NULL = NULL` | UNKNOWN |
| `5 <> NULL` | UNKNOWN |
| `x IS NULL` | TRUE or FALSE, properly tested |

> [!IMPORTANT]
> **Remember this line:** `NOT IN` with a NULL in the list can return no rows; prefer `NOT EXISTS` for safe anti-joins.

### 🧮 Relational algebra operators
- Relational algebra is a small set of table-building steps: select rows, project columns, combine tables, join matching rows, and rename when needed.
- Think of it as cooking steps for tables: filter, pick columns, then combine.
> [!IMPORTANT]
> **Remember this line:** Projection removes duplicate rows because pure relations are sets.

### ➗ Division and tuple calculus
- Division answers “who is linked to every required item?”, like vendors supplying every part in a kit.
- Tuple calculus describes what the answer should look like, instead of giving step-by-step building instructions.
> [!IMPORTANT]
> **Remember this line:** A natural join with no common attribute becomes a Cartesian product; with all attributes common, it becomes intersection.

### 🎯 Functional dependency and closure
- $X \to Y$ means: if two rows agree on $X$, they must also agree on $Y$. For example, employee id determines employee name.
- Closure $X^+$ means everything you can reach by repeatedly using such rules, like following signboards from one town to all reachable towns.
> [!IMPORTANT]
> **Remember this line:** $X$ is a superkey exactly when $X^+$ contains every attribute.

### 🔑 Candidate keys
- A candidate key is a smallest set of columns that can identify every row uniquely, like a roll number for students.
- If removing any column breaks uniqueness, it was truly minimal; if not, it was only a superkey.
> [!IMPORTANT]
> **Remember this line:** Attributes that never appear on any right-hand side must belong to every candidate key.

### 🧹 Normal forms: 2NF, 3NF and BCNF
- Normalisation removes repeated facts so one fact is stored in one place, reducing update mistakes.
- 2NF removes dependence on only part of a key, 3NF removes most indirect dependence, and BCNF is the strictest of the three.

| Form | Very simple test |
|---|---|
| 2NF | No non-prime attribute depends on only part of a candidate key |
| 3NF | Every determinant is a superkey, or the dependent attribute is prime |
| BCNF | Every determinant is a superkey, with no exception |

> [!IMPORTANT]
> **Remember this line:** BCNF is stricter than 3NF, so every BCNF relation is in 3NF, but not conversely.

### 🧩 Lossless join and dependency preservation
- Splitting a table is lossless if joining the pieces brings back exactly the original rows, with no fake extra rows.
- Dependency preservation means every original rule can still be checked inside the smaller tables, without joining them first.
> [!IMPORTANT]
> **Remember this line:** A binary split is lossless when the common attributes determine one whole side.

### 💳 Transactions and ACID
- A transaction is one complete unit of work, like transferring money: debit and credit must both happen or neither should.
- ACID means all-or-nothing, valid state to valid state, concurrent work looks separate, and committed work survives a crash.
> [!IMPORTANT]
> **Remember this line:** Read–read never conflicts; a conflict needs the same item, different transactions, and at least one write.

### 🔀 Conflict serialisability
- Many transactions may run mixed together, but the result should look as if they ran one after another in some order.
- Draw an arrow when one transaction must come before another because of a conflicting operation. A circle in this graph means no such clean order exists.
> [!IMPORTANT]
> **Remember this line:** Conflict-serialisable exactly when the precedence graph has no cycle.

### 🛟 Recoverability, cascadeless and strict schedules
- If one transaction reads another's uncommitted work and then commits first, trouble follows if the first one later aborts.
- Cascadeless schedules avoid dirty reads. Strict schedules also avoid overwriting uncommitted data.
> [!IMPORTANT]
> **Remember this line:** Strict ⇒ cascadeless ⇒ recoverable.

### 🔒 Two-phase locking
- A transaction first collects all locks it needs, and only after it starts releasing locks may it take no new ones.
- Strict 2PL keeps write locks until commit or abort, so others cannot read half-finished changes.
> [!IMPORTANT]
> **Remember this line:** Basic 2PL guarantees conflict serialisability, but it does not prevent deadlock.

### 🕰️ Timestamp ordering
- Each transaction gets a ticket number showing its place in line. Reads and writes that would break that order are rejected and the transaction restarts.
- Thomas' write rule is a small relaxation: a very old, already-overwritten write can simply be ignored.
> [!IMPORTANT]
> **Remember this line:** Timestamp ordering is deadlock-free, but repeated restarts can starve a long transaction.

### 🧩 ER model and mapping to tables
- An ER diagram is a sketch of things and their relationships, like students enrolling in courses.
- Many-to-many relationships and multivalued attributes need their own tables; a one-to-many relationship usually becomes a foreign key on the many side.
> [!IMPORTANT]
> **Remember this line:** Cardinality, not drawing style, decides the minimum number of tables.

### 🗝️ Keys and referential integrity
- A primary key identifies a row and can never be NULL. A foreign key is a pointer to a key in another table.
- Referential integrity means that pointer must point to a real row, unless the foreign key itself is NULL.
> [!IMPORTANT]
> **Remember this line:** A foreign key may repeat and may be NULL, unless extra constraints forbid it.

### 📇 Dense, sparse, clustered and unclustered indexes
- An index is like a book index that helps find rows without scanning every page.
- Dense means an entry for each record or key value; sparse means an entry only for some blocks, which needs sorted data.

| Index type | Simple meaning |
|---|---|
| Clustered | Data itself is stored in key order; at most one per table |
| Unclustered | Separate lookup structure; data is not in that order |
| Sparse | Only some entries stored; data must be sorted on the key |

> [!IMPORTANT]
> **Remember this line:** A secondary (unclustered) index must be dense.

### 🌲 B+ tree
- A B+ tree is a wide, shallow tree: internal nodes only guide the search, and all actual record pointers sit in leaves.
- Leaves are linked left to right, so range questions like “salary between 50 and 80” can walk across leaves in order.
> [!IMPORTANT]
> **Remember this line:** B+ trees grow at the root when it splits, so all leaves stay at the same depth.

---

## 1. 🧩 ER model, relational model, keys & integrity *(High-yield)*

**In simple words:** first sketch the things and relationships, then convert the sketch into tables whose keys keep every row identifiable and every pointer valid.

An **entity set** is a collection of similar objects (e.g. `Member`); a **relationship set** links entities (e.g. `Borrows` between `Member` and `Book`). Attributes can be simple, composite (address = city + pin), multivalued (phone numbers), or derived (age from date of birth). A **key attribute** distinguishes entities inside a set. A **weak entity** (e.g. `Copy` of a book, identified by copy number only within one book) has no full key of its own and depends on an owner entity through an identifying relationship.

**Cardinality** says how many entities on one side can link to one on the other: 1:1, 1:N, M:N. **Participation** says whether every entity must take part (total) or may not (partial). GATE's favourite question: *given this ER diagram, what is the minimum number of relational tables needed?*

Mapping rules that decide that count:

- Strong entity → its own table, key attribute becomes primary key.
- Weak entity → table whose primary key is (owner's key + partial key).
- M:N relationship → separate table with both keys; relationship attributes live there.
- 1:N relationship → usually **no** new table: put the "1" side key as a foreign key in the "N" side table. Total participation on the N side makes that foreign key NOT NULL.
- 1:1 relationship → merge into one table, or foreign key on the total-participation side.
- Multivalued attribute → separate table (entity key + value).

> [!TIP]
> **Worked example (original).** `Member(mid, name)`, `Book(isbn, title)`, `Borrows` is M:N with attribute `due_date`; `Book` has multivalued `author`. Tables: `Member`, `Book`, `Borrows(mid, isbn, due_date)`, `BookAuthor(isbn, author)` → **4 tables**. If instead each book could be borrowed by only one member at a time *as a stored fact* (1:N from Member to Book), `Borrows` disappears and `Book` gains `mid, due_date` → 3 tables. The cardinality, not the drawing style, drives the count.

In the **relational model**, a relation is a set of tuples over named attributes; order of rows and columns is irrelevant, and duplicate tuples are not allowed (SQL tables, unlike pure relations, do allow duplicates unless constrained). A **superkey** uniquely identifies a tuple; a **candidate key** is a minimal superkey; the chosen one is the **primary key** (never NULL); remaining candidate keys are alternate keys. A **foreign key** references a candidate key elsewhere; **referential integrity** demands every non-NULL foreign-key value actually exists in the referenced table. On delete/update of a referenced row the DBMS can `RESTRICT`/`NO ACTION` (reject), `CASCADE` (propagate), or `SET NULL` / `SET DEFAULT`.

**Traps:**

- A foreign key may be NULL (unless declared NOT NULL) and may repeat.
- A primary key can be composite.
- “Key” in ER questions may mean candidate key, not primary key.

> **Quick-check:** If `Enrol(sid, cid)` has primary key `(sid, cid)`, can the same student enrol twice in the same course in different semesters?
>
> **Answer:** No — semester must join the key, or the schema is wrong.

## 2. 🔢 Relational algebra & tuple calculus *(Must-master)*

**In simple words:** relational algebra gives step-by-step table-building operations; tuple calculus describes the desired answer and lets the system find it.

Relational algebra is procedural: you say *how* to build the answer. Core operators:

| Operator | Meaning | Watch out |
|---|---|---|
| $\sigma_{cond}(R)$ | select rows satisfying cond | condition uses attributes of R only |
| $\pi_{attrs}(R)$ | project columns | duplicates collapse (set semantics) |
| $R \cup S,\ R - S,\ R \cap S$ | set ops | R, S must be union-compatible |
| $R \times S$ | Cartesian product | size multiplies: $\lvert R\rvert \cdot \lvert S\rvert$ |
| $R \bowtie_{cond} S$ | theta join $=\sigma_{cond}(R\times S)$ | equijoin keeps both join columns |
| $R \bowtie S$ | natural join | matches on *all* common attributes, keeps one copy |
| $R \div S$ | division | "for all" queries: entities linked to *every* S value |
| $\rho$ | rename | needed for self-joins |

> [!NOTE]
> **Key identities:** $\sigma$ and $\pi$ can often be pushed down to shrink intermediate results; $\pi$ does **not** distribute over $-$ carelessly because projection can create duplicates that set difference would have removed. Division can be rewritten as $R \div S = \pi_A(R) - \pi_A((\pi_A(R)\times S) - R)$ where $A$ = attributes of R not in S — GATE loves asking which expression equals a division.

**Worked example (original).** `Supplies(vendor, part)`, `Parts(part)` lists parts needed for a kit. Vendors supplying *every* kit part: $\text{Supplies} \div \text{Parts}$. In tuple calculus the same idea is $\{\,t.vendor \mid \forall p\,(\text{Parts}(p) \Rightarrow \exists s\,(\text{Supplies}(s) \land s.vendor = t.vendor \land s.part = p))\,\}$. Tuple calculus is declarative — you describe the property, not the steps — and only **safe** expressions (answer depends only on values in the database) are allowed.

**PYQ pattern:** given an algebra expression, count output tuples on a tiny instance, or pick the SQL/calculus equivalent. Method: evaluate bottom-up on the given instance; never reason from intuition about "what it should return". **Trap:** natural join on relations sharing *no* attribute degenerates to Cartesian product; sharing *all* attributes degenerates to intersection.

## 3. 💬 SQL: joins, aggregation, nesting, NULLs *(Must-master)*

**In simple words:** SQL questions are safest when you follow the fixed order: join tables, filter rows, make groups, filter groups, then select output.

SQL's logical evaluation order is the single most useful mental model:

```text
FROM / JOIN  →  WHERE  →  GROUP BY  →  HAVING  →  SELECT  →  DISTINCT  →  ORDER BY  →  LIMIT
```

`WHERE` filters rows before grouping and cannot see aggregates; `HAVING` filters groups and can. Aliases defined in `SELECT` are generally not visible in `WHERE`.

### Joins

```sql
-- Original schema: Emp(eid, name, dept_id, salary), Dept(dept_id, dname)
SELECT e.name, d.dname
FROM Emp e LEFT JOIN Dept d ON e.dept_id = d.dept_id;
```

- **INNER JOIN:** only matching pairs. If a key value appears $m$ times on the left and $n$ times on the right, it contributes $m \times n$ rows — duplicate keys multiply output.
- **LEFT/RIGHT/FULL OUTER JOIN:** unmatched rows survive, padded with NULLs. Moving a condition from `ON` to `WHERE` can silently turn a LEFT JOIN into an INNER JOIN, because `WHERE d.dname = 'Sales'` rejects the NULL-padded rows.
- **Self-join:** join a table to itself with two aliases (employee vs manager). **Anti-join pattern:** `LEFT JOIN ... WHERE right.key IS NULL` finds rows with no match.

### Aggregation

```sql
SELECT dept_id, COUNT(*) AS headcount, COUNT(salary) AS paid, AVG(salary) AS avg_sal
FROM Emp
GROUP BY dept_id
HAVING COUNT(*) >= 3;
```

`COUNT(*)` counts rows; `COUNT(col)` skips NULLs; `COUNT(DISTINCT col)` counts distinct non-NULL values. `SUM`, `AVG`, `MIN`, `MAX` all ignore NULLs, and over an empty/all-NULL set they return NULL — except `COUNT`, which returns 0. Without `GROUP BY`, the whole table is one group, so `SELECT COUNT(*) FROM Emp WHERE false;` returns one row containing 0, not zero rows. Every non-aggregated column in `SELECT` must appear in `GROUP BY` (in standard SQL).

### Nested & correlated subqueries

```sql
-- Employees earning more than their own department's average (correlated)
SELECT e.name FROM Emp e
WHERE e.salary > (SELECT AVG(e2.salary) FROM Emp e2 WHERE e2.dept_id = e.dept_id);
```

A subquery referencing the outer row is **correlated** and conceptually re-runs per outer row. `EXISTS` tests non-emptiness and ignores the select list; `IN` compares against a set; `ALL`/`ANY` compare against every/some element. Division ("supplies all parts") is classically double `NOT EXISTS`: *no required part exists that this vendor does not supply*.

### NULL semantics — the highest-frequency trap

SQL uses **three-valued logic**: TRUE, FALSE, UNKNOWN. Any comparison with NULL (`=`, `<`, `<>`) yields UNKNOWN, and `WHERE` keeps only TRUE rows.

> [!WARNING]
> `x NOT IN (1, 2, NULL)` is **never TRUE**: for x = 3 it becomes `NOT (FALSE OR FALSE OR UNKNOWN)` = UNKNOWN, so the row is filtered out. This is why `NOT EXISTS` is the safe anti-join when the subquery column can contain NULLs. Similarly `salary <> 50000` drops rows whose salary is NULL, and `COUNT(DISTINCT col)` ignores NULL while `GROUP BY` puts all NULLs in one group.

Truth-table anchors: `TRUE AND UNKNOWN = UNKNOWN`, `FALSE AND UNKNOWN = FALSE`, `TRUE OR UNKNOWN = TRUE`, `NOT UNKNOWN = UNKNOWN`. Use `IS NULL` / `IS NOT NULL` to test for NULL — never `= NULL`.

**Worked example (original).** `Emp` salaries in dept 1 are 40, 60 and NULL.

- `AVG(salary)` = 50, because NULL is ignored.
- `COUNT(*)` = 3, but `COUNT(salary)` = 2.
- `SUM(salary)` = 100.
- `WHERE salary > 45` returns only the 60 row; the NULL row gives UNKNOWN and vanishes.

> **Quick-check:** What does the following query return?
>
> ```sql
> SELECT COUNT(*)
> FROM Emp
> WHERE salary <> salary;
> ```
>
> **Answer:** 0 — even `NULL <> NULL` is UNKNOWN, and non-NULL values are equal to themselves.

## 4. 🔑 Functional dependencies & normalisation *(Must-master)*

**In simple words:** functional dependencies say what determines what; normalisation uses those rules to split tables so facts are not repeated.

A **functional dependency** $X \to Y$ means: whenever two tuples agree on $X$, they agree on $Y$. $X$ is the determinant. The **closure** $X^+$ is everything $X$ determines by repeatedly applying FDs. $X$ is a superkey iff $X^+ =$ all attributes; a candidate key iff additionally no proper subset works.

**Candidate-key hunt (procedure):** attributes never on any RHS must be in every key; attributes only on RHS are in no key; the rest need trial. Start from the must-include set, compute closure, add one attribute at a time.

> [!IMPORTANT]
> **Armstrong's axioms:** reflexivity ($Y \subseteq X \Rightarrow X \to Y$), augmentation ($X \to Y \Rightarrow XZ \to YZ$), transitivity ($X \to Y, Y \to Z \Rightarrow X \to Z$). Derived: union, decomposition, pseudo-transitivity. A **minimal cover** has single-attribute RHSs, no redundant FD, and no extraneous LHS attribute.

**Worked example (original).** $R(A,B,C,D,E)$, $F = \{A \to B,\ BC \to D,\ D \to E\}$. $A^+ = \{A,B\}$, $C^+ = \{C\}$, $(AC)^+ = \{A,B,C\} \to$ add $D$ (via $BC \to D$) $\to$ add $E$ $= \{A,B,C,D,E\}$. So $AC$ is a candidate key; is it the only one? Attributes never on an RHS: $A, C$ — both must be in every key, so $AC$ is the **unique** candidate key. Prime attributes: $A, C$; non-prime: $B, D, E$.

### Normal forms

| Form | Condition (for every non-trivial FD $X \to Y$) | Kills |
|---|---|---|
| 1NF | atomic attribute values | repeating groups |
| 2NF | 1NF + no non-prime attribute depends on a *proper part* of a candidate key | partial dependency |
| 3NF | $X$ is a superkey **or** each attribute in $Y$ is prime | transitive dependency |
| BCNF | $X$ is a superkey (no exceptions) | all FD redundancy |

In the example above, $A \to B$ has non-prime $B$ depending on part $A$ of key $AC$ → not even 2NF. Decompose: $R_1(A,B)$, $R_2(A,C,D,E)$ with $AC \to D$, $D \to E$; then $D \to E$ breaks 3NF in $R_2$ (D not superkey, E non-prime), so split again: $R_2'(A,C,D)$, $R_3(D,E)$ — now every determinant is a key of its relation: BCNF.

> [!CAUTION]
> **BCNF vs 3NF trade-off.** $R(A,B,C)$ with $AB \to C$, $C \to B$: candidate keys are $AB$ and $AC$, every attribute is prime, so $C \to B$ passes 3NF but fails BCNF. Decomposing to $(C,B)$ and $(A,C)$ is lossless but **loses** $AB \to C$ — dependency preservation fails. 3NF synthesis (from a minimal cover, one relation per FD group, plus a key relation if needed) always gives lossless + dependency-preserving; BCNF decomposition always gives lossless but may lose dependencies.

**Lossless-join test** for splitting $R$ into $R_1, R_2$: lossless iff $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$ under $F$. For more pieces, use the chase/tableau or check pairwise in sequence. **Dependency preservation:** every FD of $F$ must be implied by the union of FDs projected onto the pieces — check by computing closures restricted to each piece.

**PYQ pattern:** "highest normal form of R", "number of candidate keys", "which decomposition is lossless/preserving". Always: (1) find *all* candidate keys, (2) mark prime attributes, (3) test FDs from the given set *and* implied ones with small determinants. **Trap:** checking only the listed FDs for BCNF can miss an implied FD like $A \to C$ derived by transitivity.

## 5. 🔁 Transactions & concurrency control *(Must-master)*

**In simple words:** many users can work at once, but the final result must look clean, as if transactions had run one by one.

A transaction must satisfy **ACID**: Atomicity (all or nothing), Consistency (valid state to valid state), Isolation (concurrent execution looks serial), Durability (committed effects survive crashes). Conflicts arise between operations of different transactions on the same item where at least one is a write: read–write, write–read, write–write. Read–read never conflicts.

A schedule is **conflict-serialisable** iff its precedence (serialisability) graph — edge $T_i \to T_j$ when an operation of $T_i$ conflicts with and precedes one of $T_j$ — is acyclic; any topological order is an equivalent serial schedule. **View serialisability** is weaker (same reads-from and final writes) and NP-complete to test in general; every conflict-serialisable schedule is view-serialisable, not conversely (classic counterexample uses blind writes).

> [!TIP]
> **Worked example (original).** $S: R_1(A), W_2(A), W_1(B), R_2(B)$. Edges: $R_1(A)$ before $W_2(A)$ ⇒ $T_1 \to T_2$; $W_1(B)$ before $R_2(B)$ ⇒ $T_1 \to T_2$. Acyclic ⇒ conflict-serialisable, equivalent to $T_1;T_2$. Swap the last two operations to $R_2(B), W_1(B)$ and you add $T_2 \to T_1$ — a cycle, not conflict-serialisable.

**Recoverability:** a schedule is recoverable if no transaction commits before a transaction it read from. **Cascadeless** (no dirty reads) and **strict** (no reading *or overwriting* uncommitted data) are progressively stronger; strict ⇒ cascadeless ⇒ recoverable.

### Two-phase locking (2PL)

Each transaction locks before accessing; once it releases any lock (shrinking phase) it may acquire no new ones (growing phase first). Basic 2PL guarantees conflict serialisability but can deadlock and can cascade aborts. **Strict 2PL** holds exclusive locks till commit/abort (cascadeless, still deadlock-prone); **rigorous 2PL** holds *all* locks till the end. Deadlock handling: wait-die / wound-wait timestamp schemes, or detection via wait-for graph + victim rollback. Lock upgrades (S→X) are a classic deadlock source.

### Timestamp ordering

Each transaction gets a unique timestamp; each item tracks read-timestamp and write-timestamp. A read by $T$ is rejected (T restarts) if $TS(T) <$ write-TS of the item (a younger transaction already wrote it); a write by $T$ is rejected if $TS(T) <$ read-TS or $TS(T) <$ write-TS. **Thomas' write rule** relaxes this: an obsolete write (write-TS already larger) can simply be ignored instead of aborting. Timestamp ordering is deadlock-free but can starve long transactions through repeated restarts.

**Traps:**

- Serialisable ≠ recoverable.
- 2PL ensures conflict serialisability, not view serialisability beyond that.
- A schedule can be serialisable yet not producible by 2PL.

> **Quick-check:** If $T_1$ reads $A$ written by uncommitted $T_2$, and $T_1$ commits before $T_2$, is the schedule recoverable?
>
> **Answer:** No. If $T_2$ aborts, $T_1$'s commit was based on data that never existed.

## 6. 🌲 Indexing, B/B+ trees & file organisation *(High-yield)*

**In simple words:** indexes are shortcuts for finding rows; a B+ tree is a wide, shallow shortcut tree whose leaves also support range scans.

An index is an auxiliary structure mapping search-key values to record locations. **Dense** index: an entry per record (or per distinct key value). **Sparse** index: an entry per block — only valid when the data file is sorted on the search key. **Clustered (primary)** index: data physically ordered by the key (at most one per table). **Unclustered (secondary)** index: separate structure, data unordered; must be dense. Multilevel indexes exist because a single-level index for a big file itself needs many blocks.

### B+ tree essentials

In a B+ tree, internal nodes hold only separator keys and child pointers; **all records (or record pointers) live in leaves**, and leaves are linked left-to-right for range scans. A B-tree, by contrast, stores record pointers at internal nodes too, so leaves hold fewer keys and range scans are less direct — which is why real DBMSs use B+ trees.

> [!IMPORTANT]
> **Order calculation.** Block size $B$ bytes, key $K$ bytes, pointer $P$ bytes. Internal node with $n$ pointers holds $n-1$ keys: $nP + (n-1)K \le B$. Leaf node holding $m$ (key, record-pointer) pairs plus one next-leaf pointer: $m(K+P) + P \le B$. Minimum occupancy is $\lceil n/2 \rceil$ pointers (internal, except root) and $\lceil (m)/2 \rceil$ entries (leaf) — check whether the question defines order as max keys or max pointers before computing.

**Worked example (original).** Block 512 B, key 8 B, pointer 8 B. Internal: $8n + 8(n-1) \le 512 \Rightarrow 16n \le 520 \Rightarrow n = 32$ pointers, 31 keys. Leaf: $16m + 8 \le 512 \Rightarrow m = 31$ entries. With $10^6$ records, leaves needed $\approx 10^6 / 31 \approx 32{,}259$ at full occupancy; internal levels fan out by up to 32, so height $\approx \log_{32}(32259) + 1 \approx 4$ levels — about 4 block accesses per point lookup, the standard NAT pattern. Insertion into a full leaf splits it roughly half-half and pushes a separator key up; splits can propagate to the root, growing height by one — B+ trees grow at the root, keeping all leaves at the same depth.

**File organisation basics:**

- **Heap files:** insert anywhere; search by scanning.
- **Sequential files:** sorted, so binary search is possible, but insertion is expensive.
- **Hashing files:** bucket = $h(key)$; great for equality, useless for ranges; overflow chains form when buckets fill.
- Static hashing suffers overflow as the file grows; extendible/linear hashing grow gracefully.

**Trap:** a secondary index on a non-key attribute needs a bucket/pointer list per key value; “index is dense” does not automatically mean one entry per record when keys repeat.

---

## 🧮 Formula & theorem cheat-sheet

| Item | Statement |
|---|---|
| Closure | $X^+$ = smallest set containing $X$ closed under $F$; $X$ superkey iff $X^+ = R$ |
| Candidate key | Minimal $X$ with $X^+ = R$; attrs never on RHS ∈ every key |
| BCNF test | Every non-trivial $X \to Y$: $X$ superkey |
| 3NF test | Every non-trivial $X \to Y$: $X$ superkey or $Y$ prime |
| Lossless binary split | $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$ |
| Division | $R \div S = \pi_A(R) - \pi_A((\pi_A(R) \times S) - R)$ |
| Join size | Key appearing $m$ × $n$ times contributes $m \cdot n$ rows |
| NULL logic | Comparison with NULL = UNKNOWN; WHERE keeps only TRUE |
| Conflict serialisability | Precedence graph acyclic ⇔ conflict-serialisable |
| Strictness chain | Strict ⇒ cascadeless ⇒ recoverable |
| B+ internal order | $nP + (n-1)K \le B$ for $n$ pointers |
| B+ leaf capacity | $m(K+P) + P \le B$ for $m$ entries |
| Height | $\approx \log_{\text{fanout}}(\text{leaf count}) + 1$ |

## 🎯 Original practice set

> [!NOTE]
> All 13 questions below are **original practice** written for this repo in GATE style — not PYQs and not taken from any mock. PYQs: [topic tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years).

#### Q1 (MCQ)
Table `T(x)` contains 1, 2 and NULL. What does this query return?

```sql
SELECT COUNT(*)
FROM T
WHERE x NOT IN (
    SELECT x
    FROM T
    WHERE x > 1
);
```

- **A.** 1
- **B.** 2
- **C.** 0
- **D.** 3

<details>
<summary>✅ Answer Q1</summary>

The subquery returns {2, NULL}. For x = 1: `1 NOT IN (2, NULL)` is UNKNOWN, so the row is filtered. For x = 2: FALSE. For x = NULL: UNKNOWN.

Result: **(C) 0**. Classic NOT IN + NULL trap.

</details>

#### Q2 (NAT)
`Emp(dept, salary)` has these rows:

```text
(1, 40), (1, 60), (1, NULL), (2, NULL), (2, NULL)
```

Consider this query:

```sql
SELECT dept, COUNT(salary)
FROM Emp
GROUP BY dept
ORDER BY dept;
```

What is the second row's count?

Your answer: ______

<details>
<summary>✅ Answer Q2</summary>

Dept 2 has two rows, both with NULL salary, so `COUNT(salary)` = **0** (`COUNT(*)` would be 2). The group still appears.

</details>

#### Q3 (MCQ)
$R(A,B,C,D)$ and $F = \{A \to B, B \to C, C \to D, D \to A\}$.

Number of candidate keys:

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 8

<details>
<summary>✅ Answer Q3</summary>

Each single attribute closes to all four attributes (cycle), and each is minimal: A, B, C and D.

Answer: **(C) 4**.

</details>

#### Q4 (MSQ)
$R(A,B,C)$ and $F = \{AB \to C, C \to B\}$. Which statements are true?

- **A.** R is in 3NF
- **B.** R is in BCNF
- **C.** Candidate keys are AB and AC
- **D.** Decomposition into (C,B), (A,C) preserves all FDs

<details>
<summary>✅ Answer Q4</summary>

**A and C.** All attributes are prime, so 3NF holds; C is not a superkey, so BCNF fails; the decomposition loses $AB \to C$.

</details>

#### Q5 (MCQ)
$R(A,B,C,D)$ and $F = \{A \to B, C \to D\}$. Which split is lossless?

- **A.** (A,B) & (C,D)
- **B.** (A,B,C) & (C,D)
- **C.** (A,B) & (B,C,D)
- **D.** (A,C) & (B,D)

<details>
<summary>✅ Answer Q5</summary>

**(B):** the intersection is {C}, and $C \to D$ gives $C \to (C,D)$. In (C), the intersection {B} determines neither side; in (A) and (D), the intersections are empty.

</details>

#### Q6 (MCQ)
Given `Supplies(vendor, part)` and `Parts(part)`, vendors supplying all parts is:

- **A.** $\pi_{vendor}(Supplies) - \pi_{vendor}(Supplies \bowtie Parts)$
- **B.** $Supplies \div Parts$
- **C.** $\pi_{vendor}(Supplies \times Parts)$
- **D.** $Supplies \bowtie Parts$

<details>
<summary>✅ Answer Q6</summary>

**(B)** — division is exactly the “for all” operator.

</details>

#### Q7 (MSQ)
Schedule:

```text
R1(A), R2(A), W1(A), W2(B), R1(B)
```

Which statements hold?

- **A.** Conflict-serialisable
- **B.** Precedence graph has edge $T_2 \to T_1$
- **C.** Equivalent serial order $T_2;T_1$
- **D.** Not serialisable

<details>
<summary>✅ Answer Q7</summary>

Edges: $R_2(A)$ before $W_1(A)$ gives $T_2 \to T_1$; $W_2(B)$ before $R_1(B)$ also gives $T_2 \to T_1$. The graph is acyclic.

Answer: **A, B, C**.

</details>

#### Q8 (MCQ)
Strict 2PL guarantees:

- **A.** No deadlocks
- **B.** Cascadeless schedules
- **C.** View serialisability beyond conflict serialisability
- **D.** No starvation

<details>
<summary>✅ Answer Q8</summary>

**(B).** Holding X-locks to commit prevents dirty reads; deadlocks and starvation remain possible.

</details>

#### Q9 (NAT)
A B+ tree has block size 1024 B, key size 12 B and pointer size 8 B.

Maximum pointers in an internal node:

Your answer: ______

<details>
<summary>✅ Answer Q9</summary>

$8n + 12(n-1) \le 1024 \Rightarrow 20n \le 1036 \Rightarrow n = 51$.

Answer: **51**.

</details>

#### Q10 (MCQ)
ER diagram: `Student`—`Enrols`—`Course` is M:N with attribute `grade`; `Course` has multivalued attribute `textbook`.

Minimum number of tables:

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

<details>
<summary>✅ Answer Q10</summary>

Student, Course, Enrols(sid, cid, grade) and CourseTextbook(cid, textbook).

Answer: **(C) 4**.

</details>

#### Q11 (MCQ)
Consider this query:

```sql
SELECT dept
FROM Emp
GROUP BY dept
HAVING AVG(salary) > 50;
```

Compared with putting `AVG(salary) > 50` in `WHERE`, the `WHERE` version:

- **A.** Works identically
- **B.** Is invalid — aggregates are not allowed in WHERE
- **C.** Filters groups
- **D.** Returns more rows

<details>
<summary>✅ Answer Q11</summary>

**(B).** `WHERE` runs before grouping; aggregates belong in `HAVING`.

</details>

#### Q12 (MCQ)
Timestamp ordering: item A has read-TS 20 and write-TS 15. A transaction with TS 18 attempts to write A.

Outcome:

- **A.** Allowed
- **B.** Rejected/restart
- **C.** Ignored under Thomas' rule
- **D.** Waits

<details>
<summary>✅ Answer Q12</summary>

**(B):** TS 18 < read-TS 20, so a younger transaction already read A; writing now would break serial order. Thomas' rule only ignores writes when write-TS is already larger.

</details>

#### Q13 (NAT)
`A(id)` = {1, 2, 3} and `B(id)` = {2, 2, 4}.

How many rows are in this join?

```sql
SELECT *
FROM A
LEFT JOIN B ON A.id = B.id;
```

Your answer: ______

<details>
<summary>✅ Answer Q13</summary>

id 1: 1 padded row; id 2: matches twice, so 2 rows; id 3: 1 padded row.

Total: **4**.

</details>

## ✅ Revision checklist

- [ ] Redo the closure → candidate keys → normal-form procedure on 5 fresh FD sets without notes
- [ ] Write SQL for: anti-join with NULLs, division via double NOT EXISTS, correlated above-average, GROUP BY + HAVING
- [ ] Draw precedence graphs for 5 schedules; classify recoverable/cascadeless/strict
- [ ] Compute B+ internal order, leaf capacity, and height from block/key/pointer sizes in under 2 minutes
- [ ] ER→tables count drill: M:N, weak entity, multivalued attribute, 1:N total participation
- [ ] Topic PYQs done on GATE Overflow + misses error-logged with C/S/T/N codes

## 📚 Sources & further reading

- NPTEL — [Data Base Management System (IIT Kharagpur)](https://nptel.ac.in/courses/106105175)
- NPTEL — [Introduction to Database Systems (IIT Madras)](https://nptel.ac.in/courses/106106220)
- GeeksforGeeks — [Functional Dependency in DBMS](https://www.geeksforgeeks.org/dbms/what-is-functional-dependency-in-dbms/)
- GeeksforGeeks — [Normal Forms in DBMS](https://www.geeksforgeeks.org/dbms/normal-forms-in-dbms/)
- GeeksforGeeks — [How to Find the Highest Normal Form of a relation](https://www.geeksforgeeks.org/dbms/how-to-find-the-highest-normal-form-of-a-relation/)
- GeeksforGeeks — [Difference between 3NF and BCNF in DBMS](https://www.geeksforgeeks.org/dbms/difference-between-3nf-and-bcnf-in-dbms/)
- GeeksforGeeks — [SQL Interview Questions](https://www.geeksforgeeks.org/sql/sql-interview-questions/)
- GATE Overflow — [topic-wise PYQ tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years)
- NPTEL GATE portal — [gate.nptel.ac.in](https://gate.nptel.ac.in/) · [mock exams](https://gate.nptel.ac.in/exam.html) (Sundays 2–5 pm IST; register by Friday 5 pm; 48-hour window)

---
[← Atlas home](../README.md) · [Databases README](README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
