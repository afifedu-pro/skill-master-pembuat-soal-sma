# Pembuat Soal IPA SMA Fase E (Kelas X Terpadu)

## Purpose
Pandu user membuat soal UH, STS, dan SAS IPA SMA Fase E (Kelas X terpadu) lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar, BUKAN SMP Negeri 6 Kendari) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X. (IPA Fase E hanya Kelas X terpadu; tidak ada pilihan kelas lain.)
3. **Bab** — tampilkan bab-bab Buku IPA Kelas X, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas X (Buku Ilmu Pengetahuan Alam untuk SMA/MA Kelas X (Edisi Revisi), Krisdianti, Tjahjadarmawan & Puspaningsih, 2023):
   1. Sistem Pengukuran dalam Kerja Ilmiah (CP gugus 4 — sistem pengukuran dalam kerja ilmiah; IPA-08 Sistem Pengukuran dalam Kerja Ilmiah)
   2. Virus dan Peranannya (CP gugus 2 — peranan virus; IPA-02 Virus)
   3. Struktur Atom: Fakta di Balik Materi (CP gugus 7 — partikel penyusun materi; IPA-06 Partikel Penyusun Materi)
   4. Hukum Dasar Kimia di Sekitar Kita (CP gugus 7 — stoikiometri; IPA-07 Stoikiometri)
   5. Kimia Hijau dalam Pembangunan Berkelanjutan 2030 (TIDAK ada di CP 046 maupun Panduan — materi dari buku saja, IPA-12 Kimia Hijau; dapat dilewati bila sekolah tidak mengajarkannya — soal Bab 5 hanya dibuat bila guru memilihnya secara eksplisit)
   6. Keanekaragaman Makhluk Hidup, Interaksi dan Peranannya di Alam (CP gugus 1 — klasifikasi dan pelestarian keanekaragaman hayati; gugus 2 — peranan bakteri dan jamur; gugus 3 — interaksi antar komponen ekosistem; IPA-01 Keanekaragaman Hayati, IPA-03 Bakteri, IPA-04 Jamur, IPA-05 Ekosistem)
   7. Energi Terbarukan (CP gugus 6 — pemanfaatan energi alternatif; IPA-10 Energi Alternatif)
   8. Perubahan Iklim (CP gugus 8 — konsep IPA untuk mengatasi perubahan iklim; IPA-11 Perubahan Iklim)
   Semester: Bab 1–4 Ganjil, Bab 5–8 Genap (mengikuti urutan bab buku; kata "semester" tidak muncul di buku dan prakata tidak menyatakan pembagian semester secara eksplisit — masih menunggu konfirmasi ATP sekolah).
   **Catatan kasus khusus:** Gerak Dua Dimensi (IPA-09) TIDAK punya bab di buku — ketiga sub-materinya (Gerak dengan Kecepatan Tetap, Gerak dengan Percepatan Tetap, Gerak Parabola) diujikan dari CP/Panduan lewat Langkah 4, bukan dari Bab (lihat `references/bab-cp-map.md`). Kimia Hijau (Bab 5) hanya ada di buku, tidak di CP/Panduan — dapat dilewati.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 111 TP di `~/workspace/skill-sma-master/rpm-ipa-fase-e/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa bab khusus** (Gerak dengan Kecepatan Tetap, Gerak dengan Percepatan Tetap, Gerak Parabola — IPA-09; Konsep Mol dan Perhitungan Stoikiometri, Penyetaraan Persamaan Reaksi dan Pereaksi Pembatas — IPA-07) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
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
- **Sumber kebenaran berlapis:** CP IPA Fase E (046/H/KR/2025, Lampiran II Bagian VII, delapan gugus kompetensi Pemahaman IPA 2.1) → Panduan Mata Pelajaran IPA Fase D dan E 2025 (Pemetaan Materi Esensial Fase E hlm. 36–58 — Materi 15–25; contoh Alur Tujuan Pembelajaran hlm. 72–73) → Buku IPA Kelas X (Edisi Revisi 2023) (konten, contoh, gaya soal) → TP dari cache RPM IPA Fase E (`~/workspace/skill-sma-master/rpm-ipa-fase-e/references/tp-cache.json`, 111 TP). CP adalah panduan utama.
- **Soal bukan hafalan:** gaya mengikuti "Ayo Uji Kemampuan" buku — soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (data/grafik/kasus/gambar), bukan pengulangan isi subbab.
- **Keterampilan proses terintegrasi:** soal harus menguji mengamati, mempertanyakan & memprediksi, merencanakan & melakukan penyelidikan, memproses/menganalisis data, mengevaluasi & refleksi, mengomunikasikan hasil — sesuai CP 2.2; jangan pisahkan keterampilan proses dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (diagram/grafik terprogram atau ilustrasi skematis, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
