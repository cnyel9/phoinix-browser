<p align="center">
  <img src="assets/phoinix-logo.png" width="160" alt="Logo Phoinix Phi Sky Wing">
</p>

<h1 align="center">Phoinix</h1>

<p align="center"><strong>Oleh Levv</strong></p>

<p align="center">
  Browser Windows berbahasa Indonesia dengan Ask AI, Work, adblock, dan dukungan ekstensi Chrome.
</p>

<p align="center">
  <a href="#fitur">Fitur</a> ·
  <a href="#ai-gratis-dan-api-sendiri">AI</a> ·
  <a href="#unduh">Unduh</a> ·
  <a href="#privasi">Privasi</a> ·
  <a href="#kebutuhan-sistem">Kebutuhan sistem</a>
</p>

Phoinix dirancang untuk penggunaan harian di Windows: tab yang rapi, halaman yang tetap kompatibel, dan alat AI yang bisa langsung dipakai gratis atau memakai API pilihan pengguna sendiri. Antarmukanya memakai Bahasa Indonesia secara bawaan, dengan Bahasa Inggris sebagai pilihan kedua, dan logo Phi Sky Wing sebagai identitasnya.

> Versi 0.2.1 sedang disiapkan. Paket unduhan dan screenshot aplikasi akan diterbitkan di repo ini setelah build portable selesai diuji. Belum ada screenshot final yang diterbitkan.

## Fitur

### Browser

- Tab vertikal, spaces, profil, pinned tab, folder tab, dan split view.
- Tab tidur untuk mengurangi beban tab yang tidak aktif.
- Bookmark, riwayat, unduhan, PDF, mode privat, dan DevTools.
- Adblock dan tracker blocker bawaan.
- Dukungan ekstensi Chrome Web Store.
- Impor Essentials, Bookmark, dan Riwayat dari beberapa browser sekaligus.
- Jendela pertama dan onboarding terbuka maximized memenuhi work area layar, dengan taskbar Windows tetap terlihat.
- Pemulihan sesi setelah aplikasi ditutup atau mengalami crash.

### Ask AI dan Work

- Ask AI untuk bertanya dan memakai konteks halaman yang sedang dibuka.
- Work untuk mengerjakan tugas yang lebih panjang di browser dan folder yang diizinkan pengguna.
- AI gratis satu klik lewat OpenCode, tanpa API key dan tanpa base URL.
- Preset custom API sebagai opsi lanjutan: nama preset, base URL, API key, dan model ditentukan pengguna.
- MCP tersedia sebagai opsi dan mati secara bawaan.

### Produktivitas

- Tasks dengan Inbox, Hari Ini, Mendatang, Semua Tugas, daftar khusus, Selesai, dan Sampah.
- Ringkasan tugas hari ini di tab baru.
- Ekspor dan impor profil untuk memindahkan data antarperangkat.
- Password vault lokal terenkripsi dengan impor dari browser lain. Autofill login menyusul.

## AI gratis dan API sendiri

Satu klik **Siapkan AI gratis** mengaktifkan Ask AI dan Work tanpa API key dan tanpa base URL. Saat pertama kali disiapkan, Phoinix mengunduh OpenCode resmi versi 2.6.7 sekali, sekitar 125 MB, ke folder `Data` pada paket portable atau folder AppData pada instalasi, lalu memverifikasi SHA256-nya sebelum dipakai. Model gratisnya disediakan oleh OpenCode: kuotanya bisa habis dan daftar modelnya bisa berubah sewaktu-waktu, jadi ini bukan gratis tanpa batas. Binary OpenCode tidak dibundel di dalam paket Phoinix; ia baru diunduh saat penyiapan itu, dari rilis resmi OpenCode, dan berlisensi MIT.

Phoinix tidak mengunci pengguna ke satu provider. Sebagai opsi lanjutan, buat preset custom API dengan nama bebas, masukkan base URL dan API key milikmu, lalu pilih model dari endpoint tersebut atau ketik nama modelnya secara manual.

Phoinix tidak menyediakan API key dan tidak menjalankan layanan AI sendiri. Prompt serta konteks yang dikirim ke Ask AI atau Work diteruskan ke layanan model yang sedang aktif, baik model gratis OpenCode maupun endpoint pilihan pengguna.

## Unduh

Paket resmi yang disiapkan:

- **Phoinix-Portable.zip** untuk menjalankan Phoinix tanpa instalasi. Profil dan data AI gratis tersimpan di folder `Data` di dalam folder portable, terpisah dari instalasi utama; penanda `phoinix-portable.json` jangan dihapus. Jangan hapus folder `Data` bila AI gratis ingin tetap siap pakai. Paket portable membutuhkan Microsoft Edge WebView2 Runtime yang sudah terpasang.
- **Phoinix-Setup.exe** untuk instalasi Windows, lengkap dengan shortcut dan uninstaller. Bila WebView2 Runtime belum ada, installer mengunduh bootstrapper resmi Microsoft saat pemasangan.
- **SHA256SUMS** untuk memeriksa integritas paket sebelum dijalankan.

Build awal belum ditandatangani secara digital (unsigned), sehingga Windows SmartScreen mungkin menampilkan peringatan pada saat pertama dijalankan. Cocokkan unduhan dengan `SHA256SUMS` dari paket yang sama sebelum menjalankannya.

## Privasi

- Tidak ada akun Phoinix.
- Tidak ada telemetri produk.
- Tidak ada laporan crash yang dikirim otomatis.
- AI gratis memakai model dari OpenCode; kuota bisa habis dan daftar model bisa berubah.
- API key custom hanya dipakai untuk endpoint yang dipilih pengguna.
- Akses folder dan MCP hanya berjalan setelah diaktifkan pengguna.

## Kebutuhan sistem

- Windows 10 atau Windows 11 versi x64.
- Microsoft Edge WebView2 Runtime.
- RAM 8 GB direkomendasikan untuk penggunaan dengan banyak tab.

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).

## Lisensi

Phoinix Oleh Levv, dengan logo Phi Sky Wing. Komponen yang tercakup Mozilla Public License 2.0 tetap tunduk pada lisensi tersebut. OpenCode tidak dibundel di dalam paket Phoinix; bila AI gratis disiapkan, binary resminya diunduh sekali, berlisensi MIT, dan notice-nya ditulis di folder data. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE) untuk pemberitahuan lisensi yang berlaku.
