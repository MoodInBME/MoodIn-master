# Catatan Keputusan Arsitektur (ADR)

Status: **Diterima** = berlaku · **Diubah** = berlaku dengan perubahan · **Ditinjau** = menunggu keputusan bimbingan · **Diusulkan** = draf usulan, belum diputuskan.

ADR-01 s.d. ADR-07 dibuat pada era GEMASTIK dan sebelumnya ada di README repo ini. ADR-08 dan seterusnya dibuat pada tahap Proposal Tugas Akhir (Pra-TA). Keputusan metode yang belum boleh dipublikasikan tidak dicatat di sini.

## Ringkasan

| ID     | Keputusan                                                                      | Status Pra-TA      |
| ------ | ------------------------------------------------------------------------------ | ------------------ |
| ADR-01 | Perangkat edge: NVIDIA Jetson Orin Nano Super 8 GB, JetPack 7.2                | Diterima           |
| ADR-02 | 68 _landmark_ wajah, bukan 468 titik MediaPipe penuh                           | Diubah             |
| ADR-03 | Kepala regresi valensi-_arousal_, bukan klasifikasi langsung                   | Ditinjau           |
| ADR-04 | _Late fusion_ dua jalur menjadi satu keluaran _mood_                           | Ditinjau           |
| ADR-05 | Autentikasi di aplikasi pendamping, personalisasi di cermin                    | Ditinjau           |
| ADR-06 | Komunikasi antarmodul lewat MQTT                                               | Diubah oleh ADR-10 |
| ADR-07 | Validasi _subject-independent_ wajib                                           | Diterima           |
| ADR-08 | Arsip GEMASTIK lewat tag; Pra-TA lanjut di repo yang sama                      | Diterima           |
| ADR-09 | Semua repo publik; branch default dan tag arsip dilindungi ruleset             | Diterima           |
| ADR-10 | MQTT di jaringan lokal tanpa TLS, dengan autentikasi broker dan enkripsi pesan | Diterima           |
| ADR-11 | Antarmuka baru dengan Flutter di repo baru Interface-App                       | Diterima           |
| ADR-12 | MoodIn-master hanya dokumen; integrasi Jetson di Hardware-Connections          | Diterima           |
| ADR-13 | Hanya mahasiswa pengusul yang membuat commit; riwayat GEMASTIK tetap utuh      | Diterima           |
| ADR-14 | Data partisipan tidak disimpan di repo; dikelola sesuai protokol KEP ITS       | Diterima           |
| ADR-15 | Kamera UVC (Logitech C920) sebagai kamera utama                                | Diusulkan          |
| ADR-16 | Interaksi gestur tangan                                                        | Diusulkan          |
| ADR-17 | Proses terpisah untuk inferensi, gestur, suara, cuaca, dan UI lewat MQTT 2.1.0 | Diusulkan          |
| ADR-18 | Tingkat stres dan peluangnya di `inference/result` (kontrak 2.2.0)              | Diusulkan          |

## Rincian

### ADR-01 — Jetson Orin Nano Super sebagai perangkat edge

- **Konteks (GEMASTIK):** dua model saraf harus berjalan bersamaan secara waktu nyata, dan Raspberry Pi 5 tidak memadai untuk itu.
- **Keputusan:** NVIDIA Jetson Orin Nano Super 8 GB dengan Ubuntu 24.04 dan JetPack 7.2.
- **Tahap Pra-TA:** tetap. Pelatihan model dilakukan di luar Jetson. Sejak November 2026 jalur utamanya GPU laptop lokal; Kaggle atau Colab hanya cadangan dan tidak dipakai untuk dataset berlisensi terbatas atau data partisipan ([etika-dan-data.md](etika-dan-data.md)).

### ADR-02 — 68 _landmark_ wajah

