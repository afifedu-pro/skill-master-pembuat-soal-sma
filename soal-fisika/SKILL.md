# Pembuat Soal Fisika SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Fisika SMA Fase F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas XI, 2: Kelas XII. (Fisika Fase F hanya Kelas XI dan XII.)
3. **Bab** — tampilkan bab-bab Buku Fisika kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas XI (Buku Fisika untuk SMA/MA Kelas XI, Radjawane, Tinambunan & Jono, 2022):
   1. Vektor (CP: Hubungan Gerak dan Gaya, FIS-01 — penguatan Fase E)
   2. Kinematika (CP: Hubungan Gerak dan Gaya, FIS-01 — Gerak Lurus, Gerak Parabola, Gerak Melingkar; penguatan Fase E)
   3. Dinamika Gerak Partikel (CP: Hubungan Gerak dan Gaya, FIS-01 — Hukum Newton & Jenis Gaya, Momentum & Impuls, Dinamika Rotasi parsial: momen gaya & momen inersia saja)
   4. Fluida (CP: Fluida, FIS-02 — Fluida Statis, Fluida Dinamis; Prinsip Pascal TIDAK ada di bab ini)
   5. Gelombang, Bunyi dan Cahaya (CP: Gelombang, FIS-04 — Gelombang, Gelombang Bunyi, Gelombang Cahaya)
   6. Kalor (CP: Kalor dan Termodinamika, FIS-03 — Suhu & Kalor, Perpindahan Kalor)
   7. Termodinamika (CP: Kalor dan Termodinamika, FIS-03 — Gas Ideal & Hukum Termodinamika, Mesin Kalor & Pompa Kalor)
   Daftar Bab Kelas XII (Buku Fisika untuk SMA/MA Kelas XII, Sarah & Suwarma, 2022):
   1. Listrik Statis (CP: Rangkaian Listrik, FIS-05 — Listrik Statis)
   2. Listrik Arus Searah (CP: Rangkaian Listrik, FIS-05 — Listrik Arus Searah)
   3. Kemagnetan (CP: Fenomena Elektromagnetik, FIS-06 — Kemagnetan, Induksi Elektromagnetik)
   4. Arus Bolak-Balik (CP: Fenomena Elektromagnetik, FIS-06 — Arus Bolak-Balik)
   5. Gelombang Elektromagnetik (CP: Fenomena Elektromagnetik, FIS-06 — Gelombang Elektromagnetik)
   6. Pengantar Instrumentasi Digital (CP: Teori Dasar Digital, FIS-08 — Sistem Elektronika, Gerbang Logika)
   7. Relativitas (CP: Teori Dasar Fisika Modern, FIS-07 — Relativitas)
   8. Gejala Kuantum (CP: Teori Dasar Fisika Modern, FIS-07 — Gejala Kuantum)
   9. Fisika Inti dan Radioaktivitas (CP: Teori Dasar Fisika Modern, FIS-07 — Fisika Inti dan Radioaktivitas)
   Semester: Kelas XI Bab 1–4 Ganjil, Bab 5–7 Genap (mengikuti urutan bab; prakata XI tidak menyatakan eksplisit); Kelas XII Bab 1–5 Ganjil, Bab 6–9 Genap (prakata buku XII).
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 108 TP di `~/workspace/skill-sma-master/rpm-fisika/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa bab khusus** (Usaha & Energi, Gravitasi, Elastisitas — FIS-01; Getaran — FIS-04) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi data.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Fisika Fase F (046/H/KR/2025, 8 butir Pemahaman Fisika FIS-01 s.d. FIS-08) → Panduan Mata Pelajaran Fisika 2025 (konteks pembelajaran mendalam + Pemetaan Materi Esensial hlm. 13–14) → Buku Fisika kelas yang dipilih (XI atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Fisika (`~/workspace/skill-sma-master/rpm-fisika/references/tp-cache.json`, 108 TP). CP adalah panduan utama.
- **Soal bukan hafalan:** gaya mengikuti "Ayo Uji Kemampuan" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (data/grafik/kasus/gambar), bukan pengulangan isi subbab.
- **Keterampilan proses terintegrasi:** soal harus menguji mengamati, mempertanyakan & memprediksi, merencanakan & melakukan penyelidikan, memproses/menganalisis data, mengevaluasi & refleksi, mengomunikasikan hasil — sesuai CP; jangan pisahkan keterampilan proses dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (diagram/grafik terprogram atau ilustrasi skematis, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
