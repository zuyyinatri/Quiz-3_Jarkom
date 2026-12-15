# Network Layer Quiz — Questions, Answers & Explanations

---

## Questions, Correct Answers & Explanations

### Question 1
Sebuah router tersusun atas empat bagian: input port, *switching fabric*, output port, dan routing processor. Bagian yang bertugas **memindahkan paket dari port masuk ke port keluar yang tepat** adalah...

- A. Line termination
- B. Routing processor
- C. Link layer processor
- **D. Switching fabric** ✅

**Explanation:** The switching fabric connects input ports to output ports and physically moves each packet to the right output port. The routing processor only runs routing protocols and builds the forwarding table (control plane).

---

### Question 2
Tabel forwarding sebuah router menyimpan prefiks alamat, bukan alamat tunggal, sehingga satu alamat tujuan dapat cocok dengan lebih dari satu entri sekaligus. Dalam keadaan demikian router memilih entri dengan...

- A. Biaya tautan terkecil
- **B. Prefiks yang paling panjang** ✅
- C. Nomor antarmuka terkecil
- D. Urutan penulisan paling awal pada tabel

**Explanation:** This is the **longest prefix matching** rule. The longest matching prefix is the most specific route, so it wins regardless of cost, interface number or table order.

---

### Question 3
Header datagram IPv4 berukuran minimal 20 byte dan memuat sejumlah field. Satu di antaranya **nilainya dikurangi satu oleh setiap router yang dilewati**, dan paket dibuang ketika nilainya mencapai nol. Field tersebut adalah...

- **A. Time To Live** ✅
- B. Total Length
- C. Fragment Offset
- D. Header Checksum

**Explanation:** TTL is decremented by 1 at every router hop. When it reaches 0 the packet is discarded. This stops packets from looping forever in the network.

---

### Question 4
Pada sebuah router, paket yang menunggu giliran dikirim ditampung di buffer output port. Penyebab utama hilangnya paket (*packet loss*) di router adalah...

- A. Nilai TTL yang disetel terlalu besar
- **B. Buffer pada output port sudah penuh** ✅
- C. Kabel jaringan yang terlalu panjang
- D. Nilai header checksum yang salah hitung

**Explanation:** When packets arrive faster than the output link can send them, the queue grows. Once the output buffer is full, newly arriving packets are dropped. That is the main cause of packet loss in a router.

---

### Question 5
Masa peralihan menuju IPv6 menyisakan jaringan yang sebagian routernya hanya mendukung IPv4. Agar sebuah datagram IPv6 tetap dapat melintasi bagian jaringan yang hanya mendukung IPv4, teknik yang dipakai adalah...

- A. Penghapusan header IPv6 dan penggantiannya dengan header IPv4
- **B. Tunneling, yaitu datagram IPv6 dibawa sebagai payload datagram IPv4** ✅
- C. Translasi alamat oleh NAT
- D. Fragmentasi ulang di setiap router IPv4

**Explanation:** With tunneling, the whole IPv6 datagram is placed inside the payload of an IPv4 datagram. The IPv4-only routers just forward it as ordinary IPv4. At the tunnel end, the IPv6 datagram is extracted again.

---

### Question 6
Sebuah jaringan datagram memakai alamat host 8 bit. Routernya menerapkan *longest prefix matching* dengan tabel forwarding berikut:

| Prefix Match | Interface |
|---|---|
| 01 | 1 |
| 10 | 2 |
| 011 | 3 |
| 101 | 4 |
| 111 | 5 |
| otherwise | 6 |

Sebuah datagram tiba di router dengan alamat tujuan **01010110**. Ke antarmuka mana datagram itu diteruskan?

- A. Antarmuka 6
- B. Antarmuka 3
- C. Antarmuka 5
- **D. Antarmuka 1** ✅

**Explanation:** Destination `01010110` starts with `01` → matches prefix `01`. It does **not** match `011` (third bit is `0`, not `1`). Only one entry matches, so interface **1**.

---

### Question 7
Same forwarding table as Question 6. Sebuah datagram tiba di router dengan alamat tujuan **10111000**. Ke antarmuka mana datagram itu diteruskan?

- A. Antarmuka 2
- **B. Antarmuka 4** ✅
- C. Antarmuka 6
- D. Antarmuka 5

