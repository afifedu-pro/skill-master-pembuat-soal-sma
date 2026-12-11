# Pembuat Soal Informatika SMA

## Purpose
Pandu user membuat soal UH, STS, dan SAS Informatika SMA Fase E dan F lewat chat dengan pilihan angka (bukan tombol, karena widget tidak tampil di WhatsApp), lalu hasilkan dokumen Word (.docx) berisi kisi-kisi, naskah soal, kunci jawaban, dan rubrik/pedoman penskoran. Skill ini berdiri sendiri, terpisah dari skill RPM.

## Workflow

**Langkah 0 — Identitas guru (sekali di awal sesi, sebelum Langkah 1):** sebelum memulai alur 9 langkah, tanyakan SEKALI dengan santai, satu per satu: (1) nama lengkap guru beserta gelar, (2) NIP atau NIPPPK — isi salah satu sesuai status kepegawaian (NIP untuk PNS, NIPPPK untuk PPPK; boleh dikosongkan bila tidak ada), (3) nama sekolah — tanyakan dengan kalimat ini persis: "Bapak atau Ibu teman satu sekolahnya Herwin Hamid yah? :D" — bila jawabannya ya, ingatkan bahwa Pak Herwin mengajar di SMP Negeri 6 Kendari, lalu tanyakan nama SMA-nya (sekolah SMA tempat guru mengajar) dan kota; bila bukan, tanyakan nama sekolahnya, lalu (4) kota untuk blok tanda tangan, (5) nama folder Google Drive untuk menyimpan soal (default "Soal"). Pakai jawaban itu di seluruh dokumen dan di semua soal dalam sesi ini — kop memakai nama sekolah jawaban (3), blok tanda tangan memakai "[Kota], [tanggal]" / "Guru Mata Pelajaran" / "[Nama Guru, Gelar]" / label nomor induk mengikuti jawaban (2) — "NIP. [nomor]" bila yang diberikan NIP, "NIPPPK. [nomor]" bila yang diberikan NIPPPK, baris ini dihapus bila keduanya kosong — dari jawaban (1), (2), dan (4), dan penyerahan ganda memakai folder jawaban (5). Jangan memakai nama sekolah/guru bawaan selain jawaban guru itu sendiri — skill ini tidak mengunci identitas siapa pun. Bila guru sudah pernah menjawab di sesi sebelumnya, pakai jawaban yang tersimpan dan jangan tanyakan lagi; tanyakan ulang hanya bila guru meminta ganti identitas.

Jalankan 9 langkah berurutan. Setiap langkah: beri nomor pilihan, minta user balas dengan angka. Jangan menanyakan dua langkah sekaligus. Nomor langkah WAJIB konsisten 1–9 seperti daftar di bawah — jangan menyisipkan langkah bernomor tambahan di tengah alur. Pemicu: user mengetik "Buatkan soal".

