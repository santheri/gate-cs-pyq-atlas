# 🖥️ Operating Systems — Detailed Study Notes

![GATE CS](https://img.shields.io/badge/GATE-CS%202027%20%2B%202028-blue) ![Priority](https://img.shields.io/badge/priority-S-red) ![Sprint](https://img.shields.io/badge/sprint-Sat%2026%20Dec-orange) ![Weightage](https://img.shields.io/badge/approx.%20weightage-8.1%20marks-green)

> **Sprint slot: Saturday 26 December 2026** (Day 4 of the 23 Dec 2026–3 Jan 2027 full-time sprint). OS (~8.1 average, analyst estimate — GATE publishes no subject split) is the most NAT/MSQ-heavy core subject: paging and scheduling numericals repeat in style every year. Treat 2027 seriously; automatic calculation routines built now compound into 2028.

## 🎯 How to use these notes (one day)

1. **Morning (learn):** Must-master sections in order — memory/paging, CPU scheduling, synchronisation/deadlock. Work every example with pen before reading the answer.
2. **Afternoon (PYQs):** timed topic tests on [GATE Overflow topic-wise PYQs](https://gateoverflow.in/topic-exams) (filter: Operating Systems → topic), full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years). Mark guesses with `?`.
3. **Evening (repair):** redo wrong numericals, log them in the [error log](../error-log/README.md) (`C` concept, `S` silly, `T` time, `N` never seen), then the original practice set below.
4. **Mocks:** [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [mock exams](https://gate.nptel.ac.in/exam.html) — free Sunday 2–5 pm IST mocks for registered learners; register by Friday 5 pm, 48-hour access. Never reproduce NPTEL mock questions.

> [!TIP]
> OS is a **routine subject**: Gantt chart for scheduling, frame table for page replacement, Need matrix for Banker's, EMAT formula with units. If your routine is fixed, the only remaining risk is reading the question — arrival times, initial semaphore values, whether the page table is in memory.

## 🗺️ Topic map

| Topic | Tier | PYQ pattern GATE repeats |
|---|---|---|
| Memory: paging, virtual memory, TLB, page replacement | 🔴 Must-master | EMAT, page-table size / multilevel paging, FIFO/LRU/optimal traces, Belady's anomaly, thrashing |
| CPU scheduling | 🔴 Must-master | FCFS/SJF/SRTF/RR/priority traces, waiting/turnaround averages, convoy effect, multilevel queues |
| Synchronisation: semaphores, critical section, deadlock | 🔴 Must-master | Producer–consumer code analysis, Banker's safety, resource-allocation graphs, deadlock conditions |
| Processes, threads, fork, system calls | 🟠 High-yield | Fork counting, thread shared vs private state, state transitions, context-switch cost |
| File systems and disk scheduling | 🟠 High-yield | Inode block capacity, allocation methods, FCFS/SSTF/SCAN/C-SCAN head movement |
| IPC, protection, Unix basics | 🟡 Good-to-cover | Pipes/shared memory/message-passing statements; keep light |

```mermaid
flowchart LR
    A[Processes + threads] --> B[CPU scheduling]
    A --> C[Synchronisation]
    C --> D[Deadlock]
    E[Paging + TLB] --> F[Virtual memory]
    F --> G[Page replacement]
    H[File systems] --> I[Disk scheduling]
```

---

## 1. 🧵 Processes and threads 🟠

A **process** is a program in execution: code, data, heap, stack, registers, PCB (process control block — state, PC, registers, scheduling info, memory limits, open files). States: **new → ready → running → waiting (blocked) → terminated**; running → ready on preemption/timer, running → waiting on I/O or event, waiting → ready when the event completes. Only the dispatcher moves ready → running.

**Threads** share the process address space (code, data, heap, open files) but each has its own stack, registers and PC. Consequences GATE tests: thread creation/context switch is cheaper than process (no address-space switch, TLB mostly survives); one thread crashing can kill the process; user-level threads block the whole process on a blocking syscall (many-to-one), kernel threads do not.

**Fork counting.** Each `fork()` duplicates the caller; both continue after the call. $n$ sequential forks in one process ⇒ $2^n$ total processes, $2^n-1$ created. In a loop, count carefully who executes later iterations; a `fork()` inside a condition or after `&&`/`||` short-circuit is a favourite trap. `exec` replaces the image (same PID); `wait` reaps a zombie (terminated child whose parent has not waited); orphan is adopted by init.

> [!IMPORTANT]
> **Worked example (original).** How many processes exist after:
> ```c
> fork(); fork(); fork();
> ```
> Each fork doubles: $2^3 = \mathbf{8}$ total (7 created). If instead `for (i=0;i<3;i++) fork();` — also 8, because every existing process loops. But `if (fork()==0) fork();` gives 3 total: parent + child + grandchild.

**Context switch** saves/restores PCB state; it is pure overhead (no useful work), triggered by timer interrupt, I/O, or higher-priority arrival. CPU utilisation with quantum $q$ and switch cost $s$: $\frac{q}{q+s}$ for CPU-bound round robin.

**Quick-check:** Which is shared between threads of one process — stack or heap? Heap shared, stack private. (Global variables shared; local variables private.)

---

## 2. ⏱️ CPU scheduling 🔴

Definitions (memorise; every numerical uses them):
$$\text{Turnaround} = \text{Completion} - \text{Arrival}, \qquad \text{Waiting} = \text{Turnaround} - \text{Burst}, \qquad \text{Response} = \text{First run} - \text{Arrival}$$

| Algorithm | Preemptive? | Rule | Strength / weakness |
|---|---|---|---|
| FCFS | No | arrival order | simple; **convoy effect** — short jobs stuck behind a long one |
| SJF | No | shortest burst among arrived | optimal average waiting (non-preemptive); starvation, burst must be predicted |
| SRTF | Yes | shortest remaining time | optimal average waiting overall; starvation, many switches |
| Priority | Either | highest priority (fix convention!) | starvation → **aging** |
| Round Robin | Yes | FCFS with quantum $q$ | good response time; $q$ too small ⇒ switch overhead, too large ⇒ FCFS |
| Multilevel queue/feedback | Yes | queues by type; MLFQ demotes on quantum expiry | approximates SJF, favours I/O-bound |

**Worked example (original).** P1: arrival 0, burst 6. P2: arrival 2, burst 3. P3: arrival 4, burst 2.

- **FCFS:** P1 0–6, P2 6–9, P3 9–11. Turnaround: 6, 7, 7 (avg 6.67). Waiting: 0, 4, 5 (avg 3).
- **SJF (non-preemptive):** at 0 only P1 exists: P1 0–6; then P3 (burst 2) 6–8; P2 8–11. Turnaround 6, 9, 4 (avg 6.33); waiting 0, 6, 2 (avg 2.67).
- **SRTF:** P1 0–2 (remaining 4); P2 arrives with 3 < 4, preempts: P2 2–4 (remaining 1); P3 arrives with 2 > 1, P2 continues 4–5; P3 5–7; P1 7–11. Turnaround 11, 3, 3 (avg 5.67); waiting 5, 0, 1 (avg 2). Best average waiting, worst for P1 — starvation in miniature.
- **Round Robin, $q=2$** (arrivals enqueue before the preempted process requeues): P1 0–2, P2 2–4, P1 4–6, P3 6–8, P2 8–9, P1 9–11. Turnaround 11, 7, 4 (avg 7.33) but response times 0, 0, 2 — RR trades turnaround for responsiveness.

> [!WARNING]
> **Traps:** (i) SJF/SRTF only consider processes that have **arrived**; (ii) tie-breaking (usually lower PID / earlier arrival) must be stated; (iii) RR queue order at quantum expiry vs simultaneous arrival changes completion times — GATE usually specifies or avoids ambiguity, so check; (iv) priority numbers: is 1 highest or lowest? The question defines it; never assume.

**PYQ pattern:** average waiting/turnaround NATs, "which algorithm gives minimum average waiting" MSQs, convoy/starvation/aging statements, multilevel-feedback traces.

---

## 3. 🔐 Synchronisation 🔴

A **critical section** needs three properties: **mutual exclusion**, **progress** (no indefinite postponement of a decision when the section is free), **bounded waiting** (a bound on how many times others enter first). Race condition = outcome depends on interleaving; atomicity is the cure.

**Hardware primitives:** test-and-set / compare-and-swap (spinlocks — busy waiting, fine for short sections on multiprocessors, wasteful otherwise). **Peterson's solution** (2 processes, flag + turn) satisfies all three properties in software; know why both variables are needed.

**Semaphores.** Counting semaphore: integer + wait queue. `wait(S)` (P): decrement, block if negative (definitions vary — some block at zero; check the question's convention). `signal(S)` (V): increment, wake one waiter. Binary semaphore ≈ mutex, but a mutex has **ownership** (only the locker unlocks); a semaphore can be signalled by another thread — that is what makes it useful for ordering.

**Producer–consumer (bounded buffer, size $N$):** `mutex=1`, `empty=N`, `full=0`.
```
Producer: wait(empty); wait(mutex); add item; signal(mutex); signal(full);
Consumer: wait(full);  wait(mutex); remove item; signal(mutex); signal(empty);
```
> [!IMPORTANT]
> **Order of waits is the whole question.** If the producer does `wait(mutex)` before `wait(empty)` and the buffer is full, it holds the mutex while blocked; the consumer can never enter to free a slot — deadlock. Counting semaphore first, mutex second. Simulate initial values literally; do not guess.

**Classic problems (one line each):** readers–writers (readers may share; writer exclusive; reader-preference can starve writers); dining philosophers (deadlock if all grab left fork — fix by ordering, limiting seats to $n-1$, or asymmetric pickup); sleeping barber (semaphore trio). **Monitors:** mutual exclusion is implicit; condition variables `wait`/`signal` release/reacquire the monitor lock — a signalled thread may need to recheck its condition (Mesa semantics), hence `while` loops, not `if`.

**PYQ pattern:** given semaphore code, "which interleavings/deadlocks are possible" MSQ; maximum/minimum possible value of a shared variable after concurrent increments (lost updates); initial semaphore value needed for a given ordering.

**Quick-check:** Two processes each do `x = x + 1` (load, add, store) once, $x$ starts 0. Possible final values? 1 (lost update) or 2.

---

## 4. 💀 Deadlock 🔴

**Four necessary conditions (Coffman):** mutual exclusion, hold-and-wait, no preemption, circular wait. All four must hold; breaking any one **prevents** deadlock. **Avoidance** (Banker's) keeps all four possible but never enters an unsafe state. **Detection + recovery** allows deadlock, finds it (wait-for graph cycle), and breaks it (kill/rollback). Most real systems just ignore it (ostrich algorithm) — a statement GATE likes.

**Resource-allocation graph (RAG):** process → resource = request; resource → process = assignment. A cycle is **necessary** for deadlock; it is also **sufficient only if every resource has a single instance**. With multiple instances, a cycle may exist without deadlock.

### Banker's algorithm

Data: `Available`, `Max`, `Allocation`, and
$$\text{Need}[i][j] = \text{Max}[i][j] - \text{Allocation}[i][j]$$
**Safety check:** Work = Available; repeatedly find an unfinished process with Need ≤ Work (component-wise), pretend it finishes (Work += its Allocation); if all finish, the state is **safe** and the order found is a safe sequence. **Request handling:** if Request > Need, error; if Request > Available, wait; else pretend to grant and run safety — grant only if still safe, else roll back and make the process wait.

> [!IMPORTANT]
> **Unsafe ≠ deadlocked.** Unsafe means deadlock *might* occur depending on future requests; Banker's refuses to enter unsafe states at all. Also: a safe sequence need not be unique — MSQs ask which sequences are safe.

**Worked example (original).** Two resource types, Available = (2, 1).

| Process | Allocation | Max | Need |
|---|---|---|---|
| P0 | (1, 0) | (3, 1) | (2, 1) |
| P1 | (0, 1) | (2, 2) | (2, 1) |
| P2 | (1, 1) | (2, 1) | (1, 0) |

Work (2,1): P0's Need (2,1) fits → finish, Work (3,1). P1's Need (2,1) fits → finish, Work (3,2). P2 fits → finish. Safe sequence P0, P1, P2 (P2 could go first too). Now suppose P1 requests (2, 0): within Need and Available, pretend grant → Available (0,1), P1 Need (0,1). Safety: P1 fits (0,1)≤(0,1) → Work (2,2); P0 Need (2,1) fits → Work (3,2); P2 fits. Safe — grant it.

**Minimum resources to avoid deadlock:** $n$ processes each needing at most $m$ units of one resource type: $n(m-1)+1$ units guarantee no deadlock (worst case everyone holds $m-1$; one extra unit lets someone finish).

**PYQ pattern:** safe-sequence MSQs, "can this request be granted" NAT/MSQ, RAG cycle interpretation, prevention-vs-avoidance statement sorting.

---

## 5. 🗂️ Memory management and paging 🔴

**Paging:** logical address = page number + offset; page table maps page → frame; offset passes through unchanged. No external fragmentation; internal fragmentation averages half a page per process. Page size $2^k$ ⇒ offset is $k$ bits.

**Worked example (original).** 32-bit logical address, 4 KB pages ($2^{12}$): offset 12 bits, page number 20 bits ⇒ $2^{20}$ pages. With 4-byte page-table entries, a flat page table is $2^{20}\times4 = 4$ MB **per process** — the motivation for multilevel paging: a two-level table (10 bits + 10 bits) keeps only needed second-level tables resident, at the cost of an extra memory access per translation (without TLB). Inverted page tables have one entry per **frame** (size tied to physical memory), hashed for lookup.

**Segmentation** (contrast): logical address = segment number + offset, variable-sized segments, base+limit per segment; external fragmentation returns; supports sharing/protection per segment. Paged segmentation combines both.

### TLB and effective access time (EMAT)

A **TLB** caches recent page-table entries. With TLB access time $t$, memory access time $m$, hit ratio $h$, single-level paging:
$$\text{EMAT} = h(t+m) + (1-h)(t+2m)$$
(hit: TLB + data; miss: TLB + page table + data). Two-level paging makes the miss $t+3m$.

**Worked example (original).** $t=20$ ns, $m=100$ ns, $h=0.9$: EMAT $= 0.9(120) + 0.1(220) = 108 + 22 = \mathbf{130}$ **ns**. With two-level paging: $0.9(120)+0.1(320)=140$ ns.

**Page-fault EMAT:** with fault probability $p$ and fault service time $S$ (including restart, as the question defines it):
$$\text{EMAT} = (1-p)\,m + p\,S$$
E.g. $m=100$ ns, $S=8$ ms, tolerable slowdown 10% (EMAT ≤ 110 ns): $100 + p(8{,}000{,}000-100) \le 110 \Rightarrow p \lesssim 1.25\times10^{-6}$ — roughly one fault per 800,000 accesses. This is why fault rate dominates everything.

> [!WARNING]
> **Traps:** read whether $S$ includes the final memory access; whether the page table is in memory or registers/TLB-only; whether TLB lookup and memory access overlap (some models charge $m$ once on hit — follow the question's stated model, and if unstated, use the formula above).

### Virtual memory and page replacement

Demand paging: pages load only on fault; valid/invalid bit distinguishes resident vs on-disk. **Copy-on-write** after fork shares pages until written. **Thrashing:** working sets exceed available frames; fault rate explodes, CPU utilisation collapses; cure by reducing multiprogramming degree / working-set or page-fault-frequency allocation.

| Algorithm | Victim | Notes |
|---|---|---|
| FIFO | oldest loaded | simple; **Belady's anomaly** — more frames can mean more faults |
| Optimal (OPT) | used farthest in future | lower bound, unrealisable |
| LRU | least recently used | stack algorithm — no Belady; approximates OPT |
| Clock / second chance | FIFO with reference bit | cheap LRU approximation |
| LFU / MFU | least/most frequently used | counter-based; aging issues |

**Worked example (original).** Reference string: 1 2 3 4 1 2 5 1 2 3 4 5.

| Frames | FIFO faults | LRU faults | OPT faults |
|---|---|---|---|
| 3 | 9 | 10 | 7 |
| 4 | **10** | 8 | 8 |

FIFO faults *rise* from 9 to 10 when frames increase 3 → 4: Belady's anomaly, live. LRU and OPT are stack algorithms (the set of pages with $k$ frames is always a subset of that with $k+1$), so they can never show it. Trace FIFO with a queue of load order; trace LRU by last-use time; count a fault on every first load.

> [!TIP]
> Frame-table routine: one column per reference, mark F (fault) or H (hit), write the frame contents after each step. Most lost marks are bookkeeping slips, not concept errors — the table prevents them.

**PYQ pattern:** fault-count NATs for two algorithms on one string; EMAT with TLB + fault rate combined; page-table size with multilevel/inverted schemes; dirty-bit write-back cost; working-set/thrashing statements.

---

## 6. 💾 File systems and disk scheduling 🟠

**Allocation methods:** contiguous (fast sequential+random, external fragmentation, hard to grow); linked (no external fragmentation, slow random access, pointer overhead — FAT fixes random access partially); indexed (index block lists all blocks; Unix inode is the refined form).

**Unix inode:** metadata + block pointers; the file **name lives in the directory entry**, not the inode. With $d$ direct pointers, block size $B$, pointer size $P$, pointers per block $q=B/P$, and one single/double/triple indirect pointer:
$$\text{Max file size} = \left(d + q + q^2 + q^3\right) \times B$$

**Worked example (original).** $B=1$ KB, $P=4$ B ⇒ $q=256$; $d=10$, one single + one double indirect (no triple): max blocks $=10+256+65536=65802$, max size $\approx 65{,}802$ KB $\approx$ **64.3 MB**. Small files touch only direct pointers — one disk access for data after the inode.

Hard link = another directory entry for the same inode (link count +1; cannot cross filesystems); symbolic link = a small file containing a path (can dangle).

**Disk scheduling.** Access time = seek + rotational latency (average half a rotation) + transfer. Scheduling minimises seek/head movement:

| Algorithm | Rule | Starvation? |
|---|---|---|
| FCFS | arrival order | No |
| SSTF | nearest request | Yes (far requests) |
| SCAN | sweep to disk **end**, reverse | No |
| C-SCAN | sweep one way, jump back to start | No; most uniform wait |
| LOOK / C-LOOK | like SCAN/C-SCAN but turn at last **request** | No |

**Worked example (original).** Cylinders 0–199, head at 60, queue: 95, 180, 34, 120, 12, 160, 70.
- **FCFS:** 60→95→180→34→120→12→160→70 = 35+85+146+86+108+148+90 = **698**.
- **SSTF:** 70, 95, 120, 160, 180, 34, 12 = 10+25+25+40+20+146+22 = **288**.
- **SCAN (moving up):** 70, 95, 120, 160, 180, 199, 34, 12 = 139 + 187 = **326**.
- **LOOK (up):** same but turn at 180: 120 + 168 = **288**.
- **C-SCAN (up):** 70…180, 199, jump to 0, 12, 34 = 139 + 199 + 34 = **372** (if the return jump is counted — check the question).

> [!WARNING]
> **Traps:** SCAN goes to the physical end (0 or 199), LOOK stops at the last request — that difference is the question. C-SCAN return-jump counting varies; state your convention. Initial head direction must be given or assumed explicitly.

**IPC/protection (light):** pipes (byte stream, related processes; named pipes/FIFOs for unrelated), shared memory (fastest, needs synchronisation), message passing (kernel-mediated, slower, safer), sockets (across machines). Protection: user/kernel mode bit, base-limit registers, access-control lists vs capability lists.

---

## 📋 Formula / theorem cheat-sheet

| Item | Result |
|---|---|
| Turnaround / Waiting / Response | CT−AT / TAT−BT / first-run−AT |
| RR CPU utilisation | $q/(q+s)$, quantum $q$, switch cost $s$ |
| Forks | $n$ sequential forks ⇒ $2^n$ processes total |
| Need matrix | Need = Max − Allocation; safety: Need ≤ Work, Work += Allocation |
| Deadlock-free units | $n$ processes, max $m$ each ⇒ $n(m-1)+1$ units suffice |
| Page table (flat) | $\frac{\text{logical space}}{\text{page size}} \times \text{entry size}$ |
| EMAT with TLB (1-level) | $h(t+m)+(1-h)(t+2m)$ |
| EMAT with page faults | $(1-p)m + pS$ |
| Inode max file size | $(d+q+q^2+q^3)\times B$, $q=B/P$ |
| Disk access time | seek + ½ rotation + transfer |
| Belady's anomaly | FIFO only (among FIFO/LRU/OPT); stack algorithms immune |
| Producer–consumer inits | mutex=1, empty=N, full=0; counting wait before mutex wait |

---

## ✍️ Original practice (GATE-style, not PYQs)

> [!NOTE]
> These 12 questions are **original practice written for this repo** in GATE style (MCQ/MSQ/NAT). They are not reproductions of GATE PYQs or NPTEL mock questions. Real PYQs: [topic-wise tests](https://gateoverflow.in/topic-exams) · [previous-year papers](https://gateoverflow.in/previous-years). Time yourself: ~2 minutes each.

**Q1 (NAT).** Processes P1 (arrival 0, burst 4), P2 (arrival 1, burst 2), P3 (arrival 2, burst 1) run under SRTF. Average waiting time is ______.

<details><summary>Answer</summary>

**1.33** (4/3). Trace: P1 0–1 (remaining 3); P2 arrives (2 < 3) and preempts, runs 1–2 (remaining 1); P3 arrives with burst 1, tied with P2's remaining — either order gives the same total waiting; say P2 2–3, P3 3–4, P1 4–7. Waiting: P1 $=7-0-4=3$; P2 $=3-1-2=0$; P3 $=4-2-1=1$. Average $=4/3\approx\mathbf{1.33}$.
</details>

**Q2 (MCQ).** The convoy effect is associated with:
(A) SRTF (B) FCFS (C) Round Robin with small quantum (D) MLFQ

<details><summary>Answer</summary>

**(B).** Short processes queue behind one long process.
</details>

**Q3 (MSQ).** Which are shared between threads of the same process?
(A) Heap (B) Stack (C) Open file table (D) Program counter

<details><summary>Answer</summary>

**(A) and (C).** Stack and PC are per-thread.
</details>

**Q4 (NAT).** A program executes `fork(); if (fork() == 0) fork();` How many processes exist in total at the end (assuming none exit early)? ______

<details><summary>Answer</summary>

**6.** First fork: 2 processes. Both execute the second fork: 4 processes, of which 2 are children of that fork and each forks once more: +2 = 6.
</details>

**Q5 (MCQ).** In producer–consumer with buffer size $N$, if the consumer waits on `mutex` before waiting on `full`, then:
(A) It is always correct (B) Deadlock can occur when the buffer is empty (C) The buffer can overflow (D) Starvation of producers is guaranteed

<details><summary>Answer</summary>

**(B).** Consumer holds mutex and blocks on `full`; producer can never enter to add an item.
</details>

**Q6 (MSQ).** A resource-allocation graph contains a cycle. Which statements are true?
(A) Deadlock exists if every resource in the cycle has one instance.
(B) Deadlock always exists.
(C) With multiple instances, a cycle does not guarantee deadlock.
(D) A cycle is necessary for deadlock.

<details><summary>Answer</summary>

**(A), (C), (D).**
</details>

**Q7 (NAT).** Three processes each need at most 4 units of a single resource type. Minimum units guaranteeing deadlock-freedom is ______.

<details><summary>Answer</summary>

**10.** $n(m-1)+1 = 3(3)+1 = 10$.
</details>

**Q8 (NAT).** TLB access 10 ns, memory access 80 ns, TLB hit ratio 0.95, single-level paging. EMAT in ns is ______.

<details><summary>Answer</summary>

**94.** $0.95(10+80)+0.05(10+160)=0.95(90)+0.05(170)=85.5+8.5=94$ ns.
</details>

**Q9 (NAT).** Reference string 2 3 4 2 5 2 3 with 3 frames, LRU replacement, frames initially empty. Page faults = ______.

<details><summary>Answer</summary>

**5.** 2F, 3F, 4F (frames 2,3,4); 2H; 5F evicts LRU 3 (frames 2,4,5); 2H; 3F evicts LRU 4. Total faults $= 3+1+1 = 5$.
</details>

**Q10 (MCQ).** Belady's anomaly can occur with:
(A) LRU (B) Optimal (C) FIFO (D) All page-replacement algorithms

<details><summary>Answer</summary>

**(C).** LRU/OPT are stack algorithms.
</details>

**Q11 (NAT).** Inode with 12 direct pointers, block size 4 KB, pointer size 4 bytes, one single-indirect pointer only. Maximum file size in KB is ______.

<details><summary>Answer</summary>

**4144 KB.** Pointers per block $q=4096/4=1024$. Blocks $=12+1024=1036$; size $=1036\times4=4144$ KB.
</details>

**Q12 (NAT).** Disk cylinders 0–99, head at 50 moving toward higher cylinders, queue 20, 80, 40, 90. Total head movement under SCAN is ______.

<details><summary>Answer</summary>

**128.** Serve 80, 90, continue to the end 99, reverse and serve 40, 20. Movement: 50→80 (30), 80→90 (10), 90→99 (9), 99→40 (59), 40→20 (20); total $=30+10+9+59+20=\mathbf{128}$ cylinders. (LOOK would stop at 90 and total 119 — the SCAN/LOOK distinction.)
</details>

---

## ✅ Revision checklist

- [ ] Scheduling: one Gantt trace each for FCFS/SJF/SRTF/RR on the same process set; averages computed
- [ ] Process states + fork counting (including conditional forks) without notes
- [ ] Producer–consumer semaphore order explained; one deadlock interleaving narrated
- [ ] Banker's: Need matrix, safety check, pretend-grant request — one full numerical
- [ ] RAG cycle: single-instance vs multi-instance distinction in one sentence
- [ ] EMAT: TLB version and page-fault version, units checked, model assumptions stated
- [ ] Page replacement frame table for FIFO/LRU/OPT on one string; Belady example reproduced
- [ ] Inode capacity + disk scheduling (SCAN vs LOOK vs C-SCAN) one numerical each
- [ ] Error log updated; every `?` guess resolved or re-drilled

## 📚 Sources and further reading

Original synthesis for this repo; consult these for depth (no text copied):

- NPTEL, *Operating System Fundamentals* (Prof. Santanu Chattopadhyay, IIT Kharagpur) — follows the GATE syllabus: https://nptel.ac.in/courses/106105214
- GeeksforGeeks, Last Minute Notes — Operating Systems: https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/
- GeeksforGeeks, Page Replacement Algorithms in Operating Systems: https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/
- GeeksforGeeks, Banker's Algorithm: https://www.geeksforgeeks.org/operating-systems/bankers-algorithm-in-operating-system-2/
- PYQ practice: https://gateoverflow.in/topic-exams · https://gateoverflow.in/previous-years
- NPTEL GATE portal and mocks: https://gate.nptel.ac.in/ · https://gate.nptel.ac.in/exam.html (free Sunday 2–5 pm IST mocks for registered learners; register by Friday 5 pm; 48-hour access)

---
[← Atlas home](../README.md) · [Operating Systems README](README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
