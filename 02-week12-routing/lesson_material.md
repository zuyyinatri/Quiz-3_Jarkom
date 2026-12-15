# Week 12 Lesson Material — Routing Algorithms (Network Layer Control Plane)

---

## 1. Data plane vs control plane (Q1)

| | Data plane | Control plane |
|---|---|---|
| Job | **Forward** each datagram from input port to output port | **Compute** the forwarding table (and routes) |
| Scope | Local, one router | Network-wide logic |
| Timescale | Nanoseconds (per datagram), done in hardware | Seconds or longer |
| Example | Looking up the destination in the forwarding table | Running OSPF/BGP, building the table |

Two approaches to the control plane:
- **Per-router control**: every router runs a routing algorithm and exchanges messages with others (traditional; OSPF, BGP, RIP).
- **Logically centralized control (SDN)**: a remote controller computes tables and installs them in routers.

**Key point:** a forwarding table is *built* by the control plane and only *read* by the data plane.

---

## 2. Routing as a graph problem

- The network is a graph: **nodes = routers**, **edges = links**, each edge has a **cost** (delay, distance, bandwidth-based, congestion, etc.).
- Goal of a routing algorithm: find the **least-cost path** from a source to every destination.
- Two classic families:

| | Link state (global) | Distance vector (decentralized) |
|---|---|---|
| What a router knows | Full topology + all link costs | Only costs to its direct neighbours + neighbours' distance vectors |
| How info spreads | Flooding of link-state advertisements | Exchange of distance vectors with neighbours only |
| Algorithm | **Dijkstra** | **Bellman-Ford** |
| Protocol examples | OSPF, IS-IS | RIP |
| Problem | Heavy messaging (O(nE)), oscillation possible | Slow convergence, count-to-infinity |

(Q2, Q4)

---

## 3. Link-state routing and Dijkstra (Q2, Q4, Q6, Q7, Q8)

### 3.1 Characteristics
- Every router learns the **entire topology and all link costs** (via link-state broadcast).
- Every router computes its **own** least-cost paths with Dijkstra.
- All routers end with the same map, so the paths are consistent.

### 3.2 Dijkstra's algorithm
Notation: D(v) = current least cost from source u to v; p(v) = predecessor of v on that path; N′ = set of nodes whose least-cost path is final.

1. **Initialize:** N′ = {u}; D(v) = c(u,v) for neighbours v (∞ otherwise).
2. **Loop** until all nodes are in N′:
   - Pick node w not in N′ with the smallest D(w) and add it to N′.
   - For each neighbour v of w not in N′: D(v) = min( D(v), D(w) + c(w,v) ). If it improves, set p(v) = w.

Complexity: O(n²) simply, O(n log n) with a heap.

### 3.3 Worked example (Q6/Q7)

![Graf Dijkstra](images/q06-07_dijkstra-graph.png)
*Gambar: graf contoh Dijkstra (sumber u).*

![Pohon jalur terpendek](images/q06-07_dijkstra-solution-tree.png)
*Gambar: jalur terpendek dari u ditandai merah (ke v dan y).*
Graph: u–w 4, u–v 8, u–x 2, v–w 9, v–x 3, w–x 7, w–y 2, w–z 1, x–y 8, y–z 7. Source = u.

| Step | N′ | D(v),p | D(w),p | D(x),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | 8,u | 4,u | 2,u | ∞ | ∞ |
| 1 | u,x | **5,x** | 4,u | – | 10,x | ∞ |
| 2 | u,x,w | 5,x | – | – | **6,w** | **5,w** |
| 3 | u,x,w,v | – | – | – | 6,w | 5,w |
| 4 | u,x,w,v,z | – | – | – | 6,w | – |
| 5 | all | | | | | |

Result: u→x = 2, u→w = 4, u→v = **5 (pred x)**, u→z = 5 (pred w), u→y = **6 (pred w)**.

**Reading the answer:** the *predecessor* of a node is the node just before it on its least-cost path.

### 3.4 Reasoning backwards from a result table (Q8)

![Graf dengan biaya X dan Y](images/q08_dijkstra-unknown-costs.png)
*Gambar: soal dengan biaya tautan X dan Y yang belum diketahui.*
Given a finished table you can bound unknown link costs:
- If the table says the shortest distance to X is 4 via W, then the **direct link** u–x must cost **≥ 4**. If it were smaller, it would have been chosen.
- Equal cost (a tie) is allowed; with a tie, either predecessor may be recorded.
- A link that is *not* used on any shortest path can have any cost large enough not to beat the known path.
- The table gives a **lower bound**, not the exact value, unless the link is actually on a shortest path.

