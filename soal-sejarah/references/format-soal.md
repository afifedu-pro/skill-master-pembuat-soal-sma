# Format Dokumen Soal — Sejarah SMA Fase F

## Struktur dokumen (urutan isi)
1. **Kop:** Satuan Pendidikan ([Nama Sekolah — jawaban Langkah 0]), Mata Pelajaran (Sejarah), Kelas (XI / XII — Fase F), Jenis Asesmen (UH / STS / SAS),
   Semester + Tahun Ajaran (untuk STS/SAS), Bab/Materi yang diujikan, Jumlah
   soal, Bentuk soal, Waktu pengerjaan (saran: PG ±2 menit/soal, esai ±10
   menit/soal — tuliskan totalnya; user boleh koreksi).
2. **Kisi-kisi** (bila dipilih): tabel dengan kolom No | Materi/Submateri |
   TP/Indikator | Level Kognitif (C1–C6) | Bentuk Soal | Nomor Soal.
3. **Naskah soal:** nomor urut 1 s.d. N.
   - **PG:** stem soal (kontekstual, berbasis stimulus bila perlu) + 4 opsi
     jawaban a-d (standar jenjang SMA). Satu opsi benar; pengecoh harus
     masuk akal (kesalahan konsep atau kronologi yang umum), bukan lelucon
     atau opsi yang jelas-jelas salah. Kunci jawaban disebar merata di antara
     a-d, jangan menumpuk pada satu huruf.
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
  mengevaluasi, membandingkan, merekonstruksi, merefleksikan) dan
  keterampilan berpikir sejarah (diakronis/kronologis, sinkronis,
  kausalitas, kritik sumber, interpretasi, empati sejarah) — bukan
  "sebutkan" berulang untuk soal HOTS.

## Aturan gambar (otomatis, bukan langkah baru)
- Gambar hanya dibuat bila butir soal menuntut visual. Pemetaan per jenis:
  - **PG:** visual stimulus — sumber sejarah (kutipan teks primer:
    naskah Proklamasi, ikrar Sumpah Pemuda, teks Supersemar, kutipan
    pidato/surat kabar), peta (jalur rempah, peta pertempuran, peta
    wilayah kekuasaan), foto arsip (peristiwa, tokoh, suasana zaman),
    garis waktu/kronologi, tabel data (hasil pemilu, data ekonomi,
    jumlah korban/pengungsi), poster atau selebaran zaman.
  - **Esai:** sumber sejarah, peta, atau data/tabel sebagai bahan
    analisis (mis. dua sumber yang bertentangan untuk dikritik,
    data pemilu untuk dievaluasi, kronologi untuk direkonstruksi).
- **Gambar harus orisinal:** sumber sejarah, peta, foto arsip, dan
  kronologi dibuat untuk soal ini (terprogram atau digambar).
  **Ilustrasi (objek, tokoh, suasana, peristiwa) dibuat SEMI-KARTUN
  — DIKUNCI:** gaya seperti contoh diagram Sel Hewan (lihat
  references/contoh-semi-kartun.jpg): warna cerah, bentuk jelas dan
  langsung dikenali, shading lembut sederhana, label garis penunjuk
  dengan nama bagian. Bukan foto, bukan diagram datar bergaris tebal
  dan warna blok, bukan kotak/lingkaran abstrak. Bila hasil gambar
  belum mencapai patokan ini, perbaiki renderingnya sebelum
  dimasukkan dokumen; jangan memaksakan gambar yang gayanya meleset.
  **Pengecualian (tetap presisi/baku, tidak dikartunkan):** grafik data,
  tabel, garis waktu/kronologi (tanggal dan urutan harus persis), dan
  bagan struktur (mis. struktur pemerintahan, susunan organisasi).
  **Jangan mencomot gambar dari PDF buku** (buku terbitan) — termasuk
  foto arsip dan peta yang tercetak di buku.
- **Gambar asli vs terprogram (aturan 6 Des 2026):** stimulus visual
  yang meniru artefak dunia nyata — poster, selebaran, foto arsip,
  foto produk, suasana/latar, komik/ilustrasi naratif — WAJIB digambar
  dengan generate gambar (semi-kartun, sesuai standar mapel ini),
  JANGAN dibuat terprogram dengan PIL/matplotlib (hasilnya tampak
  datar dan palsu). Visual terprogram HANYA untuk yang angkanya harus
  persis: grafik data, tabel, garis waktu/kronologi, dan bagan
  struktur.
  **Peta:** peta digenerate sebagai peta skematis sederhana (garis
  pantai dan letak pulau/kota utama disederhanakan, TANPA teks/label
  hasil generate — label ditambahkan manual); WAJIB dicek akurasi
  geografisnya sebelum masuk dokumen. Bila letak pulau, kota, atau
  rute meleset setelah regenerate, ganti dengan tabel rute/data
  setara dan catat penggantian itu di bawah soal.
  **Kutipan teks primer:** kutipan sumber sejarah (naskah Proklamasi,
  ikrar Sumpah Pemuda, teks Supersemar, kutipan pidato) ditulis
  sebagai TEKS di dalam soal, bukan sebagai gambar — agar ejaan dan
  isinya 100% benar dan bisa dikutip murid. Bila teks primer
  ditampilkan sebagai gambar arsip (mis. foto naskah asli), gambarnya
  digenerate dan isi teksnya tetap ditulis ulang sebagai teks soal.
