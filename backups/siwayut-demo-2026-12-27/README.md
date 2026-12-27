# Backup Demo Siwayut Catering — 2026-12-27

Backup ini dibuat untuk menyimpan kondisi demo aplikasi **Siwayut Catering** (database, konfigurasi, uploads, source code, dan catatan lokal) dalam satu arsip untuk penyimpanan jangka panjang.

- **Status demo:** nonaktif
- **Arsip:** `siwayut-demo-backup-2026-12-27.7z`
- **Ukuran arsip:** 6.7 MB (`6.924.224` byte; isi mentah `10.572.636` byte, 164 file dalam 9 folder)
- **SHA-256:** `0ca13c5358a557df54c23c1176aad7e7e3b4819a146b803769f3efc52348879a`
- **Kompresi:** 7-Zip, LZMA2 ultra (`-m0=lzma2 -mx=9 -mfb=273 -md=256m -ms=on`), tanpa enkripsi
- **Catatan keamanan:** repo GitHub bersifat publik. Arsip ini tidak dienkripsi dan berisi `APP_KEY` demo, konfigurasi lokal, serta dump database dummy. Jangan dipakai ulang untuk production.

## Isi arsip dan fungsinya

| Path di arsip | Isi | Fungsi | Wajib restore? |
|---|---|---|---|
| `database/siwayut_catering.sql` | Dump MariaDB/MySQL database `siwayut_catering` | Memulihkan seluruh skema dan data: 8 tabel (`categories`, `customers`, `events`, `menus`, `migrations`, `order_items`, `orders`, `users`) | Ya |
| `config/.env` | Konfigurasi environment saat backup | Menyimpan `APP_KEY`, koneksi DB, `APP_URL`, konfigurasi AI/WhatsApp/Turnstile yang sudah disanitasi | Ya |
| `storage/uploads/` | 69 gambar menu + 69 thumbnail + `.htaccess` + `.gitkeep` | File gambar yang direferensikan kolom `menus.image`; harus ada agar gambar menu tampil | Ya |
| `source/siwayut-catering.bundle` | Git bundle semua branch/tag/remote pada commit `4de8ff3` | Snapshot source code lengkap dengan riwayat git; bisa di-clone ulang | Ya, untuk backup mandiri |
| `storage/logs/` | Log aplikasi harian | Arsip log untuk debugging; tidak dibutuhkan untuk menjalankan aplikasi | Tidak |
| `.context/` | Catatan desain dan rencana lokal | Dokumentasi kerja lokal yang tidak masuk git | Tidak |

Tidak dimasukkan ke arsip:
- `vendor/` — bisa dipasang ulang dengan `composer install` (memakai `composer.lock` di source).
- `storage/rate-limit/` — file rate limit sementara, dibuat ulang otomatis.
- `.opencode/node_modules/` — dependency tooling lokal.

### Jumlah data di database

| Tabel | Jumlah baris |
|---|---:|
| `categories` | 5 |
| `customers` | 2 |
| `events` | 5 |
| `menus` | 69 |
| `migrations` | 24 |
| `order_items` | 2 |
| `orders` | 1 |
| `users` | 2 |

Data demo berisi 1 order (`ORD-20260619-0002`, customer Yanto, 2 item, total Rp135.000) dan akun admin `admin@admin.com` dengan password default seeder (`password`).

## Audit `.env`

Nilai secret tidak ditulis di README ini.

- `APP_KEY` — sudah direstore ke nilai sebelumnya dan terverifikasi: raw key 32 byte, HMAC berjalan, dan login admin terhadap database hasil restore cocok. **Jangan diganti saat restore** kecuali semua password user akan di-reset; password user di-hash dengan HMAC dari `APP_KEY`.
- `AI_API_KEY`, `WHATSAPP_NUMBER`, `TURNSTILE_SITE_KEY_MANAGED`, `TURNSTILE_SECRET_KEY_MANAGED` — kosong (sengaja disanitasi). Isi ulang jika fitur AI/WhatsApp/Turnstile mau dipakai.
- `TURNSTILE_ENABLED=false` — CAPTCHA nonaktif.
- `APP_ENV=local` dan `APP_DEBUG=true` — jangan dipakai di production; set `APP_ENV=production`, `APP_DEBUG=false` jika demo diaktifkan lagi.
- `DB_USERNAME=root`, `DB_PASSWORD` kosong, host `127.0.0.1` — hanya cocok untuk lokal; buat user database khusus dengan password kuat untuk deployment.
- `APP_URL=https://siwayut.dxnz.my.id` — URL demo.
- Permission file `.env` saat backup `644`; setelah restore sebaiknya `chmod 600 .env`.
- `.env` tidak pernah masuk riwayat git.

