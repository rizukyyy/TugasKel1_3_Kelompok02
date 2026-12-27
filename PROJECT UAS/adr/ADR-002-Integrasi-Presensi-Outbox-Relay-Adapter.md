\# ADR-002: Integrasi Presensi Melalui Outbox, Relay Worker, Retry, dan Idempotensi



\- \*\*ID:\*\* ADR-002

\- \*\*Judul:\*\* Integrasi presensi melalui outbox, relay worker, retry, dan idempotensi

\- \*\*Status:\*\* Diterima

\- \*\*Tanggal:\*\* November 2026 (UTS); dirinci pada Iterasi 2 (21 Desember 2026)



\## Konteks



Keputusan persetujuan dosen tidak boleh hilang ketika Sistem Presensi UMI mengalami gangguan sementara (\*\*QA-03\*\*, prioritas \*\*H/H — ASR utama\*\*, \*\*UC-03\*\*). Sistem juga harus mencegah pencatatan ganda atau pesan hilang (\*\*CRN-02\*\*), menyediakan penelusuran proses asinkron (\*\*CRN-03\*\*), mengisolasi perubahan kontrak API presensi (\*\*QA-04\*\*), serta memungkinkan pemantauan status dan notifikasi (\*\*UC-04\*\*).



Target \*\*QA-03\*\* (asumsi, belum diuji): \*\*100%\*\* persetujuan tersimpan dan terantre saat presensi terganggu, serta \*\*95%\*\* tercatat dalam \*\*≤ 5 menit\*\* setelah Sistem Presensi pulih. Seluruh solusi tetap dibatasi oleh \*\*CON-01\*\* (memakai Sistem Presensi UMI yang ada) dan \*\*CON-02\*\* (tim kecil).



\## Alternatif yang Dipertimbangkan



| Driver | Alternatif | Kelebihan | Kekurangan | Status |

| --- | --- | --- | --- | --- |

| \*\*UC-03, QA-03\*\* | A. Panggilan sinkron saat dosen menyetujui | Paling sederhana; hasil langsung diketahui. | Gagal saat Sistem Presensi terganggu. | Ditolak |

| \*\*UC-03, QA-03\*\* | \*\*B. Tabel outbox sebagai antrean + relay worker\*\* | Keputusan dan pesan satu transaksi; tanpa server tambahan. | Perlu \*worker\* dan pemantauan; ada jeda waktu pencatatan. | \*\*Dipilih\*\* |

| \*\*UC-03, QA-03\*\* | C. Outbox + \*message broker\* terpisah | Kapasitas dan fitur antrean lebih lengkap. | Menambah satu infrastruktur untuk dioperasikan tim kecil. | Ditunda |

| \*\*CRN-02\*\* | \*\*A. Kunci idempotensi + batasan unik\*\* | Mencegah pencatatan ganda saat kirim ulang. | Bergantung pada dukungan API atau cek status. | \*\*Dipilih\*\* |

| \*\*CRN-02\*\* | B. Hanya menandai "terkirim" secara lokal | Mudah dibuat. | Rentan ganda bila respons API presensi hilang. | Ditolak |

| \*\*CRN-03\*\* | \*\*A. Log terstruktur + ID korelasi + jejak audit\*\* | Proses asinkron dapat ditelusuri per pengajuan. | Ruang penyimpanan log bertambah. | \*\*Dipilih\*\* |

| \*\*CRN-03\*\* | B. Log teks bebas | Cepat dibuat. | Sulit dirangkai kembali per pengajuan. | Ditolak |

| \*\*QA-04\*\* | \*\*A. `PresensiPort` + Adapter (`PresensiUmiAdapter`)\*\* | Perubahan API terpusat di satu tempat. | Menambah satu lapisan abstraksi. | \*\*Dipilih\*\* |

| \*\*QA-04\*\* | B. Panggil API langsung dari modul bisnis | Kode lebih sedikit. | Perubahan API menyebar ke modul bisnis. | Ditolak |

| \*\*UC-04\*\* | \*\*A. Status dari basis data + notifikasi peristiwa\*\* | Sederhana; status selalu tersedia. | Tampilan perlu dimuat ulang oleh pengguna. | \*\*Dipilih\*\* |

| \*\*UC-04\*\* | B. \*Push\* waktu nyata (WebSocket) | Pembaruan tampilan instan. | Koneksi persisten menambah kerumitan operasional. | Ditolak |



\## Keputusan



