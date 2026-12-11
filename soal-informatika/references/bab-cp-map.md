# Peta Bab Buku Kelas X, XI, dan XII ↔ Materi Esensial CP Fase E–F — Informatika

Sumber: Buku Siswa Informatika untuk SMA/MA/SMK/MAK Kelas X (Edisi
Revisi) (Kemendikbudristek, 2023; ISBN 978-623-118-493-1 jil. 1 PDF;
272 hlm PDF; 4 bab), Buku Siswa Informatika untuk SMA/MA Kelas XI
(Edisi Revisi) (Kemendikbudristek, 2024; 312 hlm PDF; 5 bab), Buku Siswa Informatika untuk SMA/MA Kelas XII (Budi Permana, R. Kurweni Ukar, Dela Chaerani, Solehkun Kodir; Cetakan pertama 2022; ISBN
978-602-244-505-0 no. jil. lengkap, 978-602-427-948-6 jil. 3;
xxvii + 220 hlm; 6 bab), CP Informatika Fase E–F (Keputusan Kepala
BSKAP Kemendikdasmen Nomor 046/H/KR/2025, Lampiran II Bagian XI) dan
Panduan Mata Pelajaran Informatika Fase D–F 2025 (Revisi 3, 12 Sep
2025, 146 hlm). CP adalah panduan utama. Satuan pilih di skill ini
adalah **Bab**; pemetaan CP ditulis di samping nama bab agar
ketertelusuran ke CP tetap jelas.

Judul bab mengikuti **Daftar Isi dan halaman judul bab di badan buku**
(terverifikasi identik untuk Kelas X dan XI; Kelas XII terverifikasi
lewat OCR Daftar Isi dan Buku Panduan Guru XII yang strukturnya sama).
Penomoran Bab: Kelas X memakai angka Arab (Bab 1–4), Kelas XI memakai
angka Romawi di Daftar Isi (BAB I–V) tetapi "Bab 1–5" di badan buku —
skill ini memakai angka Arab mengikuti badan buku dan skill RPM
Informatika, Kelas XII memakai angka Arab (Bab 1–6).

Materi yang CP-nya menuntut tapi buku tidak menyediakan bab khusus
tetap dipakai TP-nya dari CP/Panduan (pola "Tetap pakai TP-nya");
dokumen tidak boleh mengarang Bab yang tidak ada. Sub-materi tanpa bab
khusus di Informatika SMA: 6 sub-materi penuh + 1 bagian sub-materi —
lihat bagian "Sub-materi CP tanpa bab khusus" di akhir file ini.

Daftar TP lengkap (171 TP, 55 sub-materi, INF-01 s.d. INF-13) ada di
`~/workspace/skill-sma-master/rpm-informatika/references/tp-cache.json`
— pakai TP itu sebagai indikator soal di kisi-kisi.

## Catatan kasus khusus (baca sebelum memakai peta ini)

- **Fase E hanya 2 elemen.** CP Informatika Fase E (Kelas X) hanya
  memuat 2.1 Berpikir Komputasional dan 2.2 Literasi Digital; elemen
  Analisis Data (3.3) dan Algoritma dan Pemrograman (3.4) baru muncul
  eksplisit pada Fase F (Kelas XI–XII). Karena itu Bab Kelas X
  seluruhnya dipetakan ke 2.1/2.2, dan soal Kelas X tidak boleh
  menuntut analisis data bervolume besar atau strategi algoritmik
  lanjut (rumahnya Kelas XI).
- **Buku Siswa XII adalah hasil pindaian tanpa lapisan teks.**
  PDF BS XII tidak punya lapisan teks; isinya diverifikasi lewat
  OCR Daftar Isi dan halaman depan, serta lewat Buku Panduan Guru
  XII (Cetakan pertama 2022, 320 hlm, berlapis teks) yang struktur
  babnya sama dengan BS XII. Bila ada keraguan isi Bab XII, rujuk
  BG XII.
