# Mini Quiz Jarkom 14: Link Layer

---

## Soal 1
Sebuah adapter hendak mengirim frame agar diterima oleh seluruh perangkat pada LAN yang sama. Alamat MAC tujuan yang dipakai adalah....

* A. 00-00-00-00-00-00
* B. 255.255.255.255
* **C. FF-FF-FF-FF-FF-FF**
* D. Alamat MAC antarmuka router

**Jawaban:** **C. FF-FF-FF-FF-FF-FF**

**Penjelasan:**
* `FF-FF-FF-FF-FF-FF` adalah alamat *broadcast* pada lapisan *data link* (Layer 2). Frame dengan alamat tujuan ini akan diteruskan oleh *switch* ke seluruh perangkat yang terhubung dalam jaringan lokal (LAN) yang sama.
* `255.255.255.255` adalah alamat *broadcast* untuk lapisan jaringan (IPv4/Layer 3), bukan alamat MAC.

---

## Soal 2
Protokol ARP pada sebuah host dipakai untuk....

* A. Memetakan alamat MAC ke nomor antarmuka switch
* B. Memetakan nama domain ke alamat IP
* **C. Memetakan alamat IP ke alamat MAC perangkat pada subnet yang sama**
* D. Memberikan alamat IP kepada host yang baru bergabung

**Jawaban:** **C. Memetakan alamat IP ke alamat MAC perangkat pada subnet yang sama**

**Penjelasan:**
* **ARP (*Address Resolution Protocol*)** berfungsi menerjemahkan alamat logis (alamat IP) menjadi alamat fisik (alamat MAC) agar paket data dapat dikirim ke perangkat tujuan di dalam jaringan lokal (*subnet*) yang sama.
* Opsi A dilakukan oleh tabel alamat MAC pada *switch*, opsi B adalah tugas **DNS**, dan opsi D adalah tugas **DHCP**.

---

## Soal 3
Dibandingkan paritas satu bit, keunggulan paritas dua dimensi adalah....

* A. Dapat mendeteksi kesalahan burst sepanjang apa pun
* **B. Dapat mendeteksi sekaligus mengoreksi kesalahan satu bit**
* C. Tidak memerlukan bit tambahan sama sekali
* D. Menggantikan kebutuhan CRC pada Ethernet

**Jawaban:** **B. Dapat mendeteksi sekaligus mengoreksi kesalahan satu bit**

**Penjelasan:**
* **Paritas dua dimensi (*two-dimensional parity*)** menyusun bit data dalam bentuk matriks (baris dan kolom) lalu menambahkan bit paritas di setiap baris maupun kolom.
* Jika terjadi perubahan pada **satu bit** (*single-bit error*), bit paritas pada baris dan kolom yang bersangkutan sama-sama akan menunjukkan ketidaksesuaian. Titik potong antara baris dan kolom yang salah tersebut memungkinkan penerima mengetahui lokasi pasti bit yang rusak dan langsung memperbaikinya (*Forward Error Correction*).

---

## Soal 4
Pada CSMA/CD, yang dilakukan sebuah adapter ketika mendeteksi tabrakan di tengah pengiriman adalah....

* A. Melanjutkan pengiriman sampai frame selesai, baru mengirim ulang
* **B. Menghentikan pengiriman, lalu menunggu selama waktu acak sebelum mencoba lagi**
* C. Menunggu token dari node master sebelum mengirim lagi
* D. Menaikkan daya pancar agar frame-nya mengalahkan frame lain

**Jawaban:** **B. Menghentikan pengiriman, lalu menunggu selama waktu acak sebelum mencoba lagi**

**Penjelasan:**
* **CSMA/CD (*Carrier Sense Multiple Access with Collision Detection*)** mendeteksi adanya tabrakan (*collision*) saat transmisi berlangsung.
* Begitu tabrakan terdeteksi, adapter langsung **menghentikan transmisi** (dan mengirim sinyal *jam*), lalu menjalankan algoritma *binary exponential backoff* untuk **menunggu dalam rentang waktu acak** sebelum mencoba mengirim ulang *frame* tersebut.

---

## Soal 5
Switch Ethernet mengisi tabel penerusannya dengan cara....