1. **Jenis asesmen** — 1: Ulangan Harian (UH), 2: Sumatif Tengah Semester (STS), 3: Sumatif Akhir Semester (SAS). Bila yang dipilih STS/SAS, tanyakan semester (masih bagian langkah ini, bukan langkah baru): 1: Ganjil, 2: Genap. Tahun ajaran mengikuti tahun ajaran berjalan saat dokumen dibuat; user boleh mengoreksi.
2. **Kelas** — 1: Kelas X (Fase E), 2: Kelas XI (Fase F), 3: Kelas XII (Fase F). (Informatika Fase E hanya Kelas X; Fase F Kelas XI dan XII.)
3. **Bab** — tampilkan bab-bab Buku Informatika kelas yang dipilih, dengan pemetaan materi CP di samping nama bab (lihat `references/bab-cp-map.md`). Satuan pilih adalah **Bab**, bukan nama materi CP. UH: pilih 1 bab. STS/SAS: pilih bab-bab yang SUDAH diajarkan, angka dipisah koma atau titik — langkah ini WAJIB ditanyakan; jangan asumsikan urutan Bab dan jangan asumsikan semua bab sudah diajarkan.
   Daftar Bab Kelas X (Buku Informatika untuk SMA/MA/SMK/MAK Kelas X (Edisi Revisi), 2023):
   1. Data, Informasi, dan Validasinya (CP Fase E 2.2 Literasi Digital — mesin pencari, ekosistem periksa fakta, membaca lateral; INF-03; dan CP 2.1 — data berkualitas; INF-04 Pengolahan Data)
   2. Algoritma dan Struktur Data (CP Fase E 2.1 Berpikir Komputasional — struktur data dan algoritma standar, pseudocode; INF-02)
   3. Teknologi dan Budaya Digital (CP Fase E 2.1 — model komputer Von Neumann, sistem operasi; INF-01; dan CP 2.2 — perangkat pengolah dokumen/lembar kerja/presentasi, produksi konten, HAKI, profesi, digitalisasi budaya; INF-03, INF-05)
   4. Keamanan dan Manajemen Informasi (CP Fase E 2.2 — keamanan dasar jaringan, konfigurasi privasi akun; INF-03)
   Daftar Bab Kelas XI (Buku Informatika untuk SMA/MA Kelas XI (Edisi Revisi), 2024):
   1. Informasi Digital (CP Fase F 3.2 Literasi Digital — riset mesin pencari, verifikasi teks/gambar/video, membaca lateral, UU ITE dan UU PDP; INF-11, INF-12)
   2. Analisis Data (CP Fase F 3.3 Analisis Data — sumber data terbuka, olah data bervolume besar, keputusan dan prediksi; INF-13)
   3. Strategi Algoritmik, Desain Struktur Data, dan Analisis Solusi (CP Fase F 3.1 Berpikir Komputasional dan 3.4 Algoritma dan Pemrograman — strategi algoritmik, struktur data kompleks, alur proses pengembangan; INF-06, INF-07, INF-08)
   4. Pengembangan Kemampuan Berpikir Komputasional dan Implementasi Algoritma (CP Fase F 3.4 — menerapkan strategi algoritmik, program terstruktur/modular, App Inventor; INF-07, INF-08)
   5. Merancang Jaringan Komputer dan Konfigurasi Keamanannya (CP Fase F 3.1 — model dan topologi jaringan, transmisi data, instalasi, troubleshooting, keamanan jaringan; INF-09)
   Daftar Bab Kelas XII (Buku Informatika untuk SMA/MA Kelas XII, 2022 — pemetaan ke CP 046 bersifat tematis, lihat `references/bab-cp-map.md`):
   1. Informatika Sekarang dan Masa Depan (tematis CP 3.2/3.3 — komputasi awan, INF-10; big data dan kecerdasan artifisial, INF-13)
   2. Sistem Komputer (tematis — konteks sistem komputer/embedded untuk IoT; INF-08)
   3. Berpikir Komputasional dan Algoritma Pemrograman (tematis CP 3.4 — pemrograman perangkat IoT dengan Arduino; INF-08)
   4. Jaringan Komputer dan Internet (tematis CP 3.2 — keamanan siber, tata kelola data dan keamanan database; INF-10; pendalaman dari Bab 5 Kelas XI)
   5. Dampak Sosial Informatika (tematis CP 3.2 — dampak sosial informatika dan media sosial; INF-12)
   6. Praktik Lintas Bidang (tematis CP 3.1 — wadah proyek peluncuran dan penyempurnaan produk digital; INF-06)
   Semester (asumsi urutan bab, menunggu konfirmasi ATP sekolah): Kelas X Bab 1–2 Ganjil, Bab 3–4 Genap; Kelas XI Bab 1–2 Ganjil, Bab 3–5 Genap; Kelas XII Bab 1–3 Ganjil, Bab 4–6 Genap.
4. **Submateri/TP yang diujikan** — tampilkan submateri dari bab terpilih (lihat `references/bab-cp-map.md`; TP lengkap 171 TP di `~/workspace/skill-sma-master/rpm-informatika/references/tp-cache.json`). UH: user pilih submateri (angka dipisah koma atau titik). STS/SAS: OTOMATIS semua submateri dari bab terpilih; user boleh mengurangi (kirim angka yang dipakai saja) atau "ok" untuk memakai semua. **Sub-materi CP tanpa bab khusus** (Kualitas, pemeliharaan, dan penyempurnaan program — INF-08; Merancang kebutuhan sistem komputer — INF-09; Mengkreasi konten digital dengan peralatan dan metode yang bervariasi — INF-11; Teknologi digital dalam demokrasi, Pengelolaan kata sandi dan autentikasi dua langkah beragam moda, Platform lokapasar, perbankan digital, dan dompet digital — INF-12; serta bagian "menyaring konten negatif" dari INF-05) boleh ditambahkan di langkah ini dengan menyebutkan namanya — soal disusun dari CP/Panduan, bukan dari bab buku, dan dokumen tidak mengarang Bab yang tidak ada.
5. **Jumlah soal** — 1: 10 soal, 2: 15 soal, 3: 20 soal, 4: 25 soal, 5: 30 soal; atau user ketik jumlah sendiri.
6. **Bentuk soal** — 1: Pilihan Ganda saja, 2: Esai saja, 3: Campuran PG + esai. Bila campuran, tanyakan komposisinya (masih bagian langkah ini, bukan langkah baru): contoh `15 PG + 5 esai`, atau "ok" untuk komposisi saran (proporsional ±75% PG dan ±25% esai, dibulatkan).
7. **Level soal** — 1: Campuran C1–C6 ⭐ (saran; dominasi HOTS C4–C6 sesuai gaya buku), 2: HOTS saja (C4–C6). User balas angka atau "ok" untuk memakai yang disarankan.
8. **Kelengkapan** — "ok" = paket lengkap: kisi-kisi + naskah soal + kunci jawaban + rubrik/pedoman penskoran. Atau user pilih yang dibutuhkan saja, angka dipisah koma atau titik: 1 kisi-kisi, 2 naskah soal, 3 kunci jawaban, 4 rubrik/pedoman penskoran. Nama sekolah memakai jawaban Langkah 0 — jangan tanyakan lagi.
9. **Soal bergambar** — berapa persen soal yang memakai stimulus visual: 1: 25%, 2: 50% ⭐ (saran), 3: 75%, 4: 100% (semua soal bergambar); atau user ketik persen sendiri, termasuk 0 untuk tanpa gambar. Yang dihitung adalah stimulus FUNGSIONAL — gambar/diagram/grafik/tabel data/potongan kode atau algoritma yang WAJIB dibaca untuk menjawab, bukan gambar hiasan. Persen dihitung dari jumlah soal (langkah 5); bila tidak habis dibagi, bulatkan ke soal terdekat. Visual diprioritaskan untuk soal HOTS dan soal interpretasi data.

