# uas-struktur-data-Q1--2501010343-Daud-gollu-wola--C

# Kuis 1 Struktur Data: Array dan Linked List

> **Mata Kuliah:** Struktur Data  
> **Topik:** Dasar Teori & Implementasi Konseptual  
> **Materi:** Array, Singly Linked List, Doubly Linked List, Circular Linked List, Dynamic Array

---

## Soal 1 — Karakteristik Memori dan Akses Data

### Mengapa Array O(1) dan Singly Linked List O(n)?

**Array** menyimpan elemen-elemennya secara **kontinu di memori** (contiguous memory allocation). Karena letak setiap elemen berurutan tanpa jeda, CPU dapat menghitung alamat elemen ke-`i` secara langsung menggunakan rumus:

```
alamat_elemen[i] = alamat_awal + (i × ukuran_tipe_data)
```

Tidak peduli indeks berapapun yang diminta, perhitungan ini hanya membutuhkan satu operasi aritmatika sederhana. Itulah mengapa akses array selalu **O(1) — waktu konstan**.

**Singly Linked List** menggunakan **alokasi memori non-kontinu**. Setiap node tersebar di lokasi memori yang tidak berurutan; satu-satunya cara mengetahui alamat node berikutnya adalah melalui pointer `next` yang tersimpan di dalam node saat ini. Untuk mencapai elemen ke-`i`, program harus melakukan traversal dari node `head`, mengikuti pointer satu per satu sebanyak `i` langkah.

Dalam kasus terburuk (elemen terakhir), traversal dilakukan sebanyak `n` langkah → kompleksitas **O(n) — waktu linear**.

**Analogi:** Array seperti deretan rumah bernomor urut di satu jalan — kita langsung bisa pergi ke rumah nomor 50 tanpa singgah di nomor 1–49. Linked List seperti perburuan harta karun — setiap petunjuk hanya memberitahu lokasi petunjuk berikutnya.

| Aspek | Array | Singly Linked List |
|---|---|---|
| Alokasi memori | Kontinu | Non-kontinu (tersebar) |
| Rumus akses elemen | `base + i × size` | Traversal dari head |
| Kompleksitas akses | **O(1)** | **O(n)** |

---

## Soal 2 — Analisis Efisiensi Operasi Manipulasi

### Kapan Linked List Lebih Unggul dari Array?

Linked List lebih efisien dibandingkan Array untuk operasi **insertion** dan **deletion** dalam kondisi-kondisi berikut:

### Kondisi 1: Penyisipan/Penghapusan di Tengah atau di Awal

Pada **Array**, menyisipkan elemen di posisi ke-`i` mengharuskan program menggeser semua elemen di posisi `i` ke atas satu langkah ke kanan untuk memberi ruang. Kompleksitas: **O(n)** karena ada pergeseran massal.

Pada **Linked List**, penyisipan hanya membutuhkan pengubahan dua pointer — pointer `next` dari node sebelumnya diarahkan ke node baru, dan pointer `next` node baru diarahkan ke node berikutnya. Tidak ada elemen yang perlu digeser → **O(1)** jika posisi node sebelumnya sudah diketahui.

```
Sebelum: A → C → D
Sisipkan B antara A dan C:
  1. B.next = C
  2. A.next = B
Sesudah: A → B → C → D
```

### Kondisi 2: Penghapusan di Awal (Head)

Menghapus elemen pertama Array membutuhkan pergeseran seluruh elemen → **O(n)**.  
Menghapus head Linked List hanya menggeser pointer `head` ke node berikutnya → **O(1)**.

### Kondisi 3: Ukuran Data Sangat Dinamis

Array membutuhkan alokasi ulang memori (reallocation) jika penuh. Linked List tidak memiliki batas kapasitas tetap — node baru dialokasikan di mana saja ada memori tersedia.

### Ringkasan Perbandingan

| Operasi | Array | Linked List |
|---|---|---|
| Akses elemen ke-i | **O(1)** | O(n) |
| Sisipkan di awal | O(n) | **O(1)** |
| Sisipkan di tengah (posisi diketahui) | O(n) | **O(1)** |
| Sisipkan di akhir | O(1)* | O(n) atau O(1)** |
| Hapus di awal | O(n) | **O(1)** |
| Penggunaan memori | Lebih efisien | Lebih besar (menyimpan pointer) |

