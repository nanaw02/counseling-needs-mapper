# counseling-needs-mapper
Client-side web application for mapping student guidance and counseling needs across personal, social, academic, and career domains.
# Counseling Needs Mapper

Aplikasi web interaktif berbasis *client-side* untuk membantu mahasiswa melakukan refleksi diri dan memetakan tingkat kebutuhan layanan bimbingan dan konseling di empat bidang utama: **Pribadi, Sosial, Belajar, dan Karier**.

**Live Demo:** https://nanaw02.github.io/counseling-needs-mapper/

## Fitur Utama
- **Asesmen 20 Pernyataan:** Terbagi menjadi 4 bagian (masing-masing 5 pernyataan dengan skala Likert 1–4) yang dilengkapi indikator progres pengisian.
- **Visualisasi Profil Otomatis:** Menghitung skor per bidang secara otomatis (rentang skor 5–20), mengurutkan prioritas kebutuhan tertinggi, dan menampilkannya dalam bentuk grafik batang horizontal.
- **Rekomendasi & Tindak Lanjut:** Memberikan saran spesifik berdasarkan kategori tingkat kebutuhan (Rendah, Sedang, Tinggi) serta menampilkan informasi layanan bantuan darurat jika terdeteksi indikasi tekanan emosional tinggi.
- **Privasi Terjaga & Responsif:** Seluruh perhitungan diproses langsung di *browser* tanpa memerlukan login atau penyimpanan data ke server, mendukung mode terang/gelap (*dark mode*), dan ramah untuk layar seluler (*mobile-friendly*).

## Teknologi yang Digunakan
- **HTML5:** Struktur semantik dan aksesibilitas formulir (`ARIA attributes`).
- **CSS3:** *Responsive layout* menggunakan CSS Grid & Flexbox, variabel tema dinamis (*light/dark mode* otomatis mengikuti preferensi sistem), serta tipografi modern.
- **Vanilla JavaScript (ES5/ES6):** Manajemen *state* navigasi halaman, validasi input per bagian, kalkulasi skor, pengurutan prioritas, dan *DOM rendering* dinamis tanpa *framework* eksternal.

## Cara Menjalankan di Lokal
1. *Clone* atau unduh repositori ini ke komputer lokal:
   ```bash
   git clone [https://github.com/nanaw02/counseling-needs-mapper.git](https://github.com/nanaw02/counseling-needs-mapper.git)
