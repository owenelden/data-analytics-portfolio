<h1 align="center">Owen Elden | Data Portofolio</h1>

## Tentang Saya

Halo, saya Owen! Saya mahasiswa Computer Science di BINUS University dengan jalur Database Technology. Lewat perkuliahan dan belajar mandiri, saya membangun fondasi yang kuat dalam mengolah data, mulai dari menulis query SQL hingga mengubah tabel mentah menjadi insight yang jelas dan bermanfaat.

Mulai Februari 2027 saya akan magang sebagai Data Analyst Intern di Blibli. Repositori ini adalah tempat saya menampilkan proyek sekaligus mencatat perkembangan saya di topik-topik terkait data.

## Proyek Portofolio

Proyek dibagi menjadi dua: project end-to-end yang saya kerjakan dari data mentah sampai dashboard, dan studi kasus SQL serta Excel dari kursus yang saya pakai untuk melatih penulisan query dan rumus.

### Project End-to-End

#### Analisis Booking Resort Hotel

Project dengan data booking asli sebuah resort hotel: data mentah saya cek dan bersihkan di Google Sheets dengan setiap keputusan tercatat, lalu saya analisis untuk menjawab empat pertanyaan bisnis tentang pembatalan, dan saya sajikan dalam dashboard Looker Studio beserta rekomendasinya.

