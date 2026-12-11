# Format Dokumen Soal — Informatika SMA Fase E–F

## Struktur dokumen (urutan isi)
1. **Kop:** Satuan Pendidikan ([Nama Sekolah — jawaban Langkah 0]), Mata Pelajaran (Informatika), Kelas (X — Fase E / XI / XII — Fase F), Jenis Asesmen (UH / STS / SAS),
   Semester + Tahun Ajaran (untuk STS/SAS), Bab/Materi yang diujikan, Jumlah
   soal, Bentuk soal, Waktu pengerjaan (saran: PG ±2 menit/soal, esai ±10
   menit/soal — tuliskan totalnya; user boleh koreksi).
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
     Esai Informatika menuntut **penalaran yang ditunjukkan langkah demi
     langkah**: murid menuliskan analisis kasus (apa yang diketahui dan
     ditanya), penerapan fondasi berpikir komputasional yang relevan
     (dekomposisi/abstraksi/pola/algoritma), penelusuran atau langkah
     penyelesaian yang berurutan, dan kesimpulan/keputusan beserta
     alasannya.
   - **Petunjuk umum** di awal naskah: cara menjawab PG dan esai, jumlah soal,
     waktu. Untuk esai, cantumkan petunjuk "Tuliskan langkah penalaran
     secara berurutan; jawaban akhir tanpa langkah tidak mendapat skor penuh."
