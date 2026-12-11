# Format Dokumen Soal — Seni Tari SMA Fase E/F

## Struktur dokumen (urutan isi)
1. **Kop:** Satuan Pendidikan ([Nama Sekolah — jawaban Langkah 0]), Mata Pelajaran (Seni Tari), Kelas (X / XI / XII — Fase E / Fase F),
   Jenis Asesmen (UH / STS / SAS), Semester + Tahun Ajaran (untuk
   STS/SAS), Bab/Unit yang diujikan, Jumlah soal, Bentuk soal, Waktu
   pengerjaan (saran: PG ±2 menit/soal, esai ±10 menit/soal — tuliskan
   totalnya; user boleh koreksi).
2. **Kisi-kisi** (bila dipilih): tabel dengan kolom No | Materi/Submateri |
   TP/Indikator | Level Kognitif (C1–C6) | Bentuk Soal | Nomor Soal.
3. **Naskah soal:** nomor urut 1 s.d. N.
   - **PG:** stem soal (kontekstual, berbasis stimulus bila perlu) + 4 opsi
     jawaban a-d (standar jenjang SMA). Satu opsi benar; pengecoh harus
     masuk akal (kesalahan konsep yang umum), bukan lelucon atau opsi yang
     jelas-jelas salah. Kunci jawaban disebar merata di antara a-d, jangan
     berkumpul pada satu huruf.
   - **Esai:** studi kasus/konteks + perintah yang jelas + ruang jawaban
     (garis secukupnya). Esai memakai taksonomi SOLO untuk rubriknya
     (prastruktural, unistruktural, multistruktural, relasional,
     extended abstract), selaras dengan esai SOLO di dokumen RPM.
   - **Petunjuk umum** di awal naskah: cara menjawab PG dan esai, jumlah soal,
     waktu.
4. **Kunci jawaban** (bila dipilih): PG — nomor + kunci + pembahasan singkat
   (1–2 kalimat: mengapa benar, dan mengapa pengecoh utama salah). Esai —
   jawaban acuan + poin-poin yang dinilai.
5. **Rubrik/pedoman penskoran** (bila dipilih): PG — skor per soal dan total;
   esai — rubrik SOLO per soal dengan deskriptor tiap level dan skornya;
   rumus nilai akhir = (skor diperoleh / skor maksimum) × 100. Jangan
   mencantumkan KKM (bukan kewenangan dokumen ini).

## Aturan level soal
- **Campuran C1–C6 (saran):** ±40% LOTS (C1–C3) dan ±60% HOTS (C4–C6),
  disesuaikan dengan jumlah soal dan dibulatkan secara wajar. Tuliskan
  sebaran level di kisi-kisi.
- **HOTS saja:** 100% C4–C6 (menganalisis, mengevaluasi, mencipta).
- Kata kerja soal harus selaras dengan kata kerja CP (menginterpretasi,
  membandingkan, mengapresiasi, mengevaluasi, mengkritik, merancang,
  mengomposisikan, menciptakan, menyusun, menampilkan) — bukan
  "sebutkan" berulang untuk soal HOTS.
- Soal Seni Tari Fase E/F mencakup 6 materi CP: MAT-01 Makna dan Simbol
  Tari, MAT-02 Karya Tari berdasarkan Pola Garapan, MAT-03 Pertunjukkan
  Tari, MAT-04 Apresiasi Nilai Estetis Tari, MAT-05 Komposisi Tari,
  MAT-06 Manajemen Produksi (lihat `references/bab-cp-map.md`).

## Aturan gambar (otomatis, bukan langkah baru)
- Gambar hanya dibuat bila butir soal menuntut visual. Pemetaan per jenis:
  - **PG:** visual stimulus — diagram desain lantai (denah panggung
    dengan formasi penari dan lintasan gerak), diagram desain level
    (posisi tubuh rendah/sedang/tinggi), tabel data (mis. unsur
    pendukung sebuah pertunjukan, jadwal latihan, susunan kepanitiaan),
    deskripsi pertunjukan tari tertulis sebagai stimulus.
  - **Esai:** deskripsi pertunjukan tari sebagai bahan analisis dan
    apresiasi (jenis gerak, pola lantai, level, iringan, busana,
    suasana), diagram desain lantai/level sebagai bahan perancangan,
    tabel data kasus.
