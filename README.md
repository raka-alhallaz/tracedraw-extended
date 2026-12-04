<div align="center">
  <br>
  <img src="assets/icon/tracedraw-256.png" alt="TraceDraw Extended" width="115">
  <h1>TraceDraw Extended</h1>
  <p>
    <b>Ilustrasi vektor, tata letak halaman, dan kebutuhan cetak profesional — editor vektor <i>open-source</i> murni yang dirakit dari nol pakai bahasa Rust.</b>
  </p>
  <p>
    Mulai dari halaman & lapisan, kurva & titik simpul, teks artistik & paragraf, pewarnaan & garis tepi, efek langsung, simbol, standar PDF/X, sampai dukungan file asli <code>.cdr</code> — semuanya kumpul jadi satu aplikasi natif untuk Windows dan Android.
  </p>

  <p>
    <img alt="Written in Rust" src="https://img.shields.io/badge/Dibangun_dengan-Rust-b7410e?style=for-the-badge&logo=rust&logoColor=white">
    <img alt="License: MIT or Apache-2.0" src="https://img.shields.io/badge/Lisensi-MIT_%2F_Apache--2.0-2d3748?style=for-the-badge">
    <img alt="Status: Beta" src="https://img.shields.io/badge/Status-Beta-d97706?style=for-the-badge">
  </p>

  <br>

  <p>
    <a href="https://github.com/raka-alhallaz/tracedraw-extended/releases/tag/nightly">
      <img src="https://img.shields.io/badge/⬇-Unduh Disini-2563eb?style=for-the-badge" alt="Unduh Rilis Nightly">
    </a>
  </p>
  <p>
    <a href="docs/features.md"><b>Status Fitur</b></a> &nbsp;&bull;&nbsp;
    <a href="CONTRIBUTING.md"><b>Kontribusi</b></a>
  </p>

  <br>

  <img src="docs/images/tracedraw-hero.jpg" alt="Tampilan antarmuka TraceDraw Extended" width="100%">
  <br>
  <sub><i>Poster ilustrasi danau saat senja yang digambar dalam lima lapisan, dengan judul terseleksi, pengaturan huruf, dan daftar objek aktif di panel samping.</i></sub>

  <br><br>

  <p>
    <a href="#fitur-unggulan">Fitur Unggulan</a> &nbsp;&bull;&nbsp;
    <a href="#semua-lengkap-dalam-satu-paket">Kelengkapan Alat</a> &nbsp;&bull;&nbsp;
    <a href="#dukungan-file-cdr-mandiri">Dukungan .cdr</a> &nbsp;&bull;&nbsp;
    <a href="#di-balik-layar">Arsitektur</a> &nbsp;&bull;&nbsp;
    <a href="#mari-berkontribusi">Bantuan & Kontribusi</a> &nbsp;&bull;&nbsp;
    <a href="#dokumentasi">Dokumentasi</a>
  </p>
</div>

<br>

---

### Kenapa Harus Melirik TraceDraw Extended?

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Ruang Kerja Desktop yang Betulan Lengkap</h3>
      Ada bilah menu, bilah properti kontekstual, kotak alat dengan menu terbang, 49 panel yang bebas dipasang-lepas, palet warna, penggaris, garis bantu, sampai navigator halaman. Semuanya diracik biar tetap nyaman dipakai maraton desain berjam-jam.
    </td>
    <td width="50%" valign="top">
      <h3>Natif, Ngebut, dan Nggak Rakus Memori</h3>
      Dibangun di atas <code>egui</code> dengan <i>renderer</i> CPU yang presisi tanpa perlu repot pasang <i>runtime</i> tambahan. Bebas dari Electron atau <i>web view</i> — tetap jalan mulus bahkan di PC lawas keluaran 2010 (OpenGL 2.1) maupun langsung di peramban lewat WebAssembly.
    </td>
  </tr>
</table>

<br>

---

