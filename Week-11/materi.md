# Network Layer - Lesson Material

### 2.1 Router architecture (Q1, Q4)

| Component | Role |
|---|---|
| Input port | Receives bits, link-layer processing, **looks up the forwarding table** to choose the output port |
| **Switching fabric** | **Moves packets from input port to output port** (memory, bus, or crossbar/interconnection network) |
| Output port | Stores packets in a buffer and transmits them on the outgoing link |
| Routing processor | **Control plane**: runs routing protocols, builds the forwarding table, management |

- **Data plane** = per-packet forwarding (fast, hardware). **Control plane** = routing decisions (slower, software).
- **Packet loss** happens when a queue overflows: arrival rate > link rate for long enough that the **buffer is full** → new packets are dropped.
- Queueing delay grows as traffic intensity (L·a/R) approaches 1.

### 2.2 IPv4 datagram header (Q3)

- Minimum header size: **20 bytes** (up to 60 with options).
- Key fields: version, header length, type of service, total length, identification / flags / **fragment offset** (fragmentation), **TTL**, protocol (upper-layer, e.g. 6 = TCP, 17 = UDP), **header checksum**, source IP, destination IP.
- **TTL**: decremented by 1 at each router; at 0 the packet is dropped (prevents infinite loops; also used by `traceroute`).
- **Header checksum** is recomputed at every router because TTL changes.

### 2.3 Forwarding & longest prefix matching (Q2, Q6, Q7)

- A forwarding table stores **prefixes** (ranges), not individual addresses.
- If several entries match, the router uses the **longest prefix match** (most specific route).
- Procedure:
  1. Write the destination address in binary.
  2. Find every table prefix that matches the leading bits.
  3. Choose the longest one; if none match, use the default ("otherwise") entry.
- Worked examples (table from Q6):
  - `01010110` → matches `01` only → interface 1
  - `10111000` → matches `10` and `101` → longest = `101` → interface 4

### 2.4 Subnetting & CIDR (Q9–Q13)

**Basics**
- CIDR notation `a.b.c.d/x`: `x` network bits, `32 − x` host bits.
- Addresses in a block = 2^(32−x). **Usable hosts = 2^(32−x) − 2** (minus network and broadcast).
- Network address = all host bits 0. Broadcast address = all host bits 1.

**Mask ↔ prefix cheat sheet**

| Prefix | Mask | Block size | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

**Sizing a subnet** (Q9): required addresses = hosts + 2 → round up to the next power of 2 → prefix = 32 − log₂(block size).
Example: 96 hosts → 98 → 128 → 7 host bits → **/25**.

**Allocating several subnets** (Q10): sort by size (largest first), give each its own block, align each block to its size boundary, then subtract from the parent block to find what is left.

**Finding broadcast** (Q13): block size = 256 − last mask octet (here 256 − 240 = 16). Network `172.16.0.0` → broadcast = network + 16 − 1 = `172.16.0.15`.

**Home network case** (Q11): `/24` → 254 usable, minus the router's own address → 253 for end devices.

### 2.5 Private (RFC 1918) addresses (Q8)

| Range | Prefix | Class-like size |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | very large |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | medium |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | small |

- Not routable on the public Internet; can be reused in any local network.
- Other special ranges (not the answer here): link-local `169.254.0.0/16`, multicast `224.0.0.0/4`, loopback `127.0.0.0/8`.
- Public addresses are allocated by IANA → **RIRs** (e.g. APNIC for Asia-Pacific) → ISPs → organisations.

### 2.6 NAT — Network Address Translation (Q14)

- Lets many hosts with private addresses share **one public IP**.
- For **outgoing** datagrams: replace (private source IP, source port) with (NAT public IP, new port) and store the mapping in the **NAT translation table**.
- For **incoming** datagrams: look up the destination (public IP, port) in the table and replace it with the original (private IP, port).
- Example from Q14:

| Step | Source | Destination |
|---|---|---|
| 1 (LAN side, out) | 10.0.1.11 : 3413 | 128.119.165.184 : 80 |
| 2 (Internet side, out) | **135.122.204.214** : new port | 128.119.165.184 : 80 |
| 3 (Internet side, reply) | 128.119.165.184 : 80 | 135.122.204.214 : new port |
| 4 (LAN side, reply) | 128.119.165.184 : 80 | 10.0.1.11 : 3413 |

- Side note: NAT breaks the end-to-end principle and complicates inbound connections (needs port forwarding / NAT traversal). IPv6 removes the need for it.

### 2.7 IPv6 transition (Q5)

- IPv6 uses 128-bit addresses and a fixed 40-byte header (no checksum, no fragmentation by routers, no options in the base header).
- A "flag day" switch of the whole Internet is impossible, so IPv4 and IPv6 coexist.
- **Tunneling**: the IPv6 datagram is carried as the **payload of an IPv4 datagram** between two IPv6-capable routers; IPv4-only routers just forward it.
- Alternative approach: **dual-stack** (nodes run both IPv4 and IPv6).
- NAT is *not* a tunneling method; it translates addresses, it doesn't carry one protocol inside another.

### 2.8 Packet scheduling (Q15)

| Discipline | Rule |
|---|---|
| **FIFO** | First come, first served |
| **Priority** | Always send from the highest-priority non-empty class; FIFO inside a class. Non-preemptive: a packet already being sent is not interrupted |
| Round Robin | Cycle through classes, one packet each if available |
| WFQ (Weighted Fair Queueing) | Round robin with weights → each class gets a share of bandwidth |

**How to solve slot-based scheduling problems**
1. List the packets that have arrived **before** (or at) the start of the slot.
2. Remove packets already sent.
3. Apply the discipline to the remaining queue.
4. A packet arriving *after* the slot start (e.g. 4.01 vs slot at 4) has to wait for the next slot.

---

## Quick Answer Key

| Q | Answer | Q | Answer |
|---|---|---|---|
| 1 | D — Switching fabric | 9 | A — /25 |
| 2 | B — Longest prefix | 10 | A — /27 (32 addresses) |
| 3 | A — Time To Live | 11 | A — 253 |
| 4 | B — Output buffer full | 12 | B — 14 hosts |
| 5 | B — Tunneling | 13 | D — 172.16.0.15 |
| 6 | D — Interface 1 | 14 | A — 135.122.204.214 |
| 7 | B — Interface 4 | 15 | C — Packet 6 |
| 8 | D — Private (RFC 1918) | | |