# PJOK Guru SMP – Aplikasi Perangkat Ajar (oleh MHRN_KI) – Versi 2

Aplikasi web (PWA) satu file untuk guru PJOK SMP. Struktur: `www/` berisi aplikasi; `.github/workflows/` berisi deploy dan pembuat APK.

## 1. Pasang di GitHub Pages (paling cepat)
1. Buat repositori baru di github.com, unggah seluruh isi paket ini (termasuk folder `.github`).
2. Settings → Pages → Source: **GitHub Actions**.
3. Setiap push ke `main` akan men-deploy `www/`. Buka alamat `https://USERNAME.github.io/NAMA-REPO/`.
4. Di Chrome Android: menu ⋮ → **Tambahkan ke layar utama** (terpasang seperti aplikasi, bisa offline).

## 2. Buat file APK
Cara A (otomatis, Capacitor): tab **Actions** → **Build APK** → Run workflow. Setelah selesai, unduh `PJOK-Guru-SMP-apk` dari bagian Artifacts (APK debug, aktifkan "pasang dari sumber tidak dikenal" di HP). Alur ini belum diuji dari sisi saya; bila gagal, salin pesan error Actions untuk diperbaiki.
Cara B (tanpa kode): buka pwabuilder.com, masukkan alamat GitHub Pages, pilih Android.

## Catatan
- Data tersimpan di penyimpanan peramban/HP masing-masing (tidak ada server). Lakukan cadangan berkala bila perlu.
- Ekspor Excel memakai pustaka SheetJS dari CDN; agar Excel jalan offline, unduh `xlsx.full.min.js` ke `www/` dan ubah `src` di `index.html`.
- Untuk APK rilis (Play Store) diperlukan penandatanganan kunci sendiri.

## Yang baru di Versi 2
- **Materi master di semua generator**: modul tambahan A–D dan modul inti (termasuk pencak silat dan gulat) kini ada di pilihan materi Modul Ajar, Prota/Prosem, LKPD, dan Jurnal. Daftar materi dikelompokkan per topik, tanpa kode kelas; kelas dan semester dipilih bebas. Untuk materi dari master, Modul Ajar menampilkan modul lengkap dari dokumen master.
- **Referensi Master** (menu baru): bab, rubrik, asesmen, keselamatan, dan lampiran dari dokumen master, dengan pencarian.
- Isi modul ajar dan dokumen kini rata kanan-kiri. Kelas sasaran pada modul master mengikuti kelas yang dipilih.
- **Visual & gambar di setiap modul ajar**: panel di pratinjau menyusun 4 prompt gambar (sampul, infografis, suasana belajar, poster keselamatan) sesuai materi dan gaya pilihan, untuk disalin ke alat AI gambar. Hasil gambar diunggah ke modul (maks. 8, dengan keterangan, urutan, dan jumlah per baris) dan ikut tercetak di bagian Visual Pendukung. Aplikasi tidak membuat gambar sendiri; gambar tidak disimpan permanen, jadi unduh PDF sebelum menutup aplikasi. Untuk topik sensitif dan P3K, prompt otomatis memakai simbol dan melarang gambar eksplisit atau menakutkan.
- **Tombol ← Beranda** di setiap menu; tombol Back perangkat juga kembali ke Beranda.
- **Pratinjau sebelum unduh**: pilih *pakai kop surat* atau tidak, dan *pakai tanda tangan Kepala Sekolah* atau tidak (bila tidak, hanya tanda tangan guru). Ada zoom ➖ ➕, 100%, dan Pas layar. Pilihan diingat untuk dokumen berikutnya. Untuk memperbaiki isi, tekan ← Kembali.
- **Tutup aplikasi**: aplikasi tidak berjalan sendiri dan tidak menutup sendiri; tombol ⏻ menutupnya (di APK keluar dari aplikasi; di peramban, jika tidak tertutup otomatis, tutup tab secara manual).

## Memperbarui dari Versi 1
Unggah ulang seluruh isi paket ke repositori yang sama (timpa file lama; file baru: `www/master-data.js`). Data lama di perangkat tetap aman. Bila tampilan lama masih muncul, tutup dan buka aplikasi sekali lagi.