## Fitur Unggulan

> **Catatan Visual:** Seluruh tangkapan layar di bawah ini dijepret otomatis langsung dari TraceDraw lewat `scripts/visual/readme_shots.sh`. Karya ilustrasinya sendiri dibuat murni dari nol oleh `apps/tracedraw-cli/examples/showcase.rs`, lengkap dengan tampilan tema *Dark* dan *Medium Dark*.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-curves.jpg" alt="Pengeditan kurva dan titik simpul" width="100%">
      <br>
      <sub><i>Alat Shape beraksi pada objek daun dengan seluruh titik simpul dan tuas kendali terpilih.</i></sub>
      <h3>Kurva yang Nurut Diajak Nego</h3>
      Mau gambar bebas atau presisi? Pilih saja <i>Freehand</i>, <i>Bezier</i>, <i>Pen</i>, <i>Curvature Pen</i>, <i>B-Spline</i>, <i>Polyline</i>, atau <i>3-Point Curve</i>. Titik simpulnya bisa diatur mau lancip, halus, atau simetris — ditambah fitur tambah, hapus, gabung, pisah, kurangi simpul, sampai mode elastis.
      <br><br>
      Urusan potong-memotong objek juga beres berkat <i>weld, trim, intersect, simplify, front/back minus</i>, <i>Shape Builder</i> interaktif, hingga <i>Smear, Twirl, Attract, Repel, Roughen, Knife, Eraser,</i> dan <i>Crop</i>.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-effects.jpg" alt="Enam efek langsung dalam satu halaman" width="100%">
      <br>
      <sub><i>Enam efek langsung kumpul dalam satu halaman dengan pengaturan langkah Blend di panel kanan.</i></sub>
      <h3>Efek yang Tetap Hidup (Non-Destruktif)</h3>
      Mainkan efek <i>Blend, Contour, Extrude, Drop Shadow, Inner Shadow, Block Shadow, Envelope, Distort, Perspective, Bevel, Symmetry,</i> 13 jenis <i>Lens</i>, plus transparansi dengan beragam mode pencampuran.
      <br><br>
      Kabar baiknya, setiap efek menempel secara dinamis pada objek. Jadi kapan pun kamu berubah pikiran, tinggal otak-atik lagi lewat panel atau bilah properti tanpa merusak bentuk aslinya.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-type.jpg" alt="Tata letak tipografi dan kolom paragraf" width="100%">
      <br>
      <sub><i>Dua kolom paragraf rata kanan-kiri lengkap dengan drop cap, pemenggalan kata, dan panel Text.</i></sub>
      <h3>Tipografi & Tata Letak Presisi</h3>
      Bikin judul mencolok pakai teks artistik atau susun artikel panjang dengan teks paragraf dalam bingkai. Atur kolom, perataan, pemenggalan kata, indentasi, tabulasi, poin, <i>drop cap</i>, spasi baris, teks membungkus objek, hingga teks yang melengkung mengikuti jalur kurva.
      <br><br>
      Dilengkapi juga dengan pemeriksa ejaan, cari & ganti, penjelajah glif, dukungan fitur OpenType, dan manajer huruf otomatis.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-fills.jpg" alt="Delapan jenis pewarnaan objek" width="100%">
      <br>
      <sub><i>Delapan jenis isi warna dengan alat Interactive Fill yang menyunting gradasi langsung di atas objek.</i></sub>
      <h3>Segala Jenis Pewarnaan & Garis</h3>
      Dari warna solid (RGB, CMYK, Gray, HSB, HSL, Lab, YIQ), gradasi multi-titik (linear, radial, kerucut, persegi), pola dua warna, pola bitmap & vektor, tekstur prosedural, sampai <i>Mesh Fill</i> dan <i>Area Fill</i> yang rumit sekalipun.
      <br><br>
      Garis tepinya pun tidak kalah fleksibel: ketebalan bervariasi, garis putus-putus, ujung panah, mata pena kaligrafi, serta pengaturan bentuk sudut dan ujung garis.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-bitmaps.jpg" alt="Efek Swirl pada gambar bitmap" width="100%">
      <br>
      <sub><i>Pratinjau sebelum dan sesudah pada efek Effects &rsaquo; Distort &rsaquo; Swirl.</i></sub>
      <h3>Olah Gambar Bitmap Tanpa Pindah Aplikasi</h3>
      Impor PNG, JPEG, BMP, GIF, TIFF, WebP, dan JPEG XL, atau ubah vektor jadi bitmap dalam sekejap. Tersedia <b>111 efek bitmap</b> dalam 17 kategori yang dilengkapi pratinjau sebelum dan sesudah.
      <br><br>
      Efeknya tercatat rapi di daftar properti objek, jadi gampang diubah, disembunyikan, atau dihapus. Ada juga pengubah mode warna, penghapus latar belakang lokal (tanpa ketergantungan AI), pelurusan, pemotongan, dan pengatur resolusi.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-trace.jpg" alt="Dialog Trace Bitmap" width="100%">
      <br>
      <sub><i>Trace Bitmap dengan preset Flat Colors menyulap gambar piksel menjadi kurva vektor.</i></sub>
      <h3>Sulap Piksel Jadi Kurva Vektor</h3>
      Fitur <b>Trace Bitmap</b> siap mengubah gambar piksel menjadi kurva vektor yang bisa diedit bebas: mulai dari pelacakan otomatis sekali klik, pelacakan garis tepi hingga 256 warna lengkap dengan hapus latar, sampai pelacakan garis tengah untuk sketsa.
      <br><br>
      Tersedia 8 preset praktis dan opsi penyempurnaan geometris biar tepian logo berubah jadi garis lurus, busur, dan lingkaran yang mulus.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-export.jpg" alt="Dialog ekspor ke PNG dengan pratinjau" width="100%">
      <br>
      <sub><i>Dialog ekspor ke format PNG lengkap dengan pratinjau, dimensi piksel, dan estimasi ukuran file.</i></sub>
      <h3>Ekspor ke Mana Saja, Siap Naik Cetak</h3>
      Kirim hasil karyamu ke format SVG, PDF (termasuk standar cetak PDF/X-1a, X-3, X-4 dengan <i>bleed</i>), EPS, PostScript, AI, DXF, EMF, WMF, HPGL, PSD, HTML, hingga berbagai format gambar dengan resolusi sesuka hati.
      <br><br>
      Urusan percetakan makin tenang berkat fitur imposisi halaman, susunan buklet, tanda potong, pemisahan pelat warna, pengecekan <i>Preflight</i>, serta <i>Data Merge</i> dari file CSV atau XLSX.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-languages.jpg" alt="Antarmuka TraceDraw dalam bahasa Jepang" width="100%">
      <br>
      <sub><i>Halaman yang sama dengan antarmuka aplikasi yang beralih ke bahasa Jepang.</i></sub>
      <h3>Fasih Bahasa Indonesia & 20+ Bahasa Dunia</h3>
      Antarmuka aplikasi sudah tersedia dalam Bahasa Indonesia, Inggris, Jepang, Mandarin, Arab (mendukung tata letak kanan-ke-kiri), Jerman, Prancis, Spanyol, Korea, Rusia, dan masih banyak lagi — lengkap dengan dukungan huruf sistem untuk tiap aksara.
      <br><br>
      Mau ganti bahasa di tengah jalan? Tinggal klik lewat menu <i>Options &rsaquo; Global</i> tanpa perlu mulai ulang.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-painterly.jpg" alt="Ilustrasi dengan kuas artistik" width="100%">
      <br>
      <sub><i>Alat Painterly Brush beserta pilihan jenis kuas pada bilah properti.</i></sub>
      <h3>Melukis Ekspresif dengan Kuas Artistik</h3>
      Tersedia 12 kuas artistik dalam 3 kelompok karakter (kapur, arang, pastel; tinta basah, cat air, kuas kering; bulu kuas, semprotan, bintik, awan, pita sutra) untuk goresan bebas maupun garis tepi objek.
      <br><br>
      Serunya lagi, setiap sapuan kuas ini tetap berupa kurva vektor murni yang bisa dibentuk ulang, diganti warnanya, dan diekspor ke SVG maupun PDF.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-perspective.jpg" alt="Menggambar dalam kisi perspektif" width="100%">
      <br>
      <sub><i>Fitur Draw in Perspective dengan kisi perspektif satu titik hilang.</i></sub>
      <h3>Menggambar dalam Perspektif Tanpa Pusing</h3>
      Pakai kisi perspektif 1, 2, atau 3 titik hilang dengan titik lenyap yang bebas digeser. Apa pun yang kamu gambar otomatis menempel akurat pada bidang lantai, dinding, atau langit-langit, dan tetap bisa disunting belakangan.
      <br><br>
      Ditemani garis tepi berketebalan dinamis, mode fokus bebas gangguan, tampilan multi-halaman, dan panel komentar untuk revisi bareng tim.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-builder.webp" alt="Penggunaan alat Shape Builder" width="100%">
      <br>
      <sub><i>Shape Builder menyoroti bagian irisan yang akan digabungkan saat kursor diseret.</i></sub>
      <h3>Rakit Bentuk dari Irisan Objek</h3>
      Pilih beberapa objek yang saling bertumpuk, dan <b>Shape Builder</b> langsung memetakan setiap area irisannya. Tinggal seret kursor untuk menggabungkan bagian, tahan <code>Alt</code> untuk memotong, atau klik untuk memisahkannya jadi objek mandiri.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-picture.webp" alt="Mode penyuntingan foto di dalam dokumen" width="100%">
      <br>
      <sub><i>Image &rsaquo; Edit Inside: penyesuaian warna langsung di dalam area seleksi foto.</i></sub>
      <h3>Edit Foto Langsung di Dalam Kanvas</h3>
      Klik ganda pada gambar bitmap, dan jendela kerja seketika berubah jadi editor foto lengkap dengan lapisan, masker, 28 mode pencampuran, seleksi laso/tongkat ajaib, kuas kloning, <i>liquify</i>, hingga lapisan penyesuaian warna.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-generators.webp" alt="Panel Shape Generator Guilloche" width="100%">
      <br>
      <sub><i>Object &rsaquo; Create &rsaquo; Shape Generator menghasilkan pola guilloche presisi.</i></sub>
      <h3>Generator Pola Otomatis</h3>
      Bikin 24 jenis pola vektor rumit dalam hitungan detik dengan pratinjau langsung: kisi titik, ubin Truchet, gelombang garis, sel Voronoi, <i>halftone</i>, spirograf, <i>guilloche</i>, fraktal, sampai arsiran. Ada juga <i>Symbol Scatter</i>, <i>Frame Generator</i>, dan efek 3D.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-tracecut.webp" alt="Jendela TraceCut untuk stiker" width="100%">
      <br>
      <sub><i>Tools &rsaquo; TraceCut membuat garis potong CutContour lengkap dengan bleed pada stiker.</i></sub>
      <h3>Siap Tempur untuk Mesin Cutting & CNC</h3>
      <b>TraceCut</b> menyiapkan desainmu untuk mesin <i>cutting plotter</i> dan CNC: keluaran HPGL, jalur <i>G-code</i>, garis <i>CutContour</i> lengkap dengan <i>bleed</i>, tanda registrasi, penataan otomatis di lembaran atau gulungan, estimasi waktu potong, sampai pembuat pola kotak kemasan.
    </td>
  </tr>