4. **Kunci jawaban** (bila dipilih): PG — nomor + kunci + pembahasan singkat
   (1–2 kalimat: mengapa benar, dan mengapa pengecoh utama salah — sebutkan
   kesalahan yang diwakili pengecoh itu, mis. "pengecoh b adalah hasil bila
   murid menelusur stack sebagai antrean/FIFO, bukan tumpukan/LIFO").
   Esai — **kunci pengerjaan lengkap langkah demi langkah** (bukan hanya
   jawaban akhir): analisis kasus, penerapan fondasi berpikir
   komputasional, penelusuran langkah demi langkah (termasuk isi
   stack/tree/graph pada tiap langkah bila relevan), kesimpulan beserta
   alasannya — beserta poin-poin yang dinilai di tiap langkah.
5. **Rubrik/pedoman penskoran** (bila dipilih): PG — skor per soal dan total;
   esai — rubrik SOLO per soal dengan deskriptor tiap level dan skornya,
   **dengan skor yang menilai langkah penalaran, bukan hanya hasil
   akhir** (lihat "Aturan rubrik esai" di bawah); rumus nilai akhir =
   (skor diperoleh / skor maksimum) × 100. Jangan mencantumkan KKM (bukan
   kewenangan dokumen ini).

## Aturan level soal
- **Campuran C1–C6 (saran):** ±40% LOTS (C1–C3) dan ±60% HOTS (C4–C6),
  disesuaikan dengan jumlah soal dan dibulatkan secara wajar. Tuliskan
  sebaran level di kisi-kisi.
- **HOTS saja:** 100% C4–C6 (menganalisis, mengevaluasi, mencipta).
- Kata kerja soal harus selaras dengan kata kerja CP (menganalisis,
  mengevaluasi, menerapkan, merancang, memprediksi) — bukan "sebutkan"
  berulang untuk soal HOTS.
- Soal Informatika SMA mencakup 13 materi CP: INF-01 Pemodelan dan
  Simulasi, INF-02 Konsep dan Implementasi Struktur Data Dasar, INF-03
  Komunikasi, Kolaborasi dan Keamanan Digital, INF-04 Pengolahan Data,
  INF-05 Aspek Hukum dan Profesi (Fase E, Kelas X); INF-06 Proses
  Rekayasa, INF-07 Strategi Algoritmik, INF-08 Struktur Data dan
  Pemrograman Lanjut, INF-09 Sistem dan Keamanan Jaringan Komputer,
  INF-10 Keamanan Siber dan Tata Kelola Data, INF-11 Literasi Informasi
  Lanjut, INF-12 Keamanan, Hukum, dan Demokrasi Digital, INF-13
  Pengolahan Data Bervolume Besar (Fase F, Kelas XI–XII) — lihat
  `references/bab-cp-map.md`.

## Aturan stimulus kode/algoritma (khusus Informatika)
- **Potongan kode, pseudocode, dan algoritma dicetak sebagai TEKS, bukan
  gambar.** Tulis dalam font monospace (mis. Consolas/Courier New),
  ukuran 10–11pt, di dalam kotak/paragraph berbayang tipis, dengan
  nomor baris bila lebih dari 5 baris. Penomoran baris memudahkan murid
  merujuk langkah ("pada baris 3 ...") dan memudahkan kunci membahasnya.
- **Pseudocode memakai kosakata terbatas yang konsisten** dengan buku:
  `MULAI`, `BACA`, `TAMPILKAN`, `JIKA ... MAKA ...`, `SELAMA ...`,
  `ULANGI`, `SELESAI`; operator `mod` untuk sisa bagi; penugasan
  dengan `=` atau `←` (pilih satu dan konsisten di seluruh dokumen).
  Jangan memakai sintaks bahasa pemrograman tertentu (Python, C, dan
  sejenisnya) sebagai stimulus — kecuali soal IoT Kelas XII Bab 3,
  yang bukunya memakai bahasa C Arduino; di sana pun guru dapat
  mengganti bahasa sesuai perangkat sekolah (CP 046 tidak menyebut
  bahasa tertentu).
- **Program blok (App Inventor) ditulis sebagai daftar langkah
  bernomor dalam teks** (mis. "1. ketika tombol diklik; 2. baca isi
  kotak teks; 3. ..."), bukan tangkapan layar blok dan bukan gambar
  hasil generate — tangkapan layar buku tidak boleh dicomot, dan
  gambar blok hasil generate tidak menjamin urutan blok yang benar.
- **Diagram alir (flowchart)** yang dipakai sebagai stimulus WAJIB dibuat
  terprogram (lihat "Aturan gambar" di bawah) — bukan digambar tangan
  bebas, bukan generate AI. Simbol baku: terminator (oval), proses
  (persegi), input/output (jajar genjang), keputusan (belah ketupat),
  panah alir berlabel Ya/Tidak.
- **Setiap stimulus kode/alur WAJIB ditelusur ulang sebelum dipakai:**
  jalankan penelusuran (tracing) langkah demi langkah di atas kertas
  (atau dengan eksekusi mental yang dicatat), tulis tabel penelusuran
  (nilai variabel / isi stack / posisi simpul pada tiap langkah) di
  draf kerja, dan pastikan keluaran pada kunci sama dengan hasil
  telusur itu. Soal yang keluarannya tidak bisa diperoleh dari stimulus
  yang diberikan tidak boleh dipakai.

## Aturan gambar (otomatis, bukan langkah baru)
- Gambar hanya dibuat bila butir soal menuntut visual. Pemetaan per jenis:
  - **PG:** visual stimulus — diagram alir (flowchart), chart/diagram
    data (batang, garis, lingkaran), tabel data, struktur data
    (tumpukan/stack, pohon/tree, graf/graph), skema sistem komputer
    atau jaringan (komponen, node/link, topologi).
  - **Esai:** data/chart/tabel/diagram kasus sebagai bahan analisis
    (mis. chart hasil survei, tabel data penjualan, diagram alir
    proses, struktur tree/graf suatu kasus, tangkapan layar antarmuka
    aplikasi sebagai kasus).
- **Gambar harus orisinal:** diagram dan chart dibuat dari data/konsep
  (terprogram atau digambar). **Ilustrasi umum yang TIDAK memuat data
  (mis. suasana kelas, murid memakai laptop, pemandangan) boleh dibuat
  SEMI-KARTUN** seperti standar mapel lain: warna cerah, bentuk jelas
  dan langsung dikenali, shading lembut sederhana, latar putih, gaya
  buku teks, TANPA teks/label — label ditambahkan manual belakangan
  (lihat references/contoh-semi-kartun.jpg).
  **Pengecualian — WAJIB presisi/baku, tidak dikartunkan:** semua visual
  yang memuat data atau struktur, yaitu diagram alir, chart (batang,
  garis, lingkaran), tabel data, struktur data (stack, tree, graph),
  dan skema sistem komputer/jaringan. Visual semacam ini **dibuat
  TERPROGRAM** (mis. matplotlib atau gambar vektor terprogram), bukan
  digenerate AI, karena alur, angka, skala, dan keterhubungan
  simpulnya harus tepat. Gambar hasil generate AI **TIDAK BOLEH**
  dipakai untuk diagram alir/struktur data/chart — model gambar tidak
  menjamin alur logika, isi stack, atau keterhubungan graph yang benar.
  **Ilustrasi medis/anatomi (bila muncul) memakai patokan
  semi-realistis, bukan semi-kartun.**
  **Jangan mencomot gambar dari PDF buku** (buku terbitan).
- **Gambar asli vs terprogram (aturan 6 Des 2026):** stimulus visual
  yang meniru artefak dunia nyata — poster iklan, foto produk,
  suasana/latar, komik/ilustrasi naratif, tangkapan layar antarmuka
  aplikasi atau media sosial sebagai kasus — WAJIB digambar dengan
  generate gambar (semi-kartun, sesuai standar mapel ini), JANGAN
  dibuat terprogram dengan PIL/matplotlib (hasilnya tampak datar dan
  palsu). Visual terprogram HANYA untuk yang alur, angka, dan
  strukturnya harus persis: diagram alir, chart, tabel data, struktur
  data (stack, tree, graph), dan skema sistem komputer/jaringan.
- **Ukuran gambar (aturan 6 Des 2026):** stimulus potret (poster, foto, komik) lebar maks 5 cm, rata tengah; bagan/diagram/grafik lanskap lebar maks 13 cm; jangan sisipkan gambar pada ukuran aslinya (native) tanpa batas lebar — gambar hasil generate beresolusi besar akan memenuhi halaman. Turunkan resolusi file gambar ke maks 800 px sisi lebar sebelum disisipkan agar ukuran file dokumen tetap wajar.
- **Lebar kolom tabel (aturan 6 Des 2026):** tabel Kunci Jawaban PG — No 1,2 cm, Kunci 1,5 cm, Pembahasan 13,3 cm; tabel kisi-kisi — No 1,0 cm, Materi/Submateri 4,5 cm, Indikator 5,5 cm, Level 1,2 cm, Bentuk Soal 2,0 cm, Nomor Soal 1,8 cm; tabel memakai fixed layout + autofit mati agar lebar dipatuhi penampil. Lebar tabel 16 cm.
- **Cara membuat visual presisi (DIKUNCI untuk Informatika):**
  - Diagram alir/struktur data/chart/tabel data/skema jaringan:
    TERPROGRAM dari data yang sudah diverifikasi (langkah algoritma,
    isi struktur, angka, dan skala ditulis eksplisit sebelum gambar
    dibuat). Simbol diagram alir baku; simpul dan sisi tree/graph
    digambar dari daftar keterhubungan yang ditulis eksplisit; isi
    stack ditulis berurutan dari bawah ke atas sesuai prinsip LIFO.
  - Ilustrasi umum non-data: utamakan GENERATE gambar lewat
    media.generate_image dengan prompt gaya semi-kartun (ilustrasi
    edukasi warna cerah, shading lembut, bentuk jelas dan dikenali,
    latar putih, gaya buku teks, TANPA teks/label — label ditambahkan
    manual belakangan), karena hasil gambar terprogram kadang kurang
    oke. Setiap gambar hasil generate WAJIB dilihat tampilannya
    sebelum masuk dokumen; bila strukturnya meleset, ganti dengan
    gambar terprogram.
  - **Verifikasi alur, angka, dan topologi sebelum dipakai:** periksa
    ulang setiap gambar terhadap stem soal dan kunci (alur diagram
    alir dan keluarannya, isi stack pada tiap langkah, keterhubungan
    simpul tree/graph, nilai pada sumbu chart, persentase diagram
    lingkaran yang berjumlah 100%, sambungan skema jaringan). Bila
    ada yang meleset, perbaiki gambarnya — jangan memaksakan gambar
    yang salah alur/angka.
- **Contoh visual terprogram (patokan, di `references/`):**
  - `contoh-diagram-alir.png` — diagram alir menentukan bilangan genap
    atau ganjil: MULAI → Baca bilangan n → sisa = n mod 2 → keputusan
    "sisa = 0 ?" → Ya: Tampilkan "Genap" / Tidak: Tampilkan "Ganjil"
    → SELESAI. Simbol baku (terminator, jajar genjang input, persegi
    proses, belah ketupat keputusan), panah berlabel Ya/Tidak.
    Jejak telusur terverifikasi: n = 7 → sisa = 1 → "Ganjil";
    n = 10 → sisa = 0 → "Genap".
  Gambar dibuat terprogram (matplotlib) dari langkah algoritma yang
  ditulis eksplisit dan diverifikasi penelusurannya sebelum dipakai
  sebagai patokan gaya.
  - `contoh-semi-kartun.jpg` — patokan gaya ilustrasi semi-kartun
    (diagram Sel Hewan): warna cerah, bentuk jelas dan langsung
    dikenali, shading lembut sederhana, label garis penunjuk dengan
    nama bagian.
- **Label gambar TIDAK BOLEH membocorkan jawaban:** label hanya menamai
  bagian dan menyatakan data yang sudah diberikan di stem soal. Jangan
  melabel apa yang ditanyakan soal — mis. jangan melabel keluaran
  algoritma yang ditanyakan, isi stack akhir yang ditanyakan, atau
  simpul yang ditanyakan. Label ditambahkan manual (bukan teks hasil
  AI) agar ejaannya 100% benar, lalu tiap gambar dicek tampilannya
  sebelum masuk dokumen.
- Setiap gambar punya keterangan ("Gambar N. ...") dan catatan singkat
  "Ilustrasi dibuat untuk soal ini."
- Bila visual yang dibutuhkan tidak bisa dibuat secara akurat, ganti
  dengan tabel data, potongan kode teks, atau uraian setara dan catat
  penggantian itu di bawah soal — jangan memaksakan gambar yang salah
  alur/angka.
- User boleh minta "tanpa gambar" kapan saja; bila begitu, semua stimulus
  dialihkan ke potongan kode/teks, tabel data, atau uraian.

## Aturan rubrik esai (khusus Informatika)
- Rubrik esai menilai **langkah penalaran**, bukan hanya hasil akhir.
  Setiap esai dipecah ke dalam langkah yang dinilai, contohnya:
  1. **Analisis kasus** — menuliskan yang diketahui/ditanya dan
     memecah (dekomposisi) persoalan menjadi bagian-bagian yang
     jelas.
  2. **Penerapan fondasi berpikir komputasional** — menunjukkan
     abstraksi (ciri penting vs detail yang diabaikan), pengenalan
     pola, dan/atau penyusunan algoritma yang tepat untuk kasus itu.
  3. **Penelusuran/penyelesaian** — menelusur langkah demi langkah
     dengan benar dan berurutan (tabel telusur, isi stack/tree/graph,
     atau langkah algoritma).
  4. **Kesimpulan/keputusan dan alasan** — jawaban akhir benar dan
     disertai alasan yang merujuk pada hasil penelusuran/analisis
     (untuk soal etika/keamanan: keputusan + alasan + langkah yang
     tepat).
- Skor tiap langkah dicantumkan di rubrik; jawaban akhir yang benar tanpa
  langkah hanya mendapat sebagian skor (mis. maksimal skor langkah 4 saja),
  dan jawaban akhir yang salah tetapi langkah awalnya benar tetap mendapat
  skor langkah-langkah yang benar.
- Deskriptor SOLO tiap level tetap dipakai (prastruktural s.d. extended
  abstract), tetapi deskriptornya ditulis dalam bahasa langkah
  penalaran: mis. level multistruktural = "menuliskan beberapa langkah
  penalaran dengan benar tetapi belum menghubungkannya menjadi
  penyelesaian utuh", level relasional = "langkah-langkah penalaran
  terhubung dan mengarah ke jawaban yang benar beserta alasannya".
- Contoh kunci pengerjaan esai (benar, terverifikasi): soal "Telusur
  pseudocode berikut dan tentukan keluarannya. `MULAI; BACA n; sisa = n
  mod 2; JIKA sisa = 0 MAKA TAMPILKAN "Genap" SELAIN ITU TAMPILKAN
  "Ganjil"; SELESAI` untuk n = 7." Kunci langkah: diketahui n = 7;
  hitung sisa = 7 mod 2 = 1; uji kondisi sisa = 0 → salah; jalankan
  cabang SELAIN ITU → tampilkan "Ganjil"; kesimpulan: keluarannya
  "Ganjil". Rubrik memberi skor terpisah untuk perhitungan sisa,
  pengujian kondisi, pemilihan cabang, dan kesimpulan.

## Aturan persentase soal bergambar (langkah 9)
- Persentase dihitung dari jumlah soal. Yang dihitung adalah stimulus
  FUNGSIONAL: gambar/diagram/chart/tabel data/potongan kode/algoritma
  yang wajib dibaca untuk menjawab. Gambar hiasan tidak dihitung dan
  tidak boleh dipakai untuk menggenapi persen.
- **Potongan kode/pseudocode/algoritma dan tabel data dihitung sebagai
  stimulus fungsional setara gambar** — keduanya adalah stimulus utama
  Informatika, dicetak sebagai teks, dan sah menggenapi persen
  langkah 9.
- Distribusi: prioritaskan soal HOTS (C4-C6) dan soal interpretasi data;
  usahakan PG maupun esai mendapat stimulus (stimulus esai =
  data/chart/diagram/potongan kode kasus).
- Pembulatan: bila persen x jumlah soal bukan bilangan bulat, bulatkan ke
  soal terdekat.
- 100%: semua soal memakai stimulus visual/teks fungsional. Bila satu
  konsep tidak bisa divisualkan secara bermakna, ganti dengan tabel data
  atau potongan kode setara — jangan memaksakan gambar yang tidak relevan.
- 0% (tanpa gambar): semua stimulus dialihkan ke potongan kode/teks,
  tabel data, atau uraian.
- Tabel data dihitung sebagai visual: tabel adalah stimulus literasi yang
  sah, dan sering lebih akurat daripada gambar untuk data numerik. Untuk
  Informatika, tabel data dan potongan kode adalah stimulus yang paling
  sering dipakai (INF-02, INF-07, INF-08, INF-13).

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
- Potongan kode/pseudocode memakai font monospace 10–11pt dalam kotak
  (paragraph shading tipis), tanpa list Word; nomor baris diketik sebagai
  bagian dari teks kode (mis. "1  MULAI") karena baris kode bukan butir
  list dokumen.
- Notasi (mod, ←, =, simbol diagram alir bila disebut di teks) ditulis
  konsisten di seluruh dokumen; jangan menulis "mod" sebagai "%" di
  naskah final kecuali di dalam potongan kode yang memang memakai
  bahasa tertentu — dan buku Fase E/F hanya sampai pseudocode, kecuali
  soal IoT XII Bab 3 yang memakai bahasa C Arduino.

## Aturan mutu (wajib sebelum kirim)
- Setiap nomor soal ada di kunci jawaban; setiap kunci PG menunjuk satu opsi
  yang ada; setiap esai punya rubrik; setiap gambar punya keterangan.
- **Setiap esai punya kunci pengerjaan langkah demi langkah** (bukan hanya
  jawaban akhir); setiap langkah dalam kunci pengerjaan tercermin di
  rubrik.
- **Semua angka dan semua penelusuran dihitung/ditelusur ulang:** setiap
  jawaban PG dan esai diverifikasi dengan perhitungan/penelusuran ulang
  (termasuk angka pada grafik/diagram/tabel stimulus, isi stack,
  traversal tree/graph, dan keluaran diagram alir/pseudocode). Tidak ada
  soal yang jawabannya tidak bisa diperoleh dari stimulus yang diberikan.
- Tidak ada placeholder ("dan seterusnya", "soal disesuaikan", titik-titik
  untuk semester/tahun ajaran).
- Bahasa Indonesia yang baku dan sopan; istilah Informatika konsisten
  dengan buku (gunakan "Murid" sesuai gaya dokumen soal skill ini).
- Soal harus bisa dijawab dari materi bab yang dipilih + stimulus yang
  diberikan — jangan menguji materi di luar cakupan yang dipilih
  (mis. jangan menuntut strategi algoritmik lanjut dari Bab X, jangan
  menuntut analisis data bervolume besar dari Kelas X — lihat
  `references/bab-cp-map.md`).
- Satuan ditulis dengan benar di stem, opsi, kunci, dan rubrik (mis. KB,
  MB, GB, Mbps, detik) dan konsisten di seluruh dokumen.
- Kertas F4; font Cambria seluruh dokumen (mengikuti standar layout RPM
  AfifEdu yang berlaku untuk dokumen soal SMA ini).