### 3.5 OSPF (Q4)
- **Intra-AS** (interior gateway) protocol, **link state**, runs **Dijkstra at every router**.
- Routers broadcast link-state advertisements (LSAs) to the whole AS, using IP directly (protocol 89).
- Security: messages can be authenticated.
- Supports multiple same-cost paths, per-link multiple cost metrics (e.g. by type of service), integrated unicast and multicast, and **hierarchical routing** in large domains (local areas + backbone area; area border routers connect them).

---

## 4. Distance-vector routing and Bellman-Ford (Q3, Q9, Q10)

### 4.1 Bellman-Ford equation
d_x(y) = min over all neighbours v of { c(x,v) + d_v(y) }

- d_x(y) = least cost from x to y.
- The neighbour v that gives the minimum is the **next hop** for y in x's forwarding table.

### 4.2 How it works
- Each node keeps its own distance vector (estimates to all destinations) plus the vectors received from its neighbours.
- When its own vector changes (or a link cost changes), it **sends the new vector to its neighbours**.
- On receiving a vector, a node re-applies Bellman-Ford. This repeats until nothing changes: **convergence**.
- Characteristics: **iterative, asynchronous, distributed**. Each node only talks to direct neighbours.

### 4.3 Worked example (Q9/Q10 network)

![Graf distance vector](images/q09_distance-vector-graph.png)
*Gambar: jaringan contoh distance vector.*

![Setelah perubahan biaya](images/q10_distance-vector-vx-20.png)
*Gambar: setelah biaya v-x menjadi 20.*
Links: u–v 3, v–w 6, v–x 9, w–x 8, x–y 3.

Converged distances (before any link change):

| From \ To | u | v | w | x | y |
|---|---|---|---|---|---|
| u | 0 | 3 | 9 | 12 | 15 |
| v | 3 | 0 | 6 | 9 | 12 |
| w | 9 | 6 | 0 | 8 | 11 |
| x | 12 | 9 | 8 | 0 | 3 |
| y | 15 | 12 | 11 | 3 | 0 |

**Worked example (Q9): distance vector of u after convergence**

Apply the Bellman-Ford equation d_u(y) = min over neighbours v of { c(u,v) + d_v(y) }. Router u has only one neighbour, v (c(u,v) = 3), so:

| Destination | Calculation | d_u |
|---|---|---|
| u | 0 | 0 |
| v | c(u,v) + d_v(v) = 3 + 0 | 3 |
| w | 3 + d_v(w) = 3 + 6 | 9 |
| x | 3 + d_v(x) = 3 + 9 | 12 |
| y | 3 + d_v(y) = 3 + 12 | 15 |

Here d_v(x) = 9 comes from v's own vector, which is min(v–x = 9, v–w–x = 6 + 8 = 14) = 9.

**Answer: (0, 3, 9, 12, 15).** Tip: when a router has a single neighbour, its vector is that neighbour's vector plus the link cost, except for the router itself (0).

**Link-cost change (Q10):** v–x goes from 9 to 20.
- u→x via v directly: 3 + 20 = 23.
- u→x via v–w–x: 3 + 6 + 8 = **17**. This is now the minimum, so d_u(x) = 17 (it was 12).
- Lesson: after a cost increase, always re-check *alternative* routes. Here the alternative (through w) wins.

### 4.4 Link-cost changes: good news vs bad news
- **Good news** (cost decreases): propagates quickly, often in a few iterations.
- **Bad news** (cost increases or link failure): propagates slowly and can cause the **count-to-infinity problem**.

### 4.5 Count-to-infinity (Q3)
Why it happens: a router wrongly thinks a neighbour still has a short route to a destination, but that neighbour's route goes *through the router itself*. They keep quoting each other's old routes, increasing the cost by a small step each exchange, until the value finally reaches a large enough number.