![Dashboard Resort Booking](https://raw.githubusercontent.com/owenelden/portfolio-projects/main/resort-booking-analysis/dashboard/dashboard.png)

| | |
| --- | --- |
| **Tujuan** | Mengukur besar dan pola pembatalan, booking yang paling sering batal, perubahan harga per musim, dan potensi pendapatan yang hilang |
| **Data** | Data asli 40.060 booking sebuah resort hotel di Portugal (Jul 2015 – Agu 2017), dipublikasikan oleh Antonio, Almeida, dan Nunes (2019) |
| **Tools** | Google Sheets, Looker Studio |
| **Skill** | Pengecekan kualitas data dengan rumus, log cleaning, `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `IFS`, pivot table, calculated field, desain dashboard |
| **Project** | [Folder project lengkap](https://github.com/owenelden/portfolio-projects/tree/main/resort-booking-analysis) · [Dashboard interaktif](https://datastudio.google.com/reporting/834503d3-e241-4bd4-88fc-d4a30c9a40d8) |

<details>
<summary><b>Temuan utama (klik untuk membuka)</b></summary>

- 27,8% booking dibatalkan, dan naik dari 26,8% menjadi 30,8% (Jan–Agu 2016 dibanding Jan–Agu 2017).
- Makin jauh hari memesan, makin sering batal: dari 6,5% (0–7 hari) sampai 41,6% (lebih dari 180 hari).
- Harga per malam di bulan Agustus sekitar 4 kali harga Januari.
- Online TA menyumbang 68,6% dari potensi pendapatan yang hilang, padahal tingkat pembatalan tertinggi ada di Groups.

</details>

#### Analisis Penjualan Toko Fashion Online (Gayanara)

Project end-to-end pertama saya: lima tabel data mentah yang berantakan saya periksa dan bersihkan dengan SQL, lalu saya analisis untuk menjawab empat pertanyaan bisnis, dan saya sajikan dalam dashboard Power BI satu halaman beserta rekomendasinya.

![Dashboard Gayanara](https://raw.githubusercontent.com/owenelden/portfolio-projects/main/gayanara-sales-analysis/dashboard/dashboard.png)

| | |
| --- | --- |
| **Tujuan** | Menjawab empat pertanyaan bisnis toko fashion online: tren revenue, kategori dan brand terlaris, efektivitas promo, serta cancel dan return |
| **Data** | Dataset simulasi (perusahaan fiktif) dari Ngulik Data: 3.000 pesanan, 4.986 item, 300 produk, 800 pelanggan, dan 1.500 review (Jan 2022 – Feb 2025) |
| **Tools** | PostgreSQL, Power BI, Excel |
| **Skill** | Audit dan pembersihan data, cek konsistensi antartabel, primary dan foreign key, CTE, window function, agregasi, measure DAX, desain dashboard |
| **Project** | [Folder project lengkap](https://github.com/owenelden/portfolio-projects/tree/main/gayanara-sales-analysis) |

<details>
<summary><b>Temuan utama (klik untuk membuka)</b></summary>

- Revenue naik dari Rp198,8 juta (2022) ke Rp513,2 juta (2024), dengan lonjakan terbesar di Januari 2023.
- Promo tidak menaikkan nilai belanja: rata-rata belanja sebelum diskon hampir sama dengan pesanan tanpa promo.
- Return tertinggi ada di Pos Indonesia (6,8%), tetapi pesanannya sedikit (161). J&T (6,0%, rata-rata 5,0%) lebih perlu diperhatikan karena volumenya terbesar, sehingga jumlah return-nya paling banyak.
- 358 dari 800 pelanggan punya pesanan sebelum tanggal registrasinya, sehingga data registrasi tidak dipakai di analisis.

</details>

### Studi Kasus

Latihan dari kursus online Ngulik Data, dikerjakan dengan dataset dan brief yang disediakan bersama kasusnya.

| Studi kasus | Tools | Skill utama | Link |
| --- | --- | --- | --- |
| Analitik Rumah Sakit | SQL | `CASE WHEN`, inner dan left join, `HAVING`, `COALESCE`, `NULLIF` | [Kode](https://github.com/owenelden/portfolio-projects/blob/main/hospital-case-study.sql) |
| Analitik Platform E-Learning | SQL | Multi-table JOIN, anti-join, CTE, `CROSS JOIN` | [Kode](https://github.com/owenelden/portfolio-projects/blob/main/elearning-case-study.sql) |
| Analitik Marketplace E-Commerce | SQL | Subquery, correlated subquery, recursive CTE, `EXISTS` | [Kode](https://github.com/owenelden/portfolio-projects/blob/main/marketplace-case-study.sql) |
| Analitik Bisnis SaaS | SQL | Window function (`LAG`, `RANK`, `ROW_NUMBER`), running total, moving average | [Kode](https://github.com/owenelden/portfolio-projects/blob/main/saas-case-study.sql) |
| Rekap Komisi Sales | Excel | IF bertingkat, `IFS`, `IF` dengan `AND`/`OR` | [Folder](https://github.com/owenelden/portfolio-projects/tree/main/excel-case-studies/komisi-sales) |
| Payroll dan Slip Gaji | Excel | `XLOOKUP` exact dan approximate match, lookup antarsheet | [Folder](https://github.com/owenelden/portfolio-projects/tree/main/excel-case-studies/payroll-lookup) |
| Laporan Bulanan per Cabang | Excel | `SUMIFS`, `MAXIFS`, sel parameter, cek silang | [Folder](https://github.com/owenelden/portfolio-projects/tree/main/excel-case-studies/laporan-cabang) |

<details>
<summary><b>Detail studi kasus SQL: skema dataset dan skenario</b></summary>

#### Rumah Sakit

**Skema dataset**

| Tabel | Baris | Kolom |
| --- | --- | --- |
| `pasien` | 30 | `id`, `nama`, `umur`, `jenis_kelamin`, `kota`, `no_asuransi` (NULL berarti bayar mandiri) |
| `dokter` | 12 | `id`, `nama`, `spesialisasi`, `tahun_pengalaman` |
| `kunjungan` | 55 | `id`, `pasien_id`, `dokter_id`, `tanggal_kunjungan` (TEXT, YYYY-MM-DD), `tipe_kunjungan` (Rawat Jalan, Rawat Inap, atau IGD), `biaya` (0 berarti subsidi), `lama_inap_hari`, `triase_level` (1 sampai 5, hanya untuk IGD) |
| `diagnosa` | 45 | `id`, `kunjungan_id`, `kode_icd`, `nama_diagnosa`, `tingkat_keparahan` (Ringan, Sedang, atau Berat) |

Dataset-nya tidak disertakan di repositori ini. Skema di atas menunjukkan struktur tabel yang dipakai oleh query.


**Tiga skenario**

**1. Dashboard Operasional IGD** (brief dari Manajer Operasional)
- Beban kerja dokter
- Sebaran triase IGD per dokter
- Daftar prioritas follow-up pasien IGD

**2. Laporan Keuangan Bulanan** (brief dari Direktur Keuangan)
- Revenue dan porsi Rawat Inap per dokter
- Tren revenue bulanan per tipe kunjungan
- Tingkat biaya dan tagihan pasien mandiri

**3. Scoring dan Segmentasi Pasien** (brief dari Tim Layanan Pasien)
- Profil pasien dan program yang cocok
- Skor keparahan dan daftar tindak lanjut
- Ringkasan eksekutif per kelompok umur

#### Platform E-Learning

**Skema dataset**

| Tabel | Baris | Kolom |
| --- | --- | --- |
| `mahasiswa` | 10 | `id`, `nama`, `kota`, `email`, `tanggal_daftar` (TEXT) |
| `instruktur` | 5 | `id`, `nama`, `spesialisasi`, `tahun_bergabung` |
| `kategori_kursus` | 4 | `id`, `nama_kategori` (Data, Programming, Bisnis, Desain), `deskripsi` |
| `kursus` | 8 | `id`, `judul`, `instruktur_id`, `kategori_id`, `harga`, `level` (pemula, menengah, lanjutan), `is_aktif` |
| `pendaftaran` | 17 | `id`, `mahasiswa_id`, `kursus_id`, `tanggal_daftar`, `status` (aktif, selesai, atau batal), `nilai` (NULL jika belum selesai atau batal) |
| `review` | 13 | `id`, `mahasiswa_id`, `kursus_id`, `rating` (1 sampai 5), `komentar`, `tanggal` |

Dataset-nya tidak disertakan di repositori ini. Skema di atas menunjukkan struktur tabel yang dipakai oleh query.


**Tiga skenario**

**1. Laporan Semester** (brief dari Kepala Akademik)
- Ringkasan pendaftaran per kursus
- Pendaftaran per kategori
- Kursus sepi pendaftaran
- Mahasiswa tanpa aktivitas

**2. Evaluasi Instruktur** (brief dari Head of People)
- Scorecard instruktur
- Completion rate per instruktur
- Perbandingan jumlah mahasiswa per kursus
- Instruktur dengan rating di atas rata-rata

**3. Laporan Eksekutif** (brief dari CEO)
- Revenue per kategori dan level
- Top 3 mahasiswa paling aktif
- Kursus yang perlu perhatian
- Executive summary per kategori

#### Marketplace E-Commerce

**Kolom yang dipakai**

| Tabel | Kolom yang dipakai |
| --- | --- |
| `pelanggan` | `id`, `nama`, `kota`, `tanggal_daftar` (TEXT) |
| `penjual` | `id`, `nama`, `kota`, `referrer_id` (NULL berarti penjual root) |
| `produk` | `id`, `nama_produk`, `penjual_id`, `kategori_id`, `harga`, `stok`, `is_aktif` |
| `kategori` | `id`, `nama_kategori`, `parent_id` (NULL berarti kategori root) |
| `pesanan` | `id`, `pelanggan_id`, `tanggal_pesanan` (TEXT), `status`, `total` |
| `detail_pesanan` | `pesanan_id`, `produk_id`, `jumlah`, `harga_satuan` |
| `review` | `id`, `produk_id`, `rating` |

Dataset-nya tidak disertakan di repositori ini. Tabel di atas menunjukkan struktur yang dipakai oleh query.


**Tiga skenario**

**1. Analisis Pelanggan dan Penjual**
- Segmentasi pelanggan berdasarkan spending
- Ranking penjual berdasarkan revenue
- Pelanggan tidak aktif
- Referral chain penjual

**2. Analisis Produk dan Kategori**
- Produk terlaris per kategori
- Revenue per kategori root
- Produk stok tinggi tapi penjualan rendah
- Rating review dan penjualan

**3. Laporan Manajemen**
- Trend bulanan dengan running total
- Scorecard penjual
- Cohort pelanggan berdasarkan bulan registrasi
- Ringkasan eksekutif marketplace

#### Bisnis SaaS

**Skema dataset**

| Tabel | Baris | Kolom |
| --- | --- | --- |
| `pengguna` | 15 | `id`, `nama`, `kota`, `email`, `tanggal_daftar` (TEXT) |
| `langganan` | 21 | `id`, `pengguna_id`, `plan` (free, starter, pro, enterprise), `harga_bulanan`, `tanggal_mulai`, `tanggal_selesai` (NULL jika masih aktif), `status` (aktif, expired, cancelled) |
| `pembayaran` | 35 | `id`, `pengguna_id`, `langganan_id`, `jumlah`, `metode` (transfer, kartu_kredit, ewallet), `tanggal_bayar` (TEXT) |
| `aktivitas` | 60 | `id`, `pengguna_id`, `tipe_aktivitas` (login, buat_proyek, undang_anggota, selesai_tugas, export_laporan), `tanggal_aktivitas` (TEXT) |
| `tiket_support` | 20 | `id`, `pengguna_id`, `kategori` (bug, fitur, billing, umum), `prioritas` (rendah, sedang, tinggi), `status` (baru, diproses, selesai), `tanggal_dibuat` (TEXT), `tanggal_selesai` (NULL jika belum selesai) |

Dataset-nya tidak disertakan di repositori ini. Skema di atas menunjukkan struktur tabel yang dipakai oleh query.


**Tiga skenario**

**1. Analisis Revenue dan Churn**
- MoM growth dengan trend
- Ranking kontribusi revenue per pengguna
- Gap antar pembayaran sebagai indikator churn risk
- Revenue kumulatif dan target

**2. Analisis Aktivitas dan Retensi**
- Aktivitas bulanan per pengguna dengan ranking
- Trend aktivitas bulanan
- Lifecycle span pengguna
- Top 3 pengguna paling aktif per bulan

**3. Laporan Manajemen**
- Dashboard revenue executive
- Segmentasi plan dengan revenue share
- Tiket support: trend dan moving average
- Pengguna teratas per kota

</details>

## Skill

- **SQL:** PostgreSQL, JOIN, subquery, CTE, window function
- **Spreadsheet:** Excel dan Google Sheets (`COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `XLOOKUP`, `IF`/`IFS`, pivot table)
- **Dashboard:** Power BI (measure DAX), Looker Studio
- **Lainnya:** GitHub, Python (perkuliahan)

## Pendidikan

**BINUS University**, Jakarta
S1 Computer Science, Database Technology
*2024 - Sekarang*

## Sertifikat

- [SQL (Basic) Skill Certification](https://www.hackerrank.com/certificates/d84ef677cb83) - HackerRank *(Nov 2026)*
- SQL Track (5 kursus: SQL 101, Logika Kondisional, JOIN, Subquery & CTE, Window Function) - Ngulik Data *(Okt 2026)*
- Excel Track (4 kursus: Excel 101, Rumus IF, Lookup: VLOOKUP, XLOOKUP & INDEX MATCH, Rekap Data: SUMIFS & COUNTIFS) - Ngulik Data *(Okt-Nov 2026)*
- [Relational Database V8](https://www.freecodecamp.org/certification/owen602/relational-database-v8) - freeCodeCamp *(Sep 2026)*

## Kontak

- GitHub: [@owenelden](https://github.com/owenelden)
- LinkedIn: [@owenelden](https://www.linkedin.com/in/owen-elden)
- Email: owenelden06@gmail.com