\* Amortized O(1) untuk dynamic array  
\** O(1) jika ada pointer tail

---

## Soal 3 — Konsep Doubly Linked List

### Anatomi Node Doubly Linked List

Setiap node pada **Doubly Linked List (DLL)** memiliki **tiga komponen**:

```
┌──────────┬────────┬──────────┐
│  *prev   │  data  │  *next   │
│ (pointer)│        │ (pointer)│
└──────────┴────────┴──────────┘
```

1. **`prev`** — pointer yang menunjuk ke node *sebelumnya*
2. **`data`** — nilai/informasi yang disimpan
3. **`next`** — pointer yang menunjuk ke node *berikutnya*

Node pertama memiliki `prev = NULL`, node terakhir memiliki `next = NULL`.

```
NULL ← [A] ⇄ [B] ⇄ [C] ⇄ [D] → NULL
```

### Dampak Pointer Tambahan

#### Dampak terhadap Penggunaan Memori

Setiap node DLL menyimpan **dua pointer** alih-alih satu. Pada sistem 64-bit, setiap pointer berukuran 8 byte, sehingga overhead per node bertambah 8 byte dibanding Singly Linked List (SLL).

- Overhead SLL per node: `8 byte` (satu pointer `next`)
- Overhead DLL per node: `16 byte` (dua pointer `prev` + `next`)

Untuk list dengan `n` node dan data berukuran `d` byte:  
- Total memori SLL: `n × (d + 8)` byte  
- Total memori DLL: `n × (d + 16)` byte

#### Dampak terhadap Fleksibilitas Penelusuran

DLL mendukung **penelusuran dua arah (bidirectional traversal)**, yang memberikan keunggulan signifikan:

| Kemampuan | SLL | DLL |
|---|---|---|
| Traversal maju (head → tail) | ✅ | ✅ |
| Traversal mundur (tail → head) | ❌ | ✅ |
| Hapus node tanpa pointer sebelumnya | ❌ O(n) | ✅ **O(1)** |
| Sisipkan sebelum node tertentu | ❌ O(n) | ✅ **O(1)** |

Pada SLL, menghapus node `X` mengharuskan pencarian node sebelum `X` terlebih dahulu (O(n)). Pada DLL, cukup akses `X.prev` langsung → O(1).

---

## Soal 4 — Mekanisme Circular Linked List

### Perbedaan dengan Linked List Biasa

Pada **Linked List biasa**, node terakhir memiliki pointer `next = NULL` — ini menjadi tanda bahwa list telah berakhir.

Pada **Circular Linked List (CLL)**, node terakhir **tidak** menunjuk ke NULL, melainkan **menunjuk kembali ke node pertama (head)**, membentuk siklus tertutup.

```
Singly Linked List biasa:
HEAD → [A] → [B] → [C] → [D] → NULL

Circular Linked List:
HEAD → [A] → [B] → [C] → [D] ─┐
         └────────────────────┘
```

Pada **Doubly Circular Linked List**, selain `next` node terakhir menunjuk ke head, `prev` dari head juga menunjuk ke node terakhir.

### Perbedaan Kunci

| Aspek | Linked List Biasa | Circular Linked List |
|---|---|---|
| Pointer node terakhir | `NULL` | Menunjuk ke `head` |
| Akhir list | Ada (NULL) | Tidak ada — siklus terus |
| Traversal | Berhenti di NULL | Bisa melingkar tanpa batas |
| Akses node terakhir dari head | O(n) | O(1) jika ada pointer `tail` |

### Contoh Use Case: Sistem Antrian Round-Robin (Penjadwalan CPU)

Sistem operasi sering menggunakan algoritma **Round-Robin** untuk penjadwalan proses CPU. Setiap proses mendapatkan jatah waktu (time quantum) tertentu secara bergantian.

```
         ┌─────────────────────────────────┐
         ↓                                 │
[Proses A] → [Proses B] → [Proses C] → [Proses D]
```

