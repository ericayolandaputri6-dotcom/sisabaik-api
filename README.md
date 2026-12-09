\# SisaBaik



Aplikasi full-stack untuk menghubungkan makanan berlebih yang masih layak konsumsi dengan masyarakat.



\## 1. Teknologi

\- Frontend: Vue 3, Vue Router, Vite.

\- Backend: Node.js dan Express.

\- Database: PostgreSQL.

\- API: REST API.



\## 2. Lingkungan Pengembangan

\- Node.js: v24.16.0

\- npm: 11.13.0



\## 3. Menjalankan Aplikasi



Pastikan PostgreSQL aktif dan konfigurasi database tersedia pada file `.env`.



\### Backend Development

```powershell

npm ci

npm run dev

```



\### Frontend Development

```powershell

npm ci --prefix frontend

npm --prefix frontend run dev

```



\### Build Frontend

```powershell

npm --prefix frontend run build

```



\### Preview Frontend

```powershell

npm --prefix frontend run preview

```



\### Satu Layanan Lokal

```powershell

npm run build

npm run start:local

```



Aplikasi lokal tersedia pada http://127.0.0.1:3000.



\## 4. Integrasi Frontend dan Backend

Frontend Vue berkomunikasi dengan backend Express melalui REST API dengan prefix `/api`. Vue Router digunakan untuk navigasi halaman. Vite menggunakan proxy untuk meneruskan permintaan API saat development.



\## 5. Autentikasi dan Pengguna

Aplikasi menyediakan pendaftaran dan autentikasi pengguna dengan pembagian peran pembeli dan penyedia. Akses fitur diperiksa melalui autentikasi dan otorisasi backend.



\## 6. Penawaran

Penyedia dapat mengelola penawaran makanan. Sistem mendukung foto penawaran dan pengendalian versi data untuk membantu mencegah pembaruan menggunakan data lama.



\## 7. Alur Transaksi

Sistem mendukung pemesanan, reservasi stok, pembatalan, konfirmasi, dan pengambilan pesanan. Detail pesanan menyimpan informasi penawaran pada saat transaksi.



\## 8. Dashboard

Dashboard menampilkan ringkasan aktivitas sesuai peran pengguna, termasuk informasi pesanan dan metrik transaksi.



\## 9. Batasan Aplikasi

\- Belum menggunakan payment gateway.

\- Belum menyediakan verifikasi email.

\- Belum menyediakan reset kata sandi.

\- Token sesi disimpan di memori halaman sehingga sesi berakhir saat halaman di-refresh.

\- Belum menyediakan pembaruan data secara realtime.



\## 10. Hasil Pengerjaan Chapter 10



Pemeriksaan yang telah dilakukan:

\- Instalasi dependency backend berhasil.

\- Migrasi autentikasi dan alur transaksi berhasil.

\- Enam tabel database berhasil diperiksa.

\- Kolom tambahan transaksi berhasil diperiksa.

\- Build frontend berhasil.

\- Vite Preview berhasil dijalankan.

\- Aplikasi berhasil dijalankan melalui satu layanan lokal.



Pengujian pendaftaran akun dan alur transaksi belum dilakukan karena dilewati.



\## 11. Keamanan dan Git

Jangan memasukkan `.env`, `node\_modules`, `dist`, token, atau kata sandi ke dalam commit. Simpan file konfigurasi rahasia secara lokal.