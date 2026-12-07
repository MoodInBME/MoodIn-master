# Roadmap MoodIn: dari Pra-TA ke Tugas Akhir

Status per 7 Desember 2026. Kode milestone yang sama dipakai di semua repo. Milestone dimulai pada tahap Proposal Tugas Akhir (Pra-TA) dan berlanjut ke pelaksanaan Tugas Akhir. Rincian metode dan target ada di dokumen proposal (belum dipublikasikan). Angka hasil uji pendahuluan ada di [uji-pendahuluan.md](uji-pendahuluan.md); halaman ini hanya mencatat kemajuan.

Legenda: [x] selesai · [~] berjalan · [ ] belum mulai

## M0 — Arsip GEMASTIK dan tata kelola repo (selesai)

- [x] Tag `gemastik-xix-2026` di 5 repo era GEMASTIK
- [x] Branch default diseragamkan menjadi `main`; ruleset branch dan tag aktif
- [x] Repo Interface-App dibuat untuk antarmuka Flutter; Interface-Display diarsipkan
- [x] Dokumentasi, tampilan README, dan istilah Pra-TA diseragamkan
- [x] Aturan data partisipan dan halaman etika penelitian (ADR-14)
- [x] Label, milestone, dan _issue_ awal di setiap repo
- [x] Kontrak pesan antar-repo 2.0.0, lalu 2.1.0 (gestur, suara, cuaca); usulan 2.2.0 diajukan (ADR-18)
- [x] Workflow uji pytest GitHub Actions ditambahkan di Software-Architecture (hasil run belum diperiksa dari sesi)

## M1 — Jalur fisiologis pada dataset sekunder (berjalan)

- [x] Pemuat data UBFC-rPPG dan UBFC-Phys
- [x] Estimasi denyut dengan metode pembanding (CHROM) pada dataset publik
- [x] Turunan denyut dan fitur HRV per jendela, beserta penyaring artefak
- [ ] Pelatihan model estimasi denyut berbasis _deep learning_
- [ ] Klasifikasi tingkat stres dan evaluasinya (menunggu keputusan jendela dan fitur HRV)

## M2 — Perangkat keras dan pengujian di Jetson (berjalan)

- [x] Jetson Orin Nano Super dengan layar potret 31,5 inci dan tiga kamera terbaca
- [x] Model diekspor ke ONNX dan engine TensorRT presisi penuh dibangun di Jetson
- [~] Uji latensi per tahap dan inferensi wajah nyata di Jetson
- [ ] Keputusan bimbingan: peran tiap kamera, susunan cermin, dan pencahayaan
- [ ] Dudukan kamera dan Jetson di rangka akrilik

## M3 — Antarmuka Flutter (berjalan)

- [x] Tampilan cermin: beranda, ukur, hasil, latihan napas, cuaca, status mikrofon, lencana simulasi
- [x] _Build_ Linux arm64 dan tampilan potret di Jetson
- [x] Layanan gestur, suara, dan cuaca lewat MQTT lokal
- [ ] Satu sesi lengkap dengan hasil dari model nyata di Jetson
- [ ] Aplikasi pendamping Android

## M4 — Jalur wajah (berjalan)

- [x] Pemilihan detektor dan _landmark_ wajah diuji pada citra publik
- [x] Model valensi-_arousal_ diuji pada dataset publik dengan validasi silang per aktor
- [~] Ablasi jumlah unit model diulang dengan beberapa seed
- [~] Kepala intensitas AU diuji pada dataset AU publik
- [ ] Penetapan susunan model akhir (keputusan bimbingan)

## M5 — Integrasi dan uji sistem

- [ ] Sistem utuh berjalan di Jetson
- [ ] Pengambilan data primer, setelah persetujuan etik terbit
- [ ] Pengujian sistem sesuai Proposal Tugas Akhir

## Persetujuan etik (berjalan paralel)

- [~] Protokol penelitian disiapkan untuk diajukan ke Komite Etik Penelitian (KEP) ITS
- [ ] Persetujuan etik terbit; statusnya dicatat di [etika-dan-data.md](etika-dan-data.md)

## Risiko yang dipantau

| Risiko                                            | Mitigasi                                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Keputusan bimbingan mengubah rancangan            | Pekerjaan yang bergantung pada keputusan itu ditunda; keputusan dicatat di [adr.md](adr.md) |
| Hasil pelatihan berbeda antar-run di GPU          | Perbandingan antarkonfigurasi diulang minimal 3 seed sebelum dipakai                        |
| Memori Jetson 8 GB tidak cukup untuk semua proses | Inferensi dijalankan bertahap; pemakaian memori diukur per layanan                          |
| Model hanya dilatih dan diuji pada satu dataset   | Uji lintas dataset direncanakan, termasuk data primer setelah persetujuan etik              |
| Akses dataset tertunda                            | Mulai dari dataset yang sudah tersedia                                                      |
| Klaim berlebihan                                  | MoodIn ditegaskan sebagai prototipe riset, bukan alat diagnosis medis                       |
| Persetujuan etik terbit terlambat                 | Protokol disiapkan sedini mungkin; data primer tidak diambil sebelum persetujuan terbit     |