- **Keputusan awal:** 68 titik skema iBUG supaya graf wajah ringan. Titik diambil dari 468 titik MediaPipe lalu dipetakan.
- **Tahap Pra-TA:** jumlah 68 titik tetap. Pustaka ekstraksinya dipilih ulang lewat uji perbandingan; pemetaan dari 468 titik MediaPipe tidak lagi menjadi acuan.

### ADR-03 — Kepala regresi valensi-_arousal_

- **Keputusan awal:** model wajah memprediksi valensi dan _arousal_, lalu kategori _mood_ ditentukan di ruang circumplex.
- **Tahap Pra-TA:** menunggu keputusan bimbingan tentang luaran jalur wajah.

### ADR-04 — _Late fusion_

- **Keputusan awal:** jalur wajah dan jalur fisiologis digabung di akhir menjadi satu keluaran berupa 5 kategori _mood_. Bila satu jalur gagal, sistem tetap memberi keluaran dari jalur lain.
- **Tahap Pra-TA:** sistem menghasilkan dua keluaran, yaitu tingkat stres dan kategori _mood_. Peran fusi menunggu keputusan bimbingan.

### ADR-05 — Autentikasi di aplikasi, personalisasi di cermin

- **Keputusan awal:** cermin tetap bisa dipakai dalam mode tamu tanpa akun; akun dan riwayat dikelola di aplikasi pendamping.
- **Tahap Pra-TA:** ditinjau ulang saat merancang aplikasi Flutter (M3).

### ADR-06 — MQTT

- **Keputusan awal:** MQTT dipilih karena antarmuka butuh pola _publish/subscribe_ dan fitur _Last Will and Testament_. Broker produksi memakai TLS di port 8883.
- **Tahap Pra-TA:** MQTT tetap dipakai; bagian TLS diganti oleh ADR-10.

### ADR-07 — Validasi _subject-independent_

- **Keputusan:** data dari subjek yang sama tidak boleh muncul di data training dan data test sekaligus, agar model tidak sekadar mengenali orangnya.
- **Tahap Pra-TA:** tetap.

### ADR-08 — Arsip GEMASTIK lewat tag

- **Tanggal:** 27 Oktober 2026.
- **Keputusan:** tag `gemastik-xix-2026` dibuat di setiap repo era GEMASTIK, lalu pekerjaan tahap Pra-TA dilanjutkan di repo yang sama. Nama repo tetap "MoodIn".
- **Alasan:** riwayat dan atribusi tetap utuh tanpa menggandakan repo.

### ADR-09 — Repo publik dengan ruleset

- **Tanggal:** 27 Oktober 2026.
- **Keputusan:** semua repo publik. Ruleset membuat branch default tidak bisa dihapus atau di-_force push_, dan tag `gemastik-*` tidak bisa dihapus atau dipindah. Tidak ada pengecualian (_bypass_).
- **Konsekuensi:** isi repo terlihat oleh umum, sehingga rincian metode yang belum boleh dipublikasikan tidak ditulis di repo.

### ADR-10 — MQTT lokal tanpa TLS

- **Asal:** keputusan bimbingan bersama calon dosen pembimbing.
- **Keputusan:** broker berada di jaringan lokal. Setiap klien wajib memakai _username/password_, isi pesan dienkripsi, dan koneksi tidak memakai TLS.
- **Konsekuensi:** `Hardware-Connections/network/mqtt-tls-config.md` menjadi arsip, dan kontrak pesan ditulis ulang sebagai versi 2.0.0 di `ipc-contract.md` (22 Nov 2026) tanpa port 8883 dan TLS.

### ADR-11 — Flutter di Interface-App

- **Tanggal:** 27 Oktober 2026.
- **Keputusan:** antarmuka baru, yaitu tampilan cermin di Jetson dan aplikasi pendamping Android, dibangun dengan Flutter di repo baru Interface-App. Desainnya dibuat di Figma. Interface-Display (PySide6 + QML dan kiosk web) diarsipkan.
- **Alasan:** satu basis kode untuk cermin dan aplikasi pendamping, serta pemisahan yang jelas dari tumpukan UI lama.
- **Risiko:** dukungan Flutter di Jetson dengan JetPack 7.2 belum teruji, sehingga diuji lebih dulu di M3.

