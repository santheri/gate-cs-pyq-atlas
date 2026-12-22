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

## 🧠 Important concepts in very simple words

Read this first if the detailed sections feel dense. Each idea is explained like a daily-life story, then the one line GATE loves to test is highlighted.

### 🧵 Process
- A process is a running program, like one open app with its own notebook, memory and current page bookmark.
- The operating system keeps a small record card for it, called the PCB, so it can pause and resume it later.
> [!IMPORTANT]
> **Remember this line:** A process has its own separate address space (its own private memory area).

### 🧶 Thread
- A thread is one line of work inside a process, like one worker in a shared office.
- Workers share the office, files and shared boards, but each worker has their own desk notes and current task.
> [!IMPORTANT]
> **Remember this line:** Threads share code, data, heap and open files; stack, registers and program counter are private.

### 🍴 Fork
- `fork()` photocopies the running process. After the copy, both the original and the copy continue from the same next line.
- So one fork makes 2 processes, and another fork by both makes 4.

```c
fork();
fork();
```

> [!IMPORTANT]
> **Remember this line:** $n$ sequential forks give $2^n$ processes in total, if every process reaches every fork.

### 🔄 Context switch
- This is the CPU stopping one job, saving its place, and loading another job's saved place.
- It is like changing chefs in a kitchen: necessary sometimes, but no food is cooked during the changeover itself.
> [!IMPORTANT]
> **Remember this line:** A context switch is pure overhead — useful work does not progress during it.

### ⏱️ Scheduling numbers: turnaround, waiting, response
- **Turnaround time** is total time from arrival to finish, like time from entering a shop to leaving with your order.
- **Waiting time** is turnaround minus actual CPU work. **Response time** is time until the job first gets the CPU.
> [!IMPORTANT]
> **Remember this line:** Waiting = Turnaround − Burst, where burst means the CPU time the job actually needs.

### 🏃 FCFS, SJF and SRTF
- **FCFS** means first come, first served. One very long job can block many short jobs behind it; this is the convoy effect.
- **SJF** picks the shortest arrived job next. **SRTF** can interrupt a running job when a new job has less work left.

| Algorithm | Simple picture | Main risk |
|---|---|---|
| FCFS | One queue, no jumping | Short jobs wait behind a long job |
| SJF | Shortest waiting job goes next | Long jobs may starve (wait very long) |
| SRTF | Always run the job closest to finishing | Long jobs may starve; many switches |

> [!IMPORTANT]
> **Remember this line:** SRTF gives minimum average waiting time, but only among jobs that have already arrived.

### 🎡 Round Robin and priority with aging
- Round Robin gives each job a small time slice, called a quantum, then moves to the next job in the queue.
- Priority scheduling runs the most important job first. Aging slowly raises the priority of waiting jobs so they are not ignored forever.
> [!IMPORTANT]
> **Remember this line:** Very small quantum means too much switching; very large quantum behaves almost like FCFS.

### 🚪 Critical section
- A critical section is the small part of code where shared data is changed, like two people editing the same bank balance.
- Only one should enter at a time, the decision of who enters should not get stuck, and nobody should wait forever.
> [!IMPORTANT]
> **Remember this line:** The three requirements are mutual exclusion, progress and bounded waiting.

### 🚦 Semaphore
- A semaphore is a counter with a waiting line. `wait` takes one token, or waits if none is free; `signal` returns a token and may wake someone.
- Think of a parking lot board showing free spaces: entry reduces the count, exit increases it.
> [!IMPORTANT]
> **Remember this line:** A mutex has an owner who must unlock it; a semaphore can be signalled by another thread.

### 🍞 Producer–consumer
- One side puts items into a fixed-size box and the other side takes items out.
- `empty` counts free slots, `full` counts filled slots, and `mutex` protects the box while someone is putting or taking.
> [!IMPORTANT]
> **Remember this line:** Wait on the counting semaphore (`empty` or `full`) before waiting on `mutex`, or deadlock can happen.

### 💀 Deadlock
- Deadlock is a traffic jam where everyone holds one road piece and waits for a piece held by someone else, so nobody can move.
- It needs four things together: exclusive holding, hold-and-wait, no forced taking away, and a circle of waiting.
> [!IMPORTANT]
> **Remember this line:** Breaking any one of the four Coffman conditions prevents deadlock.

