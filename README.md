# Laporan Magang CIHOPRINTSHOP

Website laporan kegiatan magang untuk siswa kelas XI RPL SMKN 20 Jakarta di CIHOPRINTSHOP. Website ini memuat profil perusahaan, tujuan magang, jurnal harian, dokumentasi kegiatan, profil peserta, serta kesimpulan selama periode 2 Oktober sampai 30 November 2026.

## Nama Proyek

**Laporan Magang CIHOPRINTSHOP**

## Nama Siswa

Proyek ini disusun oleh lima siswa:

1. Lingga Wirya Prayata
2. Muhammad Athar Fazhan
3. Riki Saputra Anwar
4. Verdiansyah
5. Wisnu Aditya Putra

## Deskripsi Singkat

Website ini digunakan sebagai laporan kegiatan magang sekaligus dokumentasi proses belajar dan pekerjaan selama magang di CIHO Jakarta Printshop. Pengunjung dapat melihat profil perusahaan, membaca jurnal harian setiap siswa, melihat galeri foto dan video, serta memahami kompetensi dan pembagian tugas setiap anggota.

## Teknologi yang Digunakan

- **HTML5** — struktur dan konten halaman.
- **CSS3** — tata letak responsif, tema terang/gelap, dan animasi.
- **JavaScript** — interaksi, penyimpanan jurnal, filter, pencarian, dan galeri.
- **GSAP dan ScrollTrigger** — animasi saat halaman digulir.
- **Lenis** — smooth scrolling.
- **Motion** — animasi elemen pada halaman.
- **Google Fonts** — jenis huruf DM Sans dan Manrope.
- **LocalStorage** — menyimpan perubahan jurnal dan tema pada browser.

## Cara Menjalankan Website

1. Buka folder proyek menggunakan Visual Studio Code.
2. Pasang ekstensi **Live Server** jika belum tersedia.
3. Klik kanan `html/laporan.html`, lalu pilih **Open with Live Server**.
4. Website akan terbuka pada browser melalui alamat Live Server.

Website juga dapat dibuka langsung dengan `html/laporan.html`, tetapi Live Server disarankan agar aset dan animasi dapat dimuat dengan lebih baik. Proyek tidak memerlukan instalasi npm atau proses build.

## Struktur Project

```text
weblaporan-magang/
|-- README.md
|-- assets/
|   |-- foto-dokumentasi-kelompok.png
|   |-- foto-kelompok-magang.png
|   |-- foto-profil-lingga-wirya-prayata.jpeg
|   |-- foto-profil-muhammad-athar-fazhan.jpeg
|   |-- foto-profil-riki-saputra-anwar.jpeg
|   |-- foto-profil-verdiansyah.jpeg
|   |-- foto-profil-wisnu-aditya-putra.jpeg
|   |-- logo-ciho-emblem-hd.png
|   |-- logo-ciho-wordmark.png
|   |-- mesin-*.png
|   |-- portofolio-*.png
|   `-- video-dokumentasi-magang.mp4
|-- css/
|   `-- laporan.css
|-- html/
|   `-- laporan.html
`-- js/
    `-- laporan.js
```

- [`html/laporan.html`](html/laporan.html) — struktur halaman dan konten laporan.
- [`css/laporan.css`](css/laporan.css) — tampilan, tema, responsivitas, dan animasi.
- [`js/laporan.js`](js/laporan.js) — data jurnal, filter, pencarian, tema, dan interaksi.
- [`assets/`](assets/) — logo, foto, gambar produk, gambar mesin, profil, dan video.

## Fitur Website

- Navigasi antarbagian laporan.
- Jurnal harian dengan tab lima anggota.
- Pencarian jurnal berdasarkan tanggal atau deskripsi.
- Filter jurnal berdasarkan bulan dan status.
- Tema gelap dan terang yang tersimpan pada browser.
- Galeri foto dengan tampilan lightbox.
- Pemutar video dokumentasi.
- Animasi halaman dan tata letak responsif.
- Dukungan pengurangan animasi untuk pengaturan **Reduce Motion**.

## Mengelola Konten

- Data jurnal berada di `js/laporan.js`.
- Perubahan jurnal disimpan pada `localStorage` browser dan hanya tersedia pada browser serta perangkat yang sama.
- Daftar foto galeri berada pada variabel `galleryImages` di `js/laporan.js`.
- Foto profil permanen disimpan di folder `assets/` dan referensinya diubah pada `html/laporan.html`.
- Foto yang dipilih melalui tombol unggah pada halaman hanya menjadi pratinjau sementara.
- Video dokumentasi berada di `assets/video-dokumentasi-magang.mp4`.
- Nama, kompetensi, divisi, alamat perusahaan, dan pembimbing perlu diperiksa kembali sebelum laporan digunakan.

## Koneksi Internet

Sebagian aset disimpan lokal pada folder `assets/`. Namun, Google Fonts, GSAP, ScrollTrigger, Lenis, Motion, dan sebagian logo/gambar perusahaan dimuat dari layanan eksternal sehingga koneksi internet diperlukan untuk tampilan dan animasi lengkap.
