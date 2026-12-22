# Operating Systems

**Approximate weightage:** ~8.1 avg (range 6-10) · **Priority:** S · **Sprint slot:** 26 Dec

> 📖 **Detailed study notes:** [NOTES.md](NOTES.md) — explanations, worked examples, cheat-sheet and original practice for the sprint day.

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

A top core subject and the most NAT/MSQ-heavy: paging and scheduling numericals repeat in style every year. Solve PYQs until the calculations are automatic.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **Memory management: paging, virtual memory, TLB, page replacement** | COA cache, probability (EMAT) | Effective access time, page-table size/multilevel paging, FIFO/LRU/optimal traces, Belady's anomaly, thrashing. | [Topic tests](https://gateoverflow.in/topic-exams) → Virtual Memory / Page Replacement / Memory Management |
| Must-master | **CPU scheduling** | Processes, queues | FCFS/SJF/SRTF/RR/priority traces, waiting/turnaround averages, convoy effect, multilevel queues. | [Topic tests](https://gateoverflow.in/topic-exams) → Process Scheduling |
| Must-master | **Synchronisation: semaphores, critical section, deadlock** | Processes/threads | Producer-consumer style code analysis, Banker's algorithm safety, resource-allocation graphs, deadlock conditions. | [Topic tests](https://gateoverflow.in/topic-exams) → Process Synchronization / Semaphore / Bankers Algorithm |
| High-yield | **Processes, threads, fork, system calls** | C programming | Fork counting, thread sharing vs private state, process state transitions, context-switch cost. | [Topic tests](https://gateoverflow.in/topic-exams) → Threads / Fork System Call / Process |
| High-yield | **File systems and disk scheduling** | Indexing (DBMS B+ trees) | Inode direct/indirect block capacity, allocation methods, FCFS/SSTF/SCAN/C-SCAN head movement. | [Topic tests](https://gateoverflow.in/topic-exams) → File System / Disk Scheduling |
| Good-to-cover | **IPC, protection, Unix basics** | Synchronisation | Pipes/shared memory/message passing statements; keep this light. | [Topic tests](https://gateoverflow.in/topic-exams) → Unix / System Calls |

## Study tracker

- [ ] Memory management: paging, virtual memory, TLB, page replacement (Must-master) — notes done · PYQs done · error-logged
- [ ] CPU scheduling (Must-master) — notes done · PYQs done · error-logged
- [ ] Synchronisation: semaphores, critical section, deadlock (Must-master) — notes done · PYQs done · error-logged
- [ ] Processes, threads, fork, system calls (High-yield) — notes done · PYQs done · error-logged
- [ ] File systems and disk scheduling (High-yield) — notes done · PYQs done · error-logged
- [ ] IPC, protection, Unix basics (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- EMAT: include TLB hit ratio and page-fault service time exactly as stated; read whether page table is in memory.
- Scheduling: arrival times change everything; SRTF re-evaluates at each arrival.
- Semaphore initial values decide the answer; simulate, do not guess.

## Revision checklist

- [ ] Paging/EMAT formula sheet + 20 PYQs
- [ ] Scheduling trace drill (all algorithms)
- [ ] Deadlock safety-algorithm practice

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
