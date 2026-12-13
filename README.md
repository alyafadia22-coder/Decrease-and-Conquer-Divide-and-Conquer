# Decrease-and-Conquer & Divide-and-Conquer

Media pembelajaran interaktif berbahasa Indonesia tentang **Strategi Desain Algoritma Berbasis Pengurangan dan Pemecahan Masalah secara Rekursif**.

## Tujuan pembelajaran
Setelah mempelajari materi ini, pembaca diharapkan dapat:
- Menjelaskan strategi desain algoritma.
- Membedakan Decrease-and-Conquer dan Divide-and-Conquer.
- Mengidentifikasi base case dan recursive case.
- Mengikuti proses Binary Search, faktorial, dan Merge Sort.
- Memahami ide dasar kompleksitas waktu Big-O.
- Memilih strategi berdasarkan karakteristik masalah.

## 1. Decrease-and-Conquer
Menyelesaikan satu submasalah yang lebih kecil, kemudian menggunakan hasilnya untuk menyelesaikan masalah awal.

Tiga bentuk pengurangan:
- **Decrease by a constant:** n menjadi n−1, contoh faktorial rekursif.
- **Decrease by a constant factor:** n menjadi n/2, contoh Binary Search.
- **Variable-size decrease:** ukuran berkurang dengan jumlah berubah, contoh algoritma Euclid untuk FPB.

### Contoh kasus
Mencari nama siswa dalam daftar yang sudah diurutkan. Periksa elemen tengah. Jika nama target berada setelahnya, lanjutkan ke bagian kanan; jika sebelum, lanjutkan ke bagian kiri. Ulangi sampai ditemukan atau rentang kosong.

### Contoh faktorial
4! = 4 × 3! = 4 × 3 × 2! = 4 × 3 × 2 × 1 = 24. Setiap langkah meneruskan satu masalah lebih kecil sampai base case 1! = 1.

## 2. Divide-and-Conquer
Membagi masalah menjadi dua atau lebih submasalah, menyelesaikan masing-masing, lalu menggabungkan hasilnya.

Tiga tahap:
1. **Divide:** membagi masalah menjadi bagian lebih kecil.
2. **Conquer:** menyelesaikan setiap bagian secara rekursif.
3. **Combine:** menggabungkan hasil menjadi jawaban lengkap.

### Contoh kasus
Merge Sort mengurutkan [8, 3, 6, 2]:
- Bagi menjadi [8, 3] dan [6, 2].
- Bagi lagi sampai [8], [3], [6], [2].
- Gabungkan menjadi [3, 8] dan [2, 6].
- Gabungkan akhir menjadi [2, 3, 6, 8].

## 3. Rekursi
- **Base case:** kondisi berhenti yang dapat diselesaikan langsung.
- **Recursive case:** langkah yang memanggil fungsi yang sama dengan masalah lebih kecil.
- Setiap pemanggilan harus bergerak menuju base case agar tidak terjadi rekursi tanpa akhir.

## 4. Perbandingan strategi
| Aspek | Decrease-and-Conquer | Divide-and-Conquer |
|---|---|---|
| Submasalah yang diteruskan | Satu | Dua atau lebih |
| Pola | Mengurangi ukuran | Membagi menjadi beberapa bagian |
| Penyelesaian | Hasil satu submasalah membantu jawaban awal | Hasil bagian-bagian digabungkan |
| Contoh | Binary Search, faktorial | Merge Sort, Quick Sort |

## 5. Kompleksitas waktu umum
| Algoritma | Strategi | Kompleksitas |
|---|---|---|
| Binary Search | Decrease-and-Conquer | O(log n) |
| Faktorial rekursif | Decrease-and-Conquer | O(n) pemanggilan |
| Merge Sort | Divide-and-Conquer | O(n log n) |
| Quick Sort | Divide-and-Conquer | Rata-rata O(n log n), terburuk O(n²) |

Big-O menggambarkan pertumbuhan jumlah operasi saat input bertambah, bukan waktu detik yang pasti.

## 6. Cara mencoba animasi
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
