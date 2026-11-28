# SewaMobil — Sistem Informasi & Pemesanan Rental Mobil

Aplikasi web berbasis PHP dan MySQL yang dikembangkan sebagai Tugas Besar Pemrograman Berbasis Web (PBW) untuk mempermudah proses pemesanan kendaraan bagi pelanggan serta pengelolaan armada dan transaksi oleh admin.

##  Masalah (Problem)
Pencatatan penyewaan kendaraan secara manual sering menimbulkan bentrok jadwal pemesanan, kesulitan memantau ketersediaan armada, serta risiko penyalahgunaan akses pengelolaan data apabila sistem tidak memisahkan hak akses antara pelanggan dan administrator.

##  Solusi (Solution)
Membangun aplikasi web penyewaan mobil dengan alur autentikasi dan pembagian peran pengguna:
- **Autentikasi & Manajemen Sesi (`register.php`, `login.php`, `logout.php`):** Sistem pendaftaran dan masuk pengguna menggunakan sesi PHP untuk menjaga keamanan akses akun.
- **Sistem Pemesanan Pelanggan (`index.php`, `booking.php`):** Menampilkan daftar mobil yang tersedia beserta formulir pemesanan daring yang terhubung langsung ke database.
- **Panel Administrator (`admin.php`):** Halaman khusus pengelolaan data armada mobil, pemantauan status pesanan, dan administrasi transaksi.

##  Hasil (Results)
- Proses registrasi, pemesanan kendaraan, hingga verifikasi oleh admin berjalan terstruktur dalam satu alur aplikasi web.
- Pemisahan halaman antara pengguna umum dan administrator berjalan sesuai kontrol sesi (*session-based access control*).

## Teknologi yang Digunakan
- PHP Native
- HTML5 & CSS3
- MySQL (`koneksi.php`)
- XAMPP / Laragon

## 📂 Struktur File Utama
- `index.php` — Halaman utama dan katalog mobil tersedia
- `register.php` & `login.php` — Registrasi dan autentikasi pengguna
- `booking.php` — Formulir dan pemrosesan pemesanan mobil
- `admin.php` — Dashboard pengelolaan data armada dan transaksi
- `koneksi.php` — Konfigurasi koneksi database MySQL
- `logout.php` — Penghapusan sesi pengguna