### ADR-12 — MoodIn-master hanya dokumen

- **Tanggal:** 27 Oktober 2026.
- **Keputusan:** MoodIn-master tidak memuat kode yang dijalankan. Skrip integrasi dan _deployment_ di Jetson ditempatkan di Hardware-Connections.
- **Status:** berlaku sampai ada keputusan bimbingan yang mengubahnya.

### ADR-13 — Kontributor sejak tahap Pra-TA

- **Tanggal:** 27 Oktober 2026.
- **Keputusan:** sejak tag `gemastik-xix-2026`, hanya mahasiswa pengusul (Jeremia) yang membuat commit dan push. Commit era GEMASTIK beserta penulisnya tetap di riwayat dan tidak ditulis ulang.
- **Alasan:** karya Pra-TA dan Tugas Akhir dapat dipertanggungjawabkan penulisnya tanpa menghapus atribusi karya anggota tim sebelumnya.

### ADR-14 — Data partisipan di luar repositori

- **Tanggal:** 29 Oktober 2026.
- **Konteks:** penelitian ini akan mengambil data primer dari partisipan setelah persetujuan etik dari Komite Etik Penelitian (KEP) ITS terbit. Semua repo MoodInBME publik, dan berkas yang pernah di-commit tetap tersimpan di riwayat git.
- **Keputusan:** data partisipan dalam bentuk apa pun tidak disimpan di repositori mana pun. Data dikelola di luar GitHub sesuai protokol yang disetujui KEP ITS. Repo hanya memuat kode, dokumen, dan hasil agregat tanpa identitas.
- **Konsekuensi:** pola data partisipan dan rekaman uji ditambahkan ke `.gitignore` setiap repo aktif; _pre-push hook_ di mesin penulis menolak folder data partisipan, berkas media dan sinyal, bobot model, dan berkas besar; aturannya dijelaskan di [etika-dan-data.md](etika-dan-data.md).

### ADR-15 — Kamera UVC sebagai kamera utama (usulan)

- **Tanggal:** 20 November 2026. **Status:** diusulkan, menunggu keputusan bimbingan.
- **Asal:** usulan Calon Dosen Pembimbing 1 untuk mengganti Raspberry Pi HQ Camera (IMX477) dengan Logitech C920.
- **Alasan:**
  - C920 adalah kamera yang dipakai untuk merekam dataset publik UBFC-rPPG, sehingga setelan akuisisi di cermin dapat disamakan dengan data training.
  - Pada 640 × 480 piksel, C920 dapat mengirim video tanpa kompresi (YUYV) lewat USB.
  - Dukungan driver IMX477 bergantung pada versi JetPack yang terpasang dan sudah beberapa kali menjadi kendala; kamera UVC memakai driver standar Linux.
- **Syarat:** eksposur, _white balance_, dan fokus dikunci manual, dan frekuensi jala-jala diatur 50 Hz sebelum akuisisi.
- **Konsekuensi bila diterima:** pilihan backend kamera di perangkat lunak berpindah dari CSI ke UVC, dan perbandingan kedua kamera dicatat dengan alat uji banding yang hanya menyimpan angka. Tabel spesifikasi perangkat keras baru diubah setelah keputusan.

### ADR-16 — Interaksi gestur tangan (usulan)

