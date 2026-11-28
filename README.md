# SewaMobil — Sistem Informasi & Pemesanan Rental Mobil

Aplikasi web berbasis PHP dan MySQL yang dikembangkan sebagai Tugas Besar Pemrograman Berbasis Web (PBW) untuk mempermudah proses pemesanan kendaraan lepas kunci bagi pelanggan serta pengelolaan armada dan transaksi oleh admin.

##  Tangkapan Layar
<img width="1144" height="488" alt="WhatsApp Image 2026-11-29 at 00 26 39" src="https://github.com/user-attachments/assets/10e3252f-ed27-42d9-b761-fef740e22bb0" />


##  Masalah (Problem)
Pencatatan penyewaan kendaraan secara manual sering menimbulkan bentrok jadwal pemesanan, kesulitan memantau ketersediaan unit berdasarkan merek/spesifikasi, serta risiko penyalahgunaan akses pengelolaan data apabila sistem tidak memisahkan hak akses antara pelanggan dan administrator.

##  Solusi (Solution)
Membangun aplikasi web penyewaan mobil dengan antarmuka katalog interaktif dan pembagian peran pengguna:
- **Katalog Armada & Filter Merek (`index.php`):** Menampilkan daftar mobil tersedia lengkap dengan informasi nomor polisi, jenis transmisi, tahun unit, tarif harian, serta filter kategori merek (*Honda, Mitsubishi, Suzuki, Toyota*).
- **Autentikasi & Manajemen Sesi (`register.php`, `login.php`, `logout.php`):** Sistem pendaftaran dan masuk pengguna menggunakan sesi PHP untuk menjaga keamanan akses akun.
- **Sistem Pemesanan Pelanggan (`booking.php`):** Formulir pemesanan unit kendaraan daring yang terhubung langsung ke database.
- **Panel Administrator (`admin.php`):** Halaman khusus pengelolaan data armada mobil, pemantauan status pesanan, dan administrasi transaksi.

##  Hasil (Results)
- Pelanggan dapat menelusuri spesifikasi armada, memfilter merek mobil, dan melakukan pemesanan (*booking unit*) dengan cepat dan terstruktur.
- Pemisahan halaman antara pengguna umum dan administrator berjalan aman sesuai kontrol sesi (*session-based access control*).

##  Teknologi yang Digunakan
- PHP Native
- HTML5 & CSS3
- MySQL (`koneksi.php`)
- XAMPP / Laragon

##  Struktur File Utama
- `index.php` — Halaman utama, katalog armada, dan filter kategori merek
- `register.php` & `login.php` — Registrasi dan autentikasi pengguna
- `booking.php` — Formulir dan pemrosesan pemesanan unit mobil
- `admin.php` — Dashboard pengelolaan data armada dan transaksi
- `koneksi.php` — Konfigurasi koneksi database MySQL
- `logout.php` — Penghapusan sesi pengguna
