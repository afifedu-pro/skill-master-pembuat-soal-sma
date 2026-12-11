# Pembuat Soal Bahasa Indonesia SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Bahasa Indonesia SMA Fase E dan F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu TANYAKAN nama SMA tempat guru itu mengajar (sekolah SMA tempat guru mengajar) dan kota — JANGAN memakai SMP Negeri 6 Kendari sebagai nama sekolah; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F).
3. **Bab** — tampilkan bab-bab Buku Bahasa Indonesia kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas X (Buku Bahasa Indonesia untuk SMA/SMK/MA/MAK Kelas X (Edisi Revisi), 2023):
   1. Bab I — Mengungkap Fakta Alam secara Objektif (CP: BIN-01 Teks Laporan Hasil Observasi)
   2. Bab II — Mengungkapkan Kritik Lewat Humor (CP: BIN-02 Teks Anekdot dan Teks Eksposisi)
   3. Bab III — Menyusuri Kisah Lintas Zaman (CP: BIN-03 Hikayat dan Cerpen)
   4. Bab IV — Belajar Menjadi Negosiator Ulung (CP: BIN-04 Teks Negosiasi)
   5. Bab V — Memetik Keteladanan dari Biografi Tokoh Inspiratif (CP: BIN-05 Teks Biografi)
   6. Bab VI — Berkarya dan Berekspresi Melalui Puisi (CP: BIN-06 Puisi, Teks Diskusi, dan Resensi)
   Daftar entri Kelas XI — **TIDAK ADA Buku Siswa Kelas XI** (tidak ada di katalog SIBI; dicek ulang 10 Des 2026). Satuan pilih Kelas XI adalah 4 entri materi CP, soal disusun dari CP/Panduan — BUKAN Bab buku, dan dokumen tidak boleh mengarang Bab yang tidak ada:
   1. Teks Berita (CP: BIN-07 — 4 sub-materi, 14 TP; tidak ada bab khusus — soal dari CP)
   2. Puisi (CP: BIN-08 — 3 sub-materi, 10 TP; tidak ada bab khusus — soal dari CP)
   3. Teks Argumentasi, Opini, dan Ulasan Kritis (CP: BIN-09 — 4 sub-materi, 13 TP; tidak ada bab khusus — soal dari CP)
   4. Teks Naratif (CP: BIN-10 — 3 sub-materi, 10 TP; tidak ada bab khusus — soal dari CP)
   Daftar Bab Kelas XII (Buku Bahasa Indonesia untuk SMA/MA/SMK/MAK Kelas XII (Edisi Revisi), 2025):
   1. Bab 1 — Mengomunikasikan Informasi Penting tentang Pendidikan dan/atau Pekerjaan (CP: BIN-11 Surat Resmi)
   2. Bab 2 — Meningkatkan Produktivitas Melalui Gaya Hidup Sehat, Aktif, dan Seimbang (CP: BIN-12 Teks Prosedur Kompleks)
   3. Bab 3 — Menciptakan Lingkungan Sekolah Aman dan Nyaman (CP: BIN-13 Novel)
   4. Bab 4 — Menerapkan Kecerdasan Artifisial dalam Kehidupan Modern (CP: BIN-14 Teks Eksplanasi Kompleks)
   5. Bab 5 — Mengungkapkan Kekaguman tentang Kearifan Lokal (CP: BIN-15 Teks Esai)
   Semester: Kelas X Bab I–III Ganjil, Bab IV–VI Genap; Kelas XI BIN-07, BIN-08 Ganjil, BIN-09, BIN-10 Genap; Kelas XII Bab 1–2 Ganjil, Bab 3–5 Genap (semuanya mengikuti urutan bab/materi; tidak satu pun buku menyatakan pembagian semester secara eksplisit — konfirmasi ke ATP sekolah).
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab/entri terpilih (lihat `references/bab-cp-map.md`; TP lengkap 189 TP di `~/workspace/skill-sma-master/rpm-bahasa-indonesia/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab/entri terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa bab khusus** (seluruh Kelas XI: BIN-07 s.d. BIN-10) diujikan dari CP/Panduan — soal disusun dari CP/Panduan, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/poster/komik/tabel data yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi teks multimodal (iklan, komik, buku bergambar). **Catatan Bahasa Indonesia:** stimulus utama mapel ini adalah TEKS — kutipan teks utuh (laporan hasil observasi, anekdot, hikayat, cerpen, negosiasi, biografi, puisi, berita, argumentasi, naratif, surat resmi, prosedur, novel, eksplanasi, esai) BUKAN gambar, sehingga persentase di langkah ini hanya menghitung visual non-teks; soal berbasis kutipan teks tetap dihitung sebagai soal berbasis stimulus walau tanpa gambar.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan teks stimulus; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Bahasa Indonesia Fase E dan F (046/H/KR/2025, Lampiran II Bagian III.1; elemen: Menyimak, Membaca dan Memirsa, Berbicara dan Mempresentasikan, Menulis) → Panduan Mata Pelajaran Bahasa Indonesia Fase A–F dan Fase F Tingkat Lanjut 2025 (Revisi 3, 162 hlm; Pemetaan Materi Esensial + contoh ATP Fase E hlm. 94–95 dan Fase F hlm. 96–98) → Buku Bahasa Indonesia kelas yang dipilih (X atau XII; Kelas XI tidak punya Buku Siswa) (konten, contoh, gaya soal) → TP dari cache RPM Bahasa Indonesia (`~/workspace/skill-sma-master/rpm-bahasa-indonesia/references/tp-cache.json`, 189 TP). CP adalah panduan utama.
- **Soal bukan hafalan:** gaya mengikuti "Uji Kompetensi" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus teks (kutipan utuh), bukan pengulangan isi subbab.
- **Teks stimulus dikutip utuh:** setiap soal membaca-memirsa memakai kutipan teks lengkap (laporan hasil observasi, anekdot, hikayat, cerpen, negosiasi, biografi, puisi, berita, argumentasi, naratif, surat resmi, prosedur kompleks, novel, eksplanasi kompleks, esai) dengan sumbernya; soal harus bisa dijawab dari teks itu + materi bab, bukan dari ingatan murid tentang isi buku. Teks stimulus ditulis ASLI untuk soal ini (bukan menyalin teks buku kata per kata) kecuali kutipan pendek yang memang perlu — lihat `references/format-soal.md`.
- **Soal menyimak dalam asesmen tertulis:** naskah simakan TIDAK dicetak di naskah murid — guru membacakannya (2 kali) saat ujian; transkrip lengkap dicantumkan pada bagian "Naskah Simakan (untuk guru)" di akhir dokumen, sesudah rubrik. Bila user meminta soal menyimak tanpa pembacaan guru, ubah butirnya menjadi soal membaca-memirsa dengan teks yang sama dan catat perubahan itu.
- **Esai menulis menuntut produk teks:** esai Menulis meminta murid MENGHASILKAN teks (menulis berita, teks prosedur, resensi, puisi, teks argumentasi, teks naratif, surat resmi, teks eksplanasi, esai, dan sejenisnya), bukan hanya menguraikan — kunci esai berupa teks acuan + poin-poin yang dinilai, dan rubriknya analitik (isi, struktur/organisasi, kebahasaan/diksi, ejaan dan tanda baca, kreativitas) — lihat `references/format-soal.md`.
- **Esai TANPA garis jawaban (khusus Bahasa Indonesia):** naskah soal TIDAK berisi garis jawaban untuk esai apa pun; esai dijawab di lembar jawaban terpisah, dan Petunjuk Umum di naskah WAJIB menyebutkannya — lihat `references/format-soal.md`.
- **Keterampilan berbahasa terintegrasi:** satu Bab menguji keempat elemen sekaligus (menyimak, membaca dan memirsa, berbicara dan mempresentasikan, menulis) sesuai isi Bab; soal berbicara/mempresentasikan dalam asesmen tertulis diuji lewat naskah pidato/diskusi yang disiapkan murid secara tertulis atau lewat tugas lisan terpisah yang dicatat di rubrik — jangan menguji keterampilan lisan dengan PG hafalan.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — stimulus utama Bahasa Indonesia adalah teks; gambar hanya untuk stimulus visual fungsional (poster iklan, komik/buku bergambar, tabel data, bagan struktur teks), dibuat orisinal (bukan comotan dari PDF buku). User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik dan kunci pengerjaan/teks acuan; setiap gambar punya keterangan; setiap kutipan teks stimulus lengkap dan sumbernya tercantum; semua jawaban bisa diperoleh dari stimulus yang diberikan; tidak ada bagian yang dikosongkan atau disingkat ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat bagian kosong atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
