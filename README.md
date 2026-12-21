# Cilebar EduData v2.0 — Panduan Setup & Upload GitHub Pages

Paket ini berisi seluruh file frontend untuk **GitHub Pages** dan backend **Google Apps Script**.

## Isi Paket
1. `index.html` — Landing Page, Running Text (Ticker), Batas Waktu Modul, Statistik, & Monitoring Publik.
2. `form.html` — Form Pelaporan Dinamis (Upload File Base64 / Teks & Angka) + Validasi NPSN.
3. `admin.html` — Panel Admin (Login PIN ber-token, Edit Ticker, Toggle Modul).
4. `Code.gs` — Kode Backend Google Apps Script (disalin ke Apps Script di Google Sheets).

## Langkah Instalasi
1. **Siapkan Google Sheets** dengan tab:
   - `APP_SETTINGS` (`KEY | VALUE | ACTIVE`)
   - `MASTER_SEKOLAH` (`NPSN | NAMA_SEKOLAH | JENJANG | DESA`)
   - `CONFIG_MODUL` (`MODUL_ID | NAMA_MODUL | DESKRIPSI | KATEGORI | PERIODE_TIPE | FOLDER_DRIVE | SHEET_LOG | DEADLINE | STATUS_AKTIF | URUTAN`)
   - `CONFIG_FIELDS` (`FIELD_ID | MODUL_ID | URUTAN | LABEL_FIELD | TIPE_INPUT | WAJIB | OPSI_DROPDOWN`)
2. **Siapkan Google Drive**: Buat folder induk `ARSIP_PENDIDIKAN_CILEBAR`, salin ID foldernya dari URL browser.
3. **Deploy Backend (`Code.gs`)**:
   - Buka Google Sheets → **Ekstensi → Apps Script** → tempel isi `Code.gs`.
   - Buka **Project Settings → Script Properties** → tambahkan `ROOT_FOLDER_ID` dan `ADMIN_PIN`.
   - Klik **Deploy → Deployment Baru → Aplikasi Web** (Jalankan sebagai: Saya, Akses: Siapa saja).
   - Salin **URL Web App** yang muncul.
4. **Hubungkan ke GitHub Pages**:
   - Ganti `GANTI_DENGAN_URL_WEB_APP_APPS_SCRIPT` di `index.html`, `form.html`, dan `admin.html` dengan URL Web App Anda.
   - Upload `index.html`, `form.html`, dan `admin.html` ke repository GitHub Anda, lalu aktifkan **Settings → Pages**.
