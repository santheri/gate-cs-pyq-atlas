# 🌐 Computer Networks — Detailed Study Notes

![Priority](https://img.shields.io/badge/priority-S-red) ![Weightage](https://img.shields.io/badge/avg%20marks-~8.3-blue) ![Sprint](https://img.shields.io/badge/sprint-Tue%2029%20Dec-red) ![Status](https://img.shields.io/badge/GATE-CS%202027%20%2B%202028-green)

> **Sprint slot: Tuesday, 29 December 2026** · Sprint window 23 Dec 2026–3 Jan 2027 · GATE CS 2027 is a serious attempt, with 2028 as the main aim — build reusable formula fluency and an error log, not one-day recall.

> [!WARNING]
> **2027 syllabus trim (from the [README](README.md)):** named protocols **ARP / DHCP / UDP / SMTP / FTP are no longer named** in the 2027 syllabus summary used by this atlas. Deprioritise old PYQs that hinge only on those names/details. TCP, IPv4/CIDR, data-link sliding window, routing, DNS/HTTP remain the centre of gravity. (UDP still appears below only as TCP's contrast and for DNS transport — one line, not a chapter.)

## 📖 How to use these notes (one sprint day)

1. **Numericals first (90 min):** §§3–5 — subnetting, fragmentation, sliding-window efficiency, TCP window traces. This subject pays for arithmetic done calmly with units.
2. **Concepts (60 min):** §§1–2, 6–8 — layering, framing/CRC, routing, DNS/HTTP, MAC basics.
3. **Drill (60 min):** the 14 original questions at the end, timed, then [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) filtered to Subnetting / IP Addressing / Fragmentation, Sliding Window / Stop and Wait / CRC Polynomial, TCP / Congestion Control, Routing.
4. **Close the loop (15 min):** log misses in the [error log](../error-log/README.md) as concept / silly / time / never-seen.
5. **Later:** full papers at [GATE Overflow previous years](https://gateoverflow.in/previous-years); free Sunday mocks via [NPTEL GATE portal](https://gate.nptel.ac.in/) and its [exam page](https://gate.nptel.ac.in/exam.html) — Sundays 2–5 pm IST, register by Friday 5 pm / 48 hours ahead (as verified for this atlas; re-check before relying on it). Never reproduce NPTEL questions here.

## 🗺️ Topic map

| Tier (from README) | Topic | § | GATE typically asks |
|---|---|---|---|
| 🔴 Must-master | IPv4, CIDR, subnetting, fragmentation, NAT | 4 | Hosts/subnets, longest-prefix match, fragment offsets, NAT table |
| 🔴 Must-master | Data link: sliding window, stop-and-wait, error detection | 2–3 | Efficiency with propagation delay, sequence bits, CRC, GBN vs SR |
| 🔴 Must-master | TCP flow & congestion control | 5 | Window size, RTT estimation, slow-start/avoidance traces, seq/ACK |
| 🟠 High-yield | Routing: distance vector & link state | 6 | Table updates, count-to-infinity, Dijkstra trace |
| 🟠 High-yield | Switching, delay, layering, DNS/HTTP, sockets | 1, 7 | Transmission vs propagation delay, packet switching, app-layer facts |
| 🟡 Good-to-cover | MAC/Ethernet basics still in syllabus | 8 | CSMA/CD minimum frame size; keep light after the trim |

---

## 1. 🧅 Layering, switching and delay 🟠

**Why layers:** each layer offers a service to the one above and hides how it is done; peers communicate via a protocol, adjacent layers via an interface. TCP/IP stack for GATE: **Application** (DNS, HTTP) → **Transport** (TCP; ports identify processes) → **Network** (IPv4; host-to-host, best-effort) → **Data link** (frames between adjacent nodes; MAC addresses) → **Physical** (bits/signals). Encapsulation: data → segment → packet/datagram → frame → bits, each step adding a header (and the link layer a trailer/FCS). A router processes up to network layer; a switch up to link layer; a hub/repeater only physical. **Socket** = (IP address, port) endpoint; a TCP connection is identified by the 4-tuple (src IP, src port, dst IP, dst port), so one server port serves many clients.

**Circuit vs packet switching:** circuit switching reserves a dedicated path (guaranteed rate, setup cost, idle waste); packet switching shares links statistically (store-and-forward at routers, queueing delay, possible loss). GATE numericals: total time to push $P$ packets over $H$ hops, each hop transmission time $T_t=L/R$ (ignore propagation): first packet arrives after $H\cdot T_t$, the rest pipeline one per $T_t$:

> [!IMPORTANT]
> $$\text{Packet switching time} = (H+P-1)\cdot \frac{L}{R} \quad (+\ H\cdot T_p \text{ if propagation counted})$$
> Delays: **transmission** $T_t=L/R$ (push bits onto link), **propagation** $T_p=d/v$ (bits travel), **queueing** (waiting in router buffers), **processing**. Bandwidth–delay product $R \times RTT$ = bits "in flight" — the window needed to keep a pipe full.

> [!NOTE]
> **Worked example (original).** 1500-byte packet, 10 Mbps link, 1000 km, signal speed $2\times10^8$ m/s. $T_t = 12000/10^7 = 1.2$ ms; $T_p = 10^6/(2\times10^8)=5$ ms. Propagation dominates — doubling bandwidth halves only the 1.2 ms. Distinguishing these two is half of all delay questions.

**Traps:** Mbps vs MB/s (×8); $T_p$ independent of packet size and rate; queueing delay is the variable one. **Quick-check:** Which delay shrinks if you buy a faster link but same distance? *(Transmission only.)*

---

## 2. 🔗 Data link layer: framing and error detection 🔴

**Framing** marks frame boundaries: byte stuffing (escape flag/ESC bytes in data), bit stuffing (HDLC-style: after five consecutive 1s insert a 0, so `01111110` flag never appears in data), or length fields. **Error detection** adds redundancy; it detects, it does not correct (unless Hamming-style codes are specified).

- **Parity:** 1 bit; detects odd number of bit errors. 2D parity can locate a single-bit error.
- **Checksum:** sum of words with end-around carry, complement stored; receiver re-sums. (IP/TCP style.)
- **CRC (cyclic redundancy check):** treat data as a polynomial; generator $G$ of degree $r$ agreed by both sides. Append $r$ zero bits, divide by $G$ using modulo-2 (XOR) division, remainder ($r$ bits) replaces the zeros. Receiver divides the whole codeword by $G$; remainder 0 ⇒ accept. Detects all burst errors of length ≤ $r$, all single/double-bit errors for suitable $G$, and odd numbers of errors if $G$ has factor $(x+1)$. Background: [GeeksforGeeks error detection](https://www.geeksforgeeks.org/computer-networks/error-detection-in-computer-networks/) and [checksum vs CRC](https://www.geeksforgeeks.org/computer-networks/difference-between-checksum-and-crc/).

> [!NOTE]
> **Worked example (original).** Data `1011001`, generator $G=x^3+x^2+1$ → `1101`, so $r=3$. Append `000`: `1011001000`. Mod-2 division by `1101` gives remainder `110`. Transmit `1011001 110`. Receiver divides `1011001110` by `1101` → remainder `000` ⇒ no detected error. (Verify by XOR division on paper — that *is* the GATE skill.)

**Hamming distance** $d_{min}$ of a code: to *detect* up to $s$ errors need $d_{min}\ge s+1$; to *correct* up to $t$ errors need $d_{min}\ge 2t+1$.

**PYQ pattern:** compute a CRC remainder; bit-stuff a given string; "which error patterns does this generator miss?" (any error polynomial divisible by $G$). **Trap:** remainder width is $r$ = degree, generator width is $r+1$ bits.

---

## 3. 🪟 Sliding window: stop-and-wait, Go-Back-N, Selective Repeat 🔴

Let $T_t$ = frame transmission time, $T_p$ = one-way propagation, $a=T_p/T_t$. Assume ACKs are tiny and processing/queueing are ignored unless stated.

> [!IMPORTANT]
> $$\eta_{\text{stop-and-wait}}=\frac{T_t}{T_t+2T_p}=\frac{1}{1+2a}, \qquad \eta_{\text{window }W}=\min\!\left(1,\ \frac{W}{1+2a}\right)$$
> Full utilisation needs $W \ge 1+2a$ (window covers a full round trip). Throughput $=\eta \times$ link rate (adjust if frame includes header overhead: useful fraction $=\frac{\text{data}}{\text{frame}}$).

| | Stop-and-wait | Go-Back-N (GBN) | Selective Repeat (SR) |
|---|---|---|---|
| Sender window | 1 | $W$ | $W$ |
| Receiver window | 1 | 1 (in-order only) | $W$ (buffers out-of-order) |
| ACK type | individual | cumulative | individual |
| On loss of frame $i$ | resend $i$ | resend $i$ and all after it | resend only $i$ |
| Max $W$ with $n$-bit seq numbers | 1 ($n\ge1$) | $2^n-1$ | $2^{n-1}$ |
| Min seq numbers needed | 2 | $W+1$ | $2W$ |

Why the limits: sequence numbers wrap modulo $2^n$. GBN receiver expects exactly one number, so sender must not use all $2^n$ (else a retransmission is indistinguishable from new data). SR receiver accepts a window of $W$, so sender + receiver windows must not overlap after wrap: $2W \le 2^n$. Comparison summary: [GeeksforGeeks sliding-window summary](https://www.geeksforgeeks.org/computer-networks/sliding-window-protocols-summary-with-questions/) and [stop-and-wait vs GBN vs SR](https://www.geeksforgeeks.org/computer-networks/difference-between-stop-and-wait-gobackn-and-selective-repeat/).

> [!NOTE]
> **Worked example (original).** Link 10 Mbps, frame 625 bytes → $T_t=5000/10^7=0.5$ ms. $T_p=10$ ms, so $a=20$, $1+2a=41$. Stop-and-wait efficiency $=1/41\approx2.4\%$. With $W=16$: $\eta=16/41\approx39\%$, throughput $\approx3.9$ Mbps. To fill the pipe need $W\ge41$ frames; GBN then needs $n$ with $2^n-1\ge41$, i.e. $n=6$ (63); SR needs $2^{n-1}\ge41$, i.e. $n=7$ (64). Same window, SR costs one extra sequence bit — a favourite MSQ.

**With errors:** if frame error probability is $p$, SR efficiency scales roughly by $(1-p)$ (only lost frames resent), while GBN degrades faster because one loss wastes a window of good frames. If a question gives a specific model/formula, use theirs; state assumptions. **Traps:** using RTT $=2T_p$ but forgetting $+T_t$ in the cycle; efficiency capped at 1 (never report 130%); header bytes count in $T_t$ but not in useful data; sequence *bits* vs sequence *numbers*.

**Quick-check:** $a=4$, $W=5$: efficiency? *($5/9\approx56\%$.)* Minimum $n$ for SR with $W=12$? *($2^{n-1}\ge12\Rightarrow n=5$.)*

---

## 4. 🌍 IPv4, CIDR, subnetting, fragmentation, NAT 🔴

IPv4: 32-bit addresses, connectionless best-effort datagrams, header 20 bytes without options (IHL in 4-byte words, 5–15), total length ≤ 65535, TTL decremented per hop, header checksum covers header only. **CIDR** notation $a.b.c.d/n$: first $n$ bits are the prefix, remaining $h=32-n$ are host bits.

> [!IMPORTANT]
> $$\text{addresses in block}=2^{h}, \qquad \text{usable hosts}=2^{h}-2\ (h\ge2)$$
> Network address = IP AND mask (host bits 0); directed broadcast = host bits all 1. Borrowing $s$ host bits ⇒ $2^s$ subnets. Forwarding uses **longest-prefix match**: among matching entries, the largest $n$ wins.

> [!NOTE]
> **Worked example A (original).** $192.168.10.77/26$: mask $255.255.255.192$, block size $64$ in last octet. Network $192.168.10.64$, broadcast $192.168.10.127$, usable $.65$–$.126$ (62 hosts). $.77$ is a valid host. ✓
>
> **Worked example B — VLSM (original).** Split $192.168.1.0/24$ for 100, 50, 25, 10 hosts, largest first: 100 → /25 ($.0$–$.127$, 126 usable); 50 → /26 ($.128$–$.191$, 62); 25 → /27 ($.192$–$.223$, 30); 10 → /28 ($.224$–$.239$, 14). Each block starts on a multiple of its own size — alignment is the whole game.
>
> **Worked example C — longest prefix (original).** Table: $10.0.0.0/8\to P_1$, $10.1.0.0/16\to P_2$, $10.1.2.0/24\to P_3$, default $\to P_4$. Destination $10.1.2.9$ matches all three prefixes; longest is /24 → $P_3$. Destination $10.2.0.1$ matches only /8 → $P_1$.

**Aggregation/supernetting:** $2^k$ contiguous, aligned blocks of size $2^h$ merge into one prefix $k$ bits shorter — only if the first block starts on the combined boundary.

### Fragmentation

If a datagram exceeds the next link's MTU and DF = 0, a router fragments it; **only the destination reassembles**. Each fragment gets its own IP header, same Identification; MF = 1 on all but the last; **fragment offset is in units of 8 bytes** and counts original *data* bytes before this fragment. Non-last fragments carry a multiple of 8 data bytes: max data per fragment $=\lfloor(\text{MTU}-\text{header})/8\rfloor\times8$.

> [!NOTE]
> **Worked example D (original).** Datagram 3000 bytes total (20 header + 2980 data), MTU 1000. Max data/fragment $=\lfloor980/8\rfloor\times8=976$. Fragments: data 976, 976, 976, 52 (total lengths 996, 996, 996, 72); offsets $0, 122, 244, 366$ ($976/8=122$); MF $=1,1,1,0$. Check: $976\times3+52=2980$. ✓ Background: [IPv4 fragmentation & CIDR notes](https://gateiit.in/gate-cse/syllabus/computer-networks/ipv4-fragmentation-cidr-notation-and-network-address-translation-nat).

### NAT

A NAT router rewrites outgoing packets: private source IP/port → its public IP and a chosen port, recording the mapping; replies are rewritten back using the table. Many internal hosts share one public address, distinguished by port. Consequences GATE probes: inbound connections need an existing mapping (or port forwarding); the same internal socket to different destinations may reuse or change external port depending on NAT type — only claim what the question states.

**Traps:** $-2$ hosts only for ordinary subnets (/31 point-to-point and /32 host route are special — flag if asked); subnet count $2^s$ in modern CIDR (old "minus 2 subnets" only if question says classful/subnet-zero excluded); offset units; MTU includes IP header. **Quick-check:** Hosts in a /27? *(30.)* Prefix needed for 500 hosts? *($h=9$, /23, 510 usable.)*

---

## 5. 🚚 Transport layer: TCP flow & congestion control 🔴

TCP gives a reliable, in-order **byte stream**: sequence numbers count bytes (segment's seq = first data byte), ACK number = next byte expected (cumulative). Connection setup is a 3-way handshake (SYN, SYN-ACK, ACK — SYN and FIN each consume one sequence number); teardown uses FIN/ACK exchanges. MSS = largest data chunk per segment, typically MTU minus IP/TCP headers.

**Flow control** protects the *receiver*: each ACK advertises **rwnd** (free receive buffer). **Congestion control** protects the *network*: sender keeps **cwnd**. At all times:

> [!IMPORTANT]
> $$\text{bytes in flight} \le \min(\text{rwnd},\ \text{cwnd}), \qquad \text{throughput} \lesssim \frac{\text{window}}{RTT}$$
> A window smaller than the bandwidth–delay product caps throughput no matter how fast the link is.

> [!NOTE]
> **Worked example A (original).** rwnd $=64$ KB $=65536$ bytes, RTT $=80$ ms, link 100 Mbps. Max throughput $\approx 65536\times8/0.08 \approx 6.55$ Mbps — the window, not the link, is the bottleneck. Filling 100 Mbps at 80 ms needs BDP $=10^8\times0.08/8=1$ MB of window.

### Congestion control (classic Reno-style, as GATE tests it)

Measure cwnd in MSS units. **Slow start:** cwnd grows by 1 MSS per ACK ⇒ doubles per RTT (exponential), until ssthresh. **Congestion avoidance (AIMD):** grow by ~1 MSS per RTT (additive increase: per ACK add $\text{MSS}^2/\text{cwnd}$ in bytes). On loss:
- **Timeout:** ssthresh $=$ cwnd$/2$, cwnd $=1$ MSS, slow start again.
- **3 duplicate ACKs (fast retransmit/recovery):** ssthresh $=$ cwnd$/2$, cwnd $\approx$ ssthresh (halved, not reset to 1), then congestion avoidance. (Exact cwnd inflation during fast recovery varies by variant — follow the question's stated model.)

> [!NOTE]
> **Worked example B — trace (original).** cwnd $=1$, ssthresh $=16$ (MSS units), no loss until noted. RTTs: $1\to2\to4\to8\to16$ (slow start, doubling). At 16 = ssthresh, switch to avoidance: $17,18,19,20$. Suppose loss at cwnd $=20$ detected by **timeout**: ssthresh $=10$, cwnd $=1$, then $2,4,8$, next would double to 16 but crosses ssthresh 10 — in textbook traces cwnd is capped/enters avoidance at 10, then $11,12,\ldots$ If instead loss at 20 were signalled by 3 dupACKs: ssthresh $=10$, cwnd $\approx10$, avoidance $11,12,\ldots$ Same halving, very different restart — GATE's favourite distinction.
>
> **Worked example C — seq/ACK arithmetic (original).** MSS $=1000$. Sender transmits segments seq 5000, 6000, 7000. Middle segment lost; receiver ACKs 6000 repeatedly (cumulative: "next expected 6000") — those repeats are duplicate ACKs. Retransmit seq 6000; receiver now ACKs 8000. ACK number is never "last received + 1" unless everything before it arrived.

### RTT estimation and timeout

TCP smooths samples (EWMA) and tracks deviation; retransmission timeout (RTO) sits above the estimate:

> [!IMPORTANT]
> $$\text{Err}=\text{SampleRTT}-\text{EstimatedRTT}$$
> $$\text{EstimatedRTT} \mathrel{+}= \alpha\cdot\text{Err}\ (\alpha=1/8), \qquad \text{DevRTT}=(1-\beta)\text{DevRTT}+\beta|\text{Err}|\ (\beta=1/4)$$
> $$\text{RTO}=\text{EstimatedRTT}+4\cdot\text{DevRTT}$$
> Karn's rule: never take an RTT sample from a retransmitted segment (ACK ambiguity); on timeout, double RTO (exponential backoff). Background: [TCP timeout calculation](https://tcpcc.systemsapproach.org/algorithm.html).

> [!NOTE]
> **Worked example D (original).** EstimatedRTT $=100$ ms, DevRTT $=20$ ms, new sample $140$ ms. Err $=40$. DevRTT $=0.75(20)+0.25(40)=25$ ms. EstimatedRTT $=100+40/8=105$ ms. RTO $=105+4(25)=205$ ms. (Order matters in some presentations: deviation uses the *old* estimate — as here.)

**UDP in one line** (deprioritised per trim, needed as contrast): connectionless, no reliability/flow/congestion control, small header, port demultiplexing only — used where timeliness beats completeness, e.g. DNS queries.

**Traps:** cwnd growth *per RTT*, not per ACK, in avoidance; ssthresh halving uses cwnd *at loss*; rwnd vs cwnd; ACK = next expected byte; SYN/FIN consume sequence numbers but carry no data. **Quick-check:** cwnd $=32$ MSS in avoidance, no loss: after 3 RTTs? *(35 MSS.)* After timeout at 32? *(ssthresh 16, cwnd 1.)*

---

## 6. 🧭 Routing: distance vector & link state 🟠

Routing builds forwarding tables; forwarding uses them (longest-prefix match, §4). Model: graph, link costs, least-cost paths.

**Distance vector (DV)** — distributed Bellman–Ford. Each router knows costs to neighbours and the last vector each neighbour advertised:

> [!IMPORTANT]
> $$D_x(y)=\min_{v\ \text{neighbour of }x}\{\,c(x,v)+D_v(y)\,\}$$
> Routers exchange vectors **only with neighbours**, periodically and on change. No router knows the topology — it trusts neighbours' claims.

**Count-to-infinity:** bad news travels slowly. Line A–B–C, unit costs: A reaches C at cost 2 via B. Link B–C fails; B hears A's stale "C at cost 2" and sets C $=3$ via A; A updates to 4 via B; they count upward until "infinity" (RIP: 16, so max usable path 15 hops). Fixes: **split horizon** (don't advertise a route back to the neighbour you learned it from), **poisoned reverse** (advertise it back at infinite cost), hold-down timers, triggered updates. These cure 2-router loops, not all multi-router loops.

**Link state (LS):** each router floods a link-state packet (identity, sequence number, age, neighbour costs) to *all* routers; everyone builds the same topology map and runs **Dijkstra** locally: repeatedly finalise the unfinalised node with smallest tentative distance, relax its edges. Faster convergence, no count-to-infinity; cost is flooding + storage + computation. (RIP ≈ DV, OSPF ≈ LS, as orientation.) Background: [distance-vector & link-state notes](https://gateiit.in/gate-cse/syllabus/computer-networks/distance-vector-and-link-state-routing).

> [!NOTE]
> **Worked example (original).** Costs: S–A 2, S–B 5, A–B 1, A–C 4, B–C 1, B–D 6, C–D 2. Dijkstra from S: finalise S(0); tentative A2, B5. Finalise A(2): B improves to 3, C = 6. Finalise B(3): C improves to 4, D = 9. Finalise C(4): D improves to 6. Finalise D(6). Distances: A2, B3, C4, D6; S's next hops: A direct, B via A, C via A (then B), D via A. In DV terms, S would learn "D at cost 4" from A only after A learned it via B–C — same answer, slower, by rumour.

**Traps:** DV update uses neighbour's vector *plus link cost to that neighbour*; next hop is the neighbour achieving the min, not the destination; Dijkstra finalises in distance order — a node relaxed later can still improve before finalisation. **Quick-check:** In DV, who does a router send its vector to? *(Neighbours only.)* In LS, who receives an LSP? *(Everyone, by flooding.)*

---

## 7. 🕸️ Application layer: DNS & HTTP 🟠

**DNS** maps names to addresses via a distributed hierarchy: root → TLD (`.in`, `.com`) → authoritative servers, with a local/recursive resolver doing the walking for the host and **caching** answers for their TTL. Host→resolver is typically recursive ("give me the final answer"); resolver→root/TLD/authoritative is iterative ("ask them next"). Record types: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail server), NS (authoritative servers), PTR (reverse). Transport: UDP port 53 normally; TCP 53 for zone transfers and oversized/truncated replies.

**HTTP** is request–response over TCP (port 80; HTTPS = HTTP over TLS, 443), **stateless** — cookies add state on top. Methods GET/POST/HEAD/PUT/DELETE; status classes 2xx success, 3xx redirect, 4xx client error, 5xx server error. **Non-persistent** (HTTP/1.0 style): one object per connection. **Persistent** (HTTP/1.1 default): reuse the connection; **pipelining** sends requests without waiting for replies. Background: [DNS & HTTP notes](https://gateiit.in/gate-cse/syllabus/computer-networks/dns-and-http).

> [!NOTE]
> **Worked example (original).** Base page + 10 images, same server, DNS cached, ignore transmission time, count RTTs. Each new TCP connection costs 1 RTT (handshake; request can ride the third packet), each request–response 1 RTT. Non-persistent serial: $11\times2=22$ RTT. Persistent, no pipelining: $1+1+10=12$ RTT. Persistent with pipelining: $1+1+1=3$ RTT. If DNS is *not* cached, add the lookup RTTs *before* the first SYN — order questions (DNS → SYN → GET base → GET image) are a GATE staple.

**Email in one line** (SMTP/FTP deprioritised per trim): mail submission/transfer is push-based over TCP; retrieval protocols pull from the mailbox. Know the direction, skip the command lists.

**Traps:** HTTP stateless ≠ TCP stateless (TCP connection has state); persistent connection still serialises replies without pipelining; cached DNS answer = zero extra queries until TTL expiry. **Quick-check:** DNS query transport/port? *(UDP 53.)* First packet a browser sends for an uncached name? *(DNS query, before any SYN.)*

---

## 8. 📡 MAC & Ethernet basics 🟡 *(keep light)*

On a shared medium, **CSMA/CD**: listen before sending, detect collisions while sending, jam, back off randomly (binary exponential backoff: after $n$-th collision wait $K$ slot times, $K$ uniform in $[0,2^{\min(n,10)}-1]$). Collision detection requires the sender to still be transmitting when news of a far-end collision returns:

> [!IMPORTANT]
> $$T_t \ge 2T_p \qquad\Longrightarrow\qquad L_{min}=2T_pR$$
> Classic 10 Mbps Ethernet: $L_{min}=512$ bits $=64$ bytes (slot time 51.2 µs); short frames are padded. Ethernet frame: dst MAC (6 B), src MAC (6 B), type/length (2 B), data 46–1500 B, FCS/CRC 4 B. A commonly quoted efficiency approximation is $\eta \approx 1/(1+6.44a)$, $a=T_p/T_t$ — use only if the question's model matches. Background: [data-link layer notes incl. CSMA/CD](https://gate.athash.in/notes/computer-networks/data-link-layer/).

> [!NOTE]
> **Worked example (original).** 100 Mbps CSMA/CD bus, 1 km, $v=2\times10^8$ m/s: $T_p=5$ µs, $L_{min}=2(5\times10^{-6})(10^8)=1000$ bits $=125$ bytes. Ten times the rate on the same cable ⇒ ten times the minimum frame (or one-tenth the cable for the same frame).

Modern switched full-duplex Ethernet has no collisions; CSMA/CD matters here as a formula, not a deployment. **Network security in one breath** (only if tiered in your plan): confidentiality/integrity/authentication goals; symmetric vs public-key crypto; TLS secures HTTP; firewalls filter by header fields. Do not let this displace §§3–5 in the sprint.

---

## 📋 Cheat sheet

| Item | Formula / fact |
|---|---|
| Transmission / propagation | $T_t=L/R$; $T_p=d/v$; BDP $=R\times RTT$ |
| Packet switching, $P$ pkts, $H$ hops | $(H+P-1)L/R$ (+ propagation) |
| CRC | append $r$ zeros, XOR-divide by $G$ (degree $r$), remainder = check bits |
| Stop-and-wait / window efficiency | $1/(1+2a)$; $\min(1, W/(1+2a))$, $a=T_p/T_t$; fill pipe $W\ge1+2a$ |
| Sequence bits | GBN $W\le2^n-1$; SR $W\le2^{n-1}$ |
| CIDR hosts | $2^{32-n}-2$ usable; network = IP AND mask; longest prefix wins |
| Fragmentation | offset in 8-byte units; data/fragment multiple of 8 except last; MF flags |
| TCP window | in-flight $\le\min(rwnd,cwnd)$; throughput $\lesssim$ window/RTT |
| TCP congestion | slow start ×2/RTT → ssthresh; avoidance +1 MSS/RTT; timeout: ssthresh=cwnd/2, cwnd=1; 3 dupACK: halve |
| RTO | EstRTT $+4\,$DevRTT; $\alpha=1/8$, $\beta=1/4$; Karn: no sample from retransmits |
| Distance vector | $D_x(y)=\min_v\{c(x,v)+D_v(y)\}$; count-to-infinity; split horizon/poison reverse |
| Link state | flood LSPs, full map, Dijkstra locally |
| DNS / HTTP | UDP 53, hierarchy + TTL cache; HTTP stateless, persistent + pipelining saves RTTs |
| CSMA/CD | $L_{min}=2T_pR$; Ethernet min frame 64 B, data 46–1500 B |

---

## ✍️ Original practice questions

*All 14 questions below are **original**, written for this atlas in GATE style (MCQ/MSQ/NAT). They are not PYQs and not from NPTEL. Attempt timed (~30 min), then open the answers.*

**Q1 (NAT).** A 2000-byte packet is sent over a 20 Mbps link. Transmission delay in ms?

**Q2 (MCQ).** Bit stuffing is applied to data `011111101`. The stuffed sequence is:
(a) `0111110101` (b) `011111010` (c) `0111111010` (d) `01111100101`

**Q3 (NAT).** Data `1011001`, CRC generator `1101`. The 3-bit remainder is?

**Q4 (NAT).** Stop-and-wait, $T_t=1$ ms, $T_p=9$ ms. Efficiency in percent (nearest integer)?

**Q5 (MSQ).** Window $W=20$ frames. Which are correct?
(a) GBN needs at least 5 sequence bits. (b) SR needs at least 6 sequence bits. (c) GBN receiver window is 20. (d) SR receiver buffers out-of-order frames.

**Q6 (NAT).** How many usable host addresses in a /26 subnet?

**Q7 (MCQ).** Host $172.16.35.200/20$ belongs to network:
(a) $172.16.32.0$ (b) $172.16.35.0$ (c) $172.16.16.0$ (d) $172.16.48.0$

**Q8 (NAT).** A 3000-byte IPv4 datagram (20-byte header) crosses a link with MTU 1000. Fragment offset field of the third fragment?

**Q9 (MCQ).** Forwarding table: $192.168.0.0/16\to A$, $192.168.1.0/24\to B$, $192.168.1.128/25\to C$, default $\to D$. Packet to $192.168.1.200$ goes to:
(a) A (b) B (c) C (d) D

**Q10 (NAT).** TCP rwnd $=32$ KB (32768 bytes), RTT $=40$ ms. Maximum throughput in Mbps (approx, 2 decimal places)?

**Q11 (MCQ).** TCP cwnd $=24$ MSS, ssthresh $=12$ MSS, in congestion avoidance. A timeout occurs. Immediately after, ssthresh and cwnd are:
(a) 12, 12 (b) 12, 1 (c) 6, 1 (d) 12, 24

**Q12 (NAT).** EstimatedRTT $=80$ ms, DevRTT $=10$ ms, new sample $=120$ ms. New RTO in ms?

**Q13 (MSQ).** Which statements are true?
(a) DV routers exchange vectors only with neighbours. (b) LS routers flood link-state packets to all routers. (c) Split horizon fully solves count-to-infinity in all topologies. (d) RIP treats 16 as infinity.

**Q14 (NAT).** Base page + 5 images, same server, DNS cached, transmission time ignored. RTTs needed with persistent HTTP and pipelining?

<details>
<summary>✅ Answers (original questions)</summary>

1. **0.8 ms** ($16000/2\times10^7$ s).
2. **(a)** — insert 0 after five 1s: `0111110 101` → `0111110101`.
3. **110**.
4. **5%** ($1/(1+18)=1/19\approx5.26\%$).
5. **(a), (b), (d).** GBN: $2^5-1=31\ge20$; SR: $2^{n-1}\ge20\Rightarrow n=6$; GBN receiver window is 1.
6. **62** ($2^6-2$).
7. **(a)** /20 mask $255.255.240.0$; third octet $35\ \text{AND}\ 240=32$.
8. **244** (data/fragment 976 bytes; third starts at byte 1952; $1952/8=244$).
9. **(c)** longest match /25 ($.128$–$.255$ contains $.200$).
10. **6.55 Mbps** ($32768\times8/0.04\approx6.5536$ Mbps).
11. **(b)** ssthresh $=24/2=12$, cwnd resets to 1 MSS on timeout.
12. **155 ms** — Err $=40$; DevRTT $=0.75(10)+0.25(40)=17.5$ ms; EstRTT $=80+40/8=85$ ms; RTO $=85+4(17.5)=155$ ms.
13. **(a), (b), (d).** Split horizon does not cure multi-router loops.
14. **3 RTTs** (handshake + base page + all images pipelined).

</details>

---

## ✅ Revision checklist

- [ ] 20 subnetting questions timed (hosts, network/broadcast, VLSM alignment, longest prefix)
- [ ] One fragmentation table from scratch: sizes, offsets, MF, total lengths
- [ ] Efficiency formula sheet from memory: stop-and-wait, GBN/SR windows, sequence bits, BDP
- [ ] CRC division by hand without arithmetic slips; bit-stuffing drill
- [ ] TCP trace: slow start → avoidance → timeout vs 3 dupACKs; seq/ACK arithmetic; RTO update
- [ ] DV update round + count-to-infinity story; Dijkstra trace on a 6-node graph
- [ ] DNS hierarchy/cache/TTL and HTTP RTT counting (persistent vs not, pipelining)
- [ ] CSMA/CD $L_{min}=2T_pR$ in both directions (given length find rate, and vice versa)
- [ ] Topic PYQs done on [GATE Overflow](https://gateoverflow.in/topic-exams); misses error-logged; old ARP/DHCP/UDP/SMTP/FTP-only PYQs deprioritised per 2027 trim

## 🔗 Sources & further reading

Original synthesis for this atlas; sources consulted for definitions/framing (not copied):

- [NPTEL — Computer Networks and Internet Protocol](https://nptel.ac.in/courses/106105183)
- [GeeksforGeeks — Sliding window protocols summary](https://www.geeksforgeeks.org/computer-networks/sliding-window-protocols-summary-with-questions/)
- [GeeksforGeeks — Stop-and-wait vs Go-Back-N vs Selective Repeat](https://www.geeksforgeeks.org/computer-networks/difference-between-stop-and-wait-gobackn-and-selective-repeat/)
- [GeeksforGeeks — Error detection in computer networks](https://www.geeksforgeeks.org/computer-networks/error-detection-in-computer-networks/)
- [GeeksforGeeks — Checksum vs CRC](https://www.geeksforgeeks.org/computer-networks/difference-between-checksum-and-crc/)
- [IPv4 fragmentation, CIDR and NAT notes](https://gateiit.in/gate-cse/syllabus/computer-networks/ipv4-fragmentation-cidr-notation-and-network-address-translation-nat)
- [Distance-vector and link-state routing notes](https://gateiit.in/gate-cse/syllabus/computer-networks/distance-vector-and-link-state-routing)
- [DNS and HTTP notes](https://gateiit.in/gate-cse/syllabus/computer-networks/dns-and-http)
- [TCP timeout calculation (Systems Approach)](https://tcpcc.systemsapproach.org/algorithm.html)
- [Data-link layer notes incl. CSMA/CD](https://gate.athash.in/notes/computer-networks/data-link-layer/)
- PYQs: [GATE Overflow topic tests](https://gateoverflow.in/topic-exams) · [previous years](https://gateoverflow.in/previous-years)
- Mocks: [NPTEL GATE portal](https://gate.nptel.ac.in/) · [exam page](https://gate.nptel.ac.in/exam.html) (Sunday 2–5 pm IST; register by Friday 5 pm / 48 h ahead — re-verify)

---
[← Subject README](README.md) · [← Back to atlas home](../README.md) · [Error log](../error-log/README.md) · [Mocks](../mocks/README.md)