1\. \*\*Pola Outbox \& Relay Worker:\*\* Menyimpan keputusan dosen dan pesan `PesanOutbox` (berisi `idPesan`, `idPengajuan` unik per jenis, `statusKirim`, `percobaan`, `jadwalBerikut`) dalam \*\*satu transaksi basis data\*\*.

2\. \*\*Pemisahan Status:\*\* Status keputusan (`Disetujui`/`Ditolak`) dipisahkan dari status pencatatan presensi (`MenungguKirim`, `Tercatat`, `PerluTindakan`), sehingga pengajuan yang disetujui belum tentu sudah tercatat di presensi.

3\. \*\*Mekanisme Retry:\*\* `Relay Worker` mengambil pesan jatuh tempo dan mengirimkannya secara asinkron dengan jeda percobaan ulang \*\*30 detik\*\*, \*\*60 detik\*\*, lalu tetap \*\*120 detik\*\* untuk gangguan sementara. Penolakan permanen (misalnya data tidak valid) dihentikan dan ditandai `PerluTindakan` agar ditangani oleh Operator Presensi.

4\. \*\*Idempotensi:\*\* Menggunakan \*\*nomor pengajuan\*\* (satu pengajuan berlaku untuk satu pertemuan) sebagai kunci idempotensi.

5\. \*\*Port \& Adapter:\*\* Seluruh komunikasi keluar ke Sistem Presensi UMI melewati antarmuka `PresensiPort` yang direalisasikan oleh `PresensiUmiAdapter`.

6\. \*\*Observabilitas \& Notifikasi:\*\* Menambahkan log terstruktur, ID korelasi, dan `JejakAudit` (`catat(idKorelasi, pelaku, aksi, hasil, waktu)`) tanpa menulis data sakit ke dalam log. Menerbitkan peristiwa `PengajuanDiputuskan` yang didengarkan oleh `ModulNotifikasi` (pola \*Observer\*).



\## Rasional



\- \*\*Tahan gangguan tanpa infrastruktur ekstra:\*\* Karena basis data sudah tersedia saat dosen menyetujui pengajuan, transaksi lokal dengan tabel outbox menjamin keandalan tanpa menambah \*message broker\* terpisah (\*\*CON-02\*\*).

\- \*\*Keterkaitan jeda retry dengan target 5 menit:\*\* Pembatasan jeda maksimum pada \*\*120 detik\*\* memastikan percobaan ulang pasca-pemulihan terjadi paling lambat 120 detik setelah sistem presensi pulih, menyisakan sekitar \*\*180 detik\*\* untuk menguras antrean dalam batas target 5 menit (angka asumsi yang perlu diuji).

\- \*\*Isolasi eksternal:\*\* `PresensiPort` memastikan perubahan kontrak API presensi tidak menyebar ke modul bisnis (\*\*QA-04\*\*).



\## Konsekuensi



\### Positif

\- Keputusan persetujuan dosen tidak bergantung pada ketersediaan langsung Sistem Presensi UMI.

\- Proses kirim ulang dapat ditelusuri melalui ID korelasi dan jejak audit.

\- Perubahan format API presensi terisolasi pada `PresensiUmiAdapter`.



\### Negatif / Risiko

\- Memerlukan pemantauan terhadap status `Relay Worker`, umur pesan di tabel outbox, dan daftar `PerluTindakan`.

\- Jaminan idempotensi sepenuhnya masih bergantung pada dukungan API Sistem Presensi UMI (kontrak API belum diverifikasi).

\- Jika antrean menumpuk dalam jumlah besar saat gangguan panjang, waktu pengurasan berisiko melewati target 5 menit.

\- Penyimpanan log bertambah sehingga perlu ditetapkan kebijakan masa simpan log (tanpa menyimpan data medis/sakit di dalam log).



\## Rujukan



\- L. Bass, P. Clements, and R. Kazman, \*Software Architecture in Practice\*, 4th ed. Addison-Wesley, 2021.

\- H. Cervantes and R. Kazman, \*Designing Software Architectures: A Practical Approach\*. Addison-Wesley, 2016.

\- E. Gamma et al., \*Design Patterns: Elements of Reusable Object-Oriented Software\*. Addison-Wesley, 1994.

\- M. Nygard, "Documenting architecture decisions," Cognitect, 2011.

\- Laporan Final Project: Subbab 3.2.2 (Gambar 3.2), Subbab 5.2, Gambar 4.4 (Class Diagram), Gambar 4.5 (Component Diagram), Gambar 4.8 (Sequence Diagram), Gambar 4.9 (Activity Diagram), Gambar 4.10 (State Machine), Gambar 4.13–4.14, Gambar 4.16, dan Lampiran A.

