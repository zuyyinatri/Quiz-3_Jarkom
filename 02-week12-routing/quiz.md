# Week 12 Quiz — Routing Algorithms (Control Plane): Questions, Answers & Explanations

---

## Question 1
Pada lapisan jaringan, penyusunan isi tabel forwarding yang dipakai setiap router merupakan tugas...

- A. Data plane, karena penyusunannya diulang setiap kali sebuah datagram tiba
- B. Data plane, karena tabel itu dibaca langsung oleh perangkat keras di setiap input port
- **C. Control plane, yang bekerja pada lingkup seluruh jaringan dalam orde detik** ✅
- D. Control plane, tetapi hanya pada router yang menjadi gerbang keluar sebuah AS

**Explanation:** Building the forwarding table is a routing (control plane) job: it runs network-wide, using routing algorithms and protocols, on a timescale of seconds. The data plane only *uses* the finished table to forward each datagram, on a nanosecond timescale in hardware. Option D is wrong because every router takes part, not only AS gateway routers.

---

## Question 2
Ciri khas algoritma routing *link state* adalah...

- A. Setiap router mengetahui peta topologi seluruh jaringan, tetapi perhitungan jalurnya dilakukan oleh satu router yang terpilih mewakili jaringan
- **B. Setiap router mengetahui peta topologi dan biaya seluruh jaringan, lalu menghitung sendiri jalur terpendeknya** ✅
- C. Setiap router hanya mengetahui biaya tautan ke tetangganya, lalu memperbaiki estimasinya dari kabar yang dikirim tetangga itu
- D. Setiap router menyimpan jalur lengkap ke tiap tujuan dalam bentuk daftar jaringan yang dilalui

**Explanation:** In link state, every router learns the full topology and all link costs (by flooding link-state advertisements) and runs Dijkstra itself. Option C describes **distance vector**. Option D describes **path vector** (BGP). Option A is wrong because no single router computes for the others.

---

## Question 3
Masalah *count-to-infinity* pada algoritma distance vector muncul karena...

- A. Router harus menunggu seluruh jaringan selesai menghitung sebelum boleh memperbarui tabelnya
- B. Setiap router menambahkan biaya tautannya sendiri pada setiap putaran pertukaran, tanpa memandang tujuannya
- C. Kabar naiknya biaya menyebar terlalu cepat, sehingga router memperbarui tabelnya sebelum tetangganya sempat menghitung ulang
- **D. Kabar naiknya biaya menyebar lambat, sehingga dua router saling mengutip rute lama satu sama lain** ✅

**Explanation:** "Good news travels fast, bad news travels slowly." When a link cost increases (or a link fails), a router may believe a neighbour still has a short route to the destination, but that neighbour's route actually goes *through the first router*. They keep exchanging stale, slowly increasing estimates (the cost "counts to infinity"). Fixes: poison reverse, and defining a maximum "infinity" value (e.g. 16 in RIP).

---

## Question 4
OSPF termasuk protokol routing...

- A. Intra-AS berbasis link state, tetapi Dijkstra dipusatkan pada area border router
- B. Intra-AS berbasis distance vector, dan Bellman-Ford dijalankan di setiap router
- **C. Intra-AS berbasis link state, dan Dijkstra dijalankan di setiap router** ✅
- D. Inter-AS berbasis link state, dan Dijkstra dijalankan atas peta antar-AS

**Explanation:** OSPF is an **intra-AS** (interior gateway) protocol. It is **link state**: each router floods link-state advertisements, builds the full topology map and runs Dijkstra on its own. Distance vector (Bellman-Ford) belongs to RIP. Inter-AS routing is BGP, which is path-vector based, not link state.

---

## Question 5
Dalam BGP, pemilihan rute antar-AS terutama ditentukan oleh...

- **A. Kebijakan penyedia jaringan, yang dipertimbangkan lebih dahulu daripada panjang jalur** ✅
- B. Jarak menuju router NEXT-HOP di dalam AS sendiri, yang selalu menjadi kriteria pertama
- C. Biaya tautan antar-AS, yang dihitung dengan Dijkstra atas peta antar-AS
- D. Panjang AS-PATH, yang selalu menjadi kriteria pertama sebelum hal lain dipertimbangkan

**Explanation:** In inter-AS routing, **policy dominates performance**. BGP's route selection order is: (1) local preference, i.e. the operator's policy, (2) shortest AS-PATH, (3) closest NEXT-HOP router (hot-potato routing), (4) additional tie-breakers. So AS-PATH length (D) and NEXT-HOP distance (B) are *not* the first criteria. BGP does not use Dijkstra (C).

---

## Question 6
Perhatikan jaringan enam node berikut beserta biaya setiap tautannya. Algoritma Dijkstra dijalankan dengan node **u** sebagai sumber untuk mencari jalur berbiaya terkecil ke seluruh node lain.

Link costs: u–w 4, u–v 8, u–x 2, v–w 9, v–x 3, w–x 7, w–y 2, w–z 1, x–y 8, y–z 7.

Berapa jarak terpendek dari u ke **node v**, dan apa node pendahulunya?

![Graf Dijkstra](images/q06-07_dijkstra-graph.png)
*Gambar: graf enam node untuk Soal 6 dan 7 (sumber: u).*

- **A. 5, dengan pendahulu x** ✅
- B. 13, dengan pendahulu w
- C. 5, dengan pendahulu u
- D. 8, dengan pendahulu u

**Explanation:** Candidate paths to v: direct u–v = 8; u–x–v = 2 + 3 = **5**; u–w–v = 4 + 9 = 13. The best is 5 and the node just before v on that path (the predecessor) is **x**.

---