### 🏦 Banker's algorithm
- The system acts like a careful bank manager: before giving resources, it checks whether everyone could still finish in some safe order.
- `Need` simply means maximum claim minus what the process already holds.
> [!IMPORTANT]
> **Remember this line:** Unsafe does not mean deadlocked; it only means deadlock might become possible later.

### 🕸️ Resource-allocation graph
- Draw arrows for “process wants resource” and “resource is given to process”. A circle in this drawing is a warning sign.
- If every resource has only one copy, that circle proves deadlock. With many copies, someone outside the circle may still finish and free a copy.
> [!IMPORTANT]
> **Remember this line:** A cycle is necessary for deadlock, but sufficient only when each resource has a single instance.

### 📄 Paging
- Memory is cut into equal-sized pages for a process and equal-sized frames in physical memory, like matching fixed-size boxes.
- The page table is the address book saying which frame holds each page. The offset, meaning position inside the page, stays unchanged.
> [!IMPORTANT]
> **Remember this line:** Paging removes external fragmentation but can waste up to almost one page inside the last page.

### 📚 Multilevel page table
- A single huge address book wastes space when a process uses only a small part of its address range.
- A multilevel table is like a book index pointing to smaller index pages, created only where needed.
> [!IMPORTANT]
> **Remember this line:** Multilevel paging saves page-table space but adds extra memory accesses on a TLB miss.

### ⚡ TLB and EMAT
- The TLB is a tiny fast notebook of recent page-to-frame translations, kept close to the CPU.
- EMAT means average memory access time: mostly fast hits, sometimes a slower miss to read the page table.
> [!IMPORTANT]
> **Remember this line:** For one-level paging, EMAT $= h(t+m) + (1-h)(t+2m)$.

### 🕳️ Page fault and thrashing
- A page fault means the needed page is not in memory, so the operating system must fetch it from disk; this is very slow compared with normal memory.
- Thrashing is when the system spends almost all its time fetching pages and almost no time doing real work.
> [!IMPORTANT]
> **Remember this line:** Even a tiny page-fault rate can dominate average access time because disk service is so slow.

### 🔁 Page replacement and Belady's anomaly
- When memory is full and a new page arrives, one old page must leave. FIFO removes the oldest loaded page; LRU removes the page unused for the longest time; Optimal removes the page needed farthest in the future.
- Belady's anomaly is the strange case where giving FIFO more frames causes more page faults.
> [!IMPORTANT]
> **Remember this line:** Among FIFO, LRU and Optimal, only FIFO can show Belady's anomaly.

### 🗂️ File allocation and inode
- A file's blocks can sit together, be linked like a chain, or be listed in an index block.
- An inode is the file's record card with size, permissions and block pointers. The file name is stored in the directory, not in the inode.
> [!IMPORTANT]
> **Remember this line:** Indirect pointers multiply capacity: one indirect block can point to a whole block full of block addresses.

### 💽 Disk scheduling
- Disk requests are like lift stops. FCFS serves in arrival order, SSTF goes to the nearest stop, and SCAN sweeps in one direction like a lift.
- LOOK is like SCAN, except the lift turns around at the last requested floor instead of going to the building's end.
> [!IMPORTANT]
> **Remember this line:** SCAN goes to the physical disk end; LOOK turns at the last request.

---

## 1. 🧵 Processes and threads 🟠

**In simple words:** a process is a running program with private memory; threads are workers inside it who share most things but keep their own stack and current position.

A **process** is a program in execution: code, data, heap, stack, registers, PCB (process control block — state, PC, registers, scheduling info, memory limits, open files). States: **new → ready → running → waiting (blocked) → terminated**; running → ready on preemption/timer, running → waiting on I/O or event, waiting → ready when the event completes. Only the dispatcher moves ready → running.

**Threads** share the process address space (code, data, heap, open files) but each has its own stack, registers and PC. Consequences GATE tests: thread creation/context switch is cheaper than process (no address-space switch, TLB mostly survives); one thread crashing can kill the process; user-level threads block the whole process on a blocking syscall (many-to-one), kernel threads do not.

**Fork counting.** Each `fork()` duplicates the caller; both continue after the call. $n$ sequential forks in one process ⇒ $2^n$ total processes, $2^n-1$ created. In a loop, count carefully who executes later iterations; a `fork()` inside a condition or after `&&`/`||` short-circuit is a favourite trap. `exec` replaces the image (same PID); `wait` reaps a zombie (terminated child whose parent has not waited); orphan is adopted by init.

