# Akses Listrik dan Bahan Bakar Bersih Indonesia

**Capstone Data Wrangling — Kasus 18, Kelompok 18**
Program Studi Sains Data, Institut Teknologi Sumatera

Repositori ini menyajikan pipeline yang dapat dijalankan ulang untuk merapikan, memeriksa, dan membandingkan indikator akses listrik dan bahan bakar memasak bersih di Indonesia. Proyek ini tidak menambah atau mengubah pekerjaan analisis data pada Sprint 3; fokusnya adalah merapikan dokumentasi dan memastikan reproduksi dari klon baru.

## Ikhtisar

### Pertanyaan yang dijawab

- Bagaimana kelengkapan data akses listrik dan bahan bakar memasak berubah menurut provinsi dan tahun?
- Sel kosong mana yang merupakan nilai hilang sejati, tahun yang tidak diterbitkan, atau periode sebelum suatu provinsi terbentuk?
- Seberapa dekat angka nasional BPS dengan indikator pembanding World Development Indicators (WDI), dan apa kemungkinan penyebab selisihnya?

### Sumber data

- **Badan Pusat Statistik (BPS):** `var87` (persentase rumah tangga dengan sumber penerangan utama listrik PLN, 1993–2025) dan `tabel:sdg7_bahan_bakar` (rincian jenis bahan bakar memasak, 2001–2021).
- **World Bank — World Development Indicators (WDI):** `EG.ELC.ACCS.ZS` (akses listrik) dan `EG.CFT.ACCS.ZS` (bahan bakar/teknologi memasak bersih), sebagai pembanding nasional.
- Paket Bronze berisi 9 berkas snapshot BPS dan WDI. Paket diunduh ulang dengan `unduh_data.py`; berkas di `data/raw/` tidak disimpan di Git.

### Alur data

1. **Bronze:** unduh snapshot sumber dan cocokkan berkas dengan `data/raw/MANIFEST.csv`.
2. **Silver:** ekstrak dan rapikan observasi, seragamkan wilayah/periode, pertahankan missing yang bermakna, dan catat lineage ke berkas mentah.
3. **Gold:** bentuk panel provinsi × tahun × indikator dan tabel seri nasional; aturan agregasi serta status sel dicatat dalam kode dan log keputusan.
4. **SQL:** muat tabel Silver dan Gold ke SQLite yang dibangun ulang oleh pipeline. Basis data lokal tidak di-commit.
5. **Rekonsiliasi:** sandingkan seri utama BPS dengan WDI, hitung selisih, dan klasifikasikan penjelasannya tanpa menghapus nilai dari sumber.

### Temuan utama

- Panel Gold berisi **2.682 baris**: 2.041 nilai tersedia, 355 tahun tidak diterbitkan, 240 periode sebelum provinsi berdiri, dan 46 missing sejati.
- Rekonsiliasi memuat **60 baris**: 47 pasangan tahun yang tersedia pada kedua sumber dan 13 periode tanpa pasangan.
- Untuk listrik, BPS berada di bawah WDI pada semua **31 tahun berpasangan**, dengan rata-rata selisih **−2,97 poin persentase**. Kedua indikator memiliki definisi dan denominator berbeda.
- Untuk bahan bakar bersih, terdapat **16 tahun berpasangan** dengan rata-rata selisih **−0,77 poin persentase**. Perbedaan paling besar terjadi pada awal seri dan masa transisi minyak tanah ke elpiji.
- Validasi akhir menghasilkan **11/11 aturan lulus**. Nilai sumber tidak diimputasi atau dikoreksi secara diam-diam.

## Struktur repositori

```text
data/
  referensi/             dimensi provinsi dan aturan periode wilayah
  raw/                   snapshot Bronze hasil unduhan (tidak di-commit)
  silver/                Silver Parquet hasil pipeline
  gold/                  panel, tabel nasional, dan rekonsiliasi Parquet/CSV
docs/                    data dictionary
reports/
  individu/              laporan per anggota dan template
  gambar/                visualisasi hasil analisis
  tim.md                 laporan gabungan tim
  validasi.md            hasil validasi yang dibuat pipeline
results/<nim>/           metrik hasil anggota
src/
  common/                manifest, pemeriksa skema, dan utilitas metrik
  ekstraksi/              pembaca berkas sumber
  silver/                 pembentukan dan perapian Silver
  gold/                   panel, tabel nasional, SQL, rekonsiliasi
  validasi/               aturan validasi otomatis
```

## Tim dan dokumentasi

| Anggota | NIM | Komponen |
|---|---:|---|
| Afdhal Rahmad Setiawan | 124450008 | Integrasi, penyimpanan, dan SQL |
| Juwita Sari | 124450066 | Profiling, anomali, dan kualitas data |
| Jaya Saputra Tamba | 124450094 | Validasi dan dokumentasi |
| Faizatun Najmi | 124450126 | Transformasi dan panel Gold |
| Aisyah Khairun Nisa | 124450096 | Ekstraksi, lineage, dan Gold nasional |

- [Laporan tim](reports/tim.md)
- Laporan individu: [124450008](reports/individu/124450008.md), [124450066](reports/individu/124450066.md), [124450094](reports/individu/124450094.md), [124450096](reports/individu/124450096.md), [124450126](reports/individu/124450126.md)
- [Data dictionary](docs/data-dictionary.md)
- [Aturan pembentukan tabel nasional](reports/aturan_tabel_nasional.md)
- [Laporan validasi](reports/validasi.md)
- [Bukti reproduksi](reports/reproduksi-sprint2.md)
- [Log keputusan wrangling](log-keputusan.csv)
- [AI_LOG.md](AI_LOG.md)

## Cara menjalankan ulang

### Perintah reproduksi

```bash
git clone https://github.com/dhalzz/Tugas-Besar-Data-Wrangling-Kelompok-18.git && cd Tugas-Besar-Data-Wrangling-Kelompok-18
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 18
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

### Windows PowerShell

Pada Windows, aktifkan virtual environment dengan `.\.venv\Scripts\Activate.ps1` (atau panggil `.\.venv\Scripts\python.exe` secara langsung jika kebijakan PowerShell membatasi aktivasi). Dari folder repositori, jalankan:

```powershell
git clone https://github.com/dhalzz/Tugas-Besar-Data-Wrangling-Kelompok-18.git
Set-Location Tugas-Besar-Data-Wrangling-Kelompok-18
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python unduh_data.py --kasus 18
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Unduhan mengambil snapshot kasus 18 dari GitHub Release starter dan memeriksa SHA-256 manifest. Hasil Silver/Gold Parquet serta laporan validasi akan dibangun ulang; SQLite dihasilkan secara lokal dan diabaikan Git. Waktu dan hasil reproduksi terbaru dicatat di [bukti reproduksi](reports/reproduksi-sprint2.md).

## Lisensi dan atribusi

Kode proyek mengikuti lisensi pada [LICENSE](LICENSE). Ketentuan data dan atribusi sumber tersedia pada `data/LISENSI.md` setelah paket kasus diunduh.
