# Pembuat Soal Sejarah SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Sejarah SMA Fase F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA tempat guru mengajar (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun, dan **JANGAN pernah menulis SMP Negeri 6 Kendari sebagai nama sekolah di dokumen skill SMA ini** (itu sekolah SMP tempat Pak Herwin mengajar; guru SMA yang memakai skill ini mengajar di SMA lain). Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas XI, 2: Kelas XII. (Sejarah Fase F hanya Kelas XI dan XII.)
3. **Bab** — tampilkan bab-bab Buku Sejarah kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas XI (Buku Sejarah untuk SMA/MA/SMK/MAK Kelas XI, Safitry, Utami & Sulistyo, Edisi Revisi 2024):
   1. Kolonialisme dan Perlawanan Bangsa Indonesia (CP: Masa Penjajahan Bangsa Barat, SEJ-01; Perlawanan Rakyat Daerah terhadap Penjajah, SEJ-02)
   2. Pergerakan Kebangsaan Indonesia (CP: Pergerakan Kebangsaan Indonesia, SEJ-03)
   3. Di Bawah Tirani Jepang (CP: Pendudukan Jepang, SEJ-04)
   4. Proklamasi Kemerdekaan (CP: Proklamasi Kemerdekaan Indonesia, SEJ-05)
   Daftar Bab Kelas XII (Buku Sejarah untuk SMA/MA Kelas XII, Safitry, Utami & Ratmanto, 2022):
   1. Perjuangan Mempertahankan Kemerdekaan (CP: Mempertahankan Kemerdekaan Indonesia, SEJ-06)
   2. Demokrasi Liberal hingga Demokrasi Terpimpin (CP: Pemerintahan Sukarno, SEJ-07)
   3. Indonesia Masa Orde Baru (CP: Pemerintahan Suharto, SEJ-08)
   4. Indonesia Masa Reformasi (CP: Reformasi, SEJ-09)
   Semester: Kelas XI Bab 1–2 Ganjil, Bab 3–4 Genap (mengikuti urutan bab; prakata Buku Siswa XI tidak menyatakan eksplisit); Kelas XII Bab 1–2 Ganjil, Bab 3–4 Genap (mengikuti urutan bab; prakata Buku Siswa XII tidak menyatakan eksplisit). Pemetaan semester ini masih menunggu konfirmasi ATP sekolah.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 117 TP di `~/workspace/skill-sma-master/rpm-sejarah/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Seluruh 34 sub-materi Sejarah Fase F punya bab khusus di Buku Siswa** — tidak ada sub-materi CP tanpa bab khusus di Sejarah; bila guru meminta materi di luar 8 Bab di atas (mis. dari Fase E Kelas X), jelaskan bahwa buku Kelas XI/XII tidak memuatnya dan tawarkan bab yang tersedia — jangan mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya "Asesmen" di akhir bab buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi sumber.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Sejarah Fase F (046/H/KR/2025, 1 butir Pemahaman Konsep yang memuat 9 topik SEJ-01 s.d. SEJ-09) → Panduan Mata Pelajaran Sejarah dan Sejarah Tingkat Lanjut Fase F 2025 (Pemetaan Materi Esensial hlm. 29, deskripsi materi hlm. 33–35; pakai HANYA bagian Sejarah reguler Fase F — dokumen ini gabungan dengan Sejarah Tingkat Lanjut dan Sejarah SMK) → Buku Sejarah kelas yang dipilih (XI atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Sejarah (`~/workspace/skill-sma-master/rpm-sejarah/references/tp-cache.json`, 117 TP). CP adalah panduan utama.
- **Soal bukan hafalan:** gaya mengikuti "Asesmen" di akhir bab buku — pilihan ganda dan uraian yang disesuaikan dengan HOTS — soal pengembangan berpikir sejarah (diakronis/kronologis, sinkronis, kausalitas, kritik sumber, interpretasi, empati sejarah), kontekstual, berbasis stimulus (sumber sejarah, peta, foto arsip, kronologi, data), bukan pengulangan isi subbab.
- **Keterampilan proses terintegrasi:** soal harus menguji mengamati fenomena sejarah, menanya (5W 1H), mengumpulkan informasi (heuristik), menganalisis informasi (kritik sumber), menarik kesimpulan, mengomunikasikan hasil, dan merefleksikan — sesuai CP; jangan pisahkan keterampilan proses dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (sumber sejarah, peta, foto arsip, kronologi yang digambar untuk soal ini, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Redaksi mengikuti buku (wajib):** kata "romusha" TIDAK ADA di Buku Siswa XI maupun XII — buku memakai frasa "mobilisasi dan pengerahan tenaga kerja secara paksa" (Bab 3 XI §C); pakai frasa buku itu di soal, kunci, dan kisi-kisi. "Tragedi Trisakti" TIDAK dinamai di Buku XII Bab 4 §A.2 — buku hanya menulis "serangkaian peristiwa penting terjadi setiap hari sejak awal Mei" 1998; pakai "rangkaian peristiwa Mei 1998". Jangan menulis kedua istilah itu sebagai judul atau isi bab bila buku tidak memakainya. (Satu-satunya kemunculan kata "Trisakti" di Buku XII adalah nama kampus "Universitas Trisakti" dalam konteks peristiwa 1974 — bukan peristiwa 1998.)
- **Rujukan silang yang sah:** sidang PPKI I–III dibahas lengkap di Buku XII Bab 1 §A (SEJ-06), bukan di Buku XI Bab 4 — soal tentang sidang PPKI dirujuk ke Bab 1 XII, jangan klaim Bab 4 XI membahasnya rinci. Perlawanan Aceh (Teuku Umar, Cut Nyak Meutia) tidak disebut namanya di Buku XI — bila dipakai sebagai contoh soal, materinya dari CP/Panduan dan sejarah lokal, bukan dari buku.
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