> [!IMPORTANT]
> **Worked example (original).** How many processes exist after:
> ```c
> fork();
> fork();
> fork();
> ```
> Each fork doubles: $2^3 = \mathbf{8}$ total (7 created). If instead `for (i=0;i<3;i++) fork();` — also 8, because every existing process loops. But `if (fork()==0) fork();` gives 3 total: parent + child + grandchild.

**Context switch** saves/restores PCB state; it is pure overhead (no useful work), triggered by timer interrupt, I/O, or higher-priority arrival. CPU utilisation with quantum $q$ and switch cost $s$: $\frac{q}{q+s}$ for CPU-bound round robin.

> **Quick-check:** Which is shared between threads of one process — stack or heap?
>
> **Answer:** Heap is shared; stack is private. Global variables are shared, local variables are private.

---

## 2. ⏱️ CPU scheduling 🔴

**In simple words:** scheduling decides which ready job gets the CPU next, and the formulas measure how long jobs wait and how quickly they first respond.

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

**In simple words:** when several threads touch shared data, we need traffic rules so their steps do not mix in harmful ways.

A **critical section** needs three properties: **mutual exclusion**, **progress** (no indefinite postponement of a decision when the section is free), **bounded waiting** (a bound on how many times others enter first). Race condition = outcome depends on interleaving; atomicity is the cure.

**Hardware primitives:** test-and-set / compare-and-swap (spinlocks — busy waiting, fine for short sections on multiprocessors, wasteful otherwise). **Peterson's solution** (2 processes, flag + turn) satisfies all three properties in software; know why both variables are needed.

