# Decrease-and-Conquer & Divide-and-Conquer

Website pembelajaran interaktif tentang dua strategi desain algoritma dengan penjelasan singkat dan simulasi studi kasus dunia kerja.

## Materi singkat
- **Decrease-and-Conquer:** menyelesaikan satu masalah yang lebih kecil, lalu melanjutkan dari hasilnya.
- **Divide-and-Conquer:** membagi masalah menjadi beberapa bagian, menyelesaikan setiap bagian, lalu menggabungkan hasilnya.
- **Rekursi:** fungsi menyelesaikan masalah dengan memanggil dirinya sendiri pada masalah yang lebih kecil.
- **Base case:** kondisi berhenti dalam rekursi.

## Lab animasi: pilih studi kasus dunia kerja

### 1. Gudang manufaktur — mencari spare part
Teknisi meminta kode barang BR-2048. Petugas gudang mencari kode tersebut pada daftar SKU yang sudah diurutkan. Simulasi menggunakan **Binary Search**: periksa kode tengah, lalu lanjutkan hanya ke bagian kiri atau kanan yang masih mungkin berisi target.

- Strategi: Decrease-and-Conquer.
- Manfaat: membantu menemukan kode dan informasi lokasi stok dengan lebih sedikit perbandingan.
- Syarat: data harus sudah terurut.

### 2. E-commerce — mengurutkan pesanan
Tim operasional perlu mengurutkan waktu pesanan agar dapat memantau antrean dan membuat laporan. Simulasi menggunakan **Merge Sort**: bagi daftar menjadi dua, pecah sampai bagian kecil, lalu gabungkan kembali dalam urutan waktu.

- Strategi: Divide-and-Conquer.
- Manfaat: membantu mengurutkan kumpulan transaksi secara efisien.

**Catatan:** nama barang, kode SKU, stok, dan waktu pesanan pada simulasi merupakan data ilustrasi untuk pembelajaran, bukan data perusahaan sungguhan.

## Cara menggunakan lab
1. Pilih salah satu studi kasus pada dropdown.
2. Baca masalah dan tujuan pekerjaan.
3. Klik **Mulai simulasi**.
4. Klik **Langkah berikutnya** untuk melihat proses algoritma.
5. Klik **Ulangi** untuk memulai kembali atau pilih studi kasus lain.

## Perbandingan
| Aspek | Decrease-and-Conquer | Divide-and-Conquer |
|---|---|---|
| Contoh kerja | Mencari spare part | Mengurutkan pesanan |
| Algoritma | Binary Search | Merge Sort |
| Cara kerja | Meneruskan satu bagian pencarian | Membagi dan menggabungkan data |
| Kompleksitas | O(log n) | O(n log n) |

## Teknologi
HTML, CSS, dan JavaScript. Tidak memerlukan backend atau instalasi dependency.

## GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
4. Tunggu deployment selesai dan buka URL yang ditampilkan GitHub Pages.