* A. Dikonfigurasi manual oleh administrator untuk setiap host
* **B. Mencatat alamat MAC sumber beserta antarmuka kedatangan dari frame yang lewat**
* C. Menyalin tabel routing dari router terdekat
* D. Bertanya kepada server DHCP ketika ada host baru

**Jawaban:** **B. Mencatat alamat MAC sumber beserta antarmuka kedatangan dari frame yang lewat**

**Penjelasan:**
* **Self-learning:** *Switch* membangun tabel penerusannya (*switch table* / tabel MAC) secara otomatis tanpa perlu konfigurasi manual.
* Setiap kali sebuah *frame* masuk melalui salah satu antarmuka (*port*), *switch* membaca **alamat MAC sumber** pada *frame* tersebut lalu menyimpannya ke dalam tabel bersama nomor *port* tempat *frame* datang.

---

## Soal 6
Muatan sebuah paket terdiri atas sepuluh nilai 8 bit yang disusun sebagai lima baris 16 bit dan dilindungi paritas dua dimensi dengan paritas genap. Lima baris pertama adalah data, masing-masing dengan bit paritas barisnya di kolom paling kanan; baris terakhir adalah baris paritas kolom beserta bit paritasnya sendiri. Pada data berikut tepat satu bit telah terbalik.

```text
Baris 1 : 01000110 01110001 | 1
Baris 2 : 01010010 10111011 | 1
Baris 3 : 00001011 11001101 | 0
Baris 4 : 11010011 00101100 | 0
Baris 5 : 01001101 01011011 | 0
---------------------------------
Paritas : 10000001 01110000 | 1
```

Di manakah letak bit yang terbalik itu?

* **A. Pada bit paritas baris ke-5**
* B. Pada bit paritas baris ke-1
* C. Pada baris ke-5 kolom ke-9
* D. Pada baris ke-3 kolom ke-2

**Jawaban:** **A. Pada bit paritas baris ke-5**

**Penjelasan:**
* **Pengecekan Baris:** Baris 1 (8 bit `1`), Baris 2 (10 bit `1`), Baris 3 (8 bit `1`), dan Baris 4 (8 bit `1`) bernilai genap, sedangkan **Baris 5** memiliki **9 bit `1`** (ganjil — salah).
* **Pengecekan Kolom:** Kolom ke-1 hingga ke-16 berjumlah genap, sedangkan **Kolom ke-17 (bit paritas paling kanan)** berisi `1, 1, 0, 0, 0, 1` yang berjumlah **3 bit `1`** (ganjil — salah).
* Titik potong **baris ke-5** dan **kolom bit paritas baris** menunjukkan bahwa bit yang terbalik berada **pada bit paritas baris ke-5**.

---

## Soal 7
Muatan sebuah paket terdiri atas sepuluh nilai 8 bit yang disusun sebagai lima baris 16 bit dan dilindungi paritas dua dimensi dengan paritas genap. Lima baris pertama adalah data, masing-masing dengan bit paritas barisnya di kolom paling kanan; baris terakhir adalah baris paritas kolom beserta bit paritasnya sendiri. Pada data berikut satu atau dua bit telah terbalik.

```text
Baris 1 : 11111000 11110100 | 0
Baris 2 : 01100011 10000100 | 0
Baris 3 : 11110111 00010000 | 0
Baris 4 : 01010111 00100111 | 0
Baris 5 : 11011110 01011000 | 1
---------------------------------
Paritas : 11100101 10011111 | 1
```

Berdasarkan pemeriksaan paritas baris dan kolom, bagaimana kesimpulannya?

* A. Satu bit terbalik pada baris ke-9 kolom ke-4, dan dapat dikoreksi
* B. Dua bit terbalik sehingga letaknya tidak dapat ditentukan
* **C. Satu bit terbalik pada baris ke-4 kolom ke-9, dan dapat dikoreksi**
* D. Satu bit terbalik pada baris ke-4 kolom ke-1, dan dapat dikoreksi

**Jawaban:** **C. Satu bit terbalik pada baris ke-4 kolom ke-9, dan dapat dikoreksi**