</table>

<br>

---

## Semua Lengkap dalam Satu Paket

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>70 Alat Desain</h4>
      Pick &middot; Freehand Pick &middot; Free Transform &middot; Shape &middot; Smooth &middot; Smear &middot; Twirl &middot; Attract &middot; Repel &middot; Smudge &middot; Roughen &middot; Variable Outline &middot; Join &middot; Crop &middot; Knife &middot; Segment Delete &middot; Eraser &middot; Shape Builder &middot; Zoom &middot; Pan &middot; Freehand &middot; 2-Point Line &middot; Bezier &middot; Pen &middot; B-Spline &middot; Curvature Pen &middot; Polyline &middot; 3-Point Curve &middot; Shape Recognition &middot; Sketch &middot; Brush Strokes &middot; Painterly Brush &middot; Rectangle &middot; Ellipse &middot; Polygon &middot; Star &middot; Spiral &middot; Common Shapes &middot; Action Lines &middot; Speech Balloon &middot; Graph Paper &middot; Shape Generator &middot; Text &middot; Table &middot; 5 alat dimensi &middot; 3 konektor &middot; Edit Anchor &middot; Drop/Inner/Block Shadow &middot; Contour &middot; Blend &middot; Distort &middot; Envelope &middot; Extrude &middot; Transparency &middot; 2 pipet warna &middot; Interactive/Area/Mesh Fill &middot; Outline Pen & Colour
    </td>
    <td width="33%" valign="top">
      <h4>50 Panel Kerja</h4>
      Properties &middot; Objects &middot; Hints &middot; Transformations &middot; Undo &middot; Align and Distribute &middot; Combine Shapes &middot; Repeat Copies &middot; Text &middot; Glyphs &middot; Colour &middot; Colour Styles &middot; Object Styles &middot; Find and Replace &middot; Scripts &middot; Palettes &middot; Lens &middot; Blend &middot; Contour &middot; Envelope &middot; Extrude &middot; Bevel &middot; Brush Strokes &middot; Color Mask &middot; Object Data &middot; Links &middot; Symbols &middot; Pages &middot; Guidelines &middot; Fonts &middot; Font Sampler &middot; Corners &middot; Join Curves &middot; Fit Objects to Path &middot; Coordinates &middot; Vector/Picture Mosaic &middot; Shape Generator &middot; Math Shapes &middot; Symbol Scatter &middot; Frame Generator &middot; Mockup &middot; 3D Revolve & Inflate &middot; Shelf &middot; Effects &middot; Export &middot; Comments &middot; AI Generate &middot; Macro Manager &middot; Data Merge (ditambah 8 panel khusus mode edit foto)
    </td>
    <td width="33%" valign="top">
      <h4>Dokumen & Halaman</h4>
      Dokumen multi-halaman dengan <i>Page Overview</i>, lapisan & lapisan master (semua, ganjil, atau genap), garis bantu berbagai sudut, kisi, <i>snapping</i> presisi ke objek/kisi/piksel, panduan dinamis, latar halaman, <i>bleed</i>, tabel, simbol, bingkai klip, tab multi-dokumen, dan pencadangan otomatis.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4>Manajemen Warna</h4>
      Model warna lengkap (RGB, CMYK, Lab, dll.), warna registrasi, gaya & harmoni warna, manajer palet, palet dokumen, manajemen warna ICC dengan <i>rendering intent</i>, warna pratinjau cetak (<i>proof colours</i>), simulasi <i>overprint</i>, dan pemisahan pelat warna.
    </td>
    <td width="33%" valign="top">
      <h4>Format File</h4>
      <b>Buka:</b> <code>.tdraw</code>, <code>.cdr</code> (v1–27) & templatnya, CMX, SVG/SVGZ, PDF, AI, EPS, PS, PRN, DXF, PSD/PSB, EMF, WMF, HPGL (PLT), TXT, RTF, DOCX, XLSX, CSV, TSV, PMD, PM6, P65, serta berbagai format bitmap (termasuk JPEG XL).
      <br><br>
      <b>Simpan & Ekspor:</b> <code>.tdraw</code>, <code>.cdr</code> (v7–27), SVG, PDF, AI, EPS, PS, DXF, EMF, WMF, PLT, PSD, HTML, PNG, JPEG, JPEG XL, WebP, GIF, BMP, dan TIFF.
    </td>
    <td width="33%" valign="top">
      <h4>Kenyamanan Harian</h4>
      Riwayat <i>Undo/Redo</i> visual &middot; duplikat, kloning & pengulangan objek &middot; perataan & distribusi &middot; pintasan papan ketik dan ruang kerja kustom &middot; bilah alat pribadi &middot; pengaturan skala antarmuka &middot; layar sambutan berisi proyek terbaru dan templat.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4>Plotter & CNC</h4>
      <b>TraceCut</b> (<i>Tools &rsaquo; TraceCut</i>): keluaran HPGL dengan kompensasi pisau, <i>overcut</i>, jalur <i>G-code</i>, garis <i>CutContour</i> di PDF/EPS/SVG, tanda registrasi, penataan hemat bahan (<i>nesting</i>), kalkulasi biaya/waktu potong, lubang mata ayam, serta generator pola kotak.
    </td>
    <td width="33%" valign="top">
      <h4>Generator Objek</h4>
      <i>Shape Generator</i> (24 jenis pola), <i>Math Shapes</i> (kurva rumus matematika pada bidang Kartesius), <i>Symbol Scatter</i>, <i>Frame Generator</i>, <i>mockup</i> produk, <i>3D Revolve & Inflate</i>, grafik data, kode QR, kode batang (<i>barcode</i>), efek kilau cahaya, dan penomoran halaman otomatis.
    </td>
    <td width="33%" valign="top">
      <h4>Cetak & Produksi</h4>
      Pratinjau imposisi lembar cetak, pengaturan buklet dengan kompensasi lipatan (<i>creep</i>), tanda potong & registrasi, pemeriksaan <i>Preflight</i> otomatis, standar PDF/X, kompresi gambar PDF sesuai target ukuran file, <i>Data Merge</i>, dan pelacak waktu pengerjaan desain.
    </td>
  </tr>
