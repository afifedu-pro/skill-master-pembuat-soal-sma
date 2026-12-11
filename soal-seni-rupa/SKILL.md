# Pembuat Soal Seni Rupa SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Seni Rupa SMA Fase E/F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar, BUKAN SMP Negeri 6 Kendari) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Bab** — tampilkan bab-bab Buku Panduan Guru Seni Rupa kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas X (Buku Panduan Guru Seni Rupa untuk SMA/MA/SMK/MAK Kelas X, Edisi Revisi, 2023):
   1. Mendalami Unsur, Prinsip, dan Gaya Seni Rupa dan Desain (CP: Fase E 5.1 — RUP-01 Unsur rupa, prinsip desain, dan gaya seni rupa)
   2. Mengenal Design Thinking untuk Menemukan Gagasan dalam Berkarya (CP: Fase E 5.3 — RUP-02 Konsep berkarya seni rupa: design thinking)
   3. Ragam Medium Seni Rupa (CP: Fase E 5.4 — RUP-03 Jenis-jenis karya dan fungsi karya seni rupa: karya dua dimensi, teknik lukis, cetak, dan ragam hias)
   4. Eksperimen dengan Ragam Medium: Teknik dan Bahan (CP: Fase E 5.3 — RUP-04 Karakteristik alat, bahan, dan teknik berkarya seni rupa)
   5. Bercerita tentang Karya untuk Mendapat Umpan Balik (CP: Fase E 5.2 — RUP-05 Apresiasi seni dan umpan balik)
   6. Karya yang Berbicara (CP: Fase E 5.5 — RUP-06 Karya seni rupa yang berdampak)
   Semester: Bab I Ganjil, Bab II–VI Genap (petunjuk eksplisit Buku Panduan Guru X — Bab I semester pertama, Bab II–VI semester dua; Tabel 3 ATP hlm. 12–13).
   Daftar Bab Kelas XI (Buku Panduan Guru Seni Rupa untuk SMA/MA Kelas XI, Edisi Revisi, 2024):
   1. Perancangan Desain Komunikasi Visual (CP: Fase F 6.1 dan 6.3 — RUP-07 Perancangan desain komunikasi visual)
   2. Seni Rupa Tradisi Dua Dimensi (CP: Fase F 6.4 — RUP-08 Seni rupa tradisi dua dimensi)
   3. Seni Rupa Ekspresi Personal (CP: Fase F 6.4 — RUP-09 Seni rupa ekspresi personal)
   4. Publikasi dan Apresiasi Seni Rupa (CP: Fase F 6.2 — RUP-10 Publikasi dan apresiasi seni rupa)
   Semester: Bab I–II Ganjil, Bab III–IV Genap (asumsi urutan Bab — Buku Panduan Guru XI tidak menyebut semester pada Bab mana pun; masih menunggu konfirmasi ATP sekolah).
   Daftar Bab Kelas XII (Buku Panduan Guru Seni Rupa untuk SMA/MA Kelas XII, Edisi Revisi, 2025):
   1. Ekspedisi Visual (CP: Fase F 6.1 — RUP-11 Ekspedisi visual)
   2. Bercerita dengan Seni Rupa (CP: Fase F 6.4 — RUP-12 Bercerita dengan seni rupa)
   3. Seni Rupa di Ruang Publik (CP: Fase F 6.3 dan 6.5 — RUP-13 Seni rupa di ruang publik)
   4. Apresiasi dan Pameran Seni Rupa (CP: Fase F 6.2 dan 6.5 — RUP-14 Apresiasi dan pameran seni rupa)
   Semester: Bab I–II Ganjil, Bab III–IV Genap (asumsi urutan Bab — Buku Panduan Guru XII tidak menyebut semester pada Bab mana pun; masih menunggu konfirmasi ATP sekolah).
   **Catatan kasus khusus:** sub-materi "Fungsi karya seni rupa" (RUP-03, Kelas X) TIDAK punya bab khusus di buku mana pun — diujikan dari CP/Panduan lewat Langkah 4, bukan dari Bab (lihat `references/bab-cp-map.md`).
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 152 TP di `~/workspace/skill-sma-master/rpm-seni-rupa/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa bab khusus** (Fungsi karya seni rupa — RUP-03, Kelas X) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya apresiasi dan kritik karya), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi karya (apresiasi, analisis unsur/prinsip, kritik seni).

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Seni Rupa Fase E/F (046/H/KR/2025, Lampiran II Bagian XVIII.2; Fase E butir 5.1–5.5, Fase F butir 6.1–6.5) → Panduan Mata Pelajaran Seni Rupa Fase A–F 2025 Revisi 3 (Pemetaan Materi Esensial hlm. 21–23; contoh ATP Fase F hlm. 71–72) → Buku Panduan Guru Seni Rupa kelas yang dipilih (X Edisi Revisi 2023, XI Edisi Revisi 2024, XII Edisi Revisi 2025) (konten, contoh, gaya soal) → TP dari cache RPM Seni Rupa (`~/workspace/skill-sma-master/rpm-seni-rupa/references/tp-cache.json`, 152 TP). CP adalah panduan utama.
- **Tidak ada Buku Siswa Seni Rupa SMA Kurikulum Merdeka** (katalog SIBI dicek 10 Des 2026: 1.669 entri; yang ada hanya Buku Panduan Guru X, XI, XII — pola sama seperti SMP Seni Tari). Rujukan buku di skill ini adalah Buku Panduan Guru per kelas; dokumen soal merujuk "Buku Panduan Guru" sebagai rujukan, bukan Buku Siswa.
- **Soal bukan hafalan:** gaya mengikuti "Uji Kompetensi" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (karya seni, poster, denah pameran, kasus, gambar), bukan pengulangan isi subbab. Soal apresiasi dan kritik karya harus menguji mengamati, mendeskripsikan, menganalisis, menafsirkan, dan menilai karya dengan kosakata seni rupa yang tepat — sesuai lima elemen CP (Mengalami, Merefleksikan, Berpikir dan Bekerja Artistik, Menciptakan, Berdampak); jangan pisahkan apresiasi dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (ilustrasi karya semi-kartun hasil generate atau visual presisi terprogram), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
