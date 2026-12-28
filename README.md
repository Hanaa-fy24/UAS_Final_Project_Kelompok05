# FINAL PROJECT – ARSITEKTUR PERANGKAT LUNAK — ADD 3.0

## Arsitektur Sistem Layanan KKN Tematik (Membangun Desa)

Repository ini berisi dokumentasi Final Project mata kuliah **Arsitektur Perangkat Lunak** yang disusun oleh **Kelompok 05 – Bagian II**, Program Studi Teknik Informatika, Fakultas Ilmu Komputer, Universitas Muslim Indonesia.

Proyek ini membahas perancangan arsitektur **Sistem Layanan KKN Tematik (Membangun Desa)** dengan menggunakan pendekatan **Attribute-Driven Design (ADD) 3.0**.

## Tujuan Proyek

Merancang sistem layanan KKN Tematik yang terintegrasi untuk mendukung pengelolaan proses pendaftaran peserta, penempatan desa, bimbingan dosen, pelaporan kegiatan, serta penilaian dan rekapitulasi hasil kegiatan KKN Tematik.

## Ruang Lingkup Dokumentasi

Dokumentasi proyek mencakup beberapa tahapan dan pembahasan sebagai berikut:

1. Pendahuluan dan identifikasi permasalahan.
2. Analisis driver arsitektur.
3. Identifikasi kebutuhan fungsional dan atribut kualitas.
4. Perancangan arsitektur melalui empat iterasi ADD.
5. Architecture Decision Records (ADR).
6. Diagram dan *architecture views* perangkat lunak.
7. Evaluasi arsitektur.
8. Kesimpulan dan penutup.

## Anggota Kelompok 05 – Bagian II

| No. | Nama Anggota |
|:---:|---|
| 1 | Ashfy Nur Raihana |
| 2 | Eka Putri Aulia |
| 3 | Siti Mutiah Nurhaliza |
| 4 | Nabila Sinta Salsabila |

## Daftar isi

- [BAB I. Pendahuluan](laporan/BAB1-pendahuluan.md)
- [BAB II. Driver arsitektur](laporan/BAB2-driver-arsitektur.md)
- [BAB III. Iterasi ADD](laporan/BAB3-iterasi-add.md)
- [BAB IV. Desain arsitektur dan views](laporan/BAB4-desain-dan-views.md)
- [BAB V. Evaluasi arsitektur](laporan/BAB5-evaluasi.md)
- [BAB VI. Penutup](laporan/BAB6-penutup.md)
- [Daftar pustaka](laporan/daftar-pustaka.md)
- [Lampiran A. ADR](lampiran/A-adr.md)
- [Lampiran B. Bukti studi kasus](lampiran/B-bukti-studi-kasus.md)
- [Lampiran C. Pembagian tugas](lampiran/C-pembagian-tugas.md)

## ADR

- [ADR-001: Arsitektur modular monolith berlapis](adr/ADR-001.md)
- [ADR-002: Role-Based Access Control](adr/ADR-002.md)
- [ADR-003: Basis data relasional dengan validasi dan transaksi](adr/ADR-003.md)
- [ADR-004: Strategi backup dan recovery](adr/ADR-004.md)
- [ADR-005: Antrean asinkron dengan Redis dan worker](adr/ADR-005.md)

## Struktur folder

```
final-project/
├── README.md
├── laporan/   BAB I–VI dan daftar pustaka
├── adr/       ADR-001 s.d. ADR-005
├── diagram/   gambar PNG dan skrip sumber
└── lampiran/  ADR lengkap, bukti, pembagian tugas
```

Data wawancara asli ada di folder [`bukti-data`](../bukti-data).

## Informasi Akademik

| Keterangan | Deskripsi |
|---|---|
| Mata Kuliah | Arsitektur Perangkat Lunak |
| Metode Perancangan | Attribute-Driven Design (ADD) 3.0 |
| Program Studi | Teknik Informatika |
| Fakultas | Ilmu Komputer |
| Universitas | Universitas Muslim Indonesia |
| Tahun | 2026 |

## Dokumentasi

Dokumen lengkap hasil perancangan arsitektur perangkat lunak tersedia dalam repository ini dan dapat diakses melalui file laporan Final Project yang telah diunggah.

---

**Kelompok 05 – Bagian II**  
Program Studi Teknik Informatika  
Fakultas Ilmu Komputer  
Universitas Muslim Indonesia
