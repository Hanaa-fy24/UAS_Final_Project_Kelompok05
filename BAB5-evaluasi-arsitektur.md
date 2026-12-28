# BAB V. Evaluasi arsitektur

### 5.1 Evaluasi arsitektur (ATAM/SAAM)

Tabel 42. Evaluasi arsitektur (ATAM/SAAM)

| Aspek | Isian |
|---|---|
| Metode dan alasan | ATAM disederhanakan, dilengkapi penilaian berbobot UTS (modular monolith 4,35; microservices 3,65; skor analitis). |
| Ruang lingkup | QA-01 s.d. QA-05 dari utility tree. |
| Peserta / tanggal | [nama peserta evaluasi] / [tanggal] |
| Artefak desain | Utility tree, blueprint, component, deployment, ADR-001..005 |

#### Analisis skenario

Tabel 43. Analisis skenario

| Skenario | Pendekatan | Sensitivitas / trade-off | Risiko / non-risiko |
|---|---|---|---|
| QA-01 | RBAC | Sensitif: matriks peran. Trade-off: keamanan vs kinerja | Risiko tinggi: salah konfigurasi |
| QA-02 | Transaksi ACID | Sensitif: aturan validasi. Trade-off: ketat vs mudah | Non-risiko: modul satu aplikasi bila batas jelas |
| QA-03 | Rollback, draf, backup | Sensitif: frekuensi backup. Trade-off: andal vs biaya | Risiko tinggi: backup tidak teruji |
| QA-04 | Redis, 2 instance | Sensitif: indeks dan worker. Trade-off: cepat vs status tertunda | Risiko: basis data bottleneck |
| QA-05 | Layered, Strategy | Sensitif: interface modul. Trade-off: fleksibel vs kompleks | Risiko: kopling antarmodul |

#### Bukti dan hasil per skenario

Tabel 44. Bukti dan hasil per skenario

| ID | Target | Metode & bukti | Hasil / status | Tindak lanjut |
|---|---|---|---|---|
| QA-01 | 100% ditolak; cek ≤ 2 detik; semua penolakan tercatat | Penalaran desain; rencana: uji otorisasi tiap peran (Postman/OWASP ZAP) | Belum diukur | Uji semua peran pada tiap endpoint |
| QA-02 | 100% data tervalidasi; simpan ≤ 3 detik; tanpa data ganda | Penalaran desain; rencana: uji konkurensi dan data tidak valid | Belum diukur | Uji perubahan bersamaan |
| QA-03 | Ketersediaan ≥ 99,5%/bulan; pulih ≤ 30 menit; data terkonfirmasi tidak hilang | Penalaran desain; rencana: simulasi putus koneksi dan restore backup | Belum diukur | Simulasi putus dan restore berkala |
| QA-04 | 95% permintaan < 3 detik | Penalaran desain; rencana: uji beban k6/JMeter | Belum diukur | Prototipe lalu uji beban |
| QA-05 | Modul tak terkait tidak berubah | Penalaran desain; rencana: skenario perubahan aturan pada prototipe | Belum diukur | Coba ubah satu aturan |

Keterbatasan: belum ada prototipe atau pengukuran. Target tugas sebelumnya juga berbeda antarbagian (misalnya pemulihan < 5 menit dan ≤ 30 menit; beban 100 dan 5.000 pengguna). Laporan ini memakai ≤ 30 menit dan 100 pengguna; angka perlu disepakati dengan pengelola.

## Keputusan dan pelacakan

### 5.2 Architecture Decision Record (ADR)

Tabel 45. Architecture Decision Record (ADR)

| Aspek | Isian |
|---|---|
| Judul dan nomor | ADR-001: Arsitektur modular monolith berlapis |
| Status dan tanggal | Accepted — 31 Oktober 2026 |
| Konteks | Lima proses KKN saling terkait (ASR-01). |
| Alternatif | Modular monolith; microservices |
| Keputusan | Modular monolith dengan lapisan Presentation, Application, Domain, Infrastructure. |
| Rasional | Integrasi dan transaksi sederhana. |
| Konsekuensi | Skala seluruh aplikasi; batas modul harus dijaga. |
| Rujukan | Iterasi 1; A5, U6 |

### 5.3 Pelacakan driver ke keputusan

Tabel 46. Pelacakan driver ke keputusan

| Driver | Iterasi | Keputusan / ADR | Diagram | Evaluasi / status |
|---|---|---|---|---|
| ASR-01 | 1 | ADR-001 | Blueprint, component | Dinilai pada desain |
| QA-01 | 2 | ADR-002 | Component, sketsa 2 | Belum diuji |
| QA-02 | 3 | ADR-003 | Class, sequence, state | Belum diuji |
| QA-03 | 4 | ADR-004 | Sketsa 4, deployment | Belum diuji |
| QA-04 | 4 | ADR-005 | Deployment | Belum diuji |
| QA-05 | 1, 3 | ADR-001 | Package, Strategy | Dinilai pada desain |
