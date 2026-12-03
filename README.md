# Laporan Praktik Kerja Lapangan CIHOPRINTSHOP

Website laporan kegiatan magang peserta didik XI RPL SMKN 20 Jakarta di CIHOPRINTSHOP, untuk periode 2 Oktober–30 November 2026.

## Isi website

- **Beranda** — layar pembuka CIHO, informasi singkat laporan, navbar, dan daftar isi.
- **Biodata CIHOPRINTSHOP** — profil perusahaan, alamat, layanan, visi, dan misi.
- **Daily Activity** — jurnal 60 tanggal untuk masing-masing dari lima anggota, dilengkapi pencarian serta filter bulan dan status.
- **Dokumentasi** — galeri foto dengan tampilan lightbox dan video kegiatan magang.
- **Tentang Kami** — profil, kompetensi, dan divisi lima peserta magang.
- **Kesimpulan** — rangkuman pengalaman kegiatan magang.

## Menjalankan secara lokal

1. Buka folder proyek di Visual Studio Code.
2. Jalankan ekstensi **Live Server**.
3. Buka `html/laporan.html` dengan Live Server.

Halaman juga dapat dibuka langsung di browser, tetapi Live Server lebih disarankan agar pemuatan modul animasi dan aset eksternal berjalan dengan baik. Proyek ini tidak memerlukan instalasi npm atau proses build.

## Fitur dan interaksi

- Navigasi antarbagian, termasuk menu Beranda, daftar isi, dan tombol kembali ke atas.
- Jurnal dengan tab anggota, pencarian tanggal/deskripsi, filter bulan, dan filter status.
- Tema gelap dan terang; preferensi tema disimpan di browser.
- Animasi judul saat discroll dengan GSAP dan ScrollTrigger, animasi card dengan Motion, serta smooth scroll dengan Lenis.
- Animasi dihentikan jika pengaturan perangkat memilih **Reduce Motion**.
- Galeri foto yang dapat dibuka dalam lightbox, serta pemutar video dengan kontrol.
- Tata letak responsif untuk desktop dan perangkat seluler.

## Struktur proyek

- [`html/laporan.html`](html/laporan.html) — struktur halaman dan konten laporan.
- [`css/laporan.css`](css/laporan.css) — tampilan, tema, responsivitas, dan animasi CSS.
- [`js/laporan.js`](js/laporan.js) — data jurnal dan interaksi halaman.
- [`assets/`](assets/) — logo, foto profil, foto dokumentasi, gambar layanan, dan video magang.

## Mengelola konten

- **Jurnal:** data kegiatan awal berada di `js/laporan.js`. Periksa deskripsi setiap anggota sebelum laporan digunakan. Data jurnal yang disimpan di `localStorage` hanya tersedia di browser dan perangkat yang sama.
- **Galeri foto:** daftar foto awal ditentukan di `galleryImages` pada `js/laporan.js`. Foto yang dipilih melalui tombol **Pilih foto kegiatan** hanya menjadi pratinjau sementara; untuk menyimpannya di proyek, tambahkan berkas ke `assets/` dan masukkan ke daftar tersebut.
- **Foto profil:** pemilihan foto melalui halaman juga hanya menjadi pratinjau sementara. Untuk mengganti foto secara permanen, simpan berkas di `assets/` lalu ubah sumber gambar anggota di `html/laporan.html`.
- **Video:** video dokumentasi saat ini dimuat dari `assets/video-dokumentasi-magang.mp4`. Ganti berkas atau perbarui elemen `<source>` di `html/laporan.html` jika ingin memakai video lain.
- **Profil:** pastikan nama, NIS/NISN, divisi, kompetensi, alamat perusahaan, dan pembimbing sudah benar.

## Koneksi internet

Gambar dan video di folder `assets/` disimpan bersama proyek. Google Fonts, animasi GSAP/ScrollTrigger/Lenis/Motion, serta sebagian gambar dan logo perusahaan dimuat dari layanan eksternal, sehingga koneksi internet diperlukan untuk mendapatkan tampilan dan animasi secara lengkap.