**Mode cepat:** bila user mengirim semua parameter sekaligus dalam satu pesan (jenis asesmen, kelas, bab, submateri, jumlah soal, bentuk soal, level, kelengkapan, persentase soal bergambar), langsung buat dokumen tanpa mengulang langkah-langkah. Identitas guru tetap ditanyakan sekali di Langkah 0 bila belum dijawab di sesi ini. Bila ada parameter yang hilang atau jumlah angka tidak cocok, tanyakan HANYA parameter yang kurang itu, jangan mengulang dari langkah 1.

## Output Contract
- Setelah semua parameter lengkap, buat dokumen Word (.docx) — langsung (mis. via python-docx agar tabel dan gambar terkendali) atau via `artifact.create_file` (kind `document`).
- Isi dokumen mengikuti `references/format-soal.md` (kisi-kisi, naskah soal, kunci jawaban, rubrik/pedoman penskoran; aturan gambar; aturan PG/esai; aturan level). Kop memakai nama sekolah dari jawaban Langkah 0.
- Kirim file ke user sebagai lampiran.
- **Penyerahan ganda (wajib):** selain lampiran di chat, unggah file docx yang sama ke Google Drive user di folder **"Soal"** (atau nama folder yang dipilih di Langkah 0; cari folder lewat konektor Google Drive; bila belum ada, buatkan). Setelah unggahan berhasil, sampaikan tautan Drive-nya ke user. Ikuti alur persetujuan upload yang berlaku.

## Operating Rules
- **Interupsi di tengah alur:** bila user mengirim pesan yang bukan jawaban langkah (mis. sapaan "halo" atau pesan nyasar), JANGAN menanyakan "mau lanjut atau ada yang lain?" — langsung ulangi LANGKAH TERAKHIR yang belum terjawab, dengan redaksi judul langkah dan label pilihan yang PERSIS SAMA seperti di Workflow (mis. tetap "Bab", jangan diganti "Materi").
- Semua pilihan user cukup dijawab dengan angka — jangan minta ketikan panjang kecuali komposisi campuran dan jumlah kustom.
- **Sumber kebenaran berlapis:** CP Informatika Fase E–F (046/H/KR/2025, Lampiran II Bagian XI — Fase E butir 2.1–2.2, Fase F butir 3.1–3.4) → Panduan Mata Pelajaran Informatika Fase D–F 2025 (Revisi 3, 12 Sep 2025, 146 hlm; Pemetaan Materi Esensial) → Buku Informatika kelas yang dipilih (X, XI, atau XII) (konten, contoh, gaya soal) → TP dari cache RPM Informatika (`~/workspace/skill-sma-master/rpm-informatika/references/tp-cache.json`, 171 TP, INF-01 s.d. INF-13). CP adalah panduan utama.
- **Soal bukan hafalan:** soal pengembangan berpikir tingkat tinggi, kontekstual, berbasis stimulus (data/grafik/kasus/potongan kode/diagram alir), bukan pengulangan isi subbab.
- **Keterampilan proses terintegrasi:** soal harus menguji berpikir komputasional (dekomposisi, abstraksi, pengenalan pola, algoritma) dan literasi digital — jangan pisahkan keterampilan proses dari kognitif.
- **Gambar:** persentase dipilih di langkah 9; aturan di `references/format-soal.md` — gambar orisinal (diagram alir/struktur data terprogram atau ilustrasi skematis, label diverifikasi), BUKAN comotan dari PDF buku. User boleh minta "tanpa gambar" (0%).
- **Verifikasi sebelum kirim:** ekstrak teks docx jadi dan periksa — setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi yang ada; setiap esai punya rubrik; setiap gambar punya keterangan; tidak ada placeholder ("dan seterusnya", "soal disesuaikan", "...." untuk semester/tahun ajaran).
- Jangan membuat placeholder atau menyingkat soal; dokumen harus siap pakai (siap cetak/ujian).
- File skill ini juga tersimpan di folder Drive paket master (salinan SKILL.md + referensi); bila skill diubah, perbarui salinan Drive-nya.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the Soal folder and uploading the finished docx for dual delivery, and for keeping the Skill Master Pembuat Soal folder copy current.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
