# Computer Networks

📖 **Detailed study notes: [NOTES.md](NOTES.md)** — concepts, worked numericals, cheat sheet and original practice questions for the Tue 29 Dec sprint slot.

**Approximate weightage:** ~8.3 avg (range 6-10) · **Priority:** S · **Sprint slot:** 29 Dec

> Weightages are approximate analyst estimates from tagging past papers, not official guarantees. GATE does not publish subject-wise marks. Sources: [weightage analysis 2014-2026](https://www.pennylume.com/blog/gate-cse-subject-wise-weightage) · [topic frequency 2021-2026](https://www.zenalpha.me/blog/gate-cs-most-important-topics-pyq-analysis) · [GATE 2027 syllabus summary](https://www.pennylume.com/blog/gate-cse-syllabus-2027)

## Why it matters

A top core subject with very repeatable numericals: subnetting/CIDR, sliding window, TCP. Note the 2027 syllabus trimmed named protocols (ARP/DHCP/UDP/SMTP/FTP no longer named) — deprioritise those old PYQs.

## Important topics (ranked from ~15 years of PYQs)

PYQ practice: open the [GATE Overflow topic-wise PYQ tests](https://gateoverflow.in/topic-exams) and filter to this subject, then the topic named in the last column. Full papers by year: [GATE Overflow previous years](https://gateoverflow.in/previous-years).

| Tier | Topic | Related / prerequisite topics | What GATE typically asks | PYQ practice (filter) |
|---|---|---|---|---|
| Must-master | **IPv4, CIDR, subnetting, fragmentation, NAT** | Binary arithmetic | Subnet counts/hosts, longest-prefix match, fragment offsets (8-byte units), NAT table behaviour. | [Topic tests](https://gateoverflow.in/topic-exams) → Subnetting / IP Addressing / Fragmentation |
| Must-master | **Data link layer: sliding window, stop-and-wait, error detection** | Probability (frame error) | Efficiency/throughput with propagation delay, sequence-number bits, CRC computation, Go-Back-N vs selective repeat. | [Topic tests](https://gateoverflow.in/topic-exams) → Sliding Window / Stop and Wait / CRC Polynomial |
| Must-master | **TCP flow and congestion control** | Sliding window | Window sizes, RTT estimation idea, slow start/congestion avoidance traces, sequence/ACK arithmetic. | [Topic tests](https://gateoverflow.in/topic-exams) → TCP / Congestion Control |
| High-yield | **Routing: distance vector and link state** | Graph algorithms (Dijkstra) | Routing-table updates, count-to-infinity, Dijkstra trace in link-state routing. | [Topic tests](https://gateoverflow.in/topic-exams) → Routing / Distance Vector Routing |
| High-yield | **Switching, delay, layering, DNS/HTTP, socket API basics** | — | Transmission vs propagation delay, circuit/packet switching, application-layer statements that remain in syllabus. | [Topic tests](https://gateoverflow.in/topic-exams) → Packet Switching / Network Layering / Application Layer Protocols |
| Good-to-cover | **MAC/Ethernet basics still in syllabus** | Data link layer | CSMA/CD minimum frame size idea; keep light after the 2027 trim. | [Topic tests](https://gateoverflow.in/topic-exams) → CSMA CD / Ethernet |

## Study tracker

- [ ] IPv4, CIDR, subnetting, fragmentation, NAT (Must-master) — notes done · PYQs done · error-logged
- [ ] Data link layer: sliding window, stop-and-wait, error detection (Must-master) — notes done · PYQs done · error-logged
- [ ] TCP flow and congestion control (Must-master) — notes done · PYQs done · error-logged
- [ ] Routing: distance vector and link state (High-yield) — notes done · PYQs done · error-logged
- [ ] Switching, delay, layering, DNS/HTTP, socket API basics (High-yield) — notes done · PYQs done · error-logged
- [ ] MAC/Ethernet basics still in syllabus (Good-to-cover) — notes done · PYQs done · error-logged

## Common traps

- Fragment offset is in units of 8 bytes; MF flag and total length change per fragment.
- Sliding-window efficiency: window size vs bandwidth-delay product; bits needed for sequence numbers differ for GBN vs SR.
- TCP congestion: threshold halving and window growth per RTT, not per ACK.

## Revision checklist

- [ ] Subnetting speed drill (20 questions)
- [ ] Delay/efficiency formula sheet
- [ ] TCP trace practice

---
[← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