</table>

<br>

---

## Dukungan File `.cdr` Mandiri

Dukungan format `.cdr` di TraceDraw dirakit dalam <i>crate</i> terpisah (`crates/cdr-format` untuk struktur berkas dan `crates/cdr` untuk urusan baca-tulis dokumen) lewat pendekatan <i>clean-room</i> — murni mengandalkan dokumentasi format publik dan sampel file milik sendiri, tanpa kode hasil dekompilasi. Catatan transparansi lengkapnya bisa kamu cek di [`CLEANROOM.md`](CLEANROOM.md) dan [`docs/cdr-format.md`](docs/cdr-format.md).

- **Rangkul Semua Generasi Kontainer:** Mulai dari format klasik `WL` (versi 1–2), kontainer RIFF (versi 3–13 dengan aliran terkompresi sejak versi 7), paket ZIP (versi 14–15), sampai aliran terpisah pada versi 16 ke atas, termasuk file pertukaran CMX.
- **Terjemahan Elemen yang Akurat:** Halaman, lapisan, lapisan master, garis bantu, persegi panjang, elips, poligon, bintang, kurva beserta tipe simpulnya, teks artistik & paragraf (termasuk teks pada jalur), grup, bingkai klip, bitmap CMYK, pewarnaan solid/gradasi/pola/tekstur, garis tepi berpanah, transparansi, huruf tertanam, hingga palet dokumen diterjemahkan dengan presisi. Kalau ada elemen yang belum terpetakan, aplikasi akan melaporkannya secara jujur tanpa diam-diam menghapusnya.
- **Simpan Ulang Sesuai Versi Target:** Dokumen bisa disimpan kembali ke `.cdr` versi 7 hingga 27 maupun format natif `.tdraw`. Khusus versi 16 ke atas, file juga bisa menyertakan profil warna CMYK dan huruf yang dipakai.
- **Tahan Banting Terhadap File Rusak:** Sudah melewati pengujian mutasi (`tracedraw-cli stress`) dan pembatasan dekompresi, jadi aplikasi tidak akan mendadak tumbang saat kamu membuka file yang korup.