- **Tanggal:** 22 November 2026. **Status:** diusulkan, menunggu keputusan bimbingan.
- **Konteks:** layar di balik cermin dua arah tidak dapat disentuh, sehingga pengguna butuh cara memilih menu dan mengisi SAM sembilan posisi tanpa sentuhan.
- **Usulan:** gestur satu tangan dari kamera yang sama. Kursor mengikuti pangkal telunjuk; cubit ibu jari ke telunjuk untuk memilih; telapak terbuka ditahan 1 detik untuk kembali. Gestur nonaktif selama fase pengukuran agar tangan tidak menutupi wajah dan tidak menambah beban komputasi saat sinyal diukur.
- **Privasi:** citra dan titik sendi tangan hanya diproses di memori; yang dikirim lewat MQTT hanya jenis peristiwa dan posisi kursor (`moodin/gesture/event`, kontrak IPC 2.0.0).
- **Implementasi:** modul `interaction/` di Software-Architecture (MediaPipe Hands 0.10.14) dan lapisan kursor di Interface-App. Implementasi ditulis sendiri; dua repositori Apache-2.0 disebut sebagai inspirasi di README modul.
- **Belum diketahui:** beban CPU di Jetson saat gestur dan pelacak wajah berjalan bersamaan, serta ambang cubit untuk pengguna yang berbeda. Keduanya diukur sebelum usulan diputuskan.

### ADR-17 — Peta proses antarmuka dan topik MQTT (usulan)

- **Tanggal:** 1 Desember 2026. **Status:** diusulkan, menunggu keputusan bimbingan. Diuji di laptop dengan data simulasi; belum di Jetson.
- **Konteks:** selain inferensi stres dan _mood_, cermin butuh gestur (ADR-16), perintah suara, informasi cuaca, dan antarmuka Flutter (ADR-11). Bila semuanya satu proses, kegagalan satu bagian (mis. jaringan ke layanan cuaca) ikut menghentikan pengukuran.
- **Keputusan yang diusulkan:** lima proses terpisah di Jetson yang hanya berbicara lewat broker MQTT lokal (ADR-10), dengan kontrak IPC 2.1.0.

| Proses | Repo, modul | Menerbitkan | Mendengarkan |
| --- | --- | --- | --- |
| Inferensi | Software-Architecture, `inference.py` | `inference/result`, `signal/quality`, `presence` | `ui/command` |
| Gestur | Software-Architecture, `layanan.gestur` | `gesture/event`, `presence` | `ui/command` (diam selama fase ukur) |
| Suara | Software-Architecture, `layanan.suara` | `voice/event`, `presence` | `voice/request` |
| Cuaca | Software-Architecture, `layanan.cuaca` | `weather/current` (retained), `presence` | - |
| UI cermin | Interface-App, Flutter Linux | `ui/command`, `voice/request` | semua topik di atas |

- **Bendera:** suara dan cuaca bawaannya mati (`MOODIN_SUARA`, `MOODIN_CUACA`); masing-masing punya mode simulasi tanpa perangkat, kunci, atau jaringan. Gestur punya sumber kamera `sim`, `webcam:N` (laptop), dan `csi:N` (IMX219 lewat `nvarguscamerasrc`).
- **Kredensial:** hanya dari variabel lingkungan (`MOODIN_MQTT_USER`, `MOODIN_MQTT_PASS`, `GOOGLE_APPLICATION_CREDENTIALS`, `TOMORROW_API_KEY`); tidak ada kunci di repo.
- **Privasi:** gestur hanya mengirim posisi kursor dan jenis peristiwa; suara hanya mengirim niat, audio dan teks ucapan dibuang di memori; cuaca hanya mengirim lokasi tetap perangkat ke tomorrow.io. Mode suara `google` mengirim audio ke server Google, sehingga perlu dicantumkan di protokol KEP ITS sebelum dipakai bersama partisipan.
- **Belum diputuskan:**
  - `moodin/presence` dipakai bersama oleh semua proses dan bersifat retained, sehingga pesan retained terakhir hanya mewakili satu proses. UI belum bisa mengetahui status semua proses sekaligus. Pilihan: subtopik per proses (`moodin/presence/<proses>`) di versi 2.2.0, bersama penyelarasan bagian 3.1.
  - Letak modul layanan: Software-Architecture (sekarang) atau Hardware-Connections (ADR-12 menempatkan skrip integrasi Jetson di sana).
  - Beban CPU di Jetson saat gestur, pelacak wajah, dan rPPG berjalan bersamaan; skrip `scripts/uji_kamera_ganda.py` di Software-Architecture (C920 lewat V4L2 dan IMX219 lewat `nvarguscamerasrc`) sudah ada tetapi belum dijalankan.

