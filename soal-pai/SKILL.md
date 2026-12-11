# Pembuat Soal PAI SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Pendidikan Agama Islam dan Budi Pekerti (PAI) SMA Fase E dan F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM. Skill ini Islam saja, seperti skill PAI SMP.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota — JANGAN memakai SMP Negeri 6 Kendari sebagai nama sekolah; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Bab** — tampilkan bab-bab Buku PAI kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas X (Buku PAI untuk SMA/SMK Kelas X, 2021, Cetakan Pertama):
   1. Meraih Kesuksesan dengan Kompetisi dalam Kebaikan dan Etos Kerja (CP: Al-Qur'an Hadis, PAI-01 — Berlomba-lomba dalam Kebaikan dan Etos Kerja; QS al-Māidah/5: 48 dan QS at-Taubah/9: 105)
   2. Memahami Hakikat dan Mewujudkan Ketauhidan dengan Syu'abul (Cabang) Iman (CP: Akidah, PAI-02 — Syu'abul Iman)
   3. Menjalani Hidup Penuh Manfaat dengan Menghindari Berfoya-foya, Riya', Sum'ah, Takabbur, dan Hasad (CP: Akhlak, PAI-03 — Menghindari Berfoya-foya, Riya', Sum'ah, Takabbur, dan Hasad)
   4. Asuransi, Bank, Koperasi Syariah untuk Perekonomian Umat dan Bisnis yang Maslahah (CP: Fikih, PAI-04 — Ekonomi Syariah: Asuransi, Bank, dan Koperasi Syariah)
   5. Meneladani Peran Ulama Penyebar Ajaran Islam di Indonesia (CP: Sejarah Peradaban Islam, PAI-05 — Peran Ulama Penyebar Islam di Indonesia)
   6. Menjauhi Pergaulan Bebas dan Perbuatan Zina untuk Melindungi Harkat dan Martabat Manusia (CP: Al-Qur'an Hadis, PAI-01 — Larangan Pergaulan Bebas dan Zina; QS al-Isrā'/17: 32 dan QS an-Nūr/24: 2)
   7. Hakikat Mencintai Allah Swt., Khauf, Raja', dan Tawakkal Kepada-Nya (CP: Akidah, PAI-02 — Mencintai Allah Swt., Khauf, Raja', dan Tawakkal)
   8. Menghindari Akhlak Madzmumah dan Membiasakan Akhlak Mahmudah Agar Hidup Nyaman dan Berkah (CP: Akhlak, PAI-03 — Menghindari Akhlak Madzmumah dan Membiasakan Akhlak Mahmudah)
   9. Menerapkan al-Kulliyatu al-Khamsah dalam Kehidupan Sehari-hari (CP: Fikih, PAI-04 — Al-Kulliyatu al-Khamsah)
   10. Peran Tokoh Ulama dalam Penyebaran Islam di Indonesia (Metode Dakwah Islam oleh Wali Songo di Tanah Jawa) (CP: Sejarah Peradaban Islam, PAI-05 — Metode Dakwah Wali Songo di Tanah Jawa)
   Materi tanpa bab khusus di Kelas X (soal dari CP — tidak ada bab khusus): Sumber Hukum Islam dan Wakaf (CP: Fikih, PAI-04).
   Daftar Bab Kelas XI (Buku PAI untuk SMA/SMK Kelas XI, 2021, Cetakan Pertama):
   1. Membiasakan Berpikir Kritis dan Semangat Mencintai Iptek (CP: Al-Qur'an Hadis, PAI-01 — Berpikir Kritis dan Semangat Mencintai Iptek; QS Āli 'Imrān/3: 190–191 dan QS ar-Raḥmān/55: 33)
   2. Bukti Beriman: Memenuhi Janji, Mensyukuri Nikmat, Memelihara Lisan, Menutupi Aib Orang Lain (CP: Akidah, PAI-02 — Bukti Beriman: Janji, Syukur, Lisan, dan Aib)
   3. Menghindari Perkelahian Pelajar, Minuman Keras, dan Narkoba (CP: Akhlak, PAI-03 — Menghindari Perkelahian Pelajar, Minuman Keras, dan Narkoba)
   4. Menebarkan Islam dengan Santun dan Damai Melalui Dakwah, Khutbah, dan Tablig (CP: Fikih, PAI-04 — Dakwah, Khotbah, dan Tablig)
   5. Meneladani Jejak Langkah Ulama Indonesia yang Mendunia (CP: Sejarah Peradaban Islam, PAI-05 — Ulama Indonesia yang Mendunia)
   6. Menguatkan Kerukunan melalui Toleransi dan Memelihara Kehidupan Manusia (CP: Al-Qur'an Hadis, PAI-01 — Toleransi dan Memelihara Kehidupan Manusia; QS Yūnus/10: 40–41 dan QS al-Māidah/5: 32)
   7. Menguatkan Iman dengan Menjaga Kehormatan, Ikhlas, Malu, dan Zuhud (CP: Akidah, PAI-02 — Menjaga Kehormatan, Ikhlas, Malu, dan Zuhud)
   8. Adab Menggunakan Media Sosial (CP: Akhlak, PAI-03 — Adab Menggunakan Media Sosial)
   9. Ketentuan Pernikahan dalam Islam (CP: Fikih, PAI-04 — Ketentuan Pernikahan dalam Islam)
   10. Peradaban Islam pada Masa Modern (CP: Sejarah Peradaban Islam, PAI-05 — Peradaban Islam pada Masa Modern)
   Daftar Bab Kelas XII (Buku PAI untuk SMA/SMK/MA Kelas XII, 2022, Cetakan Pertama):
   1. Sabar Dalam Menghadapi Musibah Dan Ujian (CP: Al-Qur'an Hadis, PAI-01 — Sabar dalam Menghadapi Musibah dan Ujian; QS al-Baqarah/2: 155–156 dan QS Ibrāhīm/14: 9)
   2. Indahnya Kehidupan Bermakna (CP: Akidah, PAI-02 — Iman, Islam, dan Ihsan)
   3. Munafik dan Keras Hati Tak Akan Pernah Maju (CP: Akhlak, PAI-03 — Munafik dan Keras Hati)
   4. Kewarisan dan Kearifan dalam Islam (CP: Fikih, PAI-04 — Kewarisan dalam Islam)
   5. Perkembangan Peradaban Islam di Dunia (CP: Sejarah Peradaban Islam, PAI-05 — Perkembangan Peradaban Islam di Dunia)
   6. Cinta Tanah Air dan Moderasi Beragama (CP: Al-Qur'an Hadis, PAI-01 — Cinta Tanah Air dan Moderasi Beragama; QS al-Qaṣaṣ/28: 85 dan QS al-Baqarah/2: 143)
   7. Ilmu Kalam (CP: Akidah, PAI-02 — Ilmu Kalam)
   8. Sikap Inovatif dan Etika dalam Berorganisasi (CP: Akhlak, PAI-03 — Sikap Inovatif dan Etika dalam Berorganisasi)
   9. Ijtihad (CP: Fikih, PAI-04 — Ijtihad)
   10. Peran Organisasi Islam di Indonesia (CP: Sejarah Peradaban Islam, PAI-05 — Peran Organisasi Islam di Indonesia)
   Materi tanpa bab khusus di Kelas XII (soal dari CP — tidak ada bab khusus): Ekonomi Syariah dan Wakaf (CP: Fikih, PAI-04).
   Semester: Kelas X Bab 1–5 Ganjil, Bab 6–10 Genap (dinyatakan eksplisit di Daftar Isi Buku X); Kelas XI dan XII Bab 1–5 Ganjil, Bab 6–10 Genap mengikuti pola Buku X — prakata Buku XI dan XII tidak menyatakan pembagian semester secara eksplisit, jadi pemetaan ini masih menunggu konfirmasi ATP sekolah.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 119 TP di `~/workspace/skill-sma-master/rpm-pai/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. Untuk Bab yang memuat dua sub-materi CP, tampilkan keduanya; untuk materi tanpa bab khusus, submaterinya adalah TP dari CP. **Sub-materi CP tanpa bab khusus** (Sumber Hukum Islam dan Wakaf — Kelas X; Ekonomi Syariah dan Wakaf — Kelas XII) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/tabel/timeline/kutipan ayat yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi stimulus. Untuk PAI, stimulus utama adalah teks (ayat, hadis, kasus) dan tabel/timeline — ketiganya dihitung sebagai stimulus fungsional (lihat `references/format-soal.md`).

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level; aturan kutipan ayat dan soal sikap/nilai). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP PAI Fase E/F (Lampiran I BKPDM No. 020 Tahun 2026 jo. CP 046/H/KR/2025, bagian 1.1 — Islam saja; 5 elemen: Al-Qur'an Hadis, Akidah, Akhlak, Fikih, Sejarah Peradaban Islam; PAI-01 s.d. PAI-05) → Buku PAI kelas yang dipilih (X, XI, atau XII) (konten, contoh, gaya soal) → TP dari cache RPM PAI (`~/workspace/skill-sma-master/rpm-pai/references/tp-cache.json`, 119 TP). CP adalah panduan utama. **PAI TIDAK MEMILIKI Buku Panduan Mata Pelajaran** (tidak ada Panduan PAI dalam seri BSKAP 2025) — karena itu tidak ada Pemetaan Materi Esensial dari Panduan; struktur 5 materi mengikuti 5 elemen CP.
- **Soal bukan hafalan:** gaya mengikuti "Penilaian" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (kutipan ayat/hadis, teks kasus, tabel, timeline), bukan pengulangan isi subbab.
- **Stimulus ayat dan hadis:** kutipan ayat Al-Qur'an ditulis lengkap dengan nomor surah dan ayat serta terjemahnya (terjemah resmi Kemenag); redaksi ayat jangan diubah. Soal hafalan/menulis ayat memakai ayat yang benar-benar diajarkan di Bab yang dipilih — lihat `references/bab-cp-map.md`.
- **Soal sikap dan nilai:** PAI menguji sikap/nilai (ikhlas, syukur, toleransi, amanah, peduli, moderasi) lewat studi kasus — kunci jawaban menilai ketepatan sikap berdasarkan dalil/nilai yang dipelajari, bukan opini bebas; pengecoh PG adalah sikap yang keliru menurut ajaran (mis. menyebarkan kabar tanpa tabayun, beribadah karena riya), bukan lelucon. Rubrik esai sikap memakai SOLO (lihat `references/format-soal.md`).
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — stimulus PAI yang utama adalah teks (ayat, hadis, kasus) dan tabel/timeline; gambar orisinal (diagram/timeline terprogram atau ilustrasi skematis, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik dan kunci pengerjaan; setiap gambar punya keterangan; semua kutipan ayat (nomor surah/ayat dan terjemah) dicek ulang terhadap buku/CP; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