- **Stimulus pertunjukan ditulis sebagai deskripsi, bukan foto:**
  pertunjukan tari tidak bisa dikutip dari buku (rujukan skill ini
  adalah Buku Panduan Guru, bukan Buku Siswa) dan gambar hasil generate
  tidak bisa dijamin ketepatan geraknya — jadi stimulus pertunjukan tari
  ditulis sebagai deskripsi gerak yang rinci: jenis gerak dan pola
  garapannya, pola lantai dan level yang dipakai, iringan musik,
  tata rias dan busana, serta suasana pertunjukan. Murid menjawab
  dari deskripsi itu. Deskripsi harus cukup rinci untuk dijawab
  tanpa menebak, dan tidak boleh membocorkan jawaban (mis. jangan
  menuliskan nama jenis tarinya bila yang ditanyakan adalah jenis
  tari itu).
- **Gambar harus orisinal:** diagram dibuat dari data/konsep
  (terprogram atau digambar). **Ilustrasi umum yang TIDAK memuat data
  (mis. suasana pentas, penonton) boleh dibuat SEMI-KARTUN** seperti
  standar IPA: warna cerah, bentuk jelas dan langsung dikenali,
  shading lembut sederhana, latar putih, gaya buku teks, TANPA teks/label —
  label ditambahkan manual belakangan.
  **Pengecualian — WAJIB presisi/baku, tidak dikartunkan:** semua visual
  yang memuat data atau ukuran, yaitu diagram desain lantai (denah
  panggung, posisi dan formasi penari, lintasan gerak) dan diagram
  desain level (posisi tubuh rendah/sedang/tinggi). Visual semacam ini
  **dibuat TERPROGRAM** (mis. matplotlib atau gambar vektor terprogram),
  bukan digenerate AI, karena posisi, jarak, formasi, dan arah gerak
  harus tepat. Gambar hasil generate AI **TIDAK BOLEH** dipakai untuk
  diagram desain lantai/level — model gambar tidak menjamin posisi
  penari, simetri formasi, atau arah lintasan yang benar. Gambar hasil
  generate AI juga **TIDAK BOLEH** dipakai sebagai stimulus gerak tari
  (pose penari hasil generate tidak bisa diverifikasi kebenarannya
  terhadap deskripsi soal).
  **Jangan mencomot gambar dari PDF buku** (buku terbitan).
- **Gambar asli vs terprogram (aturan 6 Des 2026):** stimulus visual
  yang meniru artefak dunia nyata — poster pertunjukan, suasana
  pentas/penonton, foto produk, komik/ilustrasi naratif — WAJIB
  digambar dengan generate gambar (semi-kartun, sesuai standar mapel
  ini), JANGAN dibuat terprogram dengan PIL/matplotlib (hasilnya tampak
  datar dan palsu). Visual terprogram HANYA untuk yang posisi dan
  formasinya harus persis: diagram desain lantai dan diagram desain
  level. Gambar contoh terprogram yang sudah ada di `references/`
  (desain lantai) TETAP terprogram. Stimulus gerak tari sendiri TETAP
  berupa deskripsi tertulis, BUKAN gambar hasil generate (sudah diatur
  di atas).