### ADR-18 — Tingkat stres dan peluangnya di `inference/result` (usulan kontrak 2.2.0)

- **Tanggal:** 3 Desember 2026. **Status:** diusulkan, menunggu keputusan bimbingan (KK-KELAS untuk nama kelas). Hanya dipakai sumber simulasi Interface-App; mesin inferensi belum mengirimnya.
- **Konteks:** kartu hasil di cermin (Gambar 3.1 naskah Pra-TA) menampilkan suasana hati, tingkat stres, dan tingkat keyakinan. Kontrak 2.1.0 hanya membawa hasil jalur wajah (`mood_id`, `mood_label`, `decision_margin`) serta HR dan RMSSD; tidak ada field tingkat stres. `decision_margin` menurut kontrak bukan peluang dan tidak boleh tampil sebagai persen, sehingga tidak bisa dipakai sebagai angka keyakinan.
- **Keputusan yang diusulkan:** tiga field opsional di `moodin/inference/result`. Karena hanya menambah field opsional, versi naik _minor_ ke 2.2.0 (aturan 4.3); penerima 2.1.0 mengabaikannya (aturan 4.5).

| Field | Tipe | Keterangan |
| --- | --- | --- |
| `stress_level` | integer 0..2 atau null | tingkat stres ordinal dari jalur HRV; `null` bila jalur stres belum memberi hasil (sinyal tidak layak atau model belum ada) |
| `stress_label` | string atau null | nama kelas; sementara `Normal`, `Stres Ringan`, `Stres Akut` sampai KK-KELAS diputuskan |
| `stress_probability` | number [0..1] atau null | peluang kelas stres terpilih dari pengklasifikasi, dikalibrasi pada data validasi; satu-satunya angka yang boleh ditampilkan UI sebagai persen keyakinan |

- **Tambahan 3 Desember 2026, gerbang mutu sesi** (juga opsional di `inference/result`):

| Field | Tipe | Keterangan |
| --- | --- | --- |
| `quality_passed` | boolean atau null | `false` bila data sesi tidak cukup: proporsi frame dengan wajah terlacak di bawah ambang, atau SNR pulsa di bawah ambang. Saat `false`, pengirim wajib mengisi `mood_id` 4, `decision_margin` 0, `physio_used` false, dan tanpa HR; penerima 2.2.0 tidak boleh menampilkan kategori dan menulis "data belum cukup, ulangi" |
| `face_tracked_ratio` | number [0..1] atau null | proporsi frame fase ukur dengan wajah terlacak |
| `pulse_snr_db` | number atau null | SNR spektral sinyal pulsa (dB) terhadap HR yang diestimasi dari sinyal itu sendiri |

- **Risiko gerbang mutu:** penerima 2.1.0 mengabaikan `quality_passed` dan akan menampilkan Netral dengan margin 0. Satu-satunya penerima saat ini adalah Interface-App, yang sudah membaca field ini; pilihan lain (mengosongkan `mood_id`) adalah perubahan _major_. Ambang bawaan (wajah 0,8, SNR -3 dB) bersifat sementara dan belum divalidasi.
- **Akibat:** UI menulis "belum tersedia" bila field tidak ada atau `null`, jadi pesan 2.1.0 tetap tampil benar. Mesin inferensi baru mengisi field ini setelah pengklasifikasi stres dilatih dan dikalibrasi; sebelum itu angka keyakinan hanya muncul pada mode simulasi yang bertanda "Data simulasi".
- **Belum diputuskan:** metode kalibrasi peluang (mis. _temperature scaling_ atau isotonik) dan apakah keyakinan _mood_ juga perlu peluang sendiri; sampai itu, keyakinan di kartu hasil hanya untuk tingkat stres.
