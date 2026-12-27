\# ADR-001: Modular Monolith Berlapis



\- \*\*ID:\*\* ADR-001

\- \*\*Judul:\*\* Modular Monolith berlapis dalam satu unit penerapan

\- \*\*Status:\*\* Diterima

\- \*\*Tanggal:\*\* November 2026 (UTS); dirinci pada Iterasi 1 (21 Desember 2026)



\## Konteks



Layanan Izin dan Sakit Mahasiswa Terintegrasi Presensi merupakan proyek \*brownfield\* yang menata ulang proses penyampaian izin (sebelumnya lewat WhatsApp atau tatap muka) serta menghubungkannya dengan Sistem Presensi UMI yang sudah ada (\*\*CON-01\*\*). Sistem ini belum memiliki struktur awal dan batas modul yang jelas (\*\*CRN-01\*\*), dikembangkan oleh tim kecil (\*\*CON-02\*\*), dan melayani cakupan pengguna satu kampus (\*\*CON-03\*\*).



Konflik utama pada tahap ini adalah isolasi gangguan yang kuat biasanya menambah kompleksitas operasional yang berat bagi tim kecil.



\## Alternatif yang Dipertimbangkan



\### A. Gaya Arsitektur (CRN-01, CON-02)

| Alternatif | Kelebihan | Kekurangan | Status |

| --- | --- | --- | --- |

| \*\*A. Modular Monolith berlapis\*\* | Satu unit \*deployment\*; mudah diuji dan dioperasikan (skor berbobot UTS: \*\*4,15\*\*). | Skala dan isolasi kegagalan per modul terbatas. | \*\*Dipilih\*\* |

| \*\*B. Microservices\*\* | Skala dan isolasi independen per layanan (skor berbobot UTS: \*\*3,85\*\*). | Komunikasi jaringan antarlayanan dan operasi jauh lebih rumit. | Ditolak |



\### B. Integrasi ke Sistem Presensi UMI (CON-01)

| Alternatif | Kelebihan | Kekurangan | Status |

| --- | --- | --- | --- |

| \*\*A. Integrasi lewat Adapter ke API\*\* | Sistem Presensi UMI tidak diubah; detail eksternal terisolasi. | Bergantung pada ketersediaan dan kontrak API. | \*\*Dipilih\*\* \*(dirinci di ADR-002)\* |

| \*\*B. Menulis langsung ke basis data presensi\*\* | Tidak memerlukan API. | Keterikatan skema; mengubah data tanpa aturan bisnis presensi. | Ditolak |



\### C. Infrastruktur Penerapan Awal (CON-03)

| Alternatif | Kelebihan | Kekurangan | Status |

| --- | --- | --- | --- |

| \*\*A. Satu server aplikasi dan satu basis data\*\* | Biaya dan beban operasi rendah. | Menjadi titik kegagalan tunggal (\*single point of failure\*). | \*\*Dipilih\*\* |

| \*\*B. Klaster dengan penyeimbang beban\*\* | Ketersediaan lebih tinggi. | Biaya dan kerumitan operasional bertambah. | Ditunda |



\## Keputusan



1\. Membangun layanan sebagai \*\*Modular Monolith\*\* dalam satu unit penerapan (\*deployment\*).

2\. Menerapkan \*\*Layered Architecture\*\* di dalam \*monolith\* yang terdiri atas tiga lapisan:

&#x20;  - \*\*Lapisan Presentasi:\*\* antarmuka web sesuai peran pengguna.

&#x20;  - \*\*Lapisan Aplikasi / Layanan:\*\* enam modul logis, yaitu \*Pengajuan\*, \*Dokumen Bukti\*, \*Autentikasi \& Otorisasi\*, \*Persetujuan\*, \*Notifikasi\*, dan \*Rekap\*.

&#x20;  - \*\*Lapisan Data \& Integrasi:\*\* \*Repository\*, \*Outbox\*, \*Relay Worker\*, \*Jejak Audit\*, dan \*Adapter Presensi\* (`PresensiPort`).

3\. Menjaga batas antarmodul agar hanya berinteraksi melalui antarmuka atau peristiwa, sehingga kelak tetap dapat dipisahkan bila dibutuhkan.

4\. Menggunakan satu server aplikasi dan satu node basis data (usulan model IaaS cloud publik) untuk tahap awal.



\## Rasional



\- \*\*Kesesuaian kendala:\*\* Operasi yang sederhana dan biaya rendah sesuai dengan kapasitas tim kecil (\*\*CON-02\*\*) dan beban satu kampus (\*\*CON-03\*\*).

\- \*\*Perbandingan berbobot UTS:\*\* Modular Monolith memperoleh skor \*\*4,15\*\*, lebih tinggi dibandingkan Microservices (\*\*3,85\*\*). Perlu dicatat bahwa skor ini merupakan penilaian tim (bukan hasil pengukuran), dan selisihnya kecil sehingga sensitif terhadap bobot \*Reliability\*.

\- \*\*Asumsi:\*\* Beban satu kampus cukup dilayani satu server aplikasi dan satu basis data. Penanganan keandalan integrasi (\*\*QA-03\*\*) dipisahkan dan dibahas mendalam pada Iterasi 2 (\*\*ADR-002\*\*).



\## Konsekuensi



\### Positif

\- Pengujian, penerapan (\*deployment\*), dan pemeliharaan jauh lebih sederhana untuk tim kecil.

\- Pemisahan tanggung jawab antar lapisan dan modul jelas serta dapat dievolusi di masa depan.



\### Negatif / Risiko

\- Isolasi kegagalan dan penskalaan per modul terbatas dibanding Microservices.

\- Penggunaan satu server (VM aplikasi) menciptakan titik kegagalan tunggal; perlu mitigasi berupa cadangan data terjadwal dan uji pemulihan (\*restore\*).



\## Rujukan



\- Bass, P. Clements, and R. Kazman, \*Software Architecture in Practice\*, 4th ed. Addison-Wesley, 2021.

\- H. Cervantes and R. Kazman, \*Designing Software Architectures: A Practical Approach\*. Addison-Wesley, 2016.

\- M. Richards and N. Ford, \*Fundamentals of Software Architecture: An Engineering Approach\*. O'Reilly Media, 2020.

\- M. Nygard, "Documenting architecture decisions," Cognitect, 2011.

\- Laporan Final Project: Subbab 3.2.1 (Gambar 3.1), Gambar 4.6 (Package Diagram), Gambar 4.11 (Deployment Diagram), Gambar 4.12 (Gaya Modular Monolith), dan Lampiran A.