## Cara restore

1. Ekstrak arsip:
   ```bash
   7z x siwayut-demo-backup-2026-12-27.7z -o/tmp/siwayut-restore
   ```
2. Buat database dan import dump:
   ```bash
   mysql -h 127.0.0.1 -P 3306 -u root -e "CREATE DATABASE siwayut_catering CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -h 127.0.0.1 -P 3306 -u root siwayut_catering < /tmp/siwayut-restore/database/siwayut_catering.sql
   ```
3. Clone source dari bundle:
   ```bash
   git clone /tmp/siwayut-restore/source/siwayut-catering.bundle siwayut-catering
   cd siwayut-catering
   composer install
   ```
4. Salin konfigurasi dan file upload:
   ```bash
   cp /tmp/siwayut-restore/config/.env .env
   chmod 600 .env
   mkdir -p storage/uploads storage/logs storage/rate-limit
   cp -a /tmp/siwayut-restore/storage/uploads/. storage/uploads/
   cp -a /tmp/siwayut-restore/storage/logs/. storage/logs/
   ```
5. Sesuaikan `.env` jika kredensial database berbeda, lalu jalankan:
   ```bash
   php vanilla serve
   ```
6. Buka `http://localhost:8000`. Login admin demo: `admin@admin.com` / `password` (ganti password sebelum dipakai publik).

## Verifikasi arsip dan restore

Diverifikasi pada 2026-12-27:

- **Arsip:** `7z t` → `Everything is Ok`; `sha256sum -c` → OK; 164 file berhasil diekstrak; `.env` hasil ekstrak identik byte-per-byte dengan `.env` sumber; `git bundle verify` → riwayat lengkap valid; uploads 140 file (69 gambar menu + 69 thumbnail).
- **Restore database:** dump diimpor ke database temporary `siwayut_restore_test`.
  - 8 tabel sama dengan sumber.
  - Jumlah baris sama: `categories` 5, `customers` 2, `events` 5, `menus` 69, `migrations` 24, `order_items` 2, `orders` 1, `users` 2.
  - `CHECKSUM TABLE` dan `SHOW CREATE TABLE` untuk semua tabel identik dengan database sumber.
  - Semua 69 referensi `menus.image` ditemukan di `storage/uploads/`.
  - Verifikasi login admin memakai `APP_KEY` dari `.env` arsip: **MATCH**.
- **Restore browser test (headless Chromium/Playwright):** source di-clone dari bundle, database memakai hasil restore, uploads memakai hasil ekstrak, server dijalankan dengan `php -S`.
  - 31 pengecekan lulus.
  - `/` HTTP 200, branding Siwayut tampil, kartu menu tampil, gambar full + thumbnail dari `storage/uploads/menus/` terlayani HTTP 200.
  - `/api/menus?page=1` HTTP 200, total 69 menu.
  - `/menu/MNU-0079` HTTP 200 dan menampilkan nama menu.
  - `/auth` → login `admin@admin.com` / `password` → redirect `/users`, halaman pengguna tampil.
  - `/orders` menampilkan `ORD-20260619-0002` dan customer Yanto; `/orders/ORD-20260619-0002` menampilkan kedua item (`Bolu Kukus Per Pcs`, `Pastel Per Pcs`) dan total `Rp135.000`.
  - `/menus` halaman admin tampil dengan gambar menu hasil restore.
  - 0 uncaught page error, 0 failed local request, 0 response HTTP >= 400.
  - Screenshot dan ringkasan hasil test disimpan sementara di `/tmp/opencode/siwayut-demo-2026-12-27/verify/` (tidak di-commit).
- Setelah verifikasi, database temporary `siwayut_restore_test` di-drop dan folder restore sementara dibersihkan.

## Verifikasi integritas arsip

Dari folder ini:

```bash
sha256sum -c siwayut-demo-backup-2026-12-27.7z.sha256
7z t siwayut-demo-backup-2026-12-27.7z
7z l siwayut-demo-backup-2026-12-27.7z
```