**Explanation:** `10111000` starts with `10` (→ interface 2) **and** with `101` (→ interface 4). Both match, and `101` is longer, so longest prefix matching picks interface **4**.

---

### Question 8
(Figure: router with subnets A = 20 hosts, B = 38 hosts, C = 96 hosts, sharing `192.168.218.0/24`.)
Ruang alamat yang dipakai jaringan tersebut tergolong...

![Subnets A, B, C pada 192.168.218.0/24](images/q08-10_subnets-ABC.png)
*Gambar: router dengan subnet A (20 host), B (38 host), C (96 host) yang berbagi 192.168.218.0/24 (digambar ulang dari soal).*

- A. Alamat publik yang dialokasikan oleh RIR
- B. Alamat multicast
- C. Alamat link-local
- **D. Alamat privat menurut RFC 1918** ✅

**Explanation:** `192.168.0.0/16` is one of the three private ranges defined in RFC 1918. It is not globally routable and is reused inside local networks.

---

### Question 9
(Same figure.) Prefiks paling hemat yang masih mencukupi kebutuhan **subnet C** adalah...

![Subnets A, B, C pada 192.168.218.0/24](images/q08-10_subnets-ABC.png)
*Gambar: router dengan subnet A (20 host), B (38 host), C (96 host) yang berbagi 192.168.218.0/24 (digambar ulang dari soal).*

- **A. /25** ✅
- B. /27
- C. /24
- D. /26

**Explanation:** Subnet C needs 96 hosts. Add 2 reserved addresses (network + broadcast) → 98 addresses needed. 2⁶ = 64 is too small; 2⁷ = 128 fits. 7 host bits → 32 − 7 = **/25**. A /24 works but wastes space, so /25 is the most economical.

---

### Question 10
(Same figure.) Setelah ketiga subnet dialokasikan, blok kosong bersambung terbesar yang masih tersisa berukuran...

![Subnets A, B, C pada 192.168.218.0/24](images/q08-10_subnets-ABC.png)
*Gambar: router dengan subnet A (20 host), B (38 host), C (96 host) yang berbagi 192.168.218.0/24 (digambar ulang dari soal).*

- **A. /27, yaitu 32 alamat** ✅
- B. /28, yaitu 16 alamat
- C. Tidak ada alamat yang tersisa
- D. /26, yaitu 64 alamat

**Explanation:** Smallest block for each subnet (hosts + 2, rounded up to a power of 2):

| Subnet | Hosts | Needed | Block | Prefix |
|---|---|---|---|---|
| C | 96 | 98 | 128 | /25 |
| B | 38 | 40 | 64 | /26 |
| A | 20 | 22 | 32 | /27 |

Total used = 128 + 64 + 32 = 224 of 256. Remaining = 256 − 224 = **32 addresses = /27**. Example layout: C = `.0/25`, B = `.128/26`, A = `.192/27`, free = `.224/27`.

---

### Question 11
Budi memiliki jaringan rumah dengan subnet mask **255.255.255.0**. Routernya beralamat 192.168.1.1, dan ia hendak memberi alamat kepada laptop, ponsel, serta pencetak. Berapa banyak alamat pada jaringan Budi yang dapat diberikan kepada perangkat?

![Jaringan rumah Budi](images/q11_home-network.png)
*Gambar: router 192.168.1.1 dengan laptop, ponsel, pencetak; subnet mask 255.255.255.0.*

- **A. 253 alamat** ✅
- B. 255 alamat
- C. 256 alamat
- D. 254 alamat

