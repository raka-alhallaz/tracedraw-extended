<div align="center">
  <br>
  <img src="assets/icon/tracedraw-256.png" alt="TraceDraw Extended" width="115">
  <h1>TraceDraw Extended</h1>
  <p>
    <b>Editor vektor dan cetak profesional <i>open-source</i> berbasis Rust.</b><br>
    Fork langsung dari <a href="https://github.com/tracedraw/tracedraw">TraceDraw</a> dengan peningkatan pengalaman Android serta pembaruan berkelanjutan untuk desktop.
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
  <sub><i>Ilustrasi lima lapisan dengan pengaturan tipografi dan manajemen objek aktif di panel samping.</i></sub>

  <br><br>

  <p>
    <a href="#tentang-fork-extended">Tentang Fork</a> &nbsp;&bull;&nbsp;
    <a href="#fitur-unggulan">Fitur Unggulan</a> &nbsp;&bull;&nbsp;
    <a href="#ringkasan-kemampuan">Kemampuan</a> &nbsp;&bull;&nbsp;
    <a href="#dukungan-file-cdr">Dukungan .cdr</a> &nbsp;&bull;&nbsp;
    <a href="#dokumentasi">Dokumentasi</a>
  </p>
</div>

<br>

---

## Tentang Fork Extended

