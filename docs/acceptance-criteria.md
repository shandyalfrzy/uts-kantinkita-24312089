# Acceptance Criteria KantinKita

Acceptance criteria berikut menjadi kriteria penerimaan untuk beberapa GitHub Issue.

## Issue #1 – Kasir dapat masuk ke sistem

- **Given** kasir memiliki akun yang terdaftar dan aktif.
- **When** kasir memasukkan kredensial yang benar dan mengirim formulir login.
- **Then** sistem mengizinkan kasir masuk dan menampilkan halaman yang dapat diakses oleh kasir.
- **And** jika kredensial salah, sistem menampilkan pesan bahwa proses login gagal tanpa membocorkan informasi sensitif.

## Issue #5 – Kasir dapat mencatat transaksi

- **Given** kasir telah masuk ke sistem dan menu yang dipilih tersedia.
- **When** kasir memilih menu, menentukan jumlah, lalu menyimpan transaksi.
- **Then** sistem menyimpan rincian menu dan jumlah pembelian dalam transaksi.
- **And** transaksi yang berhasil dicatat dapat dilihat kembali oleh kasir.

## Issue #9 – Mahasiswa dapat membuat preorder

- **Given** mahasiswa dapat mengakses fitur pemesanan dan menu yang dipilih tersedia.
- **When** mahasiswa memilih menu, jumlah, dan waktu pengambilan lalu mengirim preorder.
- **Then** sistem menyimpan preorder dan memberikan informasi bahwa pesanan berhasil dibuat.
- **And** mahasiswa dapat melihat pesanan tersebut pada daftar pesanannya.

## Issue #14 – Pemilik stan dapat memperbarui stok

- **Given** pemilik stan memiliki akses untuk mengelola menu pada stannya.
- **When** pemilik stan memasukkan jumlah stok baru dan menyimpan perubahan.
- **Then** sistem menyimpan jumlah stok terbaru.
- **And** informasi ketersediaan menu menyesuaikan jumlah stok tersebut.

## Issue #15 – Menu habis tidak dapat dipesan

- **Given** stok suatu menu bernilai nol.
- **When** pengguna mencoba memesan menu tersebut.
- **Then** sistem menolak pesanan untuk menu itu dan memberi tahu bahwa menu sedang habis.
