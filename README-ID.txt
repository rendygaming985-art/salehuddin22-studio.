SALEHUDDIN 22 STUDIO — PANDUAN ANDROID
=====================================

ISI PAKET
---------
index.html             Aplikasi utama (HTML, CSS, JavaScript dalam satu file)
manifest.webmanifest   Identitas aplikasi PWA
sw.js                  Cache/offline service worker
icons/                 Ikon aplikasi 192px dan 512px

FITUR YANG SUDAH BERJALAN
-------------------------
- Tampilan responsif desktop dan HP.
- Menu Naskah, Karakter, Lokasi, Properti, Adegan, Thumbnail, Render Video.
- Pengaturan rasio 9:16 / 16:9, resolusi, durasi, bahasa, genre, negara.
- Menambah, mengubah, menghapus adegan dan data karakter/lokasi/properti.
- Salin prompt bahasa Indonesia dan Inggris.
- Simpan proyek otomatis di localStorage browser.
- Ekspor data proyek JSON dan naskah TXT.
- Membuat thumbnail PNG sederhana secara lokal.
- Mengunggah serta mempratinjau video lokal.
- PWA manifest dan cache offline setelah pertama kali dibuka melalui HTTPS.

BATASAN VERSI AWAL
------------------
Ilustrasi storyboard adalah placeholder, bukan gambar AI hasil generasi.
Tombol Generate Image menyiapkan/menyalin prompt.
Tombol Generate Video menjelaskan kebutuhan integrasi API video AI.
Render video AI otomatis belum tersedia karena membutuhkan backend/server dan
akun layanan AI. Jangan pernah menaruh API key rahasia di index.html.

CARA MEMBUKA FILE LANGSUNG DI ANDROID
-------------------------------------
1. Unduh dan ekstrak ZIP ini di HP Android.
2. Buka folder salehuddin22-studio.
3. Ketuk index.html lalu pilih Chrome atau browser lain.
4. Untuk mengedit kode, buka index.html menggunakan editor kode Android.
   Ubah teks/kode, simpan, lalu muat ulang halaman browser.
5. Mode file:// cocok untuk uji coba dasar. Fitur install PWA dan service worker
   membutuhkan aplikasi dipublikasikan melalui HTTPS.

CARA MEMBUAT PWA ONLINE DARI HP ANDROID (GITHUB PAGES)
------------------------------------------------------
Persiapan: akun GitHub dan browser Chrome di Android.

1. Buka https://github.com dan masuk atau buat akun.
2. Tekan tombol +, pilih New repository.
3. Beri nama repository: salehuddin22-studio.
4. Untuk cara termudah, pilih Public. Jangan taruh password, API key, atau data
   pribadi di repository publik.
5. Buat repository.
6. Masuk ke repository tersebut, pilih Add file > Upload files.
7. Upload file index.html, manifest.webmanifest, sw.js, dan README-ID.txt ke
   folder utama repository, lalu tekan Commit changes.
8. Buat folder ikon: Add file > Create new file, beri nama file
   icons/.gitkeep, lalu Commit changes. Folder icons akan terbentuk.
9. Buka folder icons, pilih Add file > Upload files, lalu upload icon-192.png
   dan icon-512.png dari folder icons pada ZIP. Commit changes.
10. Buka Settings repository > Pages.
11. Pada Build and deployment, pilih Deploy from a branch.
12. Pilih branch main dan folder /(root), lalu Save.
13. Setelah proses publikasi selesai, GitHub Pages menampilkan alamat website.
    Alamat biasanya https://NAMA-AKUN.github.io/salehuddin22-studio/.
14. Buka alamat tersebut dari Chrome Android. Pastikan halaman tampil.
15. Service worker akan terdaftar setelah website dibuka melalui HTTPS.

MEMASANG DI ANDROID
-------------------
1. Buka URL GitHub Pages di Chrome Android.
2. Tekan menu tiga titik Chrome.
3. Pilih Install app atau Add to Home screen (nama menu bisa berbeda).
4. Konfirmasi. Ikon Salehuddin 22 akan muncul di layar utama.

MEMASANG DI iPHONE / iPAD
-------------------------
1. Buka URL PWA di Safari.
2. Tekan tombol Share.
3. Pilih Add to Home Screen.
4. Aktifkan Open as Web App jika pilihan itu muncul, lalu tekan Add.
Catatan: untuk memasang dari HP Android, tidak perlu membuat file IPA. Jika
ingin aplikasi native yang diterbitkan di Apple App Store, proses signing dan
build iOS biasanya tetap membutuhkan toolchain Apple/Xcode dan akun Apple
Developer; tidak dapat diselesaikan hanya dengan browser Android.

MEMASANG DI WINDOWS
-------------------
1. Buka URL PWA di Microsoft Edge.
2. Buka menu Settings and more (...).
3. Pilih Apps > Install this site as an app, atau gunakan tombol Install bila
   muncul pada address bar.
4. Konfirmasi. Aplikasi dapat dibuka dari Start Menu dan dibuat shortcut.

MENGUBAH APLIKASI
-----------------
Edit index.html menggunakan editor kode pada Android. Setelah selesai:
1. Simpan file.
2. Upload file yang diperbarui ke repository GitHub dengan nama yang sama.
3. Commit perubahan.
4. Refresh URL aplikasi. Perubahan akan dipublikasikan.
Jika tampilan lama masih tersimpan, tutup dan buka aplikasi kembali atau hapus
cache situs dari pengaturan browser.

CATATAN PENTING
---------------
- Data proyek versi ini disimpan pada browser/perangkat yang sedang digunakan.
  Data tidak otomatis sinkron antar-HP, iPhone, dan Windows.
- Ekspor JSON secara berkala sebagai backup.
- Jangan publikasikan file yang berisi API key atau kata sandi.
- PWA ini dapat digunakan lintas perangkat setelah hosting HTTPS, tetapi
  instalasi dari layar utama bukan berarti aplikasi sudah masuk Play Store,
  App Store, atau Microsoft Store.
