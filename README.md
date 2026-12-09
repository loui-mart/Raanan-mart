# RAANAN MART Online — Paket Upload GitHub

## Isi paket
- `index.html` — halaman awal yang memakai Supabase Auth dan membaca tabel `profiles` serta `products`.
- `README.md` — panduan konfigurasi dan upload.

## A. Isi konfigurasi Supabase
1. Buka `index.html` menggunakan editor teks.
2. Cari `GANTI_DENGAN_PROJECT_URL` lalu ganti dengan Project URL Supabase.
3. Cari `GANTI_DENGAN_PUBLISHABLE_KEY` lalu ganti dengan Publishable Key Supabase.
4. Simpan file.

Gunakan hanya Project URL dan Publishable Key. Jangan pernah memasukkan `service_role`, secret key, password database, atau password akun ke file website/GitHub.

## B. Upload ke GitHub lewat HP
1. Ekstrak ZIP ini di aplikasi File Manager HP.
2. Buka repository GitHub `raanan-mart`.
3. Pilih Add file → Upload files.
4. Pilih file `index.html` dan `README.md` dari folder hasil ekstrak.
5. Tunggu upload selesai, isi pesan commit misalnya `Tambah integrasi awal Supabase`, lalu tekan Commit changes.

## C. Catatan pengujian
- Halaman ini hanya tahap integrasi awal.
- Login menggunakan akun yang sudah dibuat di Supabase Authentication.
- Setelah login, halaman mencoba membaca baris profil dari `profiles` dengan kolom `id` yang sama dengan Auth user ID, lalu membaca `products`.
- Jika muncul error, jangan mengubah kebijakan database secara sembarangan. Kirim teks error atau screenshot agar dapat diperiksa.
- Pastikan RLS aktif dan kebijakan akses diuji sebelum data pelanggan asli dipakai.
- Belum ada checkout, transaksi, pembayaran, pengelolaan stok, dashboard lengkap, atau proses kurir.
- Belum siap menerima pembayaran atau data pelanggan sungguhan.
