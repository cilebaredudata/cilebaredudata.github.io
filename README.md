# Cilebar EduData v2.1 — Upgrade Config & Admin Panel

Perubahan utama di v2.1:
1. **Opsi Periode Dinamis (`OPSI_PERIODE`)**: Backend `Code.gs` otomatis menambahkan kolom `OPSI_PERIODE` di `CONFIG_MODUL` jika belum ada.
2. **Edit & Tambah Modul dari Admin Panel**: Ubah `PERIODE_TIPE` (`SEMESTER` / `BULANAN` / `NONE`), `OPSI_PERIODE`, `DEADLINE`, dan status aktif tanpa bongkar `form.html`.
3. **Form Builder (`CONFIG_FIELDS`)**: Tambah/hapus field (`file`, `text`, `number`, `select`) langsung dari `admin.html`.
4. **Rekap & Link Drive Khusus Admin**: Cek kiriman terbaru dan link Google Drive setelah login PIN Admin.

URL Web App Apps Script sudah terpasang di `index.html`, `form.html`, dan `admin.html`.
