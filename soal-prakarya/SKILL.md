# Pembuat Soal Prakarya dan Kewirausahaan (Budi Daya) SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Prakarya dan Kewirausahaan
(Budi Daya) SMA Fase E/F lewat chat dengan pilihan angka (bukan tombol,
karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word
(.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman
penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

**Cakupan:** skill ini memakai aspek **Budi Daya dulu**, mengikuti pola
SMP. Tiga aspek lain Prakarya dan Kewirausahaan SMA — Kerajinan,
Pengolahan, Rekayasa (CP 046/H/KR/2025 Bagian XX.2–XX.4) — TIDAK
tercakup di sini; menunggu keputusan (skill terpisah atau perluasan).

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Unit** — tampilkan Unit-Unit Buku Panduan Guru Budi Daya kelas yang dipilih, dengan pemetaan materi CP di samping nama Unit (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Unit**, bukan nama materi CP. UH: pilih 1 Unit. STS/SAS: pilih Unit-Unit yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Unit dan jangan asumsikan semua Unit sudah diajarkan.
   Daftar Unit Kelas X (Buku Panduan Guru Prakarya dan Kewirausahaan: Budi Daya Kelas X, Defi Alfaniah dkk., 2022):
   1. Unit I — Budi Daya Tanaman Pangan dan Pemanfaatan Limbahnya (CP: MAT-01 Keragaman teknik budi daya + MAT-02 Rencana kegiatan budi daya + MAT-03 Praktek budi daya)
   2. Unit II — Budikdamber dan Pemanfaatan Limbahnya (CP: MAT-01 + MAT-02 + MAT-03 — ikan konsumsi air tawar)
   3. Unit III — Pemanfaatan Limbah Budi Daya Ternak (CP: MAT-01 + MAT-02 + MAT-03 — ternak unggas dan limbah, termasuk evaluasi/refleksi KP 6)
   Daftar Unit Kelas XI (Buku Panduan Guru Prakarya dan Kewirausahaan: Budi Daya Kelas XI, Cahyadi dkk., 2022):
   1. Unit 1 — Sistem Produksi Budi Daya (Peternakan, Perikanan, dan Pertanian) Berdasarkan Analisa Ekonomi dan Teknologi (CP: MAT-04 Peluang usaha + MAT-05 Proposal usaha + MAT-06 Strategi produksi dan standar produk)
   2. Unit 2 — Kegiatan Produksi Budi Daya Berdasarkan Analisa Teknologi dan Evaluasi Keberhasilan dan Kegagalan Budi Daya (CP: MAT-07 Kegiatan produksi dan pengendalian mutu)
   Daftar Unit Kelas XII (Buku Panduan Guru Prakarya Budi Daya Kelas XII, Cahyadi dkk., 2022):
   1. Unit 1 — Sistem Produksi Budi Daya Peternakan, Perikanan, Pertanian dengan Mempertimbangkan Ekologi dan Pemasaran (CP: MAT-08 Pengemasan produk budi daya)
   2. Unit 2 — Kegiatan Produksi Budi Daya berdasarkan Analisa Pemasaran dan Evaluasi Keberhasilan serta Kegagalan Budi Daya (CP: MAT-08 Pengemasan + MAT-09 Pemasaran dan layanan pelanggan + MAT-10 Evaluasi dan refleksi)
   Semester: Kelas X Unit I–II Ganjil, Unit III Genap; Kelas XI Unit 1 Ganjil, Unit 2 Genap; Kelas XII Unit 1 Ganjil, Unit 2 Genap — mengikuti urutan Unit (lihat `references/bab-cp-map.md` dan semester-map skill RPM Prakarya). MAT-08 terbelah dua semester: Fungsi dan jenis kemasan + Pembuatan kemasan di Ganjil, Kemasan kreatif di Genap.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari Unit terpilih (lihat `references/bab-cp-map.md`; TP lengkap 125 TP di `~/workspace/skill-sma-master/rpm-prakarya/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari Unit terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa Unit khusus** (Komponen rencana kegiatan budi daya — MAT-02, Kelas X; Harga pokok produksi dan Break Even Point — MAT-09, Kelas XII; Layanan pelanggan dan penanganan keluhan — MAT-09, Kelas XII; Evaluasi kepuasan pelanggan — MAT-10, Kelas XII) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari Unit buku, dan dokumen tidak mengarang Unit yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi data.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, Unit, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Unit", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Prakarya dan Kewirausahaan Budi Daya Fase E/F (046/H/KR/2025, Bagian XX.1 Fase F dan XIX.1 Fase E; 4 elemen: Observasi dan Eksplorasi, Desain/Perencanaan, Produksi, Refleksi dan Evaluasi) → Panduan Mata Pelajaran Prakarya Budi Daya Fase D–F 2025 (Pemetaan Materi Esensial hlm. 17–37; contoh ATP Fase E hlm. 54–55 dan Fase F hlm. 56–58) → Buku Panduan Guru Budi Daya kelas yang dipilih (X, XI, atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Prakarya (`~/workspace/skill-sma-master/rpm-prakarya/references/tp-cache.json`, 125 TP). CP adalah panduan utama. **Tidak ada Buku Siswa Prakarya** — rujukan buku adalah Buku Panduan Guru Budi Daya per kelas.
- **Soal bukan hafalan:** gaya mengikuti kegiatan pembelajaran buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (data biaya/panen, grafik pertumbuhan, kasus usaha, gambar komoditas/kemasan), bukan pengulangan isi Unit.
- **Keterampilan proses terintegrasi:** soal harus menguji mengamati, mempertanyakan & memprediksi, merencanakan & melakukan penyelidikan/praktik, memproses/menganalisis data, mengevaluasi & refleksi, mengomunikasikan hasil — sesuai CP; jangan pisahkan keterampilan proses dari kognitif. Esai Prakarya menuntut **langkah kerja** budi daya (persiapan → pelaksanaan → pemeliharaan → panen/pascapanen → pengemasan → pemasaran → evaluasi/refleksi), bukan hanya hasil akhir.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (diagram/grafik terprogram atau ilustrasi skematis, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
