# Decrease-and-Conquer & Divide-and-Conquer

Media pembelajaran interaktif berbahasa Indonesia tentang **Strategi Desain Algoritma Berbasis Pengurangan dan Pemecahan Masalah secara Rekursif**.

## Tujuan pembelajaran
- Menjelaskan strategi desain algoritma.
- Membedakan Decrease-and-Conquer dan Divide-and-Conquer.
- Mengidentifikasi base case dan recursive case.
- Memahami Binary Search, faktorial, dan Merge Sort.
- Menganalisis kompleksitas waktu Big-O.
- Menghubungkan strategi algoritma dengan kebutuhan dunia kerja.

## Studi kasus dunia kerja

### 1. Decrease-and-Conquer: pencarian spare part di gudang
**Situasi:** Perusahaan manufaktur menyimpan ribuan suku cadang. Petugas perlu menemukan SKU tertentu, misalnya BR-2048, untuk memenuhi permintaan teknisi.

**Penerapan:** Daftar SKU disimpan dalam urutan terurut. Binary Search memeriksa elemen tengah, lalu meneruskan pencarian hanya pada bagian kiri atau kanan yang mungkin berisi kode target. Proses berhenti saat kode ditemukan atau rentang pencarian kosong.

**Manfaat:** Mengurangi jumlah perbandingan dan membantu petugas menemukan lokasi serta stok barang lebih cepat. Binary Search membutuhkan data terurut dan akses indeks yang sesuai.

**Contoh data simulasi:**
`[AA-100, AB-220, BC-310, BR-2048, CD-410, DE-500, EF-610, FG-720]`

### 2. Divide-and-Conquer: pengurutan transaksi e-commerce
**Situasi:** Tim operasional perlu mengurutkan ribuan transaksi pesanan harian berdasarkan timestamp untuk laporan dan pemantauan antrean.

**Penerapan:** Merge Sort membagi daftar menjadi dua bagian, membagi kembali sampai setiap bagian berisi satu transaksi, lalu menggabungkan bagian-bagian tersebut dalam urutan waktu.

**Manfaat:** Membantu menyusun data transaksi secara efisien dengan kompleksitas O(n log n). Timestamp perlu konsisten, termasuk zona waktu; nomor pesanan dapat menjadi kunci urutan kedua jika waktunya sama.

> Kedua studi kasus adalah skenario ilustratif yang realistis untuk pembelajaran, bukan klaim data dari perusahaan tertentu.

## Ringkasan konsep
### Decrease-and-Conquer
Menyelesaikan satu submasalah yang lebih kecil, lalu menggunakan hasilnya untuk menyelesaikan masalah awal.
- Decrease by a constant: n menjadi n−1, contoh faktorial.
- Decrease by a constant factor: n menjadi n/2, contoh Binary Search.
- Variable-size decrease: ukuran berkurang dengan jumlah yang berubah, contoh algoritma Euclid untuk FPB.

### Divide-and-Conquer
Membagi masalah menjadi dua atau lebih submasalah, menyelesaikan masing-masing, lalu menggabungkan hasilnya.
1. Divide: membagi masalah.
2. Conquer: menyelesaikan setiap bagian.
3. Combine: menggabungkan hasil.

### Rekursi
- Base case: kondisi berhenti yang dapat diselesaikan langsung.
- Recursive case: langkah yang memanggil fungsi yang sama dengan masalah lebih kecil.
- Setiap pemanggilan harus bergerak menuju base case.

## Perbandingan
| Aspek | Decrease-and-Conquer | Divide-and-Conquer |
|---|---|---|
| Submasalah yang diteruskan | Satu | Dua atau lebih |
| Contoh kerja | Pencarian SKU gudang | Pengurutan transaksi |
| Algoritma | Binary Search | Merge Sort |
| Kompleksitas | O(log n) untuk Binary Search | O(n log n) untuk Merge Sort |

## Kompleksitas waktu umum
| Algoritma | Strategi | Kompleksitas |
|---|---|---|
| Binary Search | Decrease-and-Conquer | O(log n) |
| Faktorial rekursif | Decrease-and-Conquer | O(n) pemanggilan |
| Merge Sort | Divide-and-Conquer | O(n log n) |
| Quick Sort | Divide-and-Conquer | Rata-rata O(n log n), terburuk O(n²) |

Big-O menggambarkan pertumbuhan jumlah operasi saat input bertambah, bukan waktu detik yang pasti.

## Cara mencoba animasi
1. Buka `index.html` melalui browser atau GitHub Pages.
2. Pilih Binary Search, Faktorial, atau Merge Sort.
3. Tentukan jumlah data/nilai input.
4. Klik **Mulai**.
5. Klik **Langkah berikutnya** untuk melihat proses.
6. Klik **Reset** untuk mengulang simulasi.

## Teknologi
HTML, CSS, dan JavaScript. Tidak memerlukan backend atau instalasi dependency.

## GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
4. Tunggu deployment selesai dan buka URL yang ditampilkan GitHub Pages.