- **Ukuran gambar (aturan 6 Des 2026):** stimulus potret (poster, foto, komik) lebar maks 5 cm, rata tengah; bagan/diagram/grafik lanskap lebar maks 13 cm; jangan sisipkan gambar pada ukuran aslinya (native) tanpa batas lebar — gambar hasil generate beresolusi besar akan memenuhi halaman. Turunkan resolusi file gambar ke maks 800 px sisi lebar sebelum disisipkan agar ukuran file dokumen tetap wajar.
- **Lebar kolom tabel (aturan 6 Des 2026):** tabel Kunci Jawaban PG — No 1,2 cm, Kunci 1,5 cm, Pembahasan 13,3 cm; tabel kisi-kisi — No 1,0 cm, Materi/Submateri 4,5 cm, Indikator 5,5 cm, Level 1,2 cm, Bentuk Soal 2,0 cm, Nomor Soal 1,8 cm; tabel memakai fixed layout + autofit mati agar lebar dipatuhi penampil. Lebar tabel 16 cm.
- **Cara membuat visual presisi (DIKUNCI untuk Seni Tari):**
  - Diagram desain lantai/level: TERPROGRAM dari data yang sudah
    diverifikasi (ukuran panggung, koordinat posisi penari, dan
    lintasan gerak ditulis eksplisit sebelum gambar dibuat). Sumbu
    berlabel dan berskala benar; formasi simetris benar-benar simetris
    (koordinat dihitung, bukan diperkirakan); arah lintasan ditandai
    panah.
  - Ilustrasi umum non-data: utamakan GENERATE gambar lewat
    media.generate_image dengan prompt gaya semi-kartun (ilustrasi
    edukasi warna cerah, shading lembut, bentuk jelas dan dikenali,
    latar putih, gaya buku teks, TANPA teks/label — label ditambahkan
    manual belakangan), karena hasil gambar terprogram kadang kurang
    oke. Setiap gambar hasil generate WAJIB dilihat tampilannya
    sebelum masuk dokumen; bila strukturnya meleset, ganti dengan
    gambar terprogram atau deskripsi tertulis.
  - **Verifikasi angka dan posisi sebelum dipakai:** periksa ulang
    setiap angka dan posisi pada gambar terhadap stem soal dan kunci
    (koordinat penari, simetri formasi, arah lintasan, level yang
    digambarkan). Bila ada yang meleset, perbaiki gambarnya — jangan
    memaksakan gambar yang salah angka/posisi.
- **Contoh visual terprogram (patokan, di `references/`):**
  - `contoh-desain-lantai.png` — denah panggung 10 m × 6 m, formasi
    huruf V (5 penari): P1 (5, 5), P2 (4, 3,5), P3 (6, 3,5), P4 (3, 2),
    P5 (7, 2); simetri terhadap x = 5 (P2–P3 dan P4–P5 simetris);
    jarak P1–P2 = jarak P2–P4 = 1,8 m; lintasan P1 maju lurus ke depan
    (garis putus-putus merah dengan panah, dari y = 4,6 ke y = 1,0).
    Semua koordinat ditulis eksplisit dan diverifikasi sebelum dipakai
    sebagai patokan gaya.
  - `contoh-semi-kartun.jpg` — patokan gaya semi-kartun untuk ilustrasi
    umum non-data (warna cerah, bentuk jelas dan langsung dikenali,
    shading lembut sederhana, label garis penunjuk dengan nama bagian).
- **Label gambar TIDAK BOLEH membocorkan jawaban:** label hanya menamai
  bagian dan menyatakan data yang sudah diberikan di stem soal. Jangan
  melabel apa yang ditanyakan soal — mis. jangan melabel nama jenis
  tari yang ditanyakan, fungsi tari yang ditanyakan, atau level yang
  ditanyakan. Label ditambahkan manual (bukan teks hasil AI) agar
  ejaannya 100% benar, lalu tiap gambar dicek tampilannya sebelum
  masuk dokumen.
- Setiap gambar punya keterangan ("Gambar N. ...") dan catatan singkat
  "Ilustrasi dibuat untuk soal ini."
- Bila visual yang dibutuhkan tidak bisa dibuat secara akurat, ganti
  dengan tabel data atau uraian/deskripsi setara dan catat penggantian
  itu di bawah soal — jangan memaksakan gambar yang salah angka/label/posisi.
