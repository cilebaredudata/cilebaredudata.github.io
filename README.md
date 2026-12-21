# Cilebar EduData v2.5

## Pembaruan Utama
- Halaman detail sekolah (`sekolah.html`): terbuka saat nama sekolah di tabel monitoring diklik, menampilkan checklist item terkirim & riwayat pengiriman.
- Verifikasi NPSN sebelum Edit / Kirim Ulang: tombol Edit pada item/modul memunculkan modal verifikasi NPSN; jika cocok, sekolah bisa mengunggah file revisi (`replaceMode: true`, menimpa baris log terakhir untuk item & periode tersebut sementara file revisi tetap tersimpan di Drive).
- `form.html`: mendukung prefill `npsn` dan `periode` dari `sekolah.html`.
- `Code.gs`: endpoint `schoolSubmissions` (tanpa mengekspos `DRIVE_URL` ke publik) dan dukungan `replaceMode` di `submitItem`.
