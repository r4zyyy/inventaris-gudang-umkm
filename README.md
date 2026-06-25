# inventaris-gudang-umkm

Aplikasi web untuk mengelola data inventaris barang, transaksi masuk/keluar, dan manajemen pengguna untuk kebutuhan UMKM.
Tech Stack
Framework: React
Build Tool: Vite
Styling: Tailwind CSS (Asumsi jika Anda menggunakan ini)
API Client: Axios
Fitur Utama
Authentication: Sistem login JWT untuk akses admin.
Manajemen Barang: Menampilkan, menambah, mengupdate, dan menghapus data barang.
Manajemen Transaksi: Pencatatan barang masuk dan barang keluar secara real-time.
Riwayat: Melihat histori transaksi gudang.
Persiapan Instalasi
Pastikan Anda sudah menginstal Node.js di komputer Anda.
1. Clone & Setup
Masuk ke folder proyek frontend di terminal:
Bash
cd warehouse-frontend
2. Install Dependencies
Instal semua library yang diperlukan:
Bash
npm install
3. Konfigurasi API
Pastikan file src/utils/api.js sudah diarahkan ke backend yang benar:
JavaScript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080'
});

export default api;
4. Menjalankan Aplikasi
Jalankan aplikasi di mode pengembangan:
Bash
npm run dev
Aplikasi akan otomatis terbuka di http://localhost:5173.
Struktur Folder
src/components/: Komponen UI (Header, Sidebar, Tabel, dll).
src/pages/: Halaman aplikasi (Login, Dashboard, Barang, Transaksi).
src/utils/: Konfigurasi API (api.js).
Developer Notes
Backend: Pastikan aplikasi backend Spring Boot sudah berjalan di http://localhost:8080 sebelum menjalankan frontend.
Database: Pastikan MySQL/XAMPP sudah aktif dan database warehouse_db sudah terisi dengan tabel yang diperlukan.
Login: Gunakan kredensial yang tersimpan di tabel users database Anda.
Tips Tambahan:
Jika terjadi error Connection Refused saat login, periksa apakah backend di IntelliJ sudah benar-benar menyala (pastikan sudah ada tulisan Started ...Application).
