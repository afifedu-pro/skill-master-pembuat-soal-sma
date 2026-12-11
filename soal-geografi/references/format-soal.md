# Format Dokumen Soal — Geografi SMA Fase F

## Struktur dokumen (urutan isi)
1. **Kop:** Satuan Pendidikan ([Nama Sekolah — jawaban Langkah 0]), Mata Pelajaran (Geografi), Kelas (XI / XII — Fase F), Jenis Asesmen (UH / STS / SAS),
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
- Kata kerja soal harus selaras dengan kata kerja CP (menganalisis,
  mengevaluasi, menerapkan, merancang, memprediksi) — bukan "sebutkan"
  berulang untuk soal HOTS.

## Aturan gambar (otomatis, bukan langkah baru)
- Gambar hanya dibuat bila butir soal menuntut visual. Pemetaan per jenis:
  - **PG:** visual stimulus — peta (letak, persebaran SDA, sebaran
    flora/fauna, peta rawan bencana, peta tata ruang), citra satelit /
    penginderaan jauh, grafik data (iklim, suhu, curah hujan,
    kependudukan), piramida penduduk, tabel data (pertumbuhan
    penduduk, indikator pembangunan), diagram alir (siklus bencana,
    rantai pasok komoditas), foto bentang alam.
  - **Esai:** data/grafik/ilustrasi kasus sebagai bahan analisis (mis. grafik
    kenaikan suhu, piramida penduduk, peta rawan bencana, tabel
    indikator pembangunan, citra perubahan tutupan lahan).
- **Gambar harus orisinal:** peta, diagram, dan grafik dibuat dari data/konsep
  (terprogram atau digambar). **Ilustrasi (bentang alam, flora/fauna,
  suasana permukiman, aktivitas manusia) dibuat SEMI-KARTUN — DIKUNCI:**
  gaya seperti contoh diagram Sel Hewan
  (lihat references/contoh-semi-kartun.jpg): warna cerah, bentuk jelas dan
  langsung dikenali, shading lembut sederhana, label garis penunjuk dengan
  nama bagian. Bukan foto, bukan diagram datar bergaris tebal dan warna blok,
  bukan kotak/lingkaran abstrak. Bila hasil gambar belum mencapai patokan ini,
  perbaiki renderingnya sebelum dimasukkan dokumen; jangan memaksakan gambar
  yang gayanya meleset.
  **Pengecualian (tetap presisi/baku, tidak dikartunkan):** peta, grafik data,
  tabel, piramida penduduk, dan citra/diagram penginderaan jauh.
  **Peta dan grafik data WAJIB presisi/terprogram bila angkanya harus
  persis:** batas wilayah, posisi, skala, dan nilai data pada peta/grafik
  tidak boleh ditebak oleh gambar generate — buat terprogram dari data
  (mis. matplotlib/geopandas atau gambar manual berbasis data) dengan
  label diverifikasi, atau ganti dengan tabel data setara bila peta
  akurat tidak bisa dibuat. Peta hasil generate yang batas wilayahnya
  meleset TIDAK boleh dipakai.
  **Jangan mencomot gambar dari PDF buku** (buku terbitan).
- **Gambar asli vs terprogram (aturan 6 Des 2026):** stimulus visual
  yang meniru artefak dunia nyata — poster kampanye lingkungan, foto
  produk, foto suasana/latar (pantai, hutan, kota, permukiman),
  komik/ilustrasi naratif — WAJIB digambar dengan generate gambar
  (semi-kartun, sesuai standar mapel ini), JANGAN dibuat terprogram
  dengan PIL/matplotlib (hasilnya tampak datar dan palsu). Visual
  terprogram HANYA untuk yang angkanya harus persis: peta, grafik
  data, tabel, piramida penduduk, dan diagram penginderaan jauh
  (pengecualian yang sudah diatur di atas).