- **Ukuran gambar (aturan 6 Des 2026):** stimulus potret (poster, foto arsip, komik) lebar maks 5 cm, rata tengah; bagan/diagram/grafik/peta lanskap lebar maks 13 cm; jangan sisipkan gambar pada ukuran aslinya (native) tanpa batas lebar — gambar hasil generate beresolusi besar akan memenuhi halaman. Turunkan resolusi file gambar ke maks 800 px sisi lebar sebelum disisipkan agar ukuran file dokumen tetap wajar.
- **Lebar kolom tabel (aturan 6 Des 2026):** tabel Kunci Jawaban PG — No 1,2 cm, Kunci 1,5 cm, Pembahasan 13,3 cm; tabel kisi-kisi — No 1,0 cm, Materi/Submateri 4,5 cm, Indikator 5,5 cm, Level 1,2 cm, Bentuk Soal 2,0 cm, Nomor Soal 1,8 cm; tabel memakai fixed layout + autofit mati agar lebar dipatuhi penampil. Lebar tabel 16 cm.
- **Cara membuat ilustrasi (DIKUNCI 30 Okt 2026):** utamakan GENERATE gambar
  lewat media.generate_image dengan prompt gaya semi-kartun (ilustrasi
  edukasi warna cerah, shading lembut, bentuk jelas dan dikenali, latar
  putih, gaya buku teks, TANPA teks/label — label ditambahkan manual
  belakangan), karena hasil gambar terprogram kadang kurang oke. Gambar
  terprogram hanya untuk representasi presisi/baku (grafik data, tabel,
  garis waktu/kronologi, bagan struktur). Setiap gambar hasil generate
  WAJIB dilihat tampilannya sebelum masuk dokumen; bila strukturnya
  meleset, ganti dengan gambar terprogram.
- **Label gambar TIDAK BOLEH membocorkan jawaban:** label hanya menamai bagian
  dan menyatakan data yang sudah diberikan di stem soal. Jangan melabel apa
  yang ditanyakan soal — mis. jangan melabel tahun peristiwa yang
  ditanyakan, nama tokoh yang ditanyakan, atau urutan kronologi yang
  ditanyakan. Label ditambahkan manual (bukan teks hasil AI)
  agar ejaannya 100% benar, lalu tiap gambar dicek tampilannya sebelum
  masuk dokumen.
- Setiap gambar punya keterangan ("Gambar N. ...") dan catatan singkat
  "Ilustrasi dibuat untuk soal ini."
- Bila visual yang dibutuhkan tidak bisa dibuat secara akurat (mis. peta
  dengan letak yang meleset, foto arsip yang tidak dikenali), ganti
  dengan tabel data atau uraian setara dan catat penggantian itu di
  bawah soal — jangan memaksakan gambar yang salah label.
- User boleh minta "tanpa gambar" kapan saja; bila begitu, semua stimulus
  dialihkan ke tabel/data/uraian.

## Aturan persentase soal bergambar (langkah 9)
- Persentase dihitung dari jumlah soal. Yang dihitung adalah stimulus
  FUNGSIONAL: gambar/diagram/grafik/tabel data yang wajib dibaca untuk
  menjawab. Gambar hiasan tidak dihitung dan tidak boleh dipakai untuk
  menggenapi persen.
- Distribusi: prioritaskan soal HOTS (C4-C6) dan soal interpretasi sumber;
  usahakan PG maupun esai mendapat visual (visual esai = sumber/peta/
  data/grafik/ilustrasi kasus).
- Pembulatan: bila persen x jumlah soal bukan bilangan bulat, bulatkan ke
  soal terdekat.
- 100%: semua soal memakai stimulus visual. Bila satu konsep tidak bisa
  divisualkan secara bermakna, ganti dengan tabel data setara — jangan
  memaksakan gambar yang tidak relevan.
- 0% (tanpa gambar): semua stimulus dialihkan ke tabel/data/uraian.
- Tabel data dihitung sebagai visual: tabel adalah stimulus literasi yang
  sah, dan sering lebih akurat daripada gambar untuk data numerik.

## Aturan redaksi mengikuti buku (wajib)
- Kata "romusha" TIDAK ADA di Buku Siswa XI maupun XII — buku memakai
  frasa "mobilisasi dan pengerahan tenaga kerja secara paksa" (Bab 3 XI
  §C). Pakai frasa buku itu di soal, kunci, dan kisi-kisi.
- "Tragedi Trisakti" TIDAK dinamai di Buku XII Bab 4 §A.2 — pakai
  "rangkaian peristiwa Mei 1998" mengikuti redaksi buku.
- Sidang PPKI I–III dirujuk ke Buku XII Bab 1 §A, bukan ke Buku XI Bab 4.
- Perlawanan Aceh (Teuku Umar, Cut Nyak Meutia) tidak disebut namanya di
  Buku XI — bila dipakai sebagai contoh soal, materinya dari CP/Panduan
  dan sejarah lokal, bukan dari buku.
- Nama, tahun, dan urutan peristiwa harus cocok dengan buku dan CP;
  bila dua sumber berbeda versi (mis. peristiwa 1965, Supersemar),
  soal menyajikan versi-versi itu sebagai bahan kritik sumber, bukan
  memilih satu versi secara diam-diam.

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
- Bahasa Indonesia yang baku dan sopan; istilah sejarah konsisten dengan buku
  (gunakan "Murid" sesuai gaya dokumen soal skill ini).
- Soal harus bisa dijawab dari materi bab yang dipilih + stimulus yang
  diberikan — jangan menguji materi di luar cakupan yang dipilih.
- Kertas F4; font Cambria seluruh dokumen (mengikuti standar layout RPM
  AfifEdu yang berlaku untuk dokumen soal SMA ini).