**Penjelasan:**
* **Pengecekan Baris:** Hanya **Baris 4** yang memiliki jumlah bit `1` ganjil (sebanyak 9 bit `1`), sedangkan baris lainnya genap.
* **Pengecekan Kolom:** Hanya **Kolom ke-9** (`1, 1, 0, 0, 0, 1`) yang memiliki jumlah bit `1` ganjil (sebanyak 3 bit `1`), sedangkan kolom lainnya genap.
* Karena hanya satu baris dan satu kolom yang melanggar paritas genap, terdapat **satu bit yang terbalik pada baris ke-4 kolom ke-9** dan dapat langsung dikoreksi.

---

## Soal 8
Pada algoritma *Cyclic Redundancy Check*, generator yang dipakai adalah `G = 1001` (4 bit), muatan datanya `D = 10011111`, dan `r = 3`.

Berapakah bit CRC (`R`) untuk muatan data tersebut?

* A. 100
* **B. 110**
* C. 101
* D. 011

**Jawaban:** **B. 110**

**Penjelasan:**
Tambahkan `r = 3` bit `0` di belakang `D` menjadi `10011111000`, lalu bagi dengan `G = 1001` menggunakan operasi XOR (aritmetika modulo-2). Sisa pembagian (3 bit) adalah `R`.

```text
          10001110
       _______________
1001 ) 10011111000
       1001
       ----
       00001111
           1001
           ----
           01100
            1001
            ----
            01010
             1001
             ----
             00110  --> sisa 3 bit terakhir: 110
```

Langkah per bit (jendela 4 bit, XOR dengan `1001` bila bit pertama jendela adalah `1`):

| Jendela | XOR dengan 1001? | Sisa 3 bit |
|---|---|---|
| 1001 (4 bit pertama) | ya | 000 |
| 0001 | tidak | 001 |
| 0011 | tidak | 011 |
| 0111 | tidak | 111 |
| 1111 | ya, hasil 0110 | 110 |
| 1100 | ya, hasil 0101 | 101 |
| 1010 | ya, hasil 0011 | 011 |
| 0110 | tidak | **110** |

* Sisa akhirnya adalah `110`, sehingga **R = 110** dan bit yang dikirim adalah `10011111 110`.
* Catatan: pada versi sebelumnya, baris terakhir pembagian `00110` salah dibaca sebagai `011`. Tiga bit terakhir dari `00110` adalah `110`.
* Pengecekan cepat dengan polinomial: `G = x³ + 1`, jadi `x³ ≡ 1`. Bit-bit `D` dilipat berdasarkan posisi modulo 3, dan hasilnya juga `110`.

---

## Soal 9
Empat node aktif berbagi satu kanal dan masing-masing selalu punya frame untuk dikirim. Semuanya memakai *slotted ALOHA*: setiap node mengirim pada tiap slot dengan peluang $p$ yang sama.

Berapa efisiensi maksimum yang dapat dicapai kanal tersebut? (dua angka di belakang koma)

* A. 0,37
* **B. 0,42**
* C. 0,50
* D. 0,25

**Jawaban:** **B. 0,42**

**Penjelasan:**
* Rumus efisiensi *Slotted ALOHA* untuk $N$ node adalah $E = N \cdot p \cdot (1 - p)^{N - 1}$, dengan efisiensi maksimum saat $p = \frac{1}{N}$.
* Untuk $N = 4$, diperoleh $p = \frac{1}{4} = 0,25$:
  $$E_{\text{maks}} = 4 \times 0,25 \times (1 - 0,25)^{4 - 1} = (0,75)^3 = 0,421875 \approx 0,42$$

---

## Soal 10
Gambar menunjukkan kedatangan 10 pesan di beberapa node nirkabel pada waktu $t = 0,7;\; 0,9;\; 1,7;\; 1,8;\; 1,9;\; 2,5;\; 2,8;\; 2,9;\; 3,9;\; 4,4$, dan setiap pengiriman memerlukan tepat satu satuan waktu. Protokol yang dipakai adalah *slotted ALOHA*: sebuah pesan baru dikirim pada awal slot berikutnya setelah ia tiba. Abaikan pengiriman ulang.

Berapa banyak pesan yang berhasil terkirim tanpa tabrakan pada percobaan pertamanya?

* A. 5 pesan
* **B. 2 pesan**
* C. 3 pesan
* D. 4 pesan

**Jawaban:** **B. 2 pesan**

