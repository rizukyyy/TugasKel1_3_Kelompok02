\# ADR-003: RBAC, Pemeriksaan Kepemilikan, Berkas Privat, dan Cache Terbatas



\- \*\*ID:\*\* ADR-003

\- \*\*Judul:\*\* RBAC, pemeriksaan kepemilikan, penyimpanan berkas privat, dan cache data referensi

\- \*\*Status:\*\* Diterima

\- \*\*Tanggal:\*\* November 2026; dirinci pada Iterasi 3



\## Konteks



Dokumen bukti sakit mahasiswa bersifat sensitif sehingga tidak boleh diakses pengguna yang tidak berwenang (\*\*QA-02\*\*: \*\*100%\*\* akses tanpa izin ditolak). Di sisi lain, alur pengajuan harus tetap responsif pada beban puncak (\*\*QA-01\*\*: \*\*95%\*\* respons \*\*≤ 3 detik\*\* dengan asumsi 100 pengguna serentak dan ukuran berkas maksimal 5 MB sejak berkas selesai diterima server).



Berdasarkan temuan wawancara dosen (11 November 2026), aturan kelengkapan bukti mengikuti kontrak kuliah yang dapat berbeda antara kelas teori dan kelas laboratorium, serta surat sakit minimal ditandatangani dokter atau mantri (\*\*UC-01\*\*, \*\*UC-02\*\*). Konflik utama adalah pemeriksaan akses menambah waktu respons dan penggunaan cache berisiko menyajikan data kedaluwarsa.



\## Alternatif yang Dipertimbangkan



| Driver | Alternatif | Kelebihan | Kekurangan | Status |

| --- | --- | --- | --- | --- |

| \*\*QA-02\*\* | \*\*A. RBAC + pemeriksaan kepemilikan\*\* | Mahasiswa dan dosen hanya dapat melihat data yang terkait dengan dirinya/kelasnya. | Aturan akses dan skenario pengujian lebih banyak. | \*\*Dipilih\*\* |

| \*\*QA-02\*\* | B. RBAC berbasis peran saja | Sederhana untuk diterapkan. | Sesama mahasiswa dapat membuka bukti milik mahasiswa lain. | Ditolak |

| \*\*UC-01, QA-02\*\* | \*\*A. Berkas di penyimpanan privat, metadata di basis data\*\* | Basis data tetap ringan; akses berkas dikontrol aplikasi. | Pencadangan data berada di dua lokasi berbeda. | \*\*Dipilih\*\* |

| \*\*UC-01, QA-02\*\* | B. Berkas sebagai BLOB di basis data | Cadangan dan transaksi menyatu. | Ukuran basis data cepat membengkak. | Ditolak |

| \*\*QA-01\*\* | \*\*A. Indeks basis data + cache data referensi\*\* | Kueri dan pembacaan berulang lebih cepat. | Cache perlu disegarkan ketika data referensi berubah. | \*\*Dipilih\*\* |

| \*\*QA-01\*\* | B. Indeks basis data saja | Data selalu terkini. | Data referensi dibaca berulang dari basis data. | Alternatif cadangan |

| \*\*UC-02\*\* | \*\*A. Aturan bukti dapat diatur per mata kuliah (`AturanBukti`)\*\* | Mengikuti kontrak kuliah (teori vs laboratorium). | Memerlukan pengaturan oleh dosen. | \*\*Dipilih\*\* |

| \*\*UC-02\*\* | B. Satu aturan tetap untuk semua kelas | Mudah dibuat. | Tidak sesuai perbedaan ketentuan antarkelas. | Ditolak |



\## Keputusan



1\. \*\*Kontrol Akses Berlapis:\*\* Setiap permintaan melalui `Autentikasi \& Otorisasi` (`periksaAkses(pengguna, aksi, objek)`) yang memeriksa peran sekaligus kepemilikan data di lapisan aplikasi. \*\*Hak akses dan status pengajuan tidak di-cache\*\* (selalu dibaca dari basis data).

2\. \*\*Penyimpanan Berkas Privat:\*\* Berkas bukti (maksimal \*\*5 MB\*\*, tipe berkas diperiksa, dialirkan/\*stream\* ke penyimpanan tanpa ditahan penuh di memori) disimpan menggunakan nama acak di penyimpanan berkas privat \*\*tanpa URL publik\*\*. Unduhan hanya dapat dilakukan melalui aplikasi setelah lolos pemeriksaan hak akses; metadata disimpan di basis data.

3\. \*\*Indeks \& Cache Terbatas:\*\* Menambahkan indeks basis data pada kolom `(NIM, status, tanggal)`. Cache hanya digunakan untuk \*\*data referensi\*\* yang jarang berubah (mata kuliah, jadwal).

4\. \*\*Aturan Bukti \& Integritas Keputusan:\*\* Menggunakan pola \*Strategy\* melalui antarmuka `AturanBukti` (contoh implementasi `AturanKelasTeori` dan `AturanKelasLab`). Sistem hanya memastikan kelengkapan keberadaan berkas, sedangkan keabsahan surat sakit dinilai dosen. Penolakan wajib disertai alasan, dan atribut `versi` pada `PengajuanIzin` mencegah dua keputusan menimpa satu sama lain.



\## Rasional



\- \*\*Keseimbangan keamanan dan kinerja:\*\* Memisahkan penyimpanan biner dari basis data serta men-\*stream\* berkas menjaga beban memori dan basis data tetap ringan (\*\*QA-01\*\*), sementara larangan URL publik dan pemeriksaan kepemilikan langsung ke basis data melindungi privasi bukti (\*\*QA-02\*\*).

\- \*\*Kesesuaian proses nyata:\*\* Pola \*Strategy\* pada `AturanBukti` mengakomodasi perbedaan syarat kontrak kuliah antara kelas teori dan laboratorium sebagaimana disampaikan responden dosen.



\## Konsekuensi



\### Positif

\- Risiko kebocoran dokumen kesehatan antar pengguna maupun lewat tautan langsung ditekan secara ketat.

\- Basis data tetap ramping dan kueri pencarian/pembacaan data referensi lebih cepat.

\- Aturan bukti fleksibel terhadap perubahan kontrak kuliah tanpa mengubah logika inti `ModulPengajuan`.



\### Negatif / Risiko

\- Aturan dan matriks pengujian otorisasi lebih banyak; ada risiko kelalaian bila terdapat operasi yang lupa memanggil `periksaAkses()`.

\- Pemeriksaan hak akses tanpa cache menambah sedikit waktu respons (\*trade-off\* keamanan vs kecepatan).

\- Strategi pencadangan (\*backup\*) dan uji pemulihan harus mencakup dua lokasi: basis data dan penyimpanan berkas privat.

\- Sumber data akun serta relasi dosen–kelas diasumsikan tersedia dan perlu dipastikan; lokasi penyimpanan data kesehatan juga perlu disetujui oleh pihak kampus.



\## Rujukan



\- International Organization for Standardization, "ISO/IEC 25010:2023," Geneva, 2023.

\- L. Bass, P. Clements, and R. Kazman, \*Software Architecture in Practice\*, 4th ed. Addison-Wesley, 2021.

\- OWASP Foundation, "Application Security Verification Standard (ASVS) version 4.0.3," 2021.

\- H. Cervantes and R. Kazman, \*Designing Software Architectures: A Practical Approach\*. Addison-Wesley, 2016.

\- E. Gamma et al., \*Design Patterns: Elements of Reusable Object-Oriented Software\*. Addison-Wesley, 1994.

\- M. Nygard, "Documenting architecture decisions," Cognitect, 2011.

\- Laporan Final Project: Subbab 3.2.3 (Gambar 3.3), Gambar 4.2 (Blueprint), Gambar 4.7 (Sequence Pengajuan), Gambar 4.11 (Deployment), Gambar 4.15 (Pola Strategy), Lampiran A, dan Lampiran B.

