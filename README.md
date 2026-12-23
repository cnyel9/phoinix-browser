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

> **Versi 0.2.3 sedang disiapkan, belum dirilis.** Belum ada paket unduhan 0.2.3 di repo ini dan build ini **belum diuji di Acer Levi**. Paket yang pernah dibuat sejauh ini hanya portable untuk uji internal dan belum ditandatangani (unsigned); `Phoinix-Setup.exe` belum ada artifact-nya dan tidak dijanjikan tersedia. Screenshot aplikasi belum final dan belum diterbitkan; daftar wajibnya ada di [`docs/screenshots/README.md`](docs/screenshots/README.md).

Perbaikan yang masuk di 0.2.3: onboarding yang lebih rapi, radius komponen yang konsisten, titlebar yang sejajar, navigasi Pengaturan yang tampil utuh, dan perapihan jalur AI existing beserta penanganan event-nya. Itu perbaikan yang masuk ke source, bukan klaim sudah lulus uji perangkat; vonisnya menunggu uji Acer Levi. Detailnya di [CHANGELOG.md](CHANGELOG.md).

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

Satu klik **Siapkan AI gratis** mengaktifkan Ask AI dan Work tanpa API key dan tanpa base URL. Phoinix lebih dulu mencari OpenCode yang sudah ada di PC (dari `PATH` atau `%USERPROFILE%\.opencode\bin`); bila versinya cocok (2.4.2 sampai sebelum 3.0) dan penemuan model gratisnya berhasil, binary itu dipakai apa adanya tanpa unduhan besar, auth OpenCode yang sudah ada tidak dibaca atau disalin, dan konfigurasinya terisolasi milik Phoinix. Bila tidak ada yang cocok, Phoinix mengunduh OpenCode resmi versi 2.6.7 sekali ke folder `Data` pada paket portable atau folder AppData pada mode instalasi. Arsipnya 131.273.528 byte, yaitu **125,2 MiB (sekitar 131 MB)**, dan ukuran serta SHA-256-nya diverifikasi sebelum dipakai. Model gratisnya disediakan oleh OpenCode: kuotanya bisa habis dan daftar modelnya bisa berubah sewaktu-waktu, jadi ini bukan gratis tanpa batas. Binary OpenCode tidak dibundel di dalam paket Phoinix dan berlisensi MIT; teks MIT lengkapnya ada di [NOTICE](NOTICE).

Phoinix tidak mengunci pengguna ke satu provider. Sebagai opsi lanjutan, buat preset custom API dengan nama bebas, masukkan base URL dan API key milikmu, lalu pilih model dari endpoint tersebut atau ketik nama modelnya secara manual.

Phoinix tidak menyediakan API key dan tidak menjalankan layanan AI sendiri. Prompt Ask AI/Work beserta konteks yang dilampirkan fitur, misalnya isi halaman, potongan file dari folder yang diizinkan, lampiran, atau transkrip suara, diteruskan ke layanan model yang sedang aktif, baik model gratis OpenCode maupun endpoint pilihan pengguna. Retensi dan pemrosesan di sisi penyedia mengikuti ketentuan penyedia itu; jangan kirim rahasia yang tidak perlu. Binary OpenCode berjalan lokal sebagai pengguna Windows kamu.

## Unduh

Belum ada unduhan publik di repo ini, termasuk untuk 0.2.3. Bentuk paket yang pernah dibuat untuk uji internal:

- **Phoinix-Portable.zip** untuk menjalankan Phoinix tanpa instalasi. Profil dan data AI gratis hasil unduhan tersimpan di folder `Data` di dalam folder portable, terpisah dari mode instalasi; penanda `phoinix-portable.json` jangan dihapus. Jangan hapus folder `Data` bila AI gratis hasil unduhan ingin tetap siap pakai. Paket portable membutuhkan Microsoft Edge WebView2 Runtime yang sudah terpasang; paket ini tidak memasangnya.
- **SHA256SUMS** untuk memeriksa integritas paket sebelum dijalankan.

`Phoinix-Setup.exe` belum ada artifact terverifikasi, jadi installer tidak dijanjikan tersedia sampai benar-benar dibangun dan diuji.

Build uji belum ditandatangani secara digital (unsigned), sehingga Windows SmartScreen mungkin menampilkan peringatan dan dapat memeriksa reputasi file ke layanan Microsoft. Cocokkan unduhan dengan `SHA256SUMS` dari paket yang sama sebelum menjalankannya; checksum memeriksa file tidak berubah dari paket itu, bukan bukti siapa penerbitnya.

## Privasi

- Tidak ada akun Phoinix, telemetri produk, atau laporan crash yang dikirim otomatis. Itu bukan berarti tanpa lalu lintas jaringan: situs yang dikunjungi, mesin pencari, toko ekstensi, pembaruan daftar blocker, layanan model yang aktif, dan server MCP yang diaktifkan tetap berkomunikasi ke layanannya masing-masing.
- Prompt dan konteks Ask AI/Work diteruskan ke layanan model yang aktif, model gratis OpenCode atau endpoint custom pilihan pengguna, di bawah ketentuan penyedia itu. Kuota model gratis bisa habis dan daftar modelnya bisa berubah.
- API key custom hanya dipakai untuk endpoint yang dipilih pengguna; perlakukan seperti kata sandi.
- Akses folder Work hanya untuk folder yang diizinkan pengguna. Server MCP stdio mati secara bawaan dan tidak disandbox Phoinix: program lokal yang diatur pengguna berjalan sebagai pengguna Windows itu, dapat mengakses file dan jaringan sejauh akun tersebut, dan menerima data yang dikirim alat MCP kepadanya. Izin folder membatasi alat Phoinix sendiri, bukan proses server MCP.
- WebView2 adalah komponen Microsoft; perilaku diagnostiknya mengikuti pengaturan Windows dan Microsoft Edge pengguna, di luar kendali Phoinix. SmartScreen dapat memeriksa build unsigned ke layanan reputasi Microsoft.
- Data profil lokal bukan brankas terhadap proses lain yang berjalan sebagai pengguna Windows yang sama.

## Kebutuhan sistem

- Windows 10 atau Windows 11 versi x64.
- Microsoft Edge WebView2 Runtime.
- RAM 8 GB direkomendasikan untuk penggunaan dengan banyak tab.

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).

## Lisensi

Phoinix Oleh Levv, dengan logo Phi Sky Wing, adalah fork independen dari Zephium. Untuk distribusi saat ini Phoinix dinyatakan berlisensi **Mozilla Public License 2.0 (MPL-2.0)**; tidak ada klaim proprietary terpisah atas bagian Phoinix dalam dokumen ini. Repo ini adalah etalase (README, changelog, logo, dan nanti screenshot/unduhan), bukan repo source, dan ketiadaan source di sini tidak menghapus hak penerima binary atas Source Code Form bagian tercakup MPL untuk versi yang ia terima. Karena itu rilis publik harus menyertakan tautan atau cara memperoleh source yang sesuai versinya sebelum binary dibagikan ke publik. Nama dan logo Phoinix serta Zephium adalah merek pemiliknya masing-masing; lisensi kode bukan lisensi merek. OpenCode tidak dibundel di dalam paket Phoinix; bila AI gratis disiapkan dan binary-nya diunduh, teks lisensi MIT lengkap OpenCode ada di [NOTICE](NOTICE). Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