**TraceDraw Extended** adalah cabang pengembangan (*fork*) aktif dari proyek hulu [TraceDraw](https://github.com/tracedraw/tracedraw) yang tetap menyinkronkan fitur-fitur baru untuk desktop sekaligus menghadirkan perbaikan teknikal mendalam pada sisi Android:

- **Perbaikan Pintasan Keyboard Android:** Memperbaiki pemetaan tombol huruf (`A–Z`) dan angka pada keyboard fisik maupun virtual Android agar pintasan bekerja konsisten seperti di Windows (misalnya menekan `P` kini langsung menjalankan *Center to Page*).
- **Kalibrasi Posisi Kursor Android:** Memperbaiki bug pergeseran koordinat input sehingga posisi kursor internal TraceDraw kini sejajar dan presisi mengikuti kursor sistem Android (tidak lagi meleset ke atas).
- **Drag Obyek:** Kini obyek bisa digeser dan dipindahkan tanpa harus pick tool, selama kursor berada di center at  au node obyek tersebut.
- **Pembaruan Seimbang Desktop & Mobile:** Seluruh fitur dan penyempurnaan dari rilis desktop tetap ikut diperbarui secara berkala.

<br>

---

## Fitur Unggulan

> **Catatan Visual:** Tangkapan layar diambil otomatis langsung dari aplikasi lewat `scripts/visual/readme_shots.sh`.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-curves.jpg" alt="Pengeditan kurva dan titik simpul" width="100%">
      <h3>Kurva & Operasi Boolean</h3>
      Gambar presisi dengan <i>Bezier, Pen, Curvature Pen, B-Spline,</i> dan <i>3-Point Curve</i>. Lengkap dengan pengaturan simpul, operasi <i>weld/trim/intersect</i>, <i>Shape Builder</i> interaktif, <i>Knife</i>, dan <i>Eraser</i>.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-effects.jpg" alt="Enam efek langsung dalam satu halaman" width="100%">
      <h3>Efek Non-Destruktif</h3>
      <i>Blend, Contour, Extrude, Drop/Inner/Block Shadow, Envelope, Distort, Perspective, Bevel, Symmetry,</i> 13 jenis <i>Lens</i>, dan transparansi dinamis yang bisa diubah kapan saja.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-type.jpg" alt="Tata letak tipografi dan kolom paragraf" width="100%">
      <h3>Tipografi & Tata Letak</h3>
      Teks artistik dan paragraf multi-kolom dengan <i>drop cap</i>, pemenggalan kata, teks mengikuti kurva, <i>text wrap</i>, penjelajah glif, fitur OpenType, dan pemeriksa ejaan.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-fills.jpg" alt="Delapan jenis pewarnaan objek" width="100%">
      <h3>Pewarnaan & Garis Tepi</h3>
      Model warna RGB, CMYK, Lab, HSB/HSL, gradasi multi-titik, pola vektor/bitmap, tekstur prosedural, <i>Mesh Fill</i>, hingga garis tepi kaligrafi dan ujung panah.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-bitmaps.jpg" alt="Efek Swirl pada gambar bitmap" width="100%">
      <h3>Olah Bitmap & Editor Foto</h3>
      Impor PNG, JPEG, WebP, TIFF, dan JPEG XL dengan <b>111 efek bitmap</b> serta penghapus latar lokal (tanpa AI). Klik ganda gambar untuk membuka editor foto berlapis lengkap dengan masker dan 28 mode pencampuran.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-trace.jpg" alt="Dialog Trace Bitmap" width="100%">
      <h3>Trace Bitmap & Shape Builder</h3>
      Ubah gambar piksel menjadi kurva vektor siap edit hingga 256 warna lewat 8 preset. Gabungkan atau potong irisan objek bertumpuk secara visual memakai <i>Shape Builder</i>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-export.jpg" alt="Dialog ekspor ke PNG dengan pratinjau" width="100%">
      <h3>Ekspor, Cetak, & CNC</h3>
      Ekspor ke SVG, PDF/X (1a/3/4), EPS, AI, DXF, PSD, dan gambar resolusi tinggi. Dilengkapi imposisi buklet, <i>Preflight</i>, <i>Data Merge</i>, serta <b>TraceCut</b> (HPGL, <i>G-code</i>, <i>CutContour</i>, dan <i>nesting</i>).
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/tracedraw-painterly.jpg" alt="Ilustrasi dengan kuas artistik" width="100%">
      <h3>Kuas Artistik, Perspektif, & Generator</h3>
      12 kuas vektor ekspresif, kisi perspektif 1–3 titik hilang, generator 24 jenis pola otomatis (<i>guilloche</i>, Voronoi, fraktal, <i>halftone</i>), <i>3D Revolve/Inflate</i>, serta antarmuka 20+ bahasa termasuk Bahasa Indonesia.
    </td>
  </tr>
</table>

<br>

---

## Ringkasan Kemampuan

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>70 Alat & 50 Panel Kerja</h4>
      Alat seleksi, kurva, manipulasi simpul, kuas artistik, teks, tabel, dimensi, konektor, dan efek interaktif—didukung 49 panel bongkar-pasang (+8 panel khusus mode foto).
    </td>
    <td width="33%" valign="top">
      <h4>Arsitektur Ringan & Cepat</h4>
      Dibangun di atas <code>egui</code> dan rasterizer CPU <code>tiny-skia</code> tanpa Electron. Kompatibel hingga perangkat keras lawas (OpenGL 2.1), Android, maupun WebAssembly, serta teruji oleh 6.000+ tes otomatis.
    </td>
    <td width="33%" valign="top">
      <h4>Dukungan File <code>.cdr</code> Mandiri</h4>
      Implementasi <i>clean-room</i> yang membaca format <code>.cdr</code> (v1–27), CMX, SVG, PDF, AI, PSD, hingga Office, serta menyimpan kembali ke <code>.tdraw</code> maupun <code>.cdr</code> (v7–27) tanpa <i>crash</i> pada file korup.
    </td>
  </tr>
</table>

<br>

---

## Kontribusi & Dokumentasi

- **Kontribusi:** Laporkan *bug*, kirim sampel file `.cdr` bermasalah (terutama v4/v6), atau bantu penyempurnaan terjemahan di [`CONTRIBUTING.md`](CONTRIBUTING.md).
- **Keamanan & Privasi:** Binari dirakit otomatis via GitHub Actions. Aplikasi tidak mengirim data pengguna; pengecekan pembaruan ke GitHub bersifat opsional ([`PRIVACY.md`](PRIVACY.md)).
- **Dokumentasi Lengkap:** [Panduan Pengguna](https://tracedraw.github.io/tracedraw/help/en/index.html) &bull; [`docs/features.md`](docs/features.md) &bull; [`docs/architecture.md`](docs/architecture.md) &bull; [`docs/cdr-format.md`](docs/cdr-format.md) &bull; [`CLEANROOM.md`](CLEANROOM.md) &bull; [`ATTRIBUTION.md`](ATTRIBUTION.md)

<br>

---

## Lisensi & Kredit

Dirilis di bawah lisensi ganda **[MIT](LICENSE-MIT)** atau **[Apache-2.0](LICENSE-APACHE)**. Hak Cipta &copy; 2027 Anggota dan Kontributor TraceDraw.  
Proyek hulu diciptakan oleh **Ighor Toth** bersama komunitas TraceDraw; cabang **TraceDraw Extended** dikelola oleh **raka-alhallaz**.

<div align="center">
  <sub>
    TraceDraw dan TraceDraw Extended adalah proyek <i>open-source</i> independen yang tidak berafiliasi dengan Corel Corporation atau Alludo. CorelDRAW adalah merek dagang terdaftar milik Corel Corporation. Perangkat lunak ini disediakan "sebagaimana adanya".
  </sub>
</div>