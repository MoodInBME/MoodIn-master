# Uji pendahuluan

Status per 1 Desember 2026, tahap Proposal Tugas Akhir (Pra-TA). Halaman ini merangkum uji pendahuluan pada dataset publik untuk naskah dan slide. Rincian metode, arsitektur, dan ambang tidak ditulis di sini sampai Calon Dosen Pembimbing 1 menyetujui keterbukaan penuh. Kode uji ada di `Software-Architecture/scripts/validasi/`.

Semua data dataset diproses di laptop penulis dan tidak diunggah ke layanan cloud. Hasil yang disimpan hanya angka agregat; tidak ada citra, video, atau sinyal mentah di repositori.

## Ringkasan

| Uji | Pertanyaan                                                                                                             | Dataset                              | Sampel                                                                         | Angka akhir                                                                                                                                                          | ID run (commit kode)                                             | Tanggal               | Berkas hasil (lokal)                 |
| --- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------- | ------------------------------------ |
| V1  | Seberapa tepat detektor wajah dan prediktor 68 titik pada citra wajah di luar laboratorium?                            | 300-W, bagian uji indoor dan outdoor | 600 citra; irisan 518 citra yang wajahnya ditemukan benar oleh ketiga kandidat | NME rerata pada irisan: HOG dlib 0,055; YuNet 0,099; YuNet terkalibrasi 0,081. Gagal total atas 600 citra: 24,0%; 38,5%; 27,2%                                       | `v1c` (`6a466eb`), `v1_s12/gabungan` dan `v1_irisan` (`a86ba9f`) | 25 Nov dan 1 Des 2026 | `v1_irisan/v1_irisan.json`           |
| V2  | Apakah model pada titik wajah dapat memperkirakan valensi dan _arousal_ pada aktor yang tidak dilihat saat latih? | AFEW-VA                              | 820 jendela dari 240 aktor; validasi silang 5 lipatan berbasis aktor           | CCC valensi 0,32 (sd 0,14); CCC _arousal_ 0,46 (sd 0,16); akurasi lima kategori _mood_ 0,49 terhadap pembanding kelas mayoritas 0,48; F1 makro 0,35 terhadap 0,16    | `v2_b3/T90` (`6a466eb`)                                          | 25 Nov 2026           | `v2_b3/T90/v2_T90_b3_ringkasan.json` |
| V3b | Seberapa dekat HR dari video wajah dengan HR dari PPG kontak?                                                          | UBFC-rPPG DATASET_2                  | 42 subjek, 81 jendela 30 detik                                                 | MAE 1,45 bpm, RMSE 3,33 bpm (gabungan jendela); median MAE per subjek 0,64 bpm. Tiga subjek dengan MAE di atas 5 bpm                                                 | `v3b_s12/b1` sampai `b7` (`a86ba9f`)                             | 1 Des 2026            | `v3b_s12/v3b_gabungan.json`          |
| V4  | Berapa banyak jendela sinyal pulsa yang layak dipakai untuk fitur HRV per tugas?                                       | UBFC-Phys, BVP kontak                | 20 subjek; jendela 60 detik dan 90 detik sesudah 90 detik awal istirahat       | 60 detik: 79 dari 240 jendela layak (istirahat 28 dari 40; tugas bicara dan aritmetika 51 dari 200). 90 detik: 43 dari 140 (istirahat 14 dari 20; tugas 29 dari 120) | `v4_s12` (`a86ba9f`)                                             | 1 Des 2026            | `v4_s12/v4_fitur_ringkasan.json`     |

Berkas hasil berada di folder keluaran lokal penulis (`D:\moodin_runs`), bukan di repositori.

## Catatan pembacaan

- **V1.** Membandingkan rerata NME antarkandidat hanya adil pada citra yang sama. Karena itu angka utama dihitung pada irisan citra yang wajahnya ditemukan benar oleh semua kandidat, dan tingkat gagal dilaporkan terpisah atas semua citra. Hasil HOG dari run 25 November dan hasil YuNet dari run 1 Desember memakai daftar citra uji yang sama. Kecepatan di Jetson belum diukur.
- **V2.** Akurasi lima kategori hampir sama dengan menebak kelas terbanyak. F1 makro dan akurasi seimbang lebih informatif karena sebaran kategori di AFEW-VA timpang; satu kategori tidak muncul sama sekali.
- **V3b.** Video berdurasi 46 sampai 68 detik, sehingga tiap subjek hanya memberi satu atau dua jendela 30 detik. Cap waktu acuan di sembilan subjek memuat sampel ganda dan sudah ditangani sebelum dibandingkan.
- **V4.** Jendela yang ditolak berasal dari penyaringan artefak antardenyut. Penolakan lebih banyak pada tugas bicara dan aritmetika daripada istirahat, sehingga jendela yang tersisa cenderung berasal dari bagian tugas yang lebih tenang. Panjang jendela dan daftar fitur masih menunggu keputusan bimbingan.

## Yang belum diuji

- Ekspor model ke perangkat dan kecepatan di Jetson.
- Jalur rPPG dari video pada UBFC-Phys untuk semua subjek (V3 baru satu subjek).
- Klasifikasi stres dan pengujian dengan data partisipan. Data partisipan hanya diambil setelah persetujuan Komite Etik Penelitian (KEP) ITS (lihat [etika-dan-data.md](etika-dan-data.md)).
