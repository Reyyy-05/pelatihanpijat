# Pelatihan Pijat - Bale Gatra Clone

Proyek ini adalah hasil kloning tampilan *landing page* dari Bale Gatra Massage yang diterapkan pada WordPress menggunakan tema **Astra**. Halaman utama (Home) telah di-*custom* sepenuhnya menggunakan HTML murni dan **Tailwind CSS** untuk menggantikan layout bawaan WordPress/Elementor.

## 📍 Lokasi Injeksi File / Custom Template

Modifikasi desain tidak dilakukan di editor konten (Gutenberg/Elementor) maupun di file inti WordPress, melainkan menggunakan **Custom Page Template**. 

File injeksi utama yang berisi seluruh kode HTML dan desain Tailwind CSS dapat ditemukan di:
> `wp-content/themes/astra/page-custom-home.php`

Atau jika Anda menggunakan tema Twenty Twenty-Five sebelumnya:
> `wp-content/themes/twentytwentyfive/page-custom-home.php`

### Cara Mengedit Konten
Jika Anda ingin mengubah teks layanan, gambar, testimoni, atau nomor WhatsApp:
1. Buka file `wp-content/themes/astra/page-custom-home.php` menggunakan text editor (seperti VS Code atau Notepad).
2. Temukan baris teks/nomor WhatsApp yang ingin diubah.
3. Simpan file tersebut, dan muat ulang halaman website.

## ⚙️ Cara Mengaktifkan di WordPress
Jika Anda memindahkan proyek ini ke server/komputer lain, pastikan Anda mengikuti langkah berikut agar template berfungsi:

1. Pastikan tema **Astra** terinstal dan aktif.
2. Buat sebuah halaman (Page) baru di `Pages > Add New` dan beri nama **Home** (atau edit halaman Home yang sudah ada).
3. Di panel sebelah kanan (Page Attributes / Template), ubah pengaturan **Template** menjadi **Custom Home**.
4. Biarkan isi konten halaman tersebut kosong, lalu klik **Publish / Update**.
5. Buka `Settings > Reading`, dan atur **Your homepage displays** ke **A static page**, lalu pilih halaman **Home** yang baru saja Anda buat sebagai *Homepage*.

## 📂 Struktur Repositori
Repositori ini mengabaikan (menggunakan `.gitignore`) file inti WordPress yang berat (`wp-admin`, `wp-includes`, database, dll) agar lebih ringan dan profesional. Repositori ini berfokus pada menyimpan folder `wp-content` di mana modifikasi tema dan plugin Anda berada.