## Question 7
(Same figure as Q6.) Berapa jarak terpendek dari u ke **node y**, dan apa node pendahulunya?

![Graf Dijkstra](images/q06-07_dijkstra-graph.png)
*Gambar: graf enam node untuk Soal 6 dan 7 (sumber: u).*

- **A. 6, dengan pendahulu w** ✅
- B. 6, dengan pendahulu x
- C. 12, dengan pendahulu z
- D. 10, dengan pendahulu x

**Explanation:** Candidate paths to y: u–w–y = 4 + 2 = **6**; u–x–y = 2 + 8 = 10; u–w–z–y = 4 + 1 + 7 = 12. The best is 6 via **w**.

Full Dijkstra result from u for reference:

| Node | Distance from u | Predecessor |
|---|---|---|
| u | 0 | – |
| x | 2 | u |
| w | 4 | u |
| v | 5 | x |
| z | 5 | w |
| y | 6 | w |

---

## Question 8
Perhatikan jaringan enam node berikut. Biaya dua tautan belum diketahui dan diberi nama **X** (tautan u–x) serta **Y** (tautan u–v). Tabel di bawah gambar adalah hasil akhir perhitungan Dijkstra dari sumber u yang sudah lengkap.

Known link costs: u–w 1, v–w 2, v–x 3, w–x 3, w–y 1, w–z 7, x–y 6, y–z 8. Unknown: X (u–x), Y (u–v).

| Node | Shortest distance from U | Previous Node |
|---|---|---|
| U | 0 | n/a |
| W | 1 | U |
| Y | 2 | W |
| V | 3 | W |
| X | 4 | W |
| Z | 8 | W |

Berapa biaya tautan **X**?

![Graf dengan biaya X dan Y](images/q08_dijkstra-unknown-costs.png)
*Gambar: biaya tautan u-x = X dan u-v = Y belum diketahui.*

- A. Tidak dapat ditentukan, dan tabel tidak memberi batas apa pun bagi nilainya
- B. Tepat 4, karena jarak terpendek ke X pada tabel bernilai 4
- **C. Tidak dapat ditentukan, tetapi pasti tidak kurang dari 4** ✅
- D. Tidak dapat ditentukan, tetapi pasti lebih besar daripada 1, yaitu biaya tautan u–w

**Explanation:** The table says the shortest distance to X is 4, reached through W (1 + 3 = 4). If the direct link u–x cost less than 4, Dijkstra would have chosen it and the shortest distance would be below 4. So the link cost X must satisfy **X ≥ 4**. If X = 4 exactly, it ties with the route via W and the algorithm may still record W as predecessor. If X > 4, the direct link is simply never used. The table cannot tell us the exact value, so it is "undetermined, but not less than 4".

---

## Question 9
Perhatikan jaringan berikut beserta biaya setiap tautannya. Seluruh router menjalankan algoritma **distance vector (Bellman-Ford)** dan saling bertukar vektor jarak sampai konvergen.

![Graf distance vector](images/q09_distance-vector-graph.png)
*Gambar: jaringan untuk Soal 9 dan 10 (u-v 3, v-w 6, v-x 9, w-x 8, x-y 3).*

Link costs: u–v 3, v–w 6, v–x 9, w–x 8, x–y 3.

Setelah algoritma konvergen, berapakah vektor jarak dari router u ke seluruh router, ditulis berurutan sebagai u, v, w, x, y?

- **A. 0, 3, 9, 12, 15** ✅
- B. 0, 3, 20, 12, 15
- C. 0, 3, 9, 12, 18
- D. 0, 3, 9, 17, 20

**Explanation:** u has only one neighbour, v (cost 3), so every route from u goes through v. After convergence, each entry is the least-cost path:

| To | Best path | Cost |
|---|---|---|
| u | itself | 0 |
| v | u–v | 3 |
| w | u–v–w | 3 + 6 = **9** |
| x | u–v–x = 3 + 9 = **12**; u–v–w–x = 3 + 6 + 8 = 17 | **12** |
| y | u–v–x–y | 12 + 3 = **15** |

So the distance vector of u is **(0, 3, 9, 12, 15)**. Option B is wrong because w is reached at cost 9, not 20. Option C is wrong because y costs 12 + 3 = 15, not 18. Option D is wrong because it uses the longer path to x (17) instead of the direct v–x link (12).

---

## Question 10
(Same network as Q9.) Setelah seluruh tabel konvergen, biaya tautan **v–x berubah dari 9 menjadi 20**.

Berapa jarak terpendek dari u ke x setelah algoritma konvergen kembali?

![Graf setelah v-x = 20](images/q10_distance-vector-vx-20.png)
*Gambar: jaringan yang sama setelah biaya v-x berubah dari 9 menjadi 20.*

- **A. 17** ✅
- B. 23
- C. 20
- D. 12

**Explanation:** With v–x = 20, the direct-through-v path u–v–x = 3 + 20 = 23 is no longer best. The alternative u–v–w–x = 3 + 6 + 8 = **17** is shorter. So the new shortest distance from u to x is 17 (before the change it was 12 via v–x = 9).

---

## Quick Answer Key

| Q | Answer |
|---|---|
| 1 | C — Control plane, network-wide, seconds |
| 2 | B — Every router knows the full topology and computes its own paths |
| 3 | D — Bad news travels slowly; routers quote each other's stale routes |
| 4 | C — Intra-AS, link state, Dijkstra at every router |
| 5 | A — Policy comes before path length |
| 6 | A — 5, predecessor x |
| 7 | A — 6, predecessor w |
| 8 | C — Undetermined, but at least 4 |
| 9 | A — (0, 3, 9, 12, 15) |
| 10 | A — 17 |
