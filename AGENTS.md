# SUPERNOVA — Platform Operasional ISP

## Ringkasan
Dashboard operasional ISP (monitoring OLT ZTE C320 + MikroTik PPPoE, manajemen pelanggan, asset jaringan ODP/ODC/OTB, alert Telegram). PHP murni (tanpa framework), single-page app di `index.php`, API di `api.php`, database MySQL/MariaDB (`supernova_olt`).

## Stack & Cara Menjalankan
- Stack: PHP (XAMPP), MySQL/MariaDB (XAMPP), Leaflet (CDN) untuk peta, Font Awesome (CDN).
- Server lokal: XAMPP Apache → http://localhost/supernova/
- Database: `supernova_olt` (start via `C:\xampp\mysql_start.bat` bila mati).
- Login default: akun di tabel `users` (role: `superadmin`, `admin`, `teknisi`).

## Arsitektur
- `index.php` — semua tampilan (single-page, tab: Dashboard, Broadband, MikroTik, Pelanggan, Asset Jaringan, Monitoring, Kelola Admin). CSS & JS inline.
- `api.php` — seluruh backend/API (`action=...`), koneksi SSH OLT (phpseclib) & RouterOS API (MikroTik), RBAC.
- `koneksi.php` — DB, helper (sendTelegram, app_encrypt/decrypt, csrf).
- `login.php` — halaman login.
- `img/logo.png` — logo (bisa diganti dari Kelola Admin).

## Role (RBAC)
- `superadmin` — semua + Kelola Admin (akun/pengaturan/audit/backup/import/logo).
- `admin` — operasional (Broadband, MikroTik, Pelanggan CRUD, Monitoring, deploy OLT), tanpa Kelola Admin.
- `teknisi` — Dashboard, Pelanggan (lihat/detail/cek OLT), Asset, Monitoring.
- Backend memvalidasi (`$is_admin`, `$is_superadmin`) + CSRF wajib untuk semua aksi tulis.

## Modul Penting
- Monitoring online/offline: `mikrotik_monitor` (fast = sesi MikroTik cache 10s; `&deep=1` = verifikasi WAN IP di OLT via `show gpon remote wan-ip`, cache 90s).
- Peta: Leaflet satelit (Google mt1, fallback Esri), map terpisah untuk Pelanggan/Asset.
- Alert Telegram: dijalankan oleh script di MikroTik (profile PPPoE on-up/on-down), bukan dari aplikasi.
- Deploy Broadband 1-klik: `olt_deploy` (hapus ONU + registrasi SN + config PPPoE).

## Database (tabel utama)
`users`, `settings`, `pelanggan` (client, paket_profile, sn, id_pppoe, port, status, latitude, longitude), `assets` (tipe: ODP/ODC/OTB/OLT/Router/dll, nama, keterangan, lat/lng), `audit_log`.

## Catatan Operasional
- Restart MySQL bila koneksi ditolak: `C:\xampp\mysql_start.bat`.
- Koordinat default peta: Gili Trawangan (-8.348, 116.039723), zoom 14.5.
- Sesi PPPoE bisa tertahan berhari-hari (topologi via OLT) — verifikasi akurat via deep check OLT.

## Riwayat Percakapan (arsip Kilo Code)
Semua sesi pengembangan sebelumnya diarsipkan di:
`C:\Users\zorotamiya\kilo-migrasi\supernova\`

- `INDEX.md` — daftar sesi (7 sesi + 1 subagent, ±3.680 pesan).
- Sesi terakhir & terbesar: `2026-11-27_1918_de30ea.md` (27 Nov – 3 Des, 1.144 pesan)
  — berisi fitur terbaru (role, asset jaringan, logo, perbaikan monitoring) dan
  pekerjaan project lain (aplikasi-klinik, tire gripper).
- Git: `origin` = https://github.com/OhmGun/supernova-platform.git
- `AGENTS.md` ini di-commit dan di-push ke `origin/main` pada 3 Des 2026.
