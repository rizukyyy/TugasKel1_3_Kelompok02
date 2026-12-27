\# Evaluasi Arsitektur (ATAM) dan Rencana Pengujian Skenario QA



\*\*Proyek:\*\* Layanan Izin dan Sakit Mahasiswa Terintegrasi Presensi  

\*\*Kelompok / Kelas:\*\* Kelompok 2 / Kelas C4  

\*\*Program Studi:\*\* Teknik Informatika, Fakultas Ilmu Komputer, Universitas Muslim Indonesia  

\*\*Dosen Pengampu:\*\* Mardiyyah Hasnawi, S.Kom., M.T.



\---



\## 1. Informasi Pelaksanaan Evaluasi



| Aspek | Keterangan |

| --- | --- |

| \*\*Metode dan alasan\*\* | ATAM yang disederhanakan: skenario prioritas diuji terhadap keputusan desain untuk menemukan sensitivitas, \*trade-off\*, dan risiko; sesuai untuk rancangan yang belum diimplementasikan. Acuan: Kazman et al. (CMU/SEI-2000-TR-004, 2000). |

| \*\*Ruang lingkup\*\* | Skenario QA-01 s.d. QA-04 dan keputusan ADR-001 s.d. ADR-003. |

| \*\*Tanggal evaluasi\*\* | 27 Desember 2026 |

| \*\*Artefak desain yang dinilai\*\* | Utility tree (Gambar 2.1), catatan iterasi ADD 1–3 (BAB III), dan \*views\* arsitektur pada BAB IV (Gambar 4.1–4.16). |

| \*\*Status implementasi\*\* | Rancangan arsitektur (belum ada prototipe atau pengukuran aktual). |



\### Peserta dan Peran



| Kode | Nama Lengkap | Stambuk / NIM | Peran dalam Evaluasi |

| --- | --- | --- | --- |

| A1 | Airil Nasbi | 13020240075 | Koordinator evaluasi ATAM, ADR, matriks pelacakan, dan rencana uji QA (T26–T28) |

| A2 | Zulfajrin | 13020240084 | Perancang iterasi ADD 1–3 (T07–T09) |

| A3 | Muh Aslam | 13020240088 | Perancang diagram UML, 4+1 \*views\*, pola desain, dan pemetaan cloud (T10–T25) |

| A4 | Ariel Satyawan Syarah | 13020240017 | Perumus konteks, stakeholder, bukti wawancara, dan driver/QA (T01–T06) |

| A5 | Andi Muhammad Dzaki Idrus | 13020240306 | Pengelola repository, kontribusi, kesimpulan, referensi, dan finalisasi (T29–T30) |



\---



\## 2. Ringkasan Keputusan Arsitektur yang Dievaluasi



\- \*\*ADR-001 (Modular Monolith berlapis):\*\* Satu unit penerapan dengan batas modul logis; dipilih atas alternatif Microservices karena tim kecil (CON-02) dan cakupan satu kampus (CON-03).

\- \*\*ADR-002 (Outbox, Relay Worker, Retry, Idempotensi):\*\* Keputusan dosen dan `PesanOutbox` disimpan dalam satu transaksi; `Relay Worker` mengirim ke Sistem Presensi UMI lewat `PresensiPort` dan `PresensiUmiAdapter` dengan jeda retry 30, 60, lalu tetap 120 detik serta kunci idempotensi berupa nomor pengajuan.

\- \*\*ADR-003 (RBAC, Kepemilikan, Berkas Privat, Cache Terbatas):\*\* Pemeriksaan peran dan kepemilikan di lapisan aplikasi, berkas bukti disimpan privat tanpa URL publik, dan cache hanya digunakan untuk data referensi (mata kuliah, jadwal).



\---



\## 3. Analisis Skenario ATAM



| Skenario (Prioritas) | Pendekatan Arsitektur | Sensitivitas / \*Trade-off\* | Risiko / Non-risiko |

| --- | --- | --- | --- |

