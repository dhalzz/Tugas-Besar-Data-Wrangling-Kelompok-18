# AI_LOG – Kelompok 18

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-20 | 124450008 | ChatGPT | kerangka pembaca ekstraksi BPS & WDI di `src/ekstraksi/__init__.py` | sesuaikan penguraian HTML tabel bahan bakar, baca header tahun dinamis, tambah `_berkas_raw` dan `_sha256_raw` |
| 2026-11-22 | 124450008 | ChatGPT | draf pemetaan pasangan rekonsiliasi nasional dan pemuat SQLite Silver awal | verifikasi definisi bersih WHO (kecualikan minyak tanah), sesuaikan nama kolom dan kunci primer tabel Silver |
| 2026-11-25 | 124450008 | ChatGPT | skema DDL SQLite (`sql_schema.py`), pemuat (`muat_sql.py`), dan fungsi `rekonsiliasi.py` | tentukan kunci primer tiap tabel, periksa kategori penjelasan selisih, dan pastikan metrik Sprint 1 ikut tersimpan |
| 2026-11-26 | 124450008 | ChatGPT | penyusunan draf alasan pemilihan SQLite dan ringkasan rekonsiliasi di `reports/tim.md` | perbaiki penulisan kunci primer tabel rekonsiliasi dan sesuaikan angka dengan keluaran `pipeline.py` |
| 2026-11-27 | 124450008 | Antigravity | pemeriksaan dan perbaikan `src/gold/rekonsiliasi.py` sesuai catatan revisi dosen (#23) | hapus kode mati setelah `return rek`, rapikan indentasi, pastikan kategori `"tidak ada pasangan"` dan metrik `metrics.json` tervalidasi |
| 2026-11-21 | 124450066 | ChatGPT | Membantu memahami cara membentuk panel Gold dari data Silver. | Aturan snapshot dan agregasi disesuaikan dengan data yang ada di proyek. |
| 2026-11-23 | 124450066 | ChatGPT | Membantu mengecek hasil Gold dan tabel rekonsiliasi. | Hasilnya tetap dicek dari DataFrame dan file keluaran. |
| 2026-11-27 | 124450066 | ChatGPT | Membantu mencari tahu kenapa laporan validasi belum sesuai. | Menjalankan ulang pipeline dan mengecek laporan terbaru hingga 11/11 aturan lolos. |