Classic example: x–y cost rises from 4 to 60 while z offers a path of cost 50. y first thinks the route via z is wrong (z's route goes through y), so y and z bounce estimates between each other for dozens of iterations.

Fixes:
- **Poison reverse:** if z routes to x through y, z advertises to y that its distance to x is ∞, so y never routes back through z. (This fixes simple two-node loops, not all loops.)
- **Maximum finite value for infinity** (e.g. RIP uses 16 hops as "unreachable").

### 4.6 Link state vs distance vector
| Aspect | Link state | Distance vector |
|---|---|---|
| Message complexity | O(nE) messages to flood | Exchange between neighbours only |
| Convergence speed | O(n²) algorithm; may oscillate | Varies; may have routing loops, count-to-infinity |
| Robustness (a router misbehaves) | Computes only its own table, so errors stay local | A bad advertised cost spreads through the network |

---

## 5. Intra-AS vs Inter-AS routing (Q4, Q5)

### 5.1 Autonomous Systems (AS)
- The Internet is a network of networks. Each **AS** (also called a domain) is a group of routers under the same administrative control.
- Why use ASes: **scale** (billions of destinations can't be in one table) and **administrative autonomy** (each organisation chooses its own internal routing).

| | Intra-AS (interior gateway protocol) | Inter-AS (exterior gateway protocol) |
|---|---|---|
| Where | Inside one AS | Between ASes |
| Protocols | **OSPF** (link state), RIP (distance vector), IS-IS | **BGP** |
| Main concern | **Performance** (least-cost paths) | **Policy** (who may carry whose traffic) |
| Router role | All routers in the AS | **Gateway routers** connect to other ASes |

- Forwarding table entries are configured by **both** intra-AS and inter-AS algorithms: intra-AS gives entries for internal destinations; inter-AS plus intra-AS give entries for external destinations.

### 5.2 BGP (Q5)
- **Border Gateway Protocol:** the glue that holds the Internet together; the only inter-AS protocol in practice.
- Lets each subnet advertise its existence to the rest of the Internet ("I am here").
- **Path-vector** protocol: advertises *paths* as a sequence of ASes (the **AS-PATH**), together with the **NEXT-HOP** router.
- Two session types: **eBGP** (between ASes) and **iBGP** (inside an AS, spreading learned routes to all internal routers).
- BGP route advertisement = prefix + attributes (AS-PATH, NEXT-HOP, local preference, etc.).

**Route selection order** (when a router learns several routes to the same prefix):
1. **Local preference** (set by policy, i.e. the network administrator's choice). **Policy comes first.**
2. **Shortest AS-PATH.**
3. **Closest NEXT-HOP router** (hot-potato routing: get the packet out of my AS as soon as possible).
4. Additional tie-breakers (e.g. BGP identifiers).

**Why policy over performance for inter-AS:**
- Policy: an ISP may refuse to carry transit traffic between two other ISPs (e.g. a customer network should not carry traffic between two providers).
- Scale: inter-AS routing is concerned with reachability and business relationships, not just cost.
- Performance matters mostly *within* an AS, where one administrator controls everything.

Policy example: stub networks A, B, C connected to providers. A customer network X advertises routes only for itself, not for traffic between its providers, so it doesn't become a transit network.

---

## 6. Quick comparison cheat sheet

| Concept | One-line summary |
|---|---|
| Forwarding (data plane) | Local, per-datagram table lookup |
| Routing (control plane) | Network-wide computation of the table |
| Link state | Everyone knows the whole map; each runs Dijkstra (OSPF) |
| Distance vector | Neighbours share estimates; Bellman-Ford (RIP) |
| Path vector | Advertise whole AS paths (BGP) |
| Predecessor (Dijkstra) | Node right before the target on its least-cost path |
| Count-to-infinity | Slow spread of bad news; routers quote each other's stale routes |
| Poison reverse | Advertise ∞ back to the neighbour you route through |
| OSPF | Intra-AS, link state, Dijkstra at every router |
| BGP | Inter-AS, policy first, then shortest AS-PATH, then closest NEXT-HOP |

---

## 7. Practice tips for exam-style questions

1. **Dijkstra/predecessor questions:** list all candidate paths to the target and take the minimum; the predecessor is the node just before the target on that path.
2. **"What can we say about an unknown link cost?"** Compare the direct link with the path recorded in the table. The direct link can't be cheaper than the recorded shortest path (lower bound).
3. **After a link-cost change in distance vector:** recompute with the Bellman-Ford equation and check every alternative route, not only the old one.
4. **Protocol identification:** OSPF → intra-AS + link state + Dijkstra everywhere; RIP → intra-AS + distance vector; BGP → inter-AS + path vector + policy.
5. **Link state vs distance vector wording:** "knows the whole topology" = link state; "only knows neighbours' costs and improves estimates from neighbours' news" = distance vector; "keeps the full path as a list of ASes" = path vector.
