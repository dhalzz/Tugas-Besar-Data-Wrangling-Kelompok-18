# AI_LOG – Kelompok 18

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-20 | 124450008 | ChatGPT | kerangka pembaca ekstraksi BPS & WDI di `src/ekstraksi/__init__.py` | sesuaikan penguraian HTML tabel bahan bakar, baca header tahun dinamis, tambah `_berkas_raw` dan `_sha256_raw` |
| 2026-11-22 | 124450008 | ChatGPT | draf pemetaan pasangan rekonsiliasi nasional dan pemuat SQLite Silver awal | verifikasi definisi bersih WHO (kecualikan minyak tanah), sesuaikan nama kolom dan kunci primer tabel Silver |
| 2026-11-25 | 124450008 | ChatGPT | skema DDL SQLite (`sql_schema.py`), pemuat (`muat_sql.py`), dan fungsi `rekonsiliasi.py` | tentukan kunci primer tiap tabel, periksa kategori penjelasan selisih, dan pastikan metrik Sprint 1 ikut tersimpan |
| 2026-11-26 | 124450008 | ChatGPT | penyusunan draf alasan pemilihan SQLite dan ringkasan rekonsiliasi di `reports/tim.md` | perbaiki penulisan kunci primer tabel rekonsiliasi dan sesuaikan angka dengan keluaran `pipeline.py` |
| 2026-11-27 | 124450008 | Antigravity | pemeriksaan dan perbaikan `src/gold/rekonsiliasi.py` sesuai catatan revisi dosen (#23) | hapus kode mati setelah `return rek`, rapikan indentasi, pastikan kategori `"tidak ada pasangan"` dan metrik `metrics.json` tervalidasi |
| 2026-11-21 | 124450066 | ChatGPT | Membantu memahami hasil profiling, statistik deskriptif, dan analisis kandidat anomali pada Sprint 1. | Hasil analisis diperiksa kembali dan disesuaikan dengan data yang digunakan dalam proyek. |
| 2026-11-21 | 124450066 | ChatGPT | Membantu memahami penanganan missing pada data indikator listrik dan bahan bakar. | Keputusan mempertahankan missing sejati disesuaikan dengan kondisi data dan dicatat dalam log keputusan K-009. |
| 2026-11-21 | 124450066 | ChatGPT | Membantu memahami cara membentuk panel Gold dari data Silver. | Aturan snapshot dan agregasi disesuaikan dengan data yang ada di proyek. |
| 2026-11-23 | 124450066 | ChatGPT | Membantu mengecek hasil Gold dan tabel rekonsiliasi. | Hasilnya tetap diperiksa menggunakan DataFrame dan file keluaran. |
| 2026-11-27 | 124450066 | ChatGPT | Membantu mencari tahu penyebab laporan validasi belum sesuai. | Pipeline dijalankan ulang dan laporan validasi diperiksa hingga 11 dari 11 aturan lolos. |
| 2026-11-21 | 124450126 | ChatGPT | Membantu memahami struktur pipeline dan proses ekstraksi data Silver. | Menyesuaikan solusi dengan struktur folder, fungsi, dan kode yang sudah ada di repository. |
| 2026-11-23 | 124450126 | ChatGPT | Membantu pembentukan tabel nasional Gold dan rekonsiliasi data. | Memeriksa kembali hasil pengolahan dan menyesuaikan implementasi dengan struktur data proyek. |
| 2026-11-24 | 124450126 | ChatGPT | Membantu memahami dan menyelesaikan tugas Sprint 2, khususnya pembentukan panel Gold. | Mempertahankan aturan pemetaan indikator dan penanganan missing sesuai ketentuan proyek. |
| 2026-11-27 | 124450126 | ChatGPT | Membantu memeriksa keunikan kunci panel dan keterlacakan lineage Gold ke Silver. | Melakukan pemeriksaan menggunakan hasil pipeline dan data aktual, bukan hanya menerima kesimpulan AI. |
| 2026-11-29 | 124450126 | ChatGPT | Membantu memperkuat validasi lineage Gold dan menyusun laporan validasi. | Menyesuaikan kode validasi, memeriksa hasil 11/11 aturan lolos, serta memperbarui dokumentasi. |
| 2026-11-29 | 124450126 | ChatGPT | Membantu menyusun dokumentasi hasil pengerjaan dan komentar pengumpulan tugas. | Memeriksa kembali angka, hasil pipeline, tautan repository, dan menyesuaikan isi komentar dengan hasil pekerjaan sebenarnya. |