**Penjelasan:**
* Slot $[0,0;\, 1,0)$: 2 pesan ($0,7$ dan $0,9$) $\rightarrow$ dikirim pada $t = 1,0$ $\rightarrow$ tabrakan (0 berhasil).
* Slot $[1,0;\, 2,0)$: 3 pesan ($1,7;\; 1,8;\; 1,9$) $\rightarrow$ dikirim pada $t = 2,0$ $\rightarrow$ tabrakan (0 berhasil).
* Slot $[2,0;\, 3,0)$: 3 pesan ($2,5;\; 2,8;\; 2,9$) $\rightarrow$ dikirim pada $t = 3,0$ $\rightarrow$ tabrakan (0 berhasil).
* Slot $[3,0;\, 4,0)$: 1 pesan ($3,9$) $\rightarrow$ dikirim sendirian pada $t = 4,0$ $\rightarrow$ **berhasil (1 pesan)**.
* Slot $[4,0;\, 5,0)$: 1 pesan ($4,4$) $\rightarrow$ dikirim sendirian pada $t = 5,0$ $\rightarrow$ **berhasil (1 pesan)**.
* Total berhasil: $1 + 1 = \mathbf{2\text{ pesan}}$.

---

## Soal 11
Perhatikan gambar topologi jaringan (node A: `8B-80-0E-0A-F4-27` / `128.119.154.34`; node B: `D1-DC-0E-1B-97-3D` / `128.119.236.216`; antarmuka kanan router: `DB-AF-28-3E-D6-A9` / `128.119.236.36`; antarmuka atas router: `12-0D-C6-DA-FC-1D` / `128.119.154.214`). Sebuah datagram IP dikirim dari node B ke node A.

Alamat MAC sumber pada titik (3) adalah....

![Topologi LAN A dan B](images/q11-13_topology.png)
*Gambar: topologi skematik dua subnet yang dihubungkan router (A <-> B). Penomoran titik (1)-(3) diperkirakan dari teks soal; ganti dengan screenshot asli bila perlu.*

* A. DB-AF-28-3E-D6-A9
* B. 12-0D-C6-DA-FC-1D
* C. 8B-80-0E-0A-F4-27
* **D. D1-DC-0E-1B-97-3D**

**Jawaban:** **D. D1-DC-0E-1B-97-3D**

**Penjelasan:**
* Titik (3) berada pada segmen LAN antara node B (melewati *switch*) dan antarmuka router di subnet `128.119.236.x`. *Switch* tidak mengubah alamat MAC pada header frame.
* Oleh karena itu, alamat MAC sumber pada titik (3) tetap milik **node B (`D1-DC-0E-1B-97-3D`)**.

---

## Soal 12
Berdasarkan topologi yang sama dengan Soal 11, sebuah datagram IP dikirim dari node B ke node A.

Alamat MAC tujuan pada titik (1) adalah....

![Topologi LAN A dan B](images/q11-13_topology.png)
*Gambar: topologi skematik dua subnet yang dihubungkan router (A <-> B). Penomoran titik (1)-(3) diperkirakan dari teks soal; ganti dengan screenshot asli bila perlu.*

* **A. 8B-80-0E-0A-F4-27**
* B. D1-DC-0E-1B-97-3D
* C. 12-0D-C6-DA-FC-1D
* D. DB-AF-28-3E-D6-A9

**Jawaban:** **A. 8B-80-0E-0A-F4-27**

**Penjelasan:**
* Setelah melewati *router*, antarmuka atas router membungkus ulang datagram IP ke dalam frame baru menuju subnet tujuan (`128.119.154.x`).
* Pada titik (1), frame sedang diteruskan oleh *switch* menuju penerima akhir, sehingga alamat MAC tujuannya adalah milik **node A (`8B-80-0E-0A-F4-27`)**.

---

## Soal 13
Berdasarkan topologi yang sama dengan Soal 11, sebuah datagram IP dikirim dari node B ke node A.

Alamat IP sumber pada titik (1) adalah....

![Topologi LAN A dan B](images/q11-13_topology.png)
*Gambar: topologi skematik dua subnet yang dihubungkan router (A <-> B). Penomoran titik (1)-(3) diperkirakan dari teks soal; ganti dengan screenshot asli bila perlu.*