- User boleh minta "tanpa gambar" kapan saja; bila begitu, semua stimulus
  dialihkan ke tabel/data/deskripsi.

## Aturan rubrik esai (khusus Seni Tari)
- Rubrik esai menilai **proses analisis dan apresiasi**, bukan hanya
  jawaban akhir. Setiap esai dipecah ke dalam unsur yang dinilai,
  contohnya:
  1. **Pengamatan** — menyebutkan unsur tari yang diamati dari stimulus
     dengan benar (jenis gerak, pola lantai, level, iringan, unsur
     pendukung).
  2. **Analisis** — mengelompokkan atau membandingkan unsur tari
     berdasarkan latar belakang budaya, atau mengaitkan unsur utama
     dan pendukung dengan makna tari.
  3. **Penilaian/apresiasi** — menilai kekuatan dan kelemahan karya
     tari atau merefleksikan nilai tari dengan alasan yang merujuk
     pada unsur yang diamati.
  4. **Kesimpulan** — jawaban akhir benar dan ditafsirkan dalam konteks
     soal (mis. kesimpulan tentang jenis, fungsi, atau nilai tari).
- Skor tiap unsur dicantumkan di rubrik; jawaban akhir yang benar tanpa
  alasan hanya mendapat sebagian skor (mis. maksimal skor unsur 4 saja),
  dan jawaban akhir yang salah tetapi analisis awalnya benar tetap
  mendapat skor unsur-unsur yang benar.
- Deskriptor SOLO tiap level tetap dipakai (prastruktural s.d. extended
  abstract), tetapi deskriptornya ditulis dalam bahasa analisis
  tari: mis. level multistruktural = "menyebutkan beberapa unsur tari
  dengan benar tetapi belum menghubungkannya menjadi analisis utuh",
  level relasional = "unsur-unsur tari terhubung dan mengarah ke
  penilaian yang beralasan".
- Contoh kunci pengerjaan esai (benar, terverifikasi): soal "Amatilah
  deskripsi pertunjukan berikut, lalu tentukan jenis tari berdasarkan
  pola garapannya beserta alasannya." Kunci: (1) pengamatan — gerak
  berpola baku turun-temurun, iringan gamelan, busana khas keraton;
  (2) analisis — pola garapan baku dan diwariskan menunjukkan tari
  klasik; (3) kesimpulan — jenis tari berdasarkan pola garapan adalah
  tari klasik, karena geraknya berpola baku dan diwariskan secara
  turun-temurun, bukan gerak rakyat yang bebas maupun kreasi baru.
  Rubrik memberi skor terpisah untuk pengamatan, analisis, dan
  kesimpulan.

## Aturan rubrik karya/penampilan (hanya untuk soal unjuk kerja)
- Dipakai **hanya** bila soal menuntut murid merancang atau menyajikan
  gerak tari kreasi (unjuk kerja), bukan untuk soal tertulis biasa.
- Aspek yang dinilai (sesuaikan dengan perintah soal):
  1. **Kesesuaian gerak dengan jenis dan fungsi tari tradisi** —
     gerak yang dirancang/disajikan merefleksikan jenis dan fungsi
     tari tradisi yang dirujuk.
  2. **Penerapan desain lantai** — formasi dan lintasan gerak jelas,
     sesuai rancangan, dan memanfaatkan ruang pentas.
  3. **Penerapan desain level** — variasi level rendah, sedang, dan
     tinggi dipakai secara bermakna, bukan asal berubah.
  4. **Unsur utama dan pendukung** — gerak, ruang, waktu, dan tenaga
     terkendali; unsur pendukung (musik, properti, tata rias, tata
     busana) mendukung penyajian.
  5. **Ekspresi dan kekompakan** — penghayatan gerak dan kekompakan
     antarpenari (untuk penyajian kelompok).