<br>

---

## Di Balik Layar

- **Arsitektur Inti yang Rapi:** Model data dokumen dan mesin perintah tinggal di `crates/core` tanpa ketergantungan kode tampilan, sementara aplikasi desktop `egui` bertugas sebagai lapisan antarmuka yang ringan di atasnya.
- **Satu Mesin Perender Konsisten:** Mengandalkan rasterizer CPU berbasis `tiny-skia` untuk kanvas, ekspor, dan pratinjau — menjamin apa yang kamu lihat di layar sama persis dengan hasil akhirnya.
- **Bersahabat dengan Komputer Lawas:** Mendukung Direct3D 12, Vulkan, Metal, OpenGL (termasuk pipeline fungsi tetap untuk kartu grafis lawas OpenGL 2.1 seperti Intel HD Graphics tahun 2010), sampai mode perangkat lunak otomatis kalau GPU sedang bermasalah.
- **Mesin Teks Mandiri:** Memuat huruf sistem lewat `fontdb`, pembentukan aksara kompleks via `rustybuzz`, plus mesin tata letak paragraf buatan sendiri.
- **Bisa Jalan di Peramban:** Seluruh kode editor siap dikompilasi ke WebAssembly.
- **Teruji Ketat:** Dikawal oleh lebih dari 6.000 pengujian otomatis, mulai dari uji bolak-balik format file, uji input korup, geometri efek, hingga verifikasi visual antarmuka tanpa kepala (<i>headless</i>).

