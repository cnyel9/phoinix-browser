# Changelog

Semua perubahan penting Phoinix dicatat di file ini. Tanggal adalah tanggal
entri disiapkan; status uji disebut apa adanya dan tidak diganti klaim
lulus sebelum benar-benar diuji di perangkat.

## 0.2.2 - belum dirilis (23 Desember 2026)

Status: sedang disiapkan, belum ada artifact atau unduhan publik 0.2.2,
**belum diuji di Acer Levi**, dan screenshot aplikasi belum diterbitkan.
Paket yang pernah dibuat sejauh ini hanya portable untuk uji internal;
`Phoinix-Setup.exe` belum ada artifact terverifikasi dan tidak dijanjikan
tersedia pada versi ini. Daftar di bawah adalah fokus perbaikan rilis ini
dari audit UI/UX 0.2.1, bukan klaim sudah lulus uji perangkat.

### Diperbaiki: temuan uji Acer 0.2.1

- Kotak pencarian tidak lagi kaku kotak: radius, padding, dan border-nya
  mengikuti token input yang sama, dan ring fokus global mengikuti radius
  komponen serta hanya tampil untuk navigasi keyboard, bukan klik pointer.
- AI gratis tidak lagi langsung kena `provider.free-limit` di prompt
  pertama karena pilihan modelnya sendiri: model bawaan mengikuti nilai
  aktif provider, fallback dibatasi maks 3 percobaan dan pindah model,
  model yang kena limit di-cooldown, dan akun OpenCode yang sudah ada di PC
  jadi jalur bawaan dengan persetujuan eksplisit. Prompt gratis yang
  benar-benar menjawab tetap menunggu uji Acer, belum diklaim sukses.
- Sidebar docked jadi bawaan saat maximized dan jendela normal, jadi
  konten tidak ditimpa overlay dan tab tidak terpotong; rail (ringkas) dan
  hidden jadi pilihan opt-in di Pengaturan. Geometri caption tombol jendela
  diselaraskan di 32 layout, dan F11 fullscreen dibedakan tegas dari
  maximized.
- Pintasan pencarian bawaan hanya Google plus mesin terakhir yang dipakai.
- 25 Skills bawaan OFF; pengguna menyalakan sendiri yang dibutuhkan, dan
  profil baru tidak disambut banner pemulihan Skills.
- Lantai versi WebView2 dikunci di 159.0.4402.55 dengan gate rilis yang
  meninjau ulang sebelum 2026-12-30.

### Diperbaiki: jendela dan navigasi

- Kontrol jendela Windows (minimize, maximize, close) tidak lagi hilang
  total atau bergantung pada strip hover tipis, termasuk di halaman
  internal seperti Ekstensi.
- Halaman Unduhan bisa di-scroll sampai item terakhir, Find tetap terlihat
  dan fokusnya jelas saat panel ringkas atau Work aktif, dan tombol Close
  mini window tidak terpotong pada lebar minimum.
- Dialog dan sheet ekstensi tidak terpotong sidebar, fokus keyboard tetap
  di dalam dialog selama dialog terbuka, dan area klik toolbar internal
  tidak lagi tertutup kontrol jendela.

### Diperbaiki: Ask AI dan Work

- Pemilih model Ask AI tidak lagi tembus pandang dan tidak melebihi lebar
  kolom Ask, jadi teks di belakang panel tidak bertumpuk.
- Composer Ask AI tidak melebihi tinggi jendela minimum, tombol Kirim tetap
  terjangkau, dan chip konteks menunjukkan konteks yang benar-benar
  dikirim, bukan janji yang diam-diam dikurangi.
- Panel Ask AI tidak muncul di permukaan yang tidak membutuhkannya
  (History dan Styles), dan token atau URL panjang tidak merusak layout.

### Diperbaiki: onboarding, pengaturan, dan panel

- Langkah import banyak browser dan editor preset AI di onboarding tidak
  lagi tumpang tindih dengan navigasi bawah dan bisa di-scroll.
- Navigasi Pengaturan tidak meluber keluar jendela, kontrol tidak lagi
  terjepit pada lebar sempit, dan tombol hapus URL panjang tetap terlihat.
- Sidebar, dock Essentials, tab tersembunyi, dan daftar Tasks tidak lagi
  terpotong diam-diam atau tetap bisa dijangkau keyboard saat tersembunyi.
- Teks Bahasa Indonesia yang panjang di tombol dan label dipendekkan atau
  diberi tooltip, bukan terpotong tanpa penjelasan.

### Diubah: dokumentasi, lisensi, dan privasi

- Klaim lisensi dibuat konsisten: Phoinix yang didistribusikan saat ini
  dinyatakan berlisensi MPL-2.0 sebagai fork Zephium, tanpa klaim
  proprietary terpisah. Penerima binary berhak atas Source Code Form
  bagian tercakup MPL untuk versi yang diterima, jadi rilis publik wajib
  menyertakan tautan atau cara memperoleh source yang sesuai versinya.
- Notice OpenCode dilengkapi teks MIT utuh beserta copyright-nya di
  `NOTICE` dan `THIRD_PARTY_NOTICES.txt`. OpenCode tetap tidak dibundel.
- Penjelasan **Siapkan AI gratis** diluruskan: OpenCode yang sudah ada di
  PC dan versinya cocok dipakai tanpa unduhan besar; bila harus mengunduh,
  arsip OpenCode 2.6.7 berukuran 131.273.528 byte, yaitu 125,2 MiB
  (sekitar 131 MB), dengan verifikasi ukuran dan SHA-256.
- Batas privasi ditulis eksplisit: prompt dan konteks Ask AI/Work
  diteruskan ke layanan model aktif, server MCP stdio tidak disandbox,
  WebView2 mengikuti pengaturan Microsoft di PC pengguna, dan SmartScreen
  dapat memeriksa build unsigned ke layanan reputasi Microsoft. Checksum
  `SHA256SUMS` memeriksa integritas file, bukan identitas penerbit.
- Header `THIRD_PARTY_NOTICES.txt` diperbaiki: Phoinix adalah fork
  Zephium, bukan fork dirinya sendiri.
- Daftar screenshot wajib diperbarui memasukkan keadaan **Siapkan AI
  gratis**, tetapi screenshot-nya sendiri belum ada dan belum diklaim ada.

## 0.2.1 (22 Desember 2026)

### Ditambahkan

- AI gratis satu klik **Siapkan AI gratis** untuk Ask AI dan Work, tanpa API key dan tanpa base URL. OpenCode yang sudah ada di PC dan versinya cocok (2.4.2 sampai sebelum 3.0) dipakai tanpa unduhan besar; bila tidak ada, Phoinix mengunduh OpenCode resmi 2.6.7 sekali, 131.273.528 byte atau 125,2 MiB (sekitar 131 MB), ke folder `Data` portable atau AppData mode instalasi, lalu memverifikasi ukuran dan SHA-256-nya sebelum memakai model gratis dari OpenCode. Kuota model gratis bisa habis dan daftar modelnya bisa berubah; ini bukan gratis tanpa batas. Binary OpenCode tidak dibundel di paket Phoinix dan berlisensi MIT.
- Preset custom API tetap tersedia sebagai opsi lanjutan.
- Jendela pertama dan onboarding terbuka maximized memenuhi work area layar, dengan taskbar Windows tetap terlihat.

### Diubah

- Dokumentasi portable diperjelas: WebView2 Runtime, build unsigned dan peringatan SmartScreen, penanda portable, serta folder `Data` yang jangan dihapus bila AI gratis ingin tetap siap pakai.

## 0.2.0 (22 Desember 2026)

Versi produksi pertama Phoinix, dibuat sebagai paket portable untuk uji internal.

### Ditambahkan

- Identitas Phoinix dengan logo Phi Sky Wing dan kredit Oleh Levv.
- Bahasa Indonesia sebagai bahasa bawaan, dengan Bahasa Inggris sebagai pilihan kedua.
- Google sebagai mesin pencari bawaan.
- Tab vertikal, spaces, profil, pinned tab, folder tab, split view, dan tab tidur.
- Adblock, tracker blocker, dan dukungan ekstensi Chrome Web Store.
- Impor Essentials, Bookmark, dan Riwayat dari beberapa browser sekaligus.
- Ask AI dan Work dengan preset custom API milik pengguna.
- Tasks lengkap dengan Inbox, Hari Ini, Mendatang, Semua Tugas, daftar khusus, Selesai, dan Sampah.
- Password vault lokal terenkripsi, ekspor dan impor profil, serta pemulihan sesi.
- Paket portable untuk dicoba tanpa instalasi. Installer Windows belum diterbitkan; belum ada artifact `Phoinix-Setup.exe` terverifikasi.

### Keamanan dan privasi

- MCP mati secara bawaan dan hanya aktif setelah diatur pengguna.
- Tidak ada akun Phoinix, telemetri produk, atau laporan crash otomatis.
- Paket rilis disertai `SHA256SUMS` untuk pemeriksaan integritas file.