- **Ukuran gambar (aturan 6 Des 2026):** stimulus potret (poster, foto, komik) lebar maks 5 cm, rata tengah; bagan/diagram/grafik/peta lanskap lebar maks 13 cm; jangan sisipkan gambar pada ukuran aslinya (native) tanpa batas lebar — gambar hasil generate beresolusi besar akan memenuhi halaman. Turunkan resolusi file gambar ke maks 800 px sisi lebar sebelum disisipkan agar ukuran file dokumen tetap wajar.
- **Lebar kolom tabel (aturan 6 Des 2026):** tabel Kunci Jawaban PG — No 1,2 cm, Kunci 1,5 cm, Pembahasan 13,3 cm; tabel kisi-kisi — No 1,0 cm, Materi/Submateri 4,5 cm, Indikator 5,5 cm, Level 1,2 cm, Bentuk Soal 2,0 cm, Nomor Soal 1,8 cm; tabel memakai fixed layout + autofit mati agar lebar dipatuhi penampil. Lebar tabel 16 cm.
- **Cara membuat ilustrasi (DIKUNCI 30 Okt 2026):** utamakan GENERATE gambar
  lewat media.generate_image dengan prompt gaya semi-kartun (ilustrasi
  edukasi warna cerah, shading lembut, bentuk jelas dan dikenali, latar
  putih, gaya buku teks, TANPA teks/label — label ditambahkan manual
  belakangan), karena hasil gambar terprogram kadang kurang oke. Gambar
  terprogram hanya untuk representasi presisi/baku (peta, grafik data,
  tabel, piramida penduduk, diagram penginderaan jauh). Setiap gambar
  hasil generate WAJIB dilihat tampilannya sebelum masuk dokumen; bila
  strukturnya meleset, ganti dengan gambar terprogram.
- **Label gambar TIDAK BOLEH membocorkan jawaban:** label hanya menamai bagian
  dan menyatakan data yang sudah diberikan di stem soal. Jangan melabel apa
  yang ditanyakan soal — mis. jangan melabel nama wilayah yang ditanyakan,
  arah sebaran yang ditanyakan, jenis bencana yang ditanyakan, atau urutan
  tahapan yang ditanyakan. Label ditambahkan manual (bukan teks hasil AI)
  agar ejaannya 100% benar, lalu tiap gambar dicek tampilannya sebelum
  masuk dokumen.
- Setiap gambar punya keterangan ("Gambar N. ...") dan catatan singkat
  "Ilustrasi dibuat untuk soal ini."
- Bila visual yang dibutuhkan tidak bisa dibuat secara akurat (mis. peta
  dengan batas wilayah yang tidak bisa dipastikan), ganti dengan tabel data
  atau uraian setara dan catat penggantian itu di bawah soal — jangan
  memaksakan gambar yang salah label.
- User boleh minta "tanpa gambar" kapan saja; bila begitu, semua stimulus
  dialihkan ke tabel/data/uraian.

## Aturan persentase soal bergambar (langkah 9)
- Persentase dihitung dari jumlah soal. Yang dihitung adalah stimulus
  FUNGSIONAL: gambar/diagram/grafik/tabel data yang wajib dibaca untuk
  menjawab. Gambar hiasan tidak dihitung dan tidak boleh dipakai untuk
  menggenapi persen.
- Distribusi: prioritaskan soal HOTS (C4-C6) dan soal interpretasi data;
  usahakan PG maupun esai mendapat visual (visual esai = data/grafik/
  ilustrasi kasus).
- Pembulatan: bila persen x jumlah soal bukan bilangan bulat, bulatkan ke
  soal terdekat.
- 100%: semua soal memakai stimulus visual. Bila satu konsep tidak bisa
  divisualkan secara bermakna, ganti dengan tabel data setara — jangan
  memaksakan gambar yang tidak relevan.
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
- Soal harus bisa dijawab dari materi bab yang dipilih + stimulus yang
  diberikan — jangan menguji materi di luar cakupan yang dipilih.
- Kertas F4; font Cambria seluruh dokumen (mengikuti standar layout RPM
  AfifEdu yang berlaku untuk dokumen soal SMA ini).
