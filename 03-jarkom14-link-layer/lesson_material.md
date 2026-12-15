# Lesson Material — Link Layer (Mini Quiz Jarkom 14)

---

## 1. Link layer basics

- **Nodes** = hosts and routers. **Links** = communication channels between *adjacent* nodes (wired, wireless, LAN).
- The link layer moves a datagram **one hop** at a time. The unit of data is a **frame**, which encapsulates a network-layer datagram.
- Implemented in the **adapter / NIC** (network interface card), which combines hardware, software and firmware.
- Main services: **framing**, link access (MAC protocol), reliable delivery (mostly on wireless), **error detection and correction**, flow control.
- Different links on a path may use different link-layer protocols (e.g. Ethernet, Wi-Fi), so one datagram may be carried in several different frames along its route.

---

## 2. MAC addresses (Q1)

- A **MAC (LAN / physical) address** is 48 bits, written as six hex pairs, e.g. `1A-2F-BB-76-09-AD`.
- Burned into the adapter; **flat** (no hierarchy), globally unique, and does not change when a device moves. Allocated by the IEEE.
- Used to get a frame from one interface to another interface **on the same LAN/subnet**.
- **Broadcast MAC address = `FF-FF-FF-FF-FF-FF`** (all 48 bits set to 1). A frame sent to it is delivered to **all** adapters on the LAN (a switch floods it out of every port except the one it arrived on).
- Do not confuse with the **network-layer** broadcast `255.255.255.255` (an IPv4 address, not a MAC address).

| Address | Layer | Example | Scope |
|---|---|---|---|
| MAC | Link (2) | `8B-80-0E-0A-F4-27` | Single LAN / hop |
| IP | Network (3) | `128.119.154.34` | End-to-end, hierarchical |

---

## 3. ARP — Address Resolution Protocol (Q2)

- Purpose: map an **IP address → MAC address** for an interface **on the same subnet**.
- Not DNS (name → IP), not DHCP (assigns IP addresses), and not the switch's table (MAC → port).
- Each host keeps an **ARP table**: IP address, MAC address, TTL (typically ~20 minutes).

**How it works (A wants to send to B on the same subnet)**
1. If A has no entry for B's IP, A broadcasts an **ARP query** in a frame with destination `FF-FF-FF-FF-FF-FF`.
2. All hosts on the LAN receive it; only B (whose IP matches) replies.
3. B replies with an **ARP response** containing its MAC address, sent as a **unicast** frame directly to A.
4. A stores the mapping in its ARP table and sends the frame to B's MAC.

ARP is **plug-and-play**: tables are built automatically, no administrator needed.

**Sending to a host on a different subnet:** A first resolves the MAC of its **first-hop router** (the default gateway). It sends the frame to the router's MAC, with the IP packet still addressed to the final destination.

---

## 4. Frame addressing across routers (Q11, Q12, Q13)

![Topologi LAN A dan B](images/q11-13_topology.png)<br>
*Gambar: topologi skematik untuk contoh pengalamatan frame B -> A.*

The key rule:

| Field | Behaviour along the path |
|---|---|
| **Source/destination IP** | **Unchanged end-to-end** (except NAT) |
| **Source/destination MAC** | **Rewritten at every hop** (each router creates a new frame for the next link) |
| Switches | **Never change** MAC addresses or IP addresses; they just forward the frame |

**Worked example (topology from Q11–Q13):**
Node A = MAC `8B-80-0E-0A-F4-27`, IP `128.119.154.34`. Node B = MAC `D1-DC-0E-1B-97-3D`, IP `128.119.236.216`. Router right interface = MAC `DB-AF-28-3E-D6-A9`, IP `128.119.236.36`. Router top interface = MAC `12-0D-C6-DA-FC-1D`, IP `128.119.154.214`. Datagram goes **B → A**.

