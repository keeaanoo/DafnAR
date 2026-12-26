# Dafn AR

<div align="center">
  <img src="public/logo.svg" alt="Logo Dafn AR" width="140" />

  <h3>Belajar Tata Cara Penguburan Jenazah dengan Materi & WebAR</h3>

  <p>
    Platform pembelajaran interaktif untuk memahami tata cara penguburan jenazah secara terstruktur,
    visual, dan mudah diakses langsung melalui browser.
  </p>

  [Buka Demo](https://keeaanoo.github.io/islamic-burial-ar/) ·
  [Panduan Penggunaan](#panduan-penggunaan) ·
  [Laporkan Masalah](https://github.com/keeaanoo/islamic-burial-ar/issues)

  <br />

  ![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
  ![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![A-Frame](https://img.shields.io/badge/A--Frame-WebAR-EF2D5E?style=for-the-badge)
  ![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?style=for-the-badge)
</div>

---

## Tentang Aplikasi

**Dafn AR** adalah aplikasi web edukasi berbasis **Augmented Reality** yang dirancang untuk membantu pelajar, mahasiswa, pengajar, dan masyarakat umum mempelajari tata cara penguburan jenazah dalam Islam.

Pengguna dapat membaca materi, melihat visualisasi 3D melalui kamera perangkat, mengakses doa dan niat, serta menguji pemahaman melalui kuis interaktif.

> [!IMPORTANT]
> Dafn AR merupakan media bantu pembelajaran. Materi keagamaan di dalam aplikasi perlu dikaji bersama guru, ustadz, atau otoritas keagamaan setempat.

## Fitur Utama

| Fitur | Deskripsi |
| :--- | :--- |
| **Materi Terstruktur** | Tujuh bab pembelajaran yang disusun dari pengantar hingga adab setelah penguburan. |
| **Simulasi WebAR** | Visualisasi model 3D interaktif melalui kamera dan pelacakan marker. |
| **Doa & Niat** | Bacaan Arab, transliterasi Latin, dan terjemahan bahasa Indonesia. |
| **Kuis Interaktif** | Pilihan ganda, benar/salah, dan urutan langkah untuk menguji pemahaman. |
| **Asisten Belajar** | Bantuan pencarian dan pendampingan berdasarkan materi pembelajaran. |
| **Referensi Materi** | Informasi rujukan untuk mendukung proses belajar. |
| **Pengaturan Kontras** | Opsi tampilan dengan kontras tambahan untuk meningkatkan keterbacaan. |

## Alur Pengguna

```mermaid
flowchart LR
    A[Landing Page] --> B[Beranda]
    B --> C[Materi]
    B --> D[Panduan AR]
    B --> E[Doa & Niat]
    B --> F[Kuis]
    D --> G[Izinkan Kamera]
    G --> H[Scan Marker]
    H --> I[Visualisasi 3D]
    I --> J[Navigasi Langkah]
```

## Teknologi

| Kategori | Teknologi |
| :--- | :--- |
| Frontend | React 19, React Router 7 |
| Build Tool | Vite 8 |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| AR / 3D | A-Frame, aframe-extras |
| Ikon | Lucide React |
| Deployment | GitHub Pages |

## Panduan Penggunaan

### Persyaratan

- Node.js **20 atau lebih baru**
- npm atau package manager lain
- Browser modern:
  - Chrome atau Edge untuk Android
  - Safari atau browser modern untuk iOS
- Koneksi **HTTPS** atau `localhost` untuk fitur kamera
- Pencahayaan yang cukup saat memindai marker

### Instalasi Lokal

```bash
git clone https://github.com/keeaanoo/islamic-burial-ar.git
cd islamic-burial-ar
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite, biasanya:

```text
http://localhost:5173/islamic-burial-ar/
```

### Menggunakan WebAR

1. Buka halaman **Panduan AR**.
2. Berikan izin akses kamera kepada browser.
3. Arahkan kamera ke marker yang tersedia pada aplikasi.
4. Pilih langkah pembelajaran untuk menampilkan materi yang sesuai.
5. Gunakan navigasi sebelumnya atau berikutnya untuk berpindah tahap.

> [!TIP]
> Jika marker tidak terdeteksi, cobalah memperbesar pencahayaan, menjaga jarak kamera, dan memastikan seluruh marker terlihat jelas.

## Perintah Pengembangan

```bash
npm run dev      # Menjalankan server pengembangan
npm run build    # Membuat build produksi ke folder dist
npm run lint     # Menjalankan pemeriksaan ESLint
npm run preview  # Meninjau build produksi secara lokal
npm run deploy   # Deploy folder dist ke GitHub Pages
```

## Struktur Direktori

```text
public/
├── logo.svg
├── favicon.svg
├── manifest.webmanifest
└── sw.js
src/
├── assets/
│   ├── targets.mind
│   └── model-backup-textured.gltf
├── components/
├── data/
├── lib/
├── pages/
├── App.jsx
├── main.jsx
└── index.css
```

## Deployment GitHub Pages

Proyek ini menggunakan base path `/islamic-burial-ar/` pada konfigurasi Vite dan React Router.

```bash
npm run build
npm run deploy
```

Setelah deployment, buka:

**https://keeaanoo.github.io/islamic-burial-ar/**

Pastikan source GitHub Pages telah mengarah ke branch atau alur deployment yang digunakan pada repository.

## Kontribusi

Kontribusi sangat terbuka untuk peningkatan tampilan, aksesibilitas, performa, konten, dan pengalaman WebAR.

1. Fork repository ini.
2. Buat branch baru dari `main`.
3. Selesaikan perubahan dan jalankan `npm run lint`.
4. Buat Pull Request dengan penjelasan yang jelas.

Jika mengubah materi keagamaan, sertakan sumber atau rujukan yang dapat ditinjau.

## Lisensi

Belum ada file lisensi yang ditetapkan pada repository ini. Pastikan hak penggunaan aset, model 3D, dan konten telah sesuai sebelum penggunaan komersial.

---

<div align="center">

Dikembangkan sebagai proyek Tugas Akhir — Grafika Komputer

[⬆ Kembali ke atas](#dafn-ar)

</div>
