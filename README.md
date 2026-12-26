<p align="center">
  <img src="og-image.png" alt="Gambar identitas PRD Studio, wawancara ide produk menjadi PRD dan roadmap" width="100%" />
</p>

<h1 align="center">PRD Studio</h1>

<p align="center">
  <strong>Jawab 7 langkah, terima PRD, roadmap, dan prompt yang tinggal ditempel.</strong><br>
  <em>Wizard wawancara ide produk di browser dengan skor kesiapan, ringkasan live, dan hasil terstruktur dari satu Spec yang sama.</em>
</p>

<p align="center">
  <a href="https://prd-rawman.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="https://prd-rawman.vercel.app/studio.html"><strong>Buka Studio</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a>
</p>

## Tentang

PRD Studio membantu mengubah ide produk yang masih samar menjadi dokumen yang bisa digarap. Pengguna menjawab wawancara tujuh langkah, melihat skor kesiapan dan ringkasan yang berubah langsung, lalu menyusun hasil berupa PRD, roadmap, diagram, dan prompt untuk AI coding agent dari satu objek Spec yang sama.

Landing page ada di `index.html`, aplikasi utamanya di `studio.html`. Demo publik berjalan di [prd-rawman.vercel.app](https://prd-rawman.vercel.app/).

## Visualisasi

![Hero PRD Studio dengan contoh output](docs/readme/01-hero-example-output.svg)

*Hero PRD Studio dengan contoh output Kasir Warung Pintar dari situs. Ini contoh tampilan, bukan hasil proyek nyata, dan skor pada gambar adalah skor contoh.*

![Tujuh langkah wawancara PRD Studio](docs/readme/02-seven-steps.svg)

*Alur wawancara tujuh langkah pada bagian cara kerja.*

![Studio PRD langkah pertama dengan skor dan ringkasan live](docs/readme/03-studio-step1.svg)

*Studio langkah pertama dengan navigasi, form kosong berplaceholder contoh, skor kesiapan 0, dan ringkasan live.*

![Tab hasil dan ekspor PRD Studio](docs/readme/04-results-export-tabs.svg)

*Bagian hasil dan tab ekspor sebelum Susun ditekan. Tombol salin dan unduh aktif sesudah Susun, ekspor berhasil belum terverifikasi pada audit ini.*

![Storyboard video motion PRD Studio](docs/readme/05-storyboard.svg)

*Bagian atas storyboard HyperFrames dengan form kosong berplaceholder contoh. Struktur storyboard terlihat, hasil render dan ekspor paket belum terverifikasi.*

![Penyimpanan lokal dan FAQ PRD Studio](docs/readme/06-local-storage-faq.svg)

*Bagian penyimpanan lokal dan FAQ. Teks pada gambar adalah klaim situs, mode offline penuh belum terverifikasi ujung ke ujung pada audit ini.*

## Fitur Utama

### 1. Wizard Tujuh Langkah

- Tiga tingkat kedalaman, Cepat, Standar, dan Lengkap. Berpindah tingkat mengubah field yang tampil tanpa menghapus jawaban yang sudah diisi.
- Navigasi langkah, form jawaban, meter skor, dan ringkasan live terlihat pada studio demo.
- Undo dan redo jawaban dengan Ctrl+Z dan Ctrl+Shift+Z menurut README dan struktur modulnya.

### 2. Skor Kesiapan dan Validator Gap

- Skor 0 sampai 100 dengan rubrik terbuka, setiap poin bisa ditelusuri ke jawaban.
- Hard rule nama, masalah, dan tiga Must-have membatasi skor pada 59 menurut aturan source yang didokumentasikan.
- Validator memberi kode gap dan daftar perbaikan per langkah.

Skor pada gambar contoh di beranda adalah contoh tampilan, bukan skor proyek nyata.

### 3. Hasil dari Satu Spec

- Arsitektur datanya satu arah: jawaban menjadi Spec, lalu Spec menjadi output.
- Output yang dirancang dari Spec yang sama meliputi PRD markdown, roadmap fase, diagram Mermaid, prompt bertahap untuk AI coding agent, dan storyboard video motion.
- Tab hasil dan ekspor terlihat pada demo, dengan tombol yang aktif sesudah proses Susun.

Hasil generate dan ekspor berhasil belum terverifikasi ujung ke ujung pada audit README ini. Bagian ini menjelaskan rancangan dan antarmuka yang terlihat, bukan janji bahwa setiap format ekspor sudah terbukti sempurna.

### 4. Penyimpanan Lokal dan Berbagi

- Proyek, riwayat versi, dan jawaban dirancang tersimpan lokal di browser.
- Share link mengompresi jawaban ke token pada URL. Siapa pun yang membuka tautan itu bisa mengimpor proyek yang sama, jadi jangan membagikan tautan berisi ide sensitif.
- Impor dan ekspor data JSON tersedia menurut dokumentasi modul.

### 5. AI Opsional

- AI adalah seam opsional lewat endpoint OpenAI-compatible, dengan preset dan konfigurasi custom.
- Usulan AI dirancang berbentuk kartu keputusan Terima atau Tolak, tidak langsung diterapkan ke Spec.
- File `.env.example` hanya memuat nama variabel LLM_BASE_URL, LLM_API_KEY, dan LLM_MODEL dengan nilai kosong.

Keberhasilan panggilan AI belum terverifikasi pada audit ini karena tidak ada endpoint dan kunci yang diuji. Jangan memasukkan API key asli ke screenshot atau issue publik.

### 6. PWA dan Aksesibilitas

- Repo memuat manifest, service worker, tema terang dan gelap, serta script test responsive, service worker, aksesibilitas, hygiene, dan kontras.
- Keberadaan script test bukan bukti hasil terbaru. Klaim offline penuh dan kontras WCAG AA perlu dibuktikan dengan menjalankan suite-nya sebelum ditulis sebagai hasil.

## Cara Memakai

1. Buka [prd-rawman.vercel.app](https://prd-rawman.vercel.app/) untuk membaca pengantar, atau langsung ke [studio.html](https://prd-rawman.vercel.app/studio.html).
2. Pilih tingkat kedalaman Cepat, Standar, atau Lengkap.
3. Jawab tujuh langkah sambil memperhatikan skor kesiapan, daftar gap, dan ringkasan live.
4. Perbaiki jawaban yang ditandai validator sampai hard rule terpenuhi.
5. Tekan Susun, lalu periksa tab hasil sebelum mengekspor atau menyalin prompt.
6. Simpan proyek secara lokal, dan hati hati saat membagikan share link karena isinya bisa dibuka penerima.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Antarmuka | HTML, CSS, JavaScript vanilla | Landing page dan studio tanpa build step |
| Data | Objek Spec dan penyimpanan lokal browser | Satu sumber kebenaran untuk semua output |
| Diagram | Mermaid | Arsitektur, alur, dan ERD dari Spec |
| PWA | Manifest dan service worker | Shell aplikasi dan cache |
| Pengujian | Node test, Playwright, axe-core | Unit, smoke, responsive, offline, aksesibilitas |
| Deployment | Vercel | Hosting demo publik |

Tidak ada dependensi runtime pada `package.json`. Playwright dan axe-core adalah dependensi pengembangan untuk test.

## Arsitektur

```text
Jawaban wizard
  -> validator dan scorer memberi gap serta skor kesiapan
  -> Spec.build menyatukan jawaban menjadi satu objek Spec
  -> renderer dan generator membaca Spec yang sama
       -> PRD, roadmap, diagram, prompt, storyboard, ekspor
  -> AI opsional memberi usulan terstruktur di pinggir alur
  -> penyimpanan lokal menjaga proyek dan riwayat di browser
```

## Struktur Direktori

```text
PRD-Studio/
├── index.html            # Landing page
├── studio.html           # Aplikasi utama
├── og-image.png          # Gambar identitas dan Open Graph
├── manifest.webmanifest  # Manifest PWA
├── sw.js                 # Service worker
├── css/                  # Design system dan gaya studio
├── js/studio/            # Modul wizard, Spec, validator, generator, ekspor
├── docs/                 # Blueprint UI dan UX
├── tests/                # Unit, smoke, responsive, sw, a11y, hygiene, kontras
├── .env.example          # Nama variabel AI, nilai kosong
├── package.json          # Script test
├── LICENSE               # MIT
└── README.md
```

## Menjalankan Lokal

Tidak ada build step. Untuk pengalaman penuh termasuk service worker, sajikan lewat server statis:

```bash
git clone https://github.com/RahmannCH/PRD-Studio.git
cd PRD-Studio
python -m http.server 8000
```

Lalu buka `http://localhost:8000/studio.html`.

### Test

```bash
npm install
npm run test
npm run test:smoke
npm run test:responsive
npm run test:sw
npm run test:a11y
npm run test:hygiene
npm run test:contrast
```

`npm run test:all` menjalankan rangkaian utama menurut `package.json`. Hasil suite terbaru tidak diklaim di README ini karena belum dijalankan ulang pada audit terakhir.

## Status dan Batasan

- Demo publik berjalan di Vercel pada domain prd-rawman.vercel.app.
- Wizard, skor, ringkasan live, tab hasil, struktur storyboard, riwayat kosong, dan pengaturan AI kosong terbukti terlihat pada scouting demo.
- Generate hasil, ekspor berhasil, mode offline, kolaborasi, dan panggilan AI belum terverifikasi ujung ke ujung pada audit ini.
- Jumlah berkas storyboard pada materi demo belum konsisten, jadi angka itu tidak ditulis sampai dibereskan.
- Share link berisi jawaban terkompresi. Perlakukan tautan itu seperti dokumen proyeknya sendiri.

## Lisensi

PRD Studio dirilis dengan [Lisensi MIT](LICENSE).

## Penutup

Dibuat oleh [Rahman CH](https://github.com/RahmannCH).