| Segment | IP source | IP destination | MAC source | MAC destination |
|---|---|---|---|---|
| B → router (B's subnet `128.119.236.x`, passes through a switch) | 128.119.236.216 | 128.119.154.34 | `D1-DC-0E-1B-97-3D` (B) | `DB-AF-28-3E-D6-A9` (router, right interface) |
| Router → A (A's subnet `128.119.154.x`) | 128.119.236.216 | 128.119.154.34 | `12-0D-C6-DA-FC-1D` (router, top interface) | `8B-80-0E-0A-F4-27` (A) |

So:
- Q11: MAC source on B's side = **B's MAC** (`D1-DC-…`), since the switch doesn't rewrite it.
- Q12: MAC destination near A = **A's MAC** (`8B-80-…`).
- Q13: IP source near A = **B's IP** (`128.119.236.216`), because IP addresses are end-to-end.

*(The answers depend on which figure points (1), (3) you are given, so always identify which side of the router a point is on.)*

**How to solve:** (1) find which subnet/link the point is on, (2) MAC = the two interfaces on *that* link, (3) IP = original sender and final receiver.

---

## 5. Error detection and correction (Q3, Q6, Q7, Q8)

General idea: the sender adds **EDC bits** (error detection and correction) to data D. Detection is never 100% reliable; more redundancy gives better detection.

### 5.1 Single parity bit
- One extra bit makes the number of 1s even (even parity) or odd.
- Detects an **odd number of bit errors** (1, 3, …). Misses an even number (2, 4, …). **Cannot locate or correct** the error.

### 5.2 Two-dimensional parity (Q3, Q6, Q7)
- Arrange the data bits in a **matrix**; add a parity bit to **each row and each column** (plus the corner parity bit).
- **Single-bit error:** exactly one row and one column parity fail → their **intersection** is the flipped bit → it can be **corrected** (forward error correction, FEC).
- Detects any **two-bit error** in the same packet, but a two-bit error cannot be corrected reliably.
- Costs extra bits compared with single parity, but gives detect **and** correct for single-bit errors.
- It does **not** detect arbitrary-length burst errors, and does not replace CRC.

**Procedure for the exam**
1. Count the 1s in every row (including the row-parity bit): list rows with an **odd** count.
2. Count the 1s in every column (including the parity row and parity column): list columns with an **odd** count.
3. One bad row + one bad column → single-bit error at their intersection (correctable).
4. A bad row/column that intersects the **parity** column/row means the flipped bit is a *parity bit itself*.

**Worked examples (verified)**
- **Q6:** only **row 5** is odd and only **column 17** (the row-parity column) is odd → the flipped bit is the **parity bit of row 5**.
- **Q7:** only **row 4** is odd and only **column 9** is odd → the flipped bit is at **row 4, column 9**, and it is correctable.

### 5.3 CRC — Cyclic Redundancy Check (Q8)
- Treat data D as a binary number. Choose an **(r+1)-bit generator G**. Compute r CRC bits **R** such that `<D, R>` is **exactly divisible by G (modulo 2)**.
- Receiver divides the received bits by G: **non-zero remainder → error detected**.
- Detects all burst errors shorter than r+1 bits, and most longer bursts (widely used in Ethernet, Wi-Fi, etc.).
- Arithmetic is **modulo-2** (addition = subtraction = XOR, no carries).

**Computing R:** `R = remainder of (D · 2^r) ÷ G`
1. Append **r zeros** to D.
2. Divide by G using XOR long division.
3. The **r-bit remainder** is R. Transmit `D` followed by `R`.

**Worked example (Q8):** `D = 10011111`, `G = 1001`, `r = 3` → dividend `10011111000`.

| Bit brought in | Window (4 bits) | XOR with 1001? | New 3-bit remainder |
|---|---|---|---|
| first 4 bits | 1001 | yes | 000 |
| 1 | 0001 | no | 001 |
| 1 | 0011 | no | 011 |
| 1 | 0111 | no | 111 |
| 1 | 1111 | yes → 0110 | 110 |
| 0 | 1100 | yes → 0101 | 101 |
| 0 | 1010 | yes → 0011 | 011 |
| 0 | 0110 | no | **110** |

**R = 110.** The transmitted bits are `10011111 110`. Sanity check by polynomial: G = x³ + 1, so x³ ≡ 1, and D·x³ mod G folds the bits by position mod 3, which also gives `110`.

---

## 6. Multiple access protocols (Q4, Q9, Q10)

When many nodes share one broadcast channel, collisions can happen. A **MAC protocol** decides who transmits when. Three families:

| Family | Idea | Examples |
|---|---|---|
| Channel partitioning | Split the channel (time or frequency) and give each node a fixed piece | TDMA, FDMA |
| **Random access** | Nodes transmit whenever they have data; handle collisions | ALOHA, slotted ALOHA, CSMA, **CSMA/CD** |
| Taking turns | Nodes take turns, nodes with more to send take longer turns | Polling, token passing |

Ideal protocol for a channel of rate R with M active nodes: when 1 node is active it gets R; when M are active each gets R/M; decentralized; simple.

### 6.1 Slotted ALOHA (Q9, Q10)
**Assumptions:** all frames equal size; time divided into equal slots (one frame transmission time); nodes start transmitting only at slot boundaries; nodes are synchronized; if 2+ nodes transmit in a slot, all detect the collision.

**Operation:** a node with a new frame transmits in the next slot. No collision → success. Collision → retransmit in each later slot with probability p until success.

- Pros: a single active node can use the full rate; highly decentralized; simple.
- Cons: collisions waste slots; idle slots; clock synchronization needed.

**Efficiency:** the long-run fraction of successful slots.
- For N nodes each transmitting with probability p: **E = N · p · (1 − p)^(N−1)**
- Maximized at **p = 1/N**. For large N, E → **1/e ≈ 0.37**.
- **Pure (unslotted) ALOHA:** E_max = 1/(2e) ≈ 0.18 (frames can collide partially, so the vulnerable period is twice as long).

**Worked example (Q9):** N = 4 → p = 0.25 → E = 4 × 0.25 × 0.75³ = 0.75³ = 0.421875 ≈ **0.42**.
(Note that 0.37 is the *limit as N → ∞*, not the value for N = 4.)

**Slot-counting method (Q10):** each message goes out at the start of the next slot after arrival, so group the arrivals by slot `[k, k+1)`. A slot with exactly **1** message = success; **0** = idle; **2+** = collision.

| Slot | Arrivals | Count | Result |
|---|---|---|---|
| [0,1) | 0.7, 0.9 | 2 | collision |
| [1,2) | 1.7, 1.8, 1.9 | 3 | collision |
| [2,3) | 2.5, 2.8, 2.9 | 3 | collision |
| [3,4) | 3.9 | 1 | **success** |
| [4,5) | 4.4 | 1 | **success** |

Total successful on first attempt = **2**.

### 6.2 CSMA and CSMA/CD (Q4)
- **CSMA** (carrier sense multiple access): **listen before transmitting**. If the channel is idle, transmit the whole frame. If busy, defer.
- Collisions can still occur because of **propagation delay**: two nodes may not hear each other's transmission yet.
- **CSMA/CD** adds **collision detection**: the node keeps listening *while transmitting*.
  - Collision detected → **abort immediately** (saves wasted channel time) and send a short **jam signal** so all nodes notice.
  - Then perform **binary exponential backoff**: after the m-th collision, choose K at random from {0, 1, 2, …, 2^m − 1}, then wait K × 512 bit times before sensing again. More collisions → longer average wait (adapts to load).
- Used in classic (shared-medium) Ethernet. It is *not* the same as waiting for a token (taking turns), and nodes do not increase transmit power.
- CSMA/CD is practical on wired links; on wireless the transmitter can't hear collisions while sending, so Wi-Fi uses CSMA/**CA** (collision avoidance).

**Efficiency of CSMA/CD** (for reference): η = 1 / (1 + 5·t_prop / t_trans). It improves as t_prop → 0 or t_trans → ∞.

---

## 7. Ethernet switches and self-learning (Q5, Q14, Q15)

### 7.1 What a switch does
- A link-layer device that **stores and forwards Ethernet frames** using the frame's **destination MAC address**.
- **Transparent:** hosts don't know the switch exists. **Plug-and-play and self-learning:** no manual configuration.
- Hosts have a **dedicated, direct connection** to the switch; the switch buffers frames. Ethernet runs on each link, and there are **no collisions** with full-duplex links.

### 7.2 Switch table
Each entry: `(MAC address of host, interface to reach host, time stamp / TTL)`. It looks like a routing table but is built differently (learning, not routing protocol).

### 7.3 Self-learning algorithm (Q5)
When a frame **arrives** on interface *i*:
1. **Learn:** record `(source MAC, interface i, current time)` in the table (refreshing the TTL if it already exists).
2. **Look up** the **destination MAC** in the table:
   - **Found, and it is on interface i** (same segment as the sender) → **drop** the frame (no need to forward).
   - **Found, on a different interface j** → **forward** the frame only to interface j.
   - **Not found** (or destination is broadcast `FF-FF-…`) → **flood**: forward on all interfaces except the one it arrived on.

Old entries are removed after an **aging time** if not refreshed.

### 7.4 Worked example (Q14)
Node K sends to L at t = 1, with both tables empty.
- The **left switch** receives K's frame on the interface that K is attached to (**interface 14**) → learns **"K → interface 14"**. L is unknown, so it floods the frame.
- The right switch receives the flooded frame on its inter-switch interface (e.g. 15 in the figure's numbering for the *other* switch) and learns **"K → that inter-switch port"**.
- L's reply then lets the switches learn L's location.

> A switch only learns the **source** address of a frame, using the interface the frame **came in on**, never the destination.

### 7.5 Reading switch tables with TTL (Q15)

![Topologi switch](images/q14_switch-topology.png)
*Gambar: topologi dua switch yang disusun dari tabel pada Soal 15.*
- Each entry's **TTL value = the time t when that entry was last created/refreshed**, i.e. the last time that host **sent** a frame that the switch saw.
- If two nodes communicate at time t and each replies immediately, **both are sources at t**, so both entries show TTL = t in every switch the frames pass through.

**Q15 reasoning:** look for the two hosts whose entries have **TTL = 8** in **both** tables. Left switch: D (8) and J (8). Right switch: D (8) and J (8). Others with 8 do not appear in both: therefore **D and J** communicated at t = 8. (H and E have TTL 9, so they communicated at t = 9; B and C have TTLs 4 and 6.)

**Interconnected switches:** hosts attached to the *other* switch appear in a switch's table with the **inter-switch interface** (e.g. in the right switch, I, H and J all show interface 7; in the left switch, D, B and C all show interface 8).

---

## 8. Summary cheat sheet

| Topic | Remember |
|---|---|
| Broadcast MAC | `FF-FF-FF-FF-FF-FF` (not `255.255.255.255`) |
| ARP | IP → MAC on the same subnet; broadcast query, unicast reply |
| MAC vs IP across a router | MAC rewritten each hop; IP end-to-end; switches change neither |
| Single parity | Detects odd number of bit errors; no correction |
| 2D parity | Detects and corrects **single-bit** errors; locate by bad row × bad column |
| CRC | `R = (D·2^r) mod G`; remainder 0 at receiver = no error detected |
| Slotted ALOHA | E = N·p·(1−p)^(N−1); max at p = 1/N; limit 1/e ≈ 0.37 |
| Pure ALOHA | max efficiency 1/(2e) ≈ 0.18 |
| CSMA/CD | Listen first; on collision abort + jam + binary exponential backoff |
| Switch | Learns **source MAC → arrival port**; forwards/filters/floods by destination |

---

## 9. Practice tips

1. **Parity grids:** include the parity row and parity column in your counting; check rows first, then columns.
2. **CRC:** always append r zeros first; the remainder has exactly r bits (keep leading zeros). Double-check with the polynomial trick (G = x³ + 1 means bits fold mod 3).
3. **ALOHA:** use the formula for finite N; use 1/e only when N is "large"/unspecified.
4. **Slot problems:** a message arriving at time t is sent at ⌈t⌉; group by slot and count.
5. **Frame header questions:** locate the point relative to the router, then apply "MAC changes, IP stays".
6. **Switch tables:** learn from the *source* MAC and arrival interface; use TTL stamps to find who talked at which time.