- **Buku XII mengutip CP lama 033/2022, bukan CP 046/2025.**
  Prakata BS XII merujuk Keputusan Mendikbudristek 56/M/2022 dan CP
  033/H/KR/2022; strukturnya mengikuti 5 pilar lama (Sistem
  Komputer, Jaringan Komputer dan Internet, Analisis Data,
  Algoritma dan Pemrograman, Dampak Sosial Informatika, Praktik
  Lintas Bidang). Karena itu **pemetaan Bab XII ke CP 046 bersifat
  tematis, bukan 1:1** — tiap Bab XII di bawah ini ditandai
  "(tematis)": Bab 1 dipakai untuk komputasi awan serta big data
  dan kecerdasan artifisial (INF-10, INF-13); Bab 2–3 dipakai untuk
  pemrograman perangkat IoT dengan Arduino (INF-08 — CP 046
  menuntut library/perangkat IoT dan robot tanpa menyebut bahasa;
  buku memakai bahasa C Arduino, guru dapat mengganti bahasa
  sesuai perangkat sekolah); Bab 4 dipakai untuk keamanan siber
  dan tata kelola data (INF-10 — pendalaman dari Bab 5 Buku XI);
  Bab 5 dipakai untuk dampak sosial informatika (INF-12); Bab 6
  dipakai sebagai wadah proyek peluncuran dan penyempurnaan produk
  (INF-06).
- **Buku XII Bab 4 mengulang sebagian materi jaringan Buku XI
  Bab 5** (topologi, OSI, TCP/IP). Skill ini memakainya sebagai
  pendalaman: XI mengajarkan model, transmisi, instalasi,
  troubleshooting, dan keamanan jaringan; XII mengajarkan ancaman
  siber, tata kelola data, dan keamanan database.
- **Buku Panduan Guru dipakai sebagai rujukan silang, bukan sumber
  Bab:** BG X (Edisi Revisi 2023, 320 hlm), BG XI (Edisi Revisi
  2024, 298 hlm), BG XII (Cetakan pertama 2022, 320 hlm) — ketiganya
  dari SIBI. Struktur Bab BG XII sama dengan BS XII dan dipakai
  untuk memverifikasi isi Bab XII yang PDF-nya hasil pindaian.
- **Pembagian semester adalah asumsi urutan bab** (semester-map
  RPM Informatika): Kelas X Bab 1–2 Ganjil, Bab 3–4 Genap; Kelas XI
  Bab 1–2 Ganjil, Bab 3–5 Genap; Kelas XII Bab 1–3 Ganjil, Bab 4–6
  Genap. Prakata ketiga buku tidak menyatakan pembagian semester
  secara eksplisit — masih menunggu konfirmasi ATP sekolah.

## Kelas X — Buku Siswa Informatika Kelas X (Edisi Revisi), Fase E

### Bab 1 — Data, Informasi, dan Validasinya
- **CP:** Fase E 2.2 Literasi Digital — memahami penggunaan mesin
  pencari dengan variabel yang lebih banyak; mengetahui ekosistem
  periksa fakta; menggunakan cara membaca lateral untuk mengevaluasi
  berbagai informasi digital (INF-03). Fase E 2.1 Berpikir
  Komputasional — menerapkan proses komputasi untuk mendapatkan data
  yang berkualitas (INF-04).
- **Submateri (buku):** A. Pencarian dengan Banyak Variabel;
  B. Koleksi Data; C. Ekosistem Periksa Fakta; D. Evaluasi Data dan
  Sumbernya.
- **Sub-materi CP (TP cache):** Literasi informasi: mesin pencari
  dan ekosistem periksa fakta (INF-03); Membaca lateral untuk
  mengevaluasi informasi digital (INF-03); Koleksi data dari
  berbagai sumber (INF-04); Pembersihan data dan penyajian data
  berkualitas (INF-04); Validasi dan verifikasi data (INF-04).
- **Catatan soal:** memilih kata kunci/variabel pencarian yang
  relevan; menilai kredibilitas sumber dan membedakan fakta dari
  bukan fakta; membaca lateral (memeriksa sumber lain); tahapan
  koleksi–pembersihan–validasi data — sangat cocok untuk soal
  analisis kasus konten digital dan soal berbasis tabel data.

### Bab 2 — Algoritma dan Struktur Data
- **CP:** Fase E 2.1 Berpikir Komputasional — memahami konsep
  struktur data dan algoritma standar; menerapkan algoritma dan
  struktur data standar untuk menghasilkan berbagai solusi;
  menuliskan solusi rancangan program sederhana dalam format
  pseudocode yang dekat dengan bahasa komputer (INF-02).
- **Submateri (buku):** A. Mengenal Algoritma dan Pemrograman;
  B. Membuat Program Sesuai Struktur Kendalinya; C. Memilih
  Algoritma untuk Masalah di Kehidupan Nyata; D. Memilih Struktur
  Data untuk Masalah di Kehidupan Nyata.
