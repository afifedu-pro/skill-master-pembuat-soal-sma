# Pembuat Soal Seni Musik SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Seni Musik SMA Fase E/F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Bab** — tampilkan Bab/Unit Buku Panduan Guru kelas yang dipilih, dengan pemetaan materi CP di samping nama Bab/Unit (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab** (Kelas X dan XI) atau **Unit** (Kelas XII), bukan nama materi CP. UH: pilih 1 Bab/Unit. STS/SAS: pilih Bab/Unit yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab/Unit dan jangan asumsikan semua Bab/Unit sudah diajarkan.
   Daftar Bab Kelas X (Buku Panduan Guru Seni Musik untuk SMA/MA/SMK/MAK Kelas X, Edisi Revisi, 2023):
   1. Eksplorasi Bunyi dalam Musik (CP Fase E 5.1 & 5.3: MUS-01 Unsur-unsur musik; MUS-04 Tahapan proses praktik musik)
   2. Eksplorasi Bentuk, Struktur, dan Genre Musik (CP Fase E 5.1–5.3: MUS-02 Genre, era, dan instrumen; MUS-03 Analisis kemampuan bermain musik dan karya musik; MUS-05 Penyajian musik nusantara — best-fit, musik tradisional sebagai salah satu genre; MUS-06 Penyajian karya musik modern Indonesia)
   3. Menciptakan Musik Sederhana (CP Fase E 5.4: MUS-07 Menciptakan karya musik kreasi sendiri)
   4. Manajemen Pertunjukan Musik (CP Fase E 5.4: MUS-07, fondasi merancang pertunjukan; pendahuluan Fase F 6.4 MUS-14 — tidak ada sub-materi CP yang dipetakan ke Bab ini di tp-cache)
   5. Apresiasi Musik (CP Fase E 5.5: MUS-08 Dampak positif kegiatan bermusik)
   Daftar Bab Kelas XI (Buku Panduan Guru Seni Musik untuk SMA/MA Kelas XI, Edisi Revisi, 2024):
   1. Eksplorasi Unsur-Unsur Bunyi Musik (CP Fase F 6.1: MUS-09 Unsur-unsur musik, pendalaman)
   2. Mengapresiasi Musik (CP Fase F 6.1: MUS-10 Evaluasi karya-karya musik; CP 6.5: MUS-15 Penghayatan kegiatan bermusik — etika dan estetika musik)
   3. Menyajikan Musik (CP Fase F 6.3: MUS-11 Kebiasaan bermusik; MUS-13 Ansambel musik remaja; CP 6.4: MUS-14 Karya kolaborasi — manajemen dan penyajian pergelaran)
   4. Kreasi Musik (CP Fase F 6.4: MUS-14 Karya kolaborasi — merancang karya kolaborasi)
   Daftar Unit Kelas XII (Buku Panduan Guru Seni Musik untuk SMA/MA Kelas XII, Cetakan Pertama 2022 — BUKAN Edisi Revisi, lihat `references/bab-cp-map.md`):
   1. Apresiasi Musik (CP Fase F 6.1/6.2: MUS-10 Evaluasi karya-karya musik — kritik dan ulasan musik tertulis; CP 6.3: MUS-12 Keberagaman konteks — ragam musik Indonesia; CP 6.5: MUS-15 Penghayatan kegiatan bermusik)
   2. Ragam Instrumen Musik (CP Fase F 6.3: MUS-12 Keberagaman konteks dalam praktik musik)
   3. Komponis Indonesia (CP Fase F 6.5: MUS-15 Penghayatan kegiatan bermusik — karya komponis Indonesia dan persatuan bangsa)
   4. Pementasan Musik (CP Fase F 6.4: MUS-14 Karya kolaborasi — best-fit, wujud pergelaran; CP 6.3: MUS-11 — kedekatan Seksi Dokumentasi; tidak ada sub-materi CP yang dipetakan ke Unit ini di tp-cache)
   Semester (asumsi urutan Bab/Unit, menunggu konfirmasi guru — tidak ada sumber semester di Buku Panduan Guru maupun Panduan Mata Pelajaran): Kelas X Bab I–II Ganjil, Bab III–V Genap; Kelas XI Bab I–II Ganjil, Bab III–IV Genap; Kelas XII Unit 1–2 Ganjil, Unit 3–4 Genap.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari Bab/Unit terpilih (lihat `references/bab-cp-map.md`; TP lengkap 140 TP di `~/workspace/skill-sma-master/rpm-seni-musik/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari Bab/Unit terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa Bab/Unit khusus** (MUS-11 "Mendokumentasikan kebiasaan bermusik", Kelas XII) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari Bab/Unit buku, dan dokumen tidak mengarang Bab/Unit yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data/notasi yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi data/notasi.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, Bab/Unit, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Seni Musik Fase E/F (046/H/KR/2025, Lampiran II Bagian XVIII.1; Fase E butir 5.1–5.5, Fase F butir 6.1–6.5) → Panduan Mata Pelajaran Seni Musik Fase A–F 2025 (Pemetaan Materi Esensial) → Buku Panduan Guru Seni Musik kelas yang dipilih (X, XI, atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Seni Musik (`~/workspace/skill-sma-master/rpm-seni-musik/references/tp-cache.json`, 140 TP). CP adalah panduan utama.
- **TIDAK ADA Buku Siswa Seni Musik SMA** — rujukan buku di skill ini adalah Buku Panduan Guru per kelas (X Edisi Revisi 2023, XI Edisi Revisi 2024, XII Cetakan Pertama 2022 — bukan Edisi Revisi). Dokumen soal merujuk "Buku Panduan Guru", bukan "Buku Siswa".
- **Soal bukan hafalan:** gaya mengikuti asesmen sumatif tiap Bab/Unit buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (cuplikan lagu/rekaman, notasi, partitur, tabel genre/era/instrumen, kasus pementasan), bukan pengulangan isi Bab/Unit.
- **Soal praktik bermusik:** soal tertulis menguji pengetahuan dan analisis tentang praktik bermusik (mendengarkan, menganalisis, merancang, mengevaluasi) — BUKAN menggantikan penilaian praktik bermain alat musik itu sendiri; bila soal menuntut praktik, tuliskan sebagai esai perancangan/analisis dengan rubrik SOLO, dan catat bahwa penilaian praktik langsung dilakukan terpisah.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (notasi/partitur terprogram atau ilustrasi instrumen, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