- Tiap aspek memakai skala 1–4 dengan deskriptor tiap skor; total skor
  dikonversi ke nilai dengan rumus yang sama (skor diperoleh / skor
  maksimum × 100). Rubrik ini dicantumkan di dokumen sebagai lampiran
  rubrik, terpisah dari rubrik SOLO esai tertulis.

## Aturan persentase soal bergambar (langkah 9)
- Persentase dihitung dari jumlah soal. Yang dihitung adalah stimulus
  FUNGSIONAL: deskripsi pertunjukan tari/gerak, diagram desain
  lantai/level, atau tabel data yang wajib dibaca untuk menjawab.
  Gambar hiasan tidak dihitung dan tidak boleh dipakai untuk menggenapi
  persen.
- Distribusi: prioritaskan soal HOTS (C4-C6) dan soal interpretasi data;
  usahakan PG maupun esai mendapat visual (visual esai = deskripsi
  pertunjukan/data/diagram desain lantai/level).
- Pembulatan: bila persen x jumlah soal bukan bilangan bulat, bulatkan ke
  soal terdekat.
- 100%: semua soal memakai stimulus visual. Bila satu konsep tidak bisa
  divisualkan secara bermakna, ganti dengan tabel data atau deskripsi
  setara — jangan memaksakan gambar yang tidak relevan.
- 0% (tanpa gambar): semua stimulus dialihkan ke tabel/data/uraian.
- Tabel data dihitung sebagai visual: tabel adalah stimulus literasi yang
  sah, dan sering lebih akurat daripada gambar untuk data numerik.

## Aturan layout naskah
- Nomor soal memakai Number List Word asli (decimal, satu list berlanjut
  1-40 melewati pemisah Bagian A/B) dan opsi memakai Letter List Word asli
  (a-d, huruf kecil, lowerLetter, restart di tiap soal) — JANGAN mengetik
  nomor/huruf secara manual seperti "1." atau "a." di teks soal, karena
  nomor ketikan tidak punya hanging indent dan mudah berantakan saat
  dokumen diedit.
- RESTART OPSI WAJIB: tiap kelompok opsi satu soal memakai numId BARU
  (lowerLetter) dengan restart dari 1
  (`<w:lvlOverride ilvl="0"><w:startOverride w:val="1"/></w:lvlOverride>`) —
  numId baru saja TIDAK CUKUP; tanpa startOverride=1 opsi soal berikutnya
  tampil menyambung (e–h, dst.) di render.
- Spasi: stem soal space_before 8pt dan space_after 2pt; opsi tanpa spasi
  antarbaris sehingga daftar opsi tampak rapat.
- List memakai hanging indent dengan patokan alignment: angka soal di
  margin (0), teks soal di 360 twips (rapat, cukup untuk nomor dua digit);
  huruf opsi tepat di bawah huruf pertama teks soal (360 twips), teks opsi
  di 720 twips. Dengan begitu baris lanjutan soal/opsi sejajar di bawah
  teksnya masing-masing tanpa jarak nomor-teks yang kelebaran.
- Aturan yang sama berlaku untuk sub-perintah esai (a), (b), (c) — ditulis
  manual dengan hanging indent yang sama (huruf 360 twips, teks 720 twips).

## Aturan mutu (wajib sebelum kirim)
- Setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi
  yang ada; setiap esai punya rubrik; setiap gambar punya keterangan.
- Tidak ada placeholder ("dan seterusnya", "soal disesuaikan", titik-titik
  untuk semester/tahun ajaran).
- Bahasa Indonesia yang baku dan sopan; istilah ilmiah konsisten dengan buku
  (gunakan "Murid" sesuai gaya dokumen soal skill ini).
- Soal harus bisa dijawab dari materi Bab/Unit yang dipilih + stimulus yang
  diberikan — jangan menguji materi di luar cakupan yang dipilih.
- Kertas F4; font Cambria seluruh dokumen (mengikuti standar layout RPM
  AfifEdu yang berlaku untuk dokumen soal SMA ini).