Dengan Circular Linked List, setelah proses D selesai mendapatkan jatah CPU, scheduler **langsung kembali ke proses A** tanpa membutuhkan logika tambahan untuk "mulai dari awal". Tidak perlu memeriksa NULL atau me-reset pointer — strukturnya sendiri sudah melingkar secara alami.

Skenario lain yang tepat menggunakan CLL:
- **Media player** dengan fitur repeat playlist
- **Buffer melingkar** (ring buffer) pada sistem I/O
- **Permainan multiplayer** berbasis giliran (turn-based game)

---

## Soal 5 — Array Dinamis di Python

### Mekanisme Dynamic Array saat Kehabisan Kapasitas

Python `list` secara internal diimplementasikan sebagai **Dynamic Array**. Tidak seperti array statis yang berukuran tetap, Python list dapat tumbuh secara otomatis. Namun ada mekanisme menarik yang terjadi "di balik layar" saat kapasitas habis.

### Struktur Internal

Python list tidak hanya menyimpan elemen yang terlihat — ia juga mempertahankan dua nilai internal:
- **`length`** — jumlah elemen yang benar-benar ada
- **`capacity`** — jumlah slot yang telah dialokasikan di memori

Awalnya, `capacity` sengaja dibuat lebih besar dari `length` untuk mengantisipasi penambahan elemen berikutnya.

### Proses saat `append()` Melampaui Kapasitas

Ketika `length == capacity` dan operasi `append()` dipanggil, terjadi proses berikut:

```
Langkah 1: Deteksi overflow
  → length == capacity → tidak ada slot kosong

Langkah 2: Alokasikan blok memori BARU yang lebih besar
  → capacity_baru = capacity_lama × faktor_pertumbuhan (~1.125 atau ~2×)
  → Python mengalokasikan blok memori baru di heap

Langkah 3: Salin semua elemen lama ke blok baru
  → Operasi copy: O(n)

Langkah 4: Bebaskan blok memori lama
  → Memori lama dikembalikan ke sistem

Langkah 5: Tambahkan elemen baru ke slot kosong yang tersedia
  → length += 1
```

### Faktor Pertumbuhan (Growth Factor)

CPython (implementasi Python standar) menggunakan faktor pertumbuhan yang bervariasi, **bukan selalu 2×**. Formula perkiraan kapasitas baru adalah:

```python
new_capacity = old_capacity + (old_capacity >> 3) + (3 if old_capacity < 9 else 6)
# Artinya: pertumbuhan ~12.5% + konstanta kecil
```

Contoh pertumbuhan kapasitas:

| Operasi append ke- | Kapasitas sebelum | Kapasitas setelah resize |
|---|---|---|
| 1 | 0 | 4 |
| 5 | 4 | 8 |
| 9 | 8 | 16 |
| 17 | 16 | 25 |
| 26 | 25 | 35 |

### Kompleksitas Waktu: Amortized O(1)

Meskipun setiap operasi resize membutuhkan O(n), proses ini terjadi semakin jarang seiring list membesar. Secara **amortized** (rata-rata di atas banyak operasi), setiap operasi `append()` tetap berjalan dalam **O(1)**.

Intuisi: Jika kapasitas digandakan setiap resize, maka untuk memasukkan `n` elemen total, jumlah total operasi copy adalah:
```
n/2 + n/4 + n/8 + ... ≈ n
```
Sehingga biaya rata-rata per `append` = n/n = **O(1) amortized**.

### Visualisasi

```
Kapasitas: [_ _ _ _]         → append(1) → [1 _ _ _]
Kapasitas: [1 2 3 4]         → append(5) → RESIZE!
           ↓
Alokasi baru: [1 2 3 4 5 _ _ _ ]   (kapasitas 8)
```

### Trade-off Memori vs Kecepatan

Strategi over-allocation ini adalah pilihan sadar: Python **memboroskan sedikit memori** (slot kosong yang belum terpakai) demi **menghindari resize yang terlalu sering**, sehingga operasi `append` tetap cepat secara praktis.

---

## Referensi

- Cormen, T.H. et al. *Introduction to Algorithms*, 4th Edition. MIT Press.
- CPython Source: `Objects/listobject.c` — implementasi `list_resize()`
- Python Documentation: [Time Complexity](https://wiki.python.org/moin/TimeComplexity)