| \*\*QA-03\*\* — Reliability (H, H — \*ASR utama\*) | Outbox satu transaksi, `Relay Worker`, retry (30/60/120 detik), kunci idempotensi | \*\*Sensitivitas:\*\* jeda retry dan laju pengiriman antrean. \*\*\*Trade-off\*:\*\* keandalan vs komponen tambahan yang harus dipelihara. | \*\*Risiko:\*\* API presensi belum terverifikasi; antrean besar dapat melewati 5 menit. \*\*Non-risiko:\*\* keputusan dosen tidak bergantung pada ketersediaan presensi. |

| \*\*QA-01\*\* — Performance (H, M) | Indeks basis data (NIM, status, tanggal), cache data referensi, pengaliran berkas (\*stream\*) | \*\*Sensitivitas:\*\* jumlah pengguna serentak dan ukuran berkas bukti (maks. 5 MB). \*\*\*Trade-off\*:\*\* pemeriksaan akses menambah waktu respons. | \*\*Risiko:\*\* satu VM aplikasi dapat jenuh saat beban puncak. |

| \*\*QA-02\*\* — Security (H, L) | RBAC, pemeriksaan kepemilikan (`periksaAkses()`), berkas privat tanpa URL publik | \*\*\*Trade-off\*:\*\* keamanan vs kecepatan; hak akses dan status tidak di-cache. | \*\*Risiko:\*\* ada operasi yang lupa memanggil `periksaAkses()`. \*\*Non-risiko:\*\* tidak ada URL publik ke berkas bukti. |

| \*\*QA-04\*\* — Maintainability (M, M) | `PresensiPort` dan `PresensiUmiAdapter` (pola Adapter) | \*\*Sensitivitas:\*\* kestabilan data yang diminta oleh `PresensiPort`. | \*\*Risiko:\*\* perubahan makna data API tetap dapat menyentuh modul bisnis. |



\---



\## 4. Bukti dan Status Evaluasi per Skenario



| ID | Target (Asumsi) | Metode \& Bukti Saat Ini | Hasil / Status | Tindak Lanjut |

| --- | --- | --- | --- | --- |

| \*\*QA-01\*\* | 95% respons ≤ 3 detik pada 100 pengguna serentak (berkas maks. 5 MB) | Tinjauan rancangan; rencana uji beban | Belum diuji | Uji beban pada prototipe. |

| \*\*QA-02\*\* | 100% akses tanpa izin ditolak | Tinjauan jalur akses; rencana uji per peran dan kepemilikan | Belum diuji | Buat dan jalankan matriks uji otorisasi. |

| \*\*QA-03\*\* | 100% persetujuan tersimpan dan terantre; 95% tercatat ≤ 5 menit setelah presensi pulih | Penelusuran sequence (Gambar 4.8); rencana simulasi dengan \*mock\* API | Belum diuji | Uji gangguan sementara, penolakan permanen, dan antrean menumpuk. |

| \*\*QA-04\*\* | 0 modul bisnis lain berubah saat kontrak API presensi berubah | Inspeksi component diagram (Gambar 4.5) | Didukung rancangan; belum diuji | Inspeksi dependensi pada kode setelah prototipe tersedia. |



\---



\## 5. Rencana Pengujian Skenario QA (Belum Dijalankan)



> \*\*Catatan:\*\* Seluruh langkah berikut adalah \*\*rencana uji\*\* yang akan dijalankan setelah prototipe tersedia. Belum ada hasil pengukuran aktual.



\### QA-01 — Uji Beban Pengajuan Izin/Sakit (Performance)

\- \*\*Kondisi:\*\* Operasi normal pada beban puncak dengan simulasi 100 pengguna serentak dan ukuran berkas bukti hingga 5 MB.

\- \*\*Pengukuran:\*\* Catat latensi sejak berkas selesai diterima server hingga nomor pengajuan dan status `Menunggu` ditampilkan.

\- \*\*Kasus uji utama:\*\*

&#x20; 1. Pengiriman pengajuan dengan berkas bukti ukuran normal dan mendekati batas 5 MB.

&#x20; 2. Pengiriman berulang saat data referensi (mata kuliah dan jadwal) sudah berada di cache vs saat cache belum terisi.

\- \*\*Kriteria lulus:\*\* 95% (p95) respons ≤ 3 detik.



\### QA-02 — Uji Otorisasi Dokumen Bukti (Security)