- **Sub-materi CP (TP cache):** Konsep struktur data: list,
  tumpukan, dan antrian (INF-02); Algoritma pencarian: sekuensial
  dan biner (INF-02); Algoritma pengurutan: bubble sort dan
  insertion sort (INF-02); Merancang program sederhana dengan
  pseudocode (INF-02).
- **Catatan soal:** menelusur (tracing) pseudocode dan menentukan
  keluarannya; membandingkan pencarian sekuensial vs biner dan
  bubble sort vs insertion sort pada data kecil; memilih struktur
  data (list/tumpukan/antrian) yang tepat untuk suatu masalah —
  stimulus potongan pseudocode dicetak sebagai teks, bukan gambar
  (lihat format-soal.md). Jangan menuntut strategi algoritmik
  lanjut (rekursi, greedy, pemrograman dinamis) dari bab ini —
  rumahnya XI Bab 3.

### Bab 3 — Teknologi dan Budaya Digital
- **CP:** Fase E 2.1 Berpikir Komputasional — memahami model dan
  menyimulasikan dinamika Input-Process-Output dalam sebuah
  komputer Von Neumann, serta memahami peran sistem operasi
  (INF-01). Fase E 2.2 Literasi Digital — memahami pemanfaatan
  perangkat teknologi untuk pengolah dokumen, lembar kerja, dan
  presentasi; memahami pemanfaatan media digital untuk produksi
  dan diseminasi konten; menghargai hak atas kekayaan intelektual;
  mengenal profesi bidang Informatika; memahami penerapan
  digitalisasi budaya Indonesia; menyaring konten negatif di dunia
  digital (INF-03, INF-05).
- **Submateri (buku):** A. Sistem Komputer; B. Otomatisasi dengan
  Perangkat Lunak Perkantoran; C. Pemrosesan Dokumen dengan
  Perangkat Lunak Perkantoran; D. Budaya Baru di Era Informatika;
  E. Budaya Karier dan Beragam Sertifikasi di Bidang Informatika.