* A. 128.119.154.214
* **B. 128.119.236.216**
* C. 128.119.154.34
* D. 128.119.236.36

**Jawaban:** **B. 128.119.236.216**

**Penjelasan:**
* Berbeda dengan alamat MAC yang diperbarui di setiap segmen antar-router, **alamat IP sumber dan tujuan** bersifat *end-to-end* (tidak berubah di sepanjang jalur).
* Maka alamat IP sumber pada titik (1) tetap IP milik **node B (`128.119.236.216`)**.

---

## Soal 14
Sebuah LAN terdiri atas sepuluh komputer yang dihubungkan dua switch Ethernet swa-belajar (*self-learning*). Nomor merah pada gambar adalah nomor antarmuka switch. Pada $t = 0$ kedua tabel switch masih kosong. Pada $t = 1$ node K mengirim ke node L, dan L langsung membalas.

Topologi (nomor = nomor antarmuka switch):

![Topologi switch Soal 15](images/q14_switch-topology.png)

| Switch | Antarmuka → node |
|---|---|
| Kiri | 8 → switch kanan, 10 → G, 11 → H, 12 → I, 13 → J, 14 → K, 15 → L |
| Kanan | 7 → switch kiri, 1 → A, 2 → B, 3 → C, 4 → D, 5 → E, 6 → F |

Entri apa yang dipelajari switch sebelah kiri dari frame yang dikirim K?

* A. K pada antarmuka 15
* **B. K pada antarmuka 14**
* C. L pada antarmuka 15
* D. Belum ada entri yang dipelajari

**Jawaban:** **B. K pada antarmuka 14**

**Penjelasan:**
* Node K terhubung langsung ke **antarmuka 14** pada *switch* sebelah kiri.
* Sesuai prinsip *self-learning*, *switch* mencatat **alamat MAC sumber** (**K**) beserta antarmuka tempat frame tersebut masuk (**14**). Switch hanya belajar dari alamat **sumber**, bukan tujuan.
* Karena L belum ada di tabel, switch meneruskan (*flooding*) frame ke semua antarmuka lain. Entri **L pada antarmuka 15** baru dipelajari saat L membalas (opsi C salah untuk frame dari K).


---

## Soal 15
Sebuah LAN terdiri atas sepuluh komputer yang dihubungkan dua switch Ethernet swa-belajar (*self-learning*). Pada $t = 0$ kedua tabel kosong. Pada $t = 1$ sampai $t = 9$, satu node mengirim ke node lain dan tujuannya langsung membalas. Nilai pada kolom TTL menunjukkan waktu $t$ saat entri itu terakhir dibuat.

**Tabel Switch Kiri:**
* `I` | interface 12 | TTL 3
* `H` | interface 11 | TTL 9
* `D` | interface 8 | TTL 8
* `J` | interface 13 | TTL 8
* `B` | interface 8 | TTL 4
* `G` | interface 10 | TTL 5
* `C` | interface 8 | TTL 6
* `E` | interface 8 | TTL 9

**Tabel Switch Kanan:**
* `I` | interface 7 | TTL 3
* `D` | interface 4 | TTL 8
* `A` | interface 1 | TTL 2
* `H` | interface 7 | TTL 9
* `B` | interface 2 | TTL 4
* `C` | interface 3 | TTL 6
* `F` | interface 6 | TTL 6
* `E` | interface 5 | TTL 9
* `J` | interface 7 | TTL 8

Pada $t = 8$, dua node manakah yang saling berkomunikasi?

![Topologi switch Soal 15](images/q14_switch-topology.png)
*Gambar: topologi yang disusun dari isi kedua tabel switch (switch kiri: G, H, I, J; switch kanan: A-F).*

* A. I dan A
* B. H dan E
* **C. D dan J**
* D. B dan C

**Jawaban:** **C. D dan J**

**Penjelasan:**
* Ketika dua *node* saling mengirim dan membalas pesan pada waktu $t = 8$, keduanya bertindak sebagai pengirim (*source*) pada saat $t = 8$ sehingga tercatat dengan **TTL = 8** pada tabel *switch*.
* Pada kedua tabel *switch*, dua *node* yang memiliki nilai **TTL = 8** adalah **D** dan **J**.
