# Pembuat Soal Seni Tari SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Seni Tari SMA Fase E/F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Bab/Unit** — tampilkan Bab/Unit Buku Panduan Guru Seni Tari kelas yang dipilih, dengan pemetaan materi CP di samping nama Bab/Unit (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab (Kelas X dan XI) / Unit (Kelas XII)**, bukan nama materi CP. UH: pilih 1 Bab/Unit. STS/SAS: pilih Bab/Unit yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab/Unit dan jangan asumsikan semua Bab/Unit sudah diajarkan.
   Daftar Bab Kelas X (Buku Panduan Guru Seni Tari untuk SMA/SMK/MA/MAK Kelas X, Edisi Revisi, 2023):
   1. Bab I — Makna dan Simbol pada Tari Tradisi (CP: Makna dan Simbol Tari, MAT-01 — makna dan simbol tari tradisi)
   2. Bab II — Apresiasi Tari Tradisi (CP: Makna dan Simbol Tari, MAT-01 — membandingkan dan mengapresiasi makna dan simbol tari tradisi dan kreasi)
   3. Bab III — Rancangan Karya Tari Tradisi Individu dan Kelompok (CP: Karya Tari berdasarkan Pola Garapan, MAT-02 — menemukan ide dan tema, mengeksplorasi dan mengimprovisasi gerak, merancang karya tari tradisi individu dan kelompok)
   4. Bab IV — Membuat Tari Kreasi Berdasarkan Makna dan Simbol Tari Tradisi (CP: Karya Tari berdasarkan Pola Garapan, MAT-02 — membuat gerak tari kreasi, mengomposisikan gerak tari kreasi dengan unsur pendukung tari)
   5. Bab V — Membuat Pertunjukan Karya Tari (CP: Pertunjukkan Tari, MAT-03 — tema, kepanitiaan dan jadwal, dekorasi/setting/tata cahaya, menyajikan pertunjukan tari)
   Semester: Ganjil Bab I–II + Bab III sub-materi 1–2; Genap Bab III sub-materi 3, Bab IV–V (Bab III terbelah dua semester; lihat catatan di `references/bab-cp-map.md`).
   Daftar Bab Kelas XI (Buku Panduan Guru Seni Tari untuk SMA/MA Kelas XI, Edisi Revisi, 2024):
   1. Bab 1 — Merancang Pertunjukan Tari Tradisi dan Kreasi (CP: Manajemen Produksi, MAT-06 — konsep, unsur dan teknik pertunjukan tari; merancang proposal pertunjukan tari tradisi dan kreasi)
   2. Bab 2 — Evaluasi Hasil Penciptaan Karya Tari Tradisi (CP: Apresiasi Nilai Estetis Tari, MAT-04 — mengevaluasi hasil penciptaan karya tari tradisi)
   3. Bab 3 — Menciptakan Ulang Tari Kreasi Individu dengan Manajemen Pertunjukan (CP: Manajemen Produksi, MAT-06 — menciptakan ulang tari kreasi individu; manajemen pertunjukan tari kreasi)
   4. Bab 4 — Membuat Tari Kreasi dari Hasil Membandingkan Berbagai Pertunjukan Tari Tradisi (CP: Komposisi Tari, MAT-05 — membuat tari kreasi dari hasil membandingkan berbagai pertunjukan tari tradisi)
   5. Bab 5 — Mengapresiasi Seni Pertunjukan Tari Kreasi (CP: Apresiasi Nilai Estetis Tari, MAT-04 — mengapresiasi seni pertunjukan tari kreasi)
   Semester: Bab 1–3 Ganjil, Bab 4–5 Genap (Bab 1 = Semester 1 dan Bab 5 = Semester 2 dikonfirmasi contoh RPP di dalam buku).
   Daftar Unit Kelas XII (Buku Panduan Guru Seni Tari untuk SMA/MA Kelas XII, 2022 — tanpa Edisi Revisi):
   1. Unit 1 — Keunikan Karya Tari Tradisi dan Kreasi dari Perspektif Seni Lain (Rupa, Musik, Drama) (CP: Apresiasi Nilai Estetis Tari, MAT-04 — membandingkan makna, simbol, dan nilai estetis tari tradisi dan kreasi)
   2. Unit 2 — Konsep Tari (CP: Komposisi Tari, MAT-05 — konsep tari kreasi baru dalam bentuk kelompok)
   3. Unit 3 — Membuat Tari Kreasi dalam Bentuk Kelompok (CP: Komposisi Tari, MAT-05 — eksplorasi dan improvisasi gerak tari kreasi; menyusun dan menampilkan tari kreasi dalam bentuk kelompok)
   4. Unit 4 — Kritik Tari (CP: Apresiasi Nilai Estetis Tari, MAT-04 — kritik tari)
   Semester: Unit 1–2 Ganjil, Unit 3–4 Genap (mengikuti urutan Unit; buku XII tidak memuat tabel ATP tahunan).
4. **Submateri/TP yang diujikan** — tampilkan submateri dari Bab/Unit terpilih (lihat `references/bab-cp-map.md`; TP lengkap 82 TP di `~/workspace/skill-sma-master/rpm-seni-tari/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari Bab/Unit terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa Bab/Unit khusus** boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari Bab/Unit buku, dan dokumen tidak mengarang Bab/Unit yang tidak ada. Pada versi ini semua 26 sub-materi punya Bab/Unit khusus di kelasnya, jadi aturan ini berlaku bila revisi buku/CP mendatang mengubah keadaan.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan). Bila soal menuntut murid merancang atau menyajikan gerak tari kreasi (unjuk kerja), sertakan rubrik kinerja penampilan tari (lihat `references/format-soal.md`).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — deskripsi pertunjukan tari/gerak, diagram desain lantai/level, atau tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi data.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, Bab/Unit, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab/Unit", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Seni Tari Fase E/F (046/H/KR/2025, Lampiran II Bagian XVIII.3, butir 5.1–5.5 Fase E dan 6.1–6.5 Fase F) → Panduan Mata Pelajaran Seni Tari Fase A–F 2025 Revisi 3 (Pemetaan Materi Esensial Fase E hlm. 36–41, Fase F hlm. 42–46) → Buku Panduan Guru Seni Tari kelas yang dipilih (X, XI, atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Seni Tari SMA (`~/workspace/skill-sma-master/rpm-seni-tari/references/tp-cache.json`, 82 TP). CP adalah panduan utama.
- **Materi mengikuti Pemetaan Panduan, bukan 5 elemen CP:** kelima elemen CP (Mengalami, Merefleksikan, Berpikir dan Bekerja Artistik, Menciptakan, Berdampak) adalah tahapan proses belajar, bukan pembagian topik. Pembagian topik mengikuti Pemetaan Materi Esensial Panduan: 6 materi (MAT-01 s.d. MAT-06), 26 sub-materi.
- **Soal bukan hafalan:** gaya mengikuti "Uji Kompetensi" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (deskripsi pertunjukan, diagram desain lantai/level, tabel data, kasus pertunjukan), bukan pengulangan isi Bab/Unit.
- **Keterampilan proses terintegrasi:** soal harus menguji mengamati pertunjukan, mengapresiasi dan mengkritik, mengeksplorasi dan mengimprovisasi gerak, merancang karya dan pertunjukan, mengevaluasi karya — sesuai CP; jangan pisahkan keterampilan proses dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — stimulus pertunjukan tari ditulis sebagai deskripsi gerak yang rinci (bukan foto atau gambar hasil generate), diagram desain lantai/level WAJIB terprogram dari koordinat yang diverifikasi, ilustrasi umum non-data semi-kartun. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