- **Sub-materi CP (TP cache):** Model komputer Von Neumann dan
  dinamika Input-Proses-Output (INF-01); Simulasi alur
  Input-Proses-Output dan tugas sistem operasi (INF-01); Sistem
  operasi: fungsi dan peran (INF-01); Perangkat teknologi digital
  untuk pengolah dokumen, lembar kerja, dan presentasi (INF-03);
  Produksi dan diseminasi konten digital (INF-03); Hak atas
  kekayaan intelektual (INF-05); Profesi bidang Informatika dan
  sertifikasi (INF-05); Digitalisasi budaya Indonesia dan
  menyaring konten negatif (INF-05 — bagian "menyaring konten
  negatif" tidak punya sub-bab khusus, lihat bagian akhir).
- **Catatan soal:** menjelaskan alur Input-Proses-Output dan peran
  CPU/memori/sistem operasi; memilih perangkat lunak perkantoran
  yang tepat untuk suatu tugas; menilai kasus HAKI dan etika
  konten digital; profesi dan sertifikasi bidang Informatika.
  **Bab gabungan:** satu bab memuat sistem komputer, perangkat
  lunak perkantoran, budaya digital, HAKI, dan profesi sekaligus —
  beberapa sub-materi merujuk ke bab yang sama dengan bagian yang
  berbeda.

### Bab 4 — Keamanan dan Manajemen Informasi
- **CP:** Fase E 2.2 Literasi Digital — memahami konsep dan
  penerapan serta konfigurasi keamanan dasar untuk konektivitas
  jaringan data lokal dan internet baik kabel maupun nirkabel;
  menerapkan pengelolaan kata sandi dengan manajer kata sandi dan
  autentikasi dua langkah secara sederhana; menerapkan konfigurasi
  privasi dan keamanan pada akun platform digital (INF-03).
- **Submateri (buku):** A. Pendahuluan; B. Jaringan Komputer dan
  Internet; C. Proteksi Data di Internet; D. Meningkatkan Keamanan
  Informasi.
- **Sub-materi CP (TP cache):** Keamanan jaringan dasar dan
  konfigurasi privasi akun (INF-03).
- **Catatan soal:** menilai risiko memakai jaringan publik;
  memilih langkah perlindungan yang tepat (kata sandi kuat,
  manajer kata sandi, autentikasi dua langkah sederhana, pengaturan
  privasi akun); konsep dasar jaringan lokal dan internet. Jangan
  menuntut keamanan siber mendalam (ancaman cyber crime, tata
  kelola database) dari bab ini — rumahnya XII Bab 4.

**Total Bab Kelas X: 4 Bab** (Bab 1–4).

## Kelas XI — Buku Siswa Informatika Kelas XI (Edisi Revisi), Fase F

### Bab 1 — Informasi Digital
- **CP:** Fase F 3.2 Literasi Digital — memahami penggunaan mesin
  pencari untuk melakukan riset; mengevaluasi kebenaran konten
  menggunakan verifikasi teks, gambar, dan video; menggunakan cara
  membaca lateral untuk mengevaluasi informasi digital yang
  kompleks; memahami hukum dan perundang-undangan terkait isu
  digital di Indonesia (INF-11, INF-12).
- **Submateri (buku):** A. Menggunakan Mesin Pencari (1. Menggunakan
  Mesin Pencari untuk Riset; 2. Menjelajah Informasi Digital dengan
  Bijak); B. Membaca Lateral: Mengevaluasi Kebenaran Konten
  (1. Triangulasi; 2. Karakteristik Sumber Konten Teks yang
  Kredibel; 3. Karakteristik Sumber Konten Gambar yang Kredibel;
  4. Karakteristik Sumber Konten Video yang Kredibel);
  C. Peraturan Perundang-undangan Teknologi dan Informasi.
- **Sub-materi CP (TP cache):** Riset dengan mesin pencari termasuk
  kecerdasan artifisial (INF-11); Verifikasi kebenaran konten
  teks, gambar, dan video (INF-11); Membaca lateral informasi
  digital yang kompleks (INF-11); Hukum dan perundang-undangan
  digital: UU ITE dan UU PDP (INF-12).
- **Catatan soal:** menilai kebenaran konten teks/gambar/video dari
  ciri-cirinya (termasuk konten hasil KA); triangulasi dan membaca
  lateral pada kasus kompleks; menerapkan UU ITE dan UU PDP pada
  kasus — sangat cocok untuk soal analisis kasus dan esai SOLO.
  **Bab gabungan:** satu bab memuat mesin pencari, membaca lateral,
  dan UU ITE sekaligus.

### Bab 2 — Analisis Data
- **CP:** Fase F 3.3 Analisis Data — memanfaatkan sumber data yang
  terbuka, terpercaya, dan legal untuk mengolah data untuk
  pengambilan keputusan dan prediksi secara efektif, efisien, dan
  optimal tanpa atau dengan komputer (INF-13).
- **Submateri (buku):** A. Pengantar Analisis Data; B. Data Terbuka,
  Terpercaya dan Legal (1. Data Terbuka; 2. Data Terpercaya;
  3. Data Legal); C. Mengolah dan Memanfaatkan Data (1. Mengolah
  Data; 2. Memanfaatkan Data: Berpikir Kritis untuk Mengambil
  Keputusan dan Memprediksi); D. Studi Kasus Analisis Data:
  Deforestasi Hutan Indonesia.
- **Sub-materi CP (TP cache):** Sumber data terbuka, terpercaya, dan
  legal (INF-13); Mengolah data bervolume besar dengan komputer
  (INF-13); Pengambilan keputusan dan prediksi berbasis data
  (INF-13).
- **Catatan soal:** menilai keterbukaan/kepercayaan/legalitas suatu
  sumber data; memilih dan menafsirkan visualisasi data; mengambil
  keputusan dan membuat prediksi dari data — sangat cocok untuk
  soal berbasis tabel/chart; visualisasi yang memuat data WAJIB
  dibuat terprogram dan presisi.

### Bab 3 — Strategi Algoritmik, Desain Struktur Data, dan Analisis Solusi
- **CP:** Fase F 3.1 Berpikir Komputasional — menganalisis persoalan
  yang bisa menghasilkan lebih dari satu solusi dengan beberapa
  strategi algoritmik, memberikan justifikasi efisiensi, kelebihan,
  dan keterbatasan tiap alternatif, memilih dan menerapkan solusi
  terbaik dengan merancang struktur data yang lebih kompleks dan
  abstrak (INF-06, INF-07, INF-08). Fase F 3.4 Algoritma dan
  Pemrograman — memahami konsep strategi algoritmik; mengembangkan
  program terstruktur berdasarkan strategi algoritmik yang tepat
  (INF-07, INF-08).
- **Submateri (buku):** A. Memahami Alur Proses Pengembangan Program
  (1. Menganalisis Permasalahan; 2. Mendesain Solusi;
  3. Mengimplementasikan Solusi dalam Bentuk Program;
  4. Menguji Program); B. Strategi Algoritmik dan Pemrograman
  (1. Rekursi; 2. Algoritma Greedy; 3. Pemrograman Dinamis);
  C. Desain Struktur Data (1. Larik (Array); 2. Karakter dan
  String).
- **Sub-materi CP (TP cache):** Alur proses pengembangan program dan
  produk teknologi digital (INF-06); Perencanaan dan desain solusi
  (INF-06); Pengembangan, pengujian, dan debugging program
  (INF-06); Strategi algoritmik: rekursi (INF-07); Strategi
  algoritmik: greedy (INF-07); Strategi algoritmik: pemrograman
  dinamis dan knapsack (INF-07); Membandingkan dan memilih strategi
  algoritmik yang optimal (INF-07); Desain struktur data kompleks:
  larik, karakter, dan string (INF-08).
- **Catatan soal:** menelusur rekursi/greedy/pemrograman dinamis
  pada contoh kecil dan menentukan keluarannya; membandingkan
  efisiensi dua strategi untuk satu persoalan beserta
  justifikasinya; memilih struktur data (larik/string) yang tepat;
  tahapan alur pengembangan program dan debugging — stimulus
  potongan algoritma dicetak sebagai teks; setiap stimulus WAJIB
  ditelusur ulang sebelum dipakai (lihat format-soal.md).
  **Bab gabungan:** satu bab memuat alur proses, strategi
  algoritmik, dan desain struktur data sekaligus.

### Bab 4 — Pengembangan Kemampuan Berpikir Komputasional dan Implementasi Algoritma
- **CP:** Fase F 3.4 Algoritma dan Pemrograman — mengembangkan
  program komputer terstruktur dalam notasi algoritma berdasarkan
  strategi algoritmik yang tepat; merancang dan mengimplementasikan
  sebuah program yang menggunakan struktur data kompleks dan tepat
  menggunakan library atau perangkat yang tersedia (INF-07,
  INF-08).
- **Submateri (buku):** A. Menerapkan Strategi Algoritmik dan
  Pemrograman (1. Problem Simulasi Burung; 2. Problem Pengelolaan
  Bank Darah; 3. Problem Persilangan Tanaman; 4. Problem
  Stoikiometri); B. Pengembangan Aplikasi Mobile dengan App
  Inventor; C. Pengembangan Aplikasi Kecerdasan Artifisial dengan
  App Inventor.
- **Sub-materi CP (TP cache):** Menerapkan strategi algoritmik pada
  masalah nyata (INF-07); Program terstruktur dan modular (INF-08);
  Pengembangan aplikasi mobile dengan App Inventor (INF-08);
  Pengembangan aplikasi kecerdasan buatan dengan App Inventor
  (INF-08).
- **Catatan soal:** menerapkan strategi algoritmik pada problem
  nyata (simulasi burung, bank darah, persilangan tanaman,
  stoikiometri); merancang program terstruktur dan modular;
  menilai rancangan aplikasi mobile dan aplikasi KA (App Inventor)
  — jangan menuntut penulisan program tekstual lengkap berbahasa
  tertentu dari bab ini; buku memakai App Inventor dan pseudocode.
  **Bab gabungan:** satu bab memuat penerapan strategi algoritmik,
  App Inventor mobile, dan App Inventor AI sekaligus.

### Bab 5 — Merancang Jaringan Komputer dan Konfigurasi Keamanannya
- **CP:** Fase F 3.1 Berpikir Komputasional — mengenali berbagai
  model jaringan komputer serta mampu melakukan pengiriman data
  antar perangkat dalam jaringan komputer dan troubleshooting
  permasalahan jaringan komputer (INF-09).
- **Submateri (buku):** A. Merancang Jaringan Komputer (1. Topologi
  Jaringan; 2. Model Jaringan Komputer; 3. Transmisi Data;
  4. Perangkat Jaringan Komputer); B. Instalasi dan Konfigurasi
  Jaringan Komputer (1. Menyiapkan Kabel UTP sebagai Media
  Transmisi; 2. Konfigurasi Jaringan Komputer; 3. Troubleshooting
  Jaringan Komputer); C. Keamanan Jaringan Komputer (1. Faktor-
  Faktor Keamanan Jaringan; 2. Konfigurasi Keamanan Jaringan).
- **Sub-materi CP (TP cache):** Model dan topologi jaringan komputer
  (INF-09); Transmisi data antar perangkat dalam jaringan (INF-09);
  Instalasi dan konfigurasi jaringan komputer (INF-09);
  Troubleshooting permasalahan jaringan komputer (INF-09);
  Keamanan jaringan komputer (INF-09).
- **Catatan soal:** memilih topologi/model jaringan yang tepat untuk
  suatu kebutuhan; menelusur alur transmisi data (paket, packet
  switching); mendiagnosis gangguan jaringan dari gejala yang
  diberikan; menilai konfigurasi keamanan jaringan — skema jaringan
  dibuat terprogram dan presisi, bukan generate AI.

**Total Bab Kelas XI: 5 Bab** (Bab 1–5).

## Kelas XII — Buku Siswa Informatika Kelas XII, Fase F (pemetaan tematis)

Seluruh pemetaan Bab XII ke CP 046 bersifat **tematis** (buku memakai
CP lama 033/2022 — lihat "Catatan kasus khusus" di atas). Judul bab
terverifikasi lewat OCR Daftar Isi BS XII dan BG XII.

### Bab 1 — Informatika Sekarang dan Masa Depan (tematis)
- **CP:** Fase F 3.2 Literasi Digital — memahami pemanfaatan
  platform loka pasar, perbankan digital, dompet digital beserta
  aspek keamanannya (konteks: teknologi digital masa kini) dan
  Fase F 3.3 Analisis Data — teknologi data saat ini (INF-10,
  INF-13, tematis).
- **Submateri (buku):** komputasi awan (cloud computing); big data
  dan kecerdasan artifisial; teknologi digital masa kini dan masa
  depan.
- **Sub-materi CP (TP cache):** Komputasi awan (cloud computing)
  (INF-10); Teknologi data saat ini: big data dan kecerdasan
  artifisial (INF-13).
- **Catatan soal:** menjelaskan konsep dan pemanfaatan komputasi
  awan; menilai peluang dan risiko big data dan KA; mengaitkan
  tren teknologi dengan kebutuhan pengguna — soal disusun dari
  CP/Panduan dengan buku sebagai konteks tematis, bukan klaim
  1:1.

### Bab 2 — Sistem Komputer (tematis)
- **CP:** Fase F 3.1 Berpikir Komputasional dan 3.4 Algoritma dan
  Pemrograman — konteks sistem komputer/embedded sebagai prasyarat
  pemrograman perangkat (INF-08, tematis).
- **Submateri (buku):** sistem komputer (komponen, arsitektur,
  dan cara kerja) sebagai konteks perangkat IoT/embedded.
- **Sub-materi CP (TP cache):** dipakai sebagai konteks sistem
  komputer untuk Pemrograman perangkat IoT dengan Arduino (INF-08)
  — sub-materi IoT itu sendiri rumah babnya Bab 3.
- **Catatan soal:** menjelaskan komponen dan alur kerja sistem
  komputer pada perangkat embedded; jangan mengklaim bab ini
  mengajarkan pemrograman IoT — pemrograman IoT rumahnya Bab 3.
  Bila guru meminta soal IoT, tawarkan Bab 3; Bab 2 dipakai untuk
  soal konsep sistem komputernya.

### Bab 3 — Berpikir Komputasional dan Algoritma Pemrograman (tematis)
- **CP:** Fase F 3.4 Algoritma dan Pemrograman — merancang dan
  mengimplementasikan sebuah program yang menggunakan struktur data
  kompleks dan tepat menggunakan library atau perangkat yang
  tersedia (INF-08, tematis).
- **Submateri (buku):** berpikir komputasional dan algoritma
  pemrograman; pemrograman perangkat IoT dengan Arduino (bahasa C
  Arduino).
- **Sub-materi CP (TP cache):** Pemrograman perangkat IoT dengan
  Arduino (INF-08).
- **Catatan soal:** menelusur program Arduino sederhana dan
  menentukan keluarannya; merancang program IoT untuk suatu
  kebutuhan; **bahasa pemrograman dapat diganti** (mis.
  MicroPython) sesuai perangkat sekolah — CP 046 tidak menyebut
  bahasa tertentu, buku memakai bahasa C Arduino. Jangan menuntut
  sintaks bahasa tertentu yang tidak diajarkan di sekolah murid.

### Bab 4 — Jaringan Komputer dan Internet (tematis)
- **CP:** Fase F 3.2 Literasi Digital — memahami konsep dan
  penerapan serta konfigurasi keamanan lanjut untuk konektivitas
  jaringan data lokal dan internet (INF-10, tematis).
- **Submateri (buku):** jaringan komputer dan internet (topologi,
  OSI, TCP/IP — pengulangan dari XI Bab 5); keamanan siber;
  tata kelola data dan keamanan database.
- **Sub-materi CP (TP cache):** Keamanan siber: ancaman dan
  pencegahan cyber crime (INF-10); Tata kelola data dan keamanan
  database (INF-10).
- **Catatan soal:** mengidentifikasi jenis ancaman siber dari suatu
  kasus (phishing, malware, dan sejenisnya) dan langkah
  pencegahannya; menilai tata kelola dan keamanan database —
  pendalaman dari XI Bab 5: bagian topologi/OSI/TCP/IP yang sudah
  diajarkan di XI jangan diujikan ulang sebagai materi baru di
  sini, kecuali sebagai prasyarat.

### Bab 5 — Dampak Sosial Informatika (tematis)
- **CP:** Fase F 3.2 Literasi Digital — memahami pemanfaatan
  teknologi digital dalam demokrasi; memahami hukum dan
  perundang-undangan terkait isu digital di Indonesia (INF-12,
  tematis).
- **Submateri (buku):** dampak sosial informatika; media sosial;
  UU ITE sebagai konteks dampak sosial.
- **Sub-materi CP (TP cache):** Dampak sosial informatika dan media
  sosial (INF-12).
- **Catatan soal:** mengevaluasi dampak positif dan negatif
  informatika dan media sosial pada individu dan masyarakat;
  menilai suatu kasus dari sisi hukum digital (UU ITE) — sangat
  cocok untuk soal analisis kasus dan esai SOLO.

### Bab 6 — Praktik Lintas Bidang (tematis)
- **CP:** Fase F 3.1 Berpikir Komputasional — memahami alur proses
  pengembangan program atau produk teknologi digital (INF-06,
  tematis).
- **Submateri (buku):** proyek lintas bidang (bukan khusus
  peluncuran produk) — dipakai sebagai wadah proyek peluncuran dan
  penyempurnaan produk digital.
- **Sub-materi CP (TP cache):** Peluncuran dan penyempurnaan produk
  digital (INF-06).
- **Catatan soal:** merancang rencana peluncuran dan penyempurnaan
  produk digital (pengujian, umpan balik pengguna, iterasi);
  mengevaluasi kualitas produk dari hasil pengujian — soal proyek/
  esai; jangan klaim bab ini bab khusus peluncuran produk, bab ini
  proyek lintas bidang yang dipakai sebagai wadahnya.

**Total Bab Kelas XII: 6 Bab** (Bab 1–6).

## Sub-materi CP tanpa bab khusus (soal dari CP/Panduan)

Tujuh sub-materi CP Fase F tidak punya bab khusus di Buku Siswa
X/XI/XII (6 penuh + 1 bagian). TP-nya tetap dipakai dari CP/Panduan;
dokumen soal TIDAK BOLEH mengarang Bab yang tidak ada. Di alur chat,
sub-materi ini diujikan lewat Langkah 4 (sebutkan namanya sebagai
tambahan di samping bab terpilih) atau sebagai UH tersendiri dengan
materi yang disebutkan eksplisit sebagai "soal dari CP — tidak ada bab
khusus". Kelas pada tabel mengikuti rumpun materinya
(semester-map RPM Informatika) — rekomendasi awal, guru boleh
mengoreksi.

| Sub-materi | Materi CP | Kelas | Keterangan |
|---|---|---|---|
| Kualitas, pemeliharaan, dan penyempurnaan program | INF-08 Struktur Data dan Pemrograman Lanjut (CP 3.4) | XI | Tidak ada bab khusus di buku kelas mana pun. TP dipakai dari CP 3.4/Panduan; semester mengikuti rumpun materi (XI Genap). |
| Merancang kebutuhan sistem komputer | INF-09 Sistem dan Keamanan Jaringan Komputer (CP 3.1) | XI | Tidak ada bab khusus di buku kelas mana pun (0 kemunculan "merancang kebutuhan sistem" di Buku XI). TP dipakai dari CP/Panduan; semester mengikuti rumpun materi (XI Genap). |
| Mengkreasi konten digital dengan peralatan dan metode yang bervariasi | INF-11 Literasi Informasi Lanjut (CP 3.2) | XI | Tidak ada bab khusus (0 kemunculan "mengkreasi konten"/"kreasi konten" di Buku XI). TP dipakai dari CP/Panduan; semester mengikuti rumpun materi (XI Ganjil). |
| Teknologi digital dalam demokrasi | INF-12 Keamanan, Hukum, dan Demokrasi Digital (CP 3.2) | XI | Tidak ada bab khusus ("demokrasi" 0 kemunculan di Buku XI dan BG XII). TP dipakai dari CP/Panduan; semester mengikuti rumpun materi (XI Ganjil). |
| Pengelolaan kata sandi dan autentikasi dua langkah beragam moda | INF-12 Keamanan, Hukum, dan Demokrasi Digital (CP 3.2) | XI | Tidak ada bab khusus (kata sandi/autentikasi dua langkah hanya disebut sepintas di Buku XI). TP dipakai dari CP/Panduan; semester mengikuti rumpun materi (XI Ganjil). |
| Platform lokapasar, perbankan digital, dan dompet digital | INF-12 Keamanan, Hukum, dan Demokrasi Digital (CP 3.2) | XI | Tidak ada bab khusus (hanya disebut sepintas di Buku XI). TP dipakai dari CP/Panduan; semester mengikuti rumpun materi (XI Ganjil). |
| Menyaring konten negatif di dunia digital (bagian dari sub-materi INF-05 "Digitalisasi budaya Indonesia dan menyaring konten negatif") | INF-05 Aspek Hukum dan Profesi (CP 2.2) | X | Sebagian: "digitalisasi budaya Indonesia" ada di Buku X Bab 3 (sub-bab D), tetapi "menyaring konten negatif" tidak punya sub-bab khusus di buku kelas mana pun. TP bagian itu dipakai dari CP/Panduan. |

**Total satuan pilih: 15 Bab** (Kelas X: 4 Bab; Kelas XI: 5 Bab;
Kelas XII: 6 Bab), ditambah 7 sub-materi CP tanpa bab khusus yang
diujikan dari CP/Panduan.

## Yang TIDAK tercakup di Buku Siswa X/XI/XII
- Strategi algoritmik lanjut (rekursi, greedy, pemrograman dinamis)
  dan struktur data kompleks (larik, karakter, string) — bukan materi
  Kelas X; rumahnya XI Bab 3. Jangan menuntutnya dari Bab X.
- Analisis data bervolume besar, sumber data terbuka, dan prediksi
  berbasis data — bukan materi Kelas X (Fase E hanya 2 elemen);
  rumahnya XI Bab 2.
- Keamanan siber mendalam (ancaman cyber crime, tata kelola
  database) — bukan materi Kelas X Bab 4; rumahnya XII Bab 4.
- Pemrograman perangkat IoT — bukan materi Kelas XI; rumahnya
  XII Bab 3 (bahasa C Arduino di buku; bahasa dapat diganti
  sesuai perangkat sekolah).
- Bila user meminta soal untuk materi di luar 15 Bab di atas, jelaskan
  bahwa buku kelas yang dipilih tidak memuatnya dan tawarkan kelas/
  bab yang tersedia — jangan mengarang konten dari luar patokan.

## Pertanyaan terbuka
- Pembagian semester XI dan XII seluruhnya asumsi urutan bab
  (XI Bab 1–2 Ganjil / Bab 3–5 Genap; XII Bab 1–3 Ganjil /
  Bab 4–6 Genap) — menunggu konfirmasi guru/ATP sekolah.
- Buku Panduan Guru XII (hlm. 15) menulis kedelapan elemen
  Informatika Kelas XII "dipetakan ke dalam tujuh bab" dan
  menyebut tujuh nama (Informatika Sekarang dan Masa Depan,
  Berpikir Komputasional, Sistem Komputer, Jaringan Komputer
  Internet, Algoritma dan Pemrograman, Dampak Sosial Informatika,
  Praktik Lintas Bidang) — sedangkan Buku Siswa XII hanya punya 6 bab ("Berpikir Komputasional" dan "Algoritma dan Pemrograman"
  digabung menjadi satu bab, Bab 3). Skill ini mengikuti Buku Siswa (6 bab); selisih ini dicatat sebagai ambiguitas terbuka.
- Penugasan kelas untuk 6 sub-materi tanpa bab khusus mengikuti
  rumpun materi (semester-map RPM) — belum dikonfirmasi guru.