**Explanation:** `/24` gives 256 addresses. Subtract the network address (`.0`) and broadcast address (`.255`) → 254 usable. The router already uses `192.168.1.1`, so **253** remain for devices.
*(Caveat: the screenshot did not show the answer key. 253 fits the question because the router's address is given. If your course counts all usable addresses without removing the router, the answer would be 254.)*

---

### Question 12
Siti menata jaringan kantor kecil dengan jaringan 172.16.0.0/16 dan ingin memberi satu subnet terpisah bagi setiap departemen. Departemen HR memperoleh subnet pertama dengan subnet mask 255.255.255.240 (/28). Berapa banyak host yang dapat terhubung pada subnet HR tersebut?

![Subnet HR](images/q12-13_hr-subnet.png)
*Gambar: subnet HR 172.16.0.0 mask 255.255.255.240 di dalam 172.16.0.0/16.*

- A. 30 host
- **B. 14 host** ✅
- C. 16 host
- D. 8 host

**Explanation:** `255.255.255.240` = `/28` → 4 host bits → 2⁴ = 16 addresses. Minus network and broadcast = **14 usable hosts**.

---

### Question 13
Subnet HR starts at `172.16.0.0` with mask `255.255.255.240`. Alamat broadcast subnet HR tersebut adalah...

![Subnet HR](images/q12-13_hr-subnet.png)
*Gambar: subnet HR 172.16.0.0 mask 255.255.255.240 di dalam 172.16.0.0/16.*

- A. 172.16.0.14
- B. 172.16.0.255
- C. 172.16.0.16
- **D. 172.16.0.15** ✅

**Explanation:** A /28 block has 16 addresses: `172.16.0.0` – `172.16.0.15`. The last address of the block is the broadcast address: **172.16.0.15**. (`.14` is the last usable host, `.16` is the next subnet's network address, `.255` would be the broadcast of a /24.)

---

### Question 14
Tiga host beralamat privat 10.0.1.11, 10.0.1.17, dan 10.0.1.23 berada di belakang sebuah router NAT. Antarmuka router di sisi LAN beralamat 10.0.1.28, sedangkan di sisi Internet beralamat 135.122.204.214. Host **10.0.1.11** mengirim datagram ke host **128.119.165.184** dengan port sumber 3413 dan port tujuan 80 (langkah 1). Setelah datagram tersebut melewati router NAT dan berada di sisi Internet (langkah 2), alamat IP sumbernya adalah...

![Topologi NAT](images/q14_nat.png)
*Gambar: alur datagram melalui router NAT (langkah 1-4). Kotak S/D pada soal kosong; di sini diisi dengan nilai jawabannya.*

- **A. 135.122.204.214** ✅
- B. 128.119.165.184
- C. 10.0.1.11
- D. 10.0.1.28

**Explanation:** The NAT router replaces the private source address with its own public WAN address. So at step 2, S = `135.122.204.214` (with a new port, e.g. 5001), D = `128.119.165.184:80`. The router records the mapping in its NAT translation table so the reply can be translated back to `10.0.1.11:3413`.

---

### Question 15
Delapan paket tiba di sebuah output link pada waktu yang ditunjukkan gambar. Waktu dibagi menjadi slot yang dimulai pada detik 0, 1, 2, dan seterusnya. Pada awal setiap slot penjadwal memilih **satu** paket dari antrean, dan setiap paket perlu tepat satu slot untuk dikirim. Paket 6 berkelas 1, paket lainnya kelas 2.

Arrival times: 1: 0.33 · 2: 1.53 · 3: 2.56 · 4: 2.86 · 5: 3.11 · 6: 4.01 · 7: 5.12 · 8: 5.95
Classes: 1: 2 · 2: 2 · 3: 2 · 4: 2 · 5: 2 · 6: 1 · 7: 2 · 8: 2

Dengan disiplin **Priority** (kelas 1 berprioritas lebih tinggi daripada kelas 2), paket manakah yang dikirim pada slot yang dimulai pada detik ke-5?

![Priority scheduling](images/q15_priority-scheduling.png)
*Gambar: kedatangan 8 paket (atas) dan urutan pengiriman dengan disiplin Priority (bawah).*

- A. Paket 5
- B. Paket 4
- **C. Paket 6** ✅
- D. Paket 7

**Explanation:** Step through the slots (only packets that arrived *before* the slot start can be sent):

| Slot start | Queue at that moment | Sent |
|---|---|---|
| t = 0 | empty (packet 1 arrives at 0.33) | – |
| t = 1 | 1 | **1** |
| t = 2 | 2 | **2** |
| t = 3 | 3, 4 (same class → FIFO) | **3** |
| t = 4 | 4, 5 (packet 6 arrives at 4.01, too late) | **4** |
| t = 5 | 5, 6, (7 arrives at 5.12, too late) | **6** (class 1 beats class 2) |

At t = 5, packet 6 is in the queue and has the highest priority, so it is sent even though packet 5 waited longer.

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