\- \*\*Acuan pengujian:\*\* OWASP ASVS versi 4.0.3 (peran dan kepemilikan dokumen).

\- \*\*Kasus uji utama (matriks peran \& kepemilikan):\*\*

&#x20; 1. Mahasiswa A mencoba mengakses/mengunduh berkas bukti milik Mahasiswa B → harus ditolak.

&#x20; 2. Dosen non-pengampu mencoba membuka pengajuan atau berkas kelas yang bukan tanggung jawabnya → harus ditolak.

&#x20; 3. Percobaan akses langsung ke penyimpanan berkas tanpa melalui aplikasi (URL publik) → harus tidak tersedia / ditolak.

&#x20; 4. Mahasiswa pengaju dan dosen pengampu yang sah mengakses berkas terkait → harus diizinkan.

\- \*\*Kriteria lulus:\*\* 100% akses tanpa izin ditolak.



\### QA-03 — Simulasi Gangguan Integrasi Presensi (Reliability)

\- \*\*Kondisi:\*\* Menggunakan tiruan (\*mock\*) API Sistem Presence UMI untuk menyimulasikan gangguan tanpa mengubah sistem asli.

\- \*\*Kasus uji utama:\*\*

&#x20; 1. Dosen menyetujui pengajuan saat \*mock\* API dimatikan/timeout → verifikasi keputusan dan `PesanOutbox` tetap tersimpan dalam satu transaksi (status `MenungguKirim`).

&#x20; 2. \*Mock\* API menyala kembali setelah gangguan → verifikasi `Relay Worker` melakukan retry dengan jeda 30, 60, lalu 120 detik hingga status menjadi `Tercatat`.

&#x20; 3. Simulasi respons hilang/kirim ulang dengan nomor pengajuan yang sama → verifikasi kunci idempotensi mencegah pencatatan ganda.

&#x20; 4. Simulasi penolakan permanen (misalnya data tidak valid) → verifikasi pesan berhenti diulang dan ditandai `PerluTindakan` untuk Operator Presensi.

&#x20; 5. Simulasi antrean menumpuk saat \*mock\* API pulih → ukur waktu pengurasan antrean.

\- \*\*Kriteria lulus:\*\* 100% persetujuan tersimpan dan terantre; 95% tercatat ≤ 5 menit setelah \*mock\* API pulih.



\### QA-04 — Inspeksi Perubahan Kontrak API Presensi (Maintainability)

\- \*\*Kondisi:\*\* Setelah kode prototipe tersedia, simulasikan perubahan format field/endpoint pada \*mock\* API presensi.

\- \*\*Pemeriksaan:\*\* Inspeksi dependensi paket/modul dan daftar berkas yang ikut berubah di \*version control\*.

\- \*\*Kriteria lulus:\*\* Perubahan hanya terjadi pada `PresensiUmiAdapter` (0 modul bisnis lain berubah).



\---



\## 6. Keterbatasan dan Mitigasi Risiko



\### Keterbatasan Evaluasi

1\. Evaluasi baru dilakukan berdasarkan dokumen rancangan, belum menggunakan prototipe atau hasil pengukuran aktual.

2\. Kontrak API Sistem Presensi UMI (format data, dukungan idempotensi, dan tingkat ketersediaan) belum diverifikasi dengan pengelola presensi.

3\. Temuan wawancara (11 November 2026) masih bersifat indikatif karena hanya melibatkan satu responden per peran dan belum menggali alur pencatatan presensi secara langsung.



\### Mitigasi Risiko

1\. Verifikasi kontrak API Sistem Presensi UMI (termasuk dukungan idempotensi) bersama pengelola presensi.

2\. Sediakan alur penanganan manual oleh Operator Presensi untuk pengajuan berstatus `PerluTindakan` saat API tidak tersedia atau menolak secara permanen.

3\. Pantau umur pesan di tabel `Outbox`, status kerja `Relay Worker`, dan tingkat kejenuhan VM aplikasi pada beban puncak.

4\. Uji pemulihan (\*restore\*) cadangan basis data dan penyimpanan berkas privat secara berkala.

5\. Tambah responden wawancara, khususnya Operator Presensi, untuk memvalidasi alur pencatatan presensi dan variasi aturan bukti antar kelas.