<br>

---

## Mari Berkontribusi

Siapa saja boleh ikut nimbrung mengembangkan proyek ini, baik lewat baris kode maupun masukan non-teknis:

- **Uji Coba File `.cdr` Koleksimu:** Punya file `.cdr` (yang aman dibagikan) tapi belum terbuka mulus? Kirimkan lewat [laporan isu](https://github.com/tracedraw/tracedraw/issues/new?template=cdr_file.yml). File versi lawas (v4, v6) serta file dengan efek perspektif atau pola bakal sangat membantu menyempurnakan pembaca format.
- **Uji Interoperabilitas:** Coba buka file sampel dari cabang [`interop`](https://github.com/tracedraw/tracedraw/tree/interop/bundles) di aplikasi vektor lain untuk mengecek kompatibilitas versi 7 hingga 15.
- **Laporkan Bug:** Temukan perilaku aneh? Sertakan langkah reproduksi dan tangkapan layarnya lewat [formulir laporan bug](https://github.com/tracedraw/tracedraw/issues/new?template=bug_report.yml).
- **Haluskan Terjemahan Bahasa Indonesia:** Bantu tinjau berkas bahasa di `apps/tracedraw/lang/` supaya istilah desain grafisnya terasa makin luwes dan pas di telinga desainer lokal.
- **Ambil Fitur atau Pemaketan:** Pilih fitur yang masih terbuka di [`docs/features.md`](docs/features.md) atau bantu urusan pemaketan untuk Flatpak, Homebrew, winget, maupun AUR.

> Sebelum mengirim *Pull Request*, pastikan kamu sudah membaca aturan main *clean-room* dan alur kontribusi di [`CONTRIBUTING.md`](CONTRIBUTING.md).

<br>

---

## Kebijakan Penandatanganan & Privasi

- **Keamanan Rilis:** Semua binari rilis dirakit otomatis lewat GitHub Actions ([`build.yml`](.github/workflows/build.yml)). Kalau Windows memunculkan peringatan *SmartScreen* karena rilis Nightly belum memakai sertifikat komersial, cukup klik *More info &rsaquo; Run anyway*.
- **Privasi Terjaga:** Aplikasi ini tidak diam-diam mengirim data apa pun ke internet tanpa izinmu. Saat pertama kali dijalankan, aplikasi akan bertanya dulu apakah kamu mengizinkan pengecekan pembaruan harian ke `api.github.com` (tanpa mengirim data pengguna atau isi dokumen). Opsi ini bebas kamu matikan kapan saja di *Tools &rsaquo; Options &rsaquo; Global &rsaquo; General*. Penjelasan lengkapnya ada di [`PRIVACY.md`](PRIVACY.md).

<br>

---

## Dokumentasi

| Dokumen | Cakupan Pembahasan |
| :--- | :--- |
| [Panduan Pengguna](https://tracedraw.github.io/tracedraw/help/en/index.html) | Manual lengkap beserta tangkapan layar (bisa juga dibuka langsung lewat tombol `?` atau `F1` di aplikasi) |
| [`docs/features.md`](docs/features.md) | Daftar lengkap setiap fitur beserta status perkembangannya |
| [`docs/behavior/`](docs/behavior/) | Perilaku baku, pintasan papan ketik, dan rumus tiap alat |
| [`docs/architecture.md`](docs/architecture.md) | Struktur *crate*, aliran data, satuan ukur, *rendering*, dan pemrosesan teks |
| [`docs/decisions.md`](docs/decisions.md) | Pertimbangan teknis di balik pemilihan tumpukan teknologi |
| [`docs/acceptance.md`](docs/acceptance.md) | Kriteria kelayakan dan pengujian fitur |
| [`docs/cdr-format.md`](docs/cdr-format.md) | Spesifikasi pembaca `.cdr` yang sudah terkonfirmasi maupun asumsi teknis |
| [`docs/i18n.md`](docs/i18n.md) | Panduan lokalisasi dan bahasa antarmuka |
| [`docs/roadmap.md`](docs/roadmap.md) | Peta jalan pengembangan proyek |
| [`CLEANROOM.md`](CLEANROOM.md) | Dokumentasi asal-usul pengetahuan tiap format berkas |
| [`ATTRIBUTION.md`](ATTRIBUTION.md) | Daftar aset bawaan beserta lisensinya |
| [`CONTRIBUTORS.md`](CONTRIBUTORS.md) | Daftar kontributor kode, pengujian, dan pelapor isu |

<br>

---

## Lisensi & Kredit

TraceDraw dirilis di bawah lisensi ganda **[MIT](LICENSE-MIT)** atau **[Apache-2.0](LICENSE-APACHE)**, silakan pilih yang paling cocok dengan kebutuhanmu.  
Hak Cipta &copy; 2026 Anggota dan Kontributor TraceDraw.

Diciptakan oleh **Ighor Toth** selaku pendiri dan pengelola utama proyek hulu, bersama para pengelola TraceDraw dan kontributor komunitas. Seluruh aset huruf, ikon, dan ilustrasi tangkapan layar dibuat khusus untuk TraceDraw dengan lisensi terbuka yang tercatat rapi di [`ATTRIBUTION.md`](ATTRIBUTION.md).

<br>

<div align="center">
  <sub>
    TraceDraw dan TraceDraw Extended adalah proyek <i>open-source</i> independen yang tidak berafiliasi, didukung, maupun disponsori oleh Corel Corporation, Alludo, atau vendor perangkat lunak lainnya. CorelDRAW adalah merek dagang terdaftar milik Corel Corporation. Dukungan format <code>.cdr</code> diimplementasikan secara mandiri dari catatan format publik demi interoperabilitas. Perangkat lunak ini disediakan "sebagaimana adanya" tanpa jaminan apa pun.
  </sub>
</div>