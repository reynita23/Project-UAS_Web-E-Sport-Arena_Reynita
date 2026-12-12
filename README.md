# E-Sport Arena — UAS Project Reynita

Aplikasi web manajemen turnamen esports dengan akun **Admin** dan **User**, tampilan responsif, serta tema Light/Dark yang tersimpan di browser.

**Pembuat:** Reynita Maulina Anggraini · 241091700334 · 05SISP005 · Absen 18

## Teknologi
- HTML5, CSS3 (responsif, tema Light/Dark, animasi)
- JavaScript (Vanilla) dan jQuery 3.7.1 (via CDN)
- LocalStorage browser sebagai penyimpanan data

## Fitur
- Registrasi akun User dan login Admin/User.
- Dashboard statistik dan ringkasan aktivitas.
- Direktori **30 turnamen** esports dengan pencarian dan filter game/status.
- Direktori **50 tim** esports, status verifikasi, dan leaderboard.
- **31 jadwal/hasil pertandingan** dan bracket preview.
- **100 data pendaftaran** demo untuk mengisi tabel manajemen pendaftar.
- Pengumuman komunitas.
- Fitur khusus Admin: kelola turnamen, jadwal, hasil pertandingan, verifikasi tim, persetujuan pendaftar, dan pengumuman.
- Profil akun, ubah password, logout, dan preferensi tema Light/Dark.

## Cara menjalankan
1. Extract ZIP.
2. Buka folder `Project UAS_ESport Arena_Reynita` di Visual Studio Code.
3. Jalankan `login.html` menggunakan ekstensi **Live Server**.
4. Login menggunakan akun Admin demo, atau pilih tab **Daftar** untuk membuat akun User.

> Koneksi internet diperlukan karena jQuery dimuat melalui CDN.

## Akun Admin demo
- Email: `admin@esportarena.id`
- Password: `Admin123!`

## Penyimpanan data (LocalStorage)
Aplikasi ini tidak memakai database server. Data disimpan di LocalStorage browser dengan key berikut:

| Key | Isi |
|---|---|
| `ea2_users` | Akun pengguna |
| `ea2_session` | Sesi login aktif |
| `ea2_theme` | Preferensi tema |
| `ea2_tournaments` | Data turnamen |
| `ea2_teams` | Data tim |
| `ea2_matches` | Jadwal dan hasil pertandingan |
| `ea2_registrations` | Data pendaftar |
| `ea2_notices` | Pengumuman |

Untuk melihatnya: tekan **F12 → Application → Local Storage**.

## Catatan data demo
Saat aplikasi dibuka, data contoh otomatis ditambahkan hingga tersedia 30 turnamen, 50 tim, 31 pertandingan, dan 100 pendaftaran. Data ini adalah simulasi untuk demonstrasi UAS, bukan data peserta atau kompetisi resmi.

Karena disimpan di LocalStorage, data tidak tersinkron antarperangkat dan akan hilang jika data browser dihapus (data demo akan dibuat ulang otomatis). Jika sebelumnya pernah membuka versi lama, data baru akan digabungkan tanpa menghapus data buatan pengguna.

## Struktur
- `login.html` — registrasi dan login
- `index.html` — dashboard
- `tournaments.html` — daftar turnamen
- `teams.html` — direktori tim
- `schedule.html` — jadwal dan hasil
- `participants.html` — manajemen pendaftar (Admin)
- `leaderboard.html` — peringkat tim
- `announcements.html` — pengumuman
- `profile.html` — profil dan preferensi
- `assets/app.js` — logika aplikasi dan data demo
- `assets/style.css` — tampilan responsif dan tema

## Tampilan dan animasi
- Transisi halus saat halaman dan konten muncul.
- Animasi kartu dan statistik yang muncul bertahap.
- Ilustrasi hero melayang dengan latar gradien yang bergerak.
- Efek hover (terangkat/menyala) pada kartu, tombol, navigasi, dan tabel.
- Animasi pada modal dan notifikasi toast.
- Mengikuti pengaturan *reduced motion* dari sistem operasi.

## Keterbatasan
Versi ini adalah **prototipe front-end** untuk keperluan pembelajaran. Untuk penggunaan produksi diperlukan:
- Backend dan database
- Autentikasi di sisi server
- Validasi server-side
- Penyimpanan password yang aman (hashing). Saat ini password masih tersimpan sebagai teks biasa di LocalStorage.