<p align="center">
  <img src="assets/phoinix-logo.png" width="160" alt="Logo Phoinix">
</p>

<h1 align="center">Phoinix</h1>

<p align="center"><strong>Oleh Levv</strong></p>

<p align="center">
  Browser Windows berbahasa Indonesia dengan Ask AI, Work, adblock, dan dukungan ekstensi Chrome.
</p>

<p align="center">
  <a href="#fitur">Fitur</a> ·
  <a href="#ai-dengan-api-sendiri">AI</a> ·
  <a href="#unduh">Unduh</a> ·
  <a href="#privasi">Privasi</a> ·
  <a href="#kebutuhan-sistem">Kebutuhan sistem</a>
</p>

Phoinix dirancang untuk penggunaan harian di Windows: tab yang rapi, halaman yang tetap kompatibel, dan alat AI yang memakai API pilihan pengguna sendiri. Antarmukanya memakai Bahasa Indonesia secara bawaan, dengan Bahasa Inggris sebagai pilihan kedua.

> Versi 0.2.0 sedang disiapkan. Paket unduhan dan screenshot aplikasi akan diterbitkan di repo ini setelah build portable selesai diuji.

## Fitur

### Browser

- Tab vertikal, spaces, profil, pinned tab, folder tab, dan split view.
- Tab tidur untuk mengurangi beban tab yang tidak aktif.
- Bookmark, riwayat, unduhan, PDF, mode privat, dan DevTools.
- Adblock dan tracker blocker bawaan.
- Dukungan ekstensi Chrome Web Store.
- Impor Essentials, Bookmark, dan Riwayat dari beberapa browser sekaligus.
- Pemulihan sesi setelah aplikasi ditutup atau mengalami crash.

### Ask AI dan Work

- Ask AI untuk bertanya dan memakai konteks halaman yang sedang dibuka.
- Work untuk mengerjakan tugas yang lebih panjang di browser dan folder yang diizinkan pengguna.
- Preset AI bebas: nama preset, base URL, API key, dan model ditentukan pengguna.
- MCP tersedia sebagai opsi dan mati secara bawaan.

### Produktivitas

- Tasks dengan Inbox, Hari Ini, Mendatang, Semua Tugas, daftar khusus, Selesai, dan Sampah.
- Ringkasan tugas hari ini di tab baru.
- Ekspor dan impor profil untuk memindahkan data antarperangkat.
- Password vault lokal terenkripsi dengan impor dari browser lain. Autofill login menyusul.

## AI dengan API sendiri

Phoinix tidak mengunci pengguna ke satu provider. Buat preset dengan nama bebas, masukkan base URL dan API key milikmu, lalu pilih model dari endpoint tersebut atau ketik nama modelnya secara manual.

Phoinix tidak menyediakan API key dan tidak menjalankan layanan AI sendiri. Prompt serta konteks yang dikirim ke Ask AI atau Work diteruskan ke endpoint yang dipilih pengguna.

## Unduh

Paket resmi yang disiapkan:

- **Phoinix-Portable.zip** untuk menjalankan Phoinix tanpa instalasi. Data profil tersimpan di folder `Data` di dalam folder portable.
- **Phoinix-Setup.exe** untuk instalasi Windows, lengkap dengan shortcut dan uninstaller.
- **SHA256SUMS** untuk memeriksa integritas paket sebelum dijalankan.

Build awal belum ditandatangani secara digital, sehingga Windows SmartScreen mungkin menampilkan peringatan pada saat pertama dijalankan.

## Privasi

- Tidak ada akun Phoinix.
- Tidak ada telemetri produk.
- Tidak ada laporan crash yang dikirim otomatis.
- API key hanya dipakai untuk endpoint yang dipilih pengguna.
- Akses folder dan MCP hanya berjalan setelah diaktifkan pengguna.

## Kebutuhan sistem

- Windows 10 atau Windows 11 versi x64.
- Microsoft Edge WebView2 Runtime.
- RAM 8 GB direkomendasikan untuk penggunaan dengan banyak tab.

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).

## Lisensi

Phoinix dibuat oleh Levv. Komponen yang tercakup Mozilla Public License 2.0 tetap tunduk pada lisensi tersebut. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE) untuk pemberitahuan lisensi yang berlaku.