**Semaphores.** Counting semaphore: integer + wait queue. `wait(S)` (P): decrement, block if negative (definitions vary — some block at zero; check the question's convention). `signal(S)` (V): increment, wake one waiter. Binary semaphore ≈ mutex, but a mutex has **ownership** (only the locker unlocks); a semaphore can be signalled by another thread — that is what makes it useful for ordering.

**Producer–consumer (bounded buffer, size $N$):** `mutex=1`, `empty=N`, `full=0`.
```text
Producer:
    wait(empty)
    wait(mutex)
    add item
    signal(mutex)
    signal(full)

Consumer:
    wait(full)
    wait(mutex)
    remove item
    signal(mutex)
    signal(empty)
```
> [!IMPORTANT]
> **Order of waits is the whole question.** If the producer does `wait(mutex)` before `wait(empty)` and the buffer is full, it holds the mutex while blocked; the consumer can never enter to free a slot — deadlock. Counting semaphore first, mutex second. Simulate initial values literally; do not guess.

**Classic problems (one line each):**

- **Readers–writers:** readers may share; a writer is exclusive; reader-preference can starve writers.
- **Dining philosophers:** deadlock if all grab the left fork — fix by ordering, limiting seats to $n-1$, or asymmetric pickup.
- **Sleeping barber:** a semaphore trio coordinates barber, customers and chairs.

**Monitors:** mutual exclusion is implicit; condition variables `wait`/`signal` release/reacquire the monitor lock — a signalled thread may need to recheck its condition (Mesa semantics), hence `while` loops, not `if`.

**PYQ pattern:** given semaphore code, "which interleavings/deadlocks are possible" MSQ; maximum/minimum possible value of a shared variable after concurrent increments (lost updates); initial semaphore value needed for a given ordering.

> **Quick-check:** Two processes each do `x = x + 1` (load, add, store) once, and $x$ starts at 0. What are the possible final values?
>
> **Answer:** 1 (lost update) or 2.

---

## 4. 💀 Deadlock 🔴

**In simple words:** deadlock is a circular traffic jam of processes, each holding something and waiting for something held by another.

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

**In simple words:** paging lets a process use scattered fixed-size blocks of physical memory while thinking its memory is one smooth space.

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

**In simple words:** file systems decide where file blocks live and how to find them; disk scheduling decides the order of visiting disk locations.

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

**IPC/protection (light):**

- **Pipes:** byte stream for related processes; named pipes/FIFOs work for unrelated processes.
- **Shared memory:** fastest, but needs synchronisation.
- **Message passing:** kernel-mediated, slower, safer.
- **Sockets:** communication across machines.
- **Protection:** user/kernel mode bit, base-limit registers, access-control lists vs capability lists.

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

#### Q1 (NAT)
Processes P1 (arrival 0, burst 4), P2 (arrival 1, burst 2) and P3 (arrival 2, burst 1) run under SRTF.

Average waiting time is:

Your answer: ______

<details>
<summary>✅ Answer Q1</summary>

**1.33** (4/3). Trace: P1 0–1 (remaining 3); P2 arrives (2 < 3) and preempts, runs 1–2 (remaining 1); P3 arrives with burst 1, tied with P2's remaining — either order gives the same total waiting; say P2 2–3, P3 3–4, P1 4–7. Waiting: P1 $=7-0-4=3$; P2 $=3-1-2=0$; P3 $=4-2-1=1$. Average $=4/3\approx\mathbf{1.33}$.

</details>

#### Q2 (MCQ)
The convoy effect is associated with:

- **A.** SRTF
- **B.** FCFS
- **C.** Round Robin with small quantum
- **D.** MLFQ

<details>
<summary>✅ Answer Q2</summary>

**(B).** Short processes queue behind one long process.

</details>

#### Q3 (MSQ)
Which are shared between threads of the same process?

- **A.** Heap
- **B.** Stack
- **C.** Open file table
- **D.** Program counter

<details>
<summary>✅ Answer Q3</summary>

**(A) and (C).** Stack and PC are per-thread.

</details>

#### Q4 (NAT)
A program executes:

```c
fork();
if (fork() == 0)
    fork();
```

How many processes exist in total at the end, assuming none exit early?

Your answer: ______

<details>
<summary>✅ Answer Q4</summary>

**6.** First fork: 2 processes. Both execute the second fork: 4 processes, of which 2 are children of that fork and each forks once more: +2 = 6.

</details>

#### Q5 (MCQ)
In producer–consumer with buffer size $N$, if the consumer waits on `mutex` before waiting on `full`, then:

- **A.** It is always correct
- **B.** Deadlock can occur when the buffer is empty
- **C.** The buffer can overflow
- **D.** Starvation of producers is guaranteed

<details>
<summary>✅ Answer Q5</summary>

**(B).** Consumer holds mutex and blocks on `full`; producer can never enter to add an item.

</details>

#### Q6 (MSQ)
A resource-allocation graph contains a cycle. Which statements are true?

- **A.** Deadlock exists if every resource in the cycle has one instance.
- **B.** Deadlock always exists.
- **C.** With multiple instances, a cycle does not guarantee deadlock.
- **D.** A cycle is necessary for deadlock.

<details>
<summary>✅ Answer Q6</summary>

**(A), (C), (D).**

</details>

#### Q7 (NAT)
Three processes each need at most 4 units of a single resource type.

Minimum units guaranteeing deadlock-freedom is:

Your answer: ______

<details>
<summary>✅ Answer Q7</summary>

**10.** $n(m-1)+1 = 3(3)+1 = 10$.

</details>

#### Q8 (NAT)
TLB access is 10 ns, memory access is 80 ns, TLB hit ratio is 0.95, and paging is single-level.

EMAT in ns is:

Your answer: ______

<details>
<summary>✅ Answer Q8</summary>

**94.** $0.95(10+80)+0.05(10+160)=0.95(90)+0.05(170)=85.5+8.5=94$ ns.

</details>

#### Q9 (NAT)
Reference string:

```text
2 3 4 2 5 2 3
```

There are 3 frames, LRU replacement is used, and frames are initially empty.

Page faults =

Your answer: ______

<details>
<summary>✅ Answer Q9</summary>

**5.** 2F, 3F, 4F (frames 2,3,4); 2H; 5F evicts LRU 3 (frames 2,4,5); 2H; 3F evicts LRU 4. Total faults $= 3+1+1 = 5$.

</details>

#### Q10 (MCQ)
Belady's anomaly can occur with:

- **A.** LRU
- **B.** Optimal
- **C.** FIFO
- **D.** All page-replacement algorithms

<details>
<summary>✅ Answer Q10</summary>

**(C).** LRU/OPT are stack algorithms.

</details>

#### Q11 (NAT)
An inode has 12 direct pointers, block size 4 KB, pointer size 4 bytes, and one single-indirect pointer only.

Maximum file size in KB is:

Your answer: ______

<details>
<summary>✅ Answer Q11</summary>

**4144 KB.** Pointers per block $q=4096/4=1024$. Blocks $=12+1024=1036$; size $=1036\times4=4144$ KB.

</details>

#### Q12 (NAT)
Disk cylinders are 0–99, the head is at 50 moving toward higher cylinders, and the queue is:

```text
20, 80, 40, 90
```

Total head movement under SCAN is:

Your answer: ______

<details>
<summary>✅ Answer Q12</summary>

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
