# Bukti Reproduksi — Sprint 2

## Lingkungan reproduksi

- Tanggal: 2026-11-29
- Klon: folder baru/bersih `capstone-reproduksi-sprint2`
- Repository: https://github.com/dhalzz/Tugas-Besar-Data-Wrangling-Kelompok-18
- Branch komit: `main`
- Commit klon: `ef9fb77bd249b745f6101d19824618e1e91b3565`
- Kasus: 18 — Akses listrik dan bahan bakar bersih

## Perintah reproduksi

```powershell
git clone --branch main --single-branch https://github.com/dhalzz/Tugas-Besar-Data-Wrangling-Kelompok-18.git
cd Tugas-Besar-Data-Wrangling-Kelompok-18
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python unduh_data.py --kasus 18
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

## Hasil

- Unduhan: 9 berkas mentah cocok dengan `MANIFEST.csv`.
- Waktu total `python pipeline.py`: 11,71 detik.
- Data Silver: 4.830 baris.
- Panel Gold: 2.682 baris.
- Gold nasional: 187 baris.
- Rekonsiliasi: 60 baris pada Parquet dan SQLite.
- SQLite: 4.830 baris Silver, 2.682 baris `gold_panel`, 187 baris `gold_nasional`, dan 60 baris `gold_rekonsiliasi`.
- Validasi: 11/11 aturan lolos; 0 aturan gagal.
- Pemeriksaan skema minimal Silver: **LOLOS** — 4.830 baris, 2 seri, 39 wilayah, 2 berkas sumber.

## Pemeriksaan Git klon

Klon tetap bersih setelah pipeline. Tidak ada perubahan tidak terkomit yang muncul dari regenerasi artefak.

## Hash SHA-256 artefak reproduksi

| Artefak | SHA-256 |
|---|---|
| `data/silver/silver.parquet` | `6f0aef988b749e4279afbbcf98dc8cd489737d3ef648269cc26059fb14b41265` |
| `data/gold/panel.parquet` | `4e6466752e7ca7cfbc7223285dce0a1dd82ff95d3e67fcd7a13cfb00b342e7e0` |
| `data/gold/tabel_rekonsiliasi.parquet` | `61558969846992d562a6d8d57e194021e36d616e5707d055f3d8b38039c25a68` |
| `data/gold/gold.sqlite` | `31edeede47ea378cdffd51ab0b4542b25fc420a8e8b0c1630c8d37af99782b1d` |
| `reports/validasi.md` | `f57b09c9547a7fea459afc616a40863f8da4dca2ffc3e75b839f7d6de7bc9fa0` |

## Bukti demo Sprint 2

Rekaman demo harus berdurasi paling lama 10 menit dan berukuran paling banyak 50 MB bila diunggah sebagai MP4/WebM.

Urutan rekaman yang direkomendasikan:

1. Tunjukkan folder klon dan commit `ef9fb77bd249b745f6101d19824618e1e91b3565`.
2. Jalankan `python unduh_data.py --kasus 18`.
3. Jalankan `python pipeline.py` dan tunjukkan hasil Silver, Gold, SQLite, rekonsiliasi, serta 11/11 validasi.
4. Buka atau muat `data/silver/silver.parquet` dan tunjukkan jumlah serta contoh baris.
5. Buka atau muat `data/gold/panel.parquet` dan tunjukkan panel hasil Gold.
6. Tunjukkan tabel SQL melalui query SQLite untuk `silver`, `gold_panel`, `gold_nasional`, dan `gold_rekonsiliasi`.
7. Buka `data/gold/tabel_rekonsiliasi.parquet` atau tabel SQL rekonsiliasi dan tunjukkan contoh pasangan.
8. Akhiri dengan `reports/validasi.md` yang menampilkan 11/11 aturan lolos.

## Pernyataan hasil

Reproduksi dari klon bersih berhasil. Artefak Silver, panel Gold, Gold nasional, rekonsiliasi, dan SQLite berhasil dibentuk ulang; seluruh aturan validasi dan skema Silver lulus pada hasil reproducible tersebut.

## Uji ulang setelah perapian repo — Sprint 3

- Tanggal uji: 2026-12-06 (Windows).
- Klon baru: `C:\Users\jayat\AppData\Local\Temp\capstone-dw-sprint3-f7f9da601caf44dd89562867629d1f3b\Tugas-Besar-Data-Wrangling-Kelompok-18`.
- Commit yang diuji: `2f5853efd109f3b98b2d22495bd428b853fd0370` pada branch PR Sprint 3. Tree kode dan berkasnya identik dengan `main` setelah merge `8770c00797dc2034a0bca1aacb5524c2b2efe03e`.
- Lingkungan: Python 3.14.5, pandas 3.1.2, pyarrow 26.0.1.
- Instalasi dependensi dan `python unduh_data.py --kasus 18` berhasil; 9 berkas cocok dengan manifest.
- Waktu `python pipeline.py`: **89,73 detik**, di bawah batas 15 menit.
- Hasil: Silver 4.830 baris, panel Gold 2.682 baris, Gold nasional 187 baris, rekonsiliasi 60 baris, validasi **11/11 lulus**.
- `python -m src.common.skema data/silver/silver.parquet`: **LOLOS** (4.830 baris, 2 seri, 39 wilayah).
- Pipeline meregenerasi empat artefak Parquet terlacak sehingga berubah secara biner. Perbandingan isi tabel hasil klon dengan artefak repo menunjukkan nilai dan urutan baris sama pada keempat file; perbedaan binernya tidak mengubah hasil analisis.
