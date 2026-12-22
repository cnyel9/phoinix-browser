# Changelog

Semua perubahan penting Phoinix dicatat di file ini.

## 0.2.1

### Ditambahkan

- AI gratis satu klik **Siapkan AI gratis** untuk Ask AI dan Work, tanpa API key dan tanpa base URL. Phoinix mengunduh OpenCode resmi 2.6.7 sekali, sekitar 125 MB, ke folder `Data` portable atau AppData instalasi, memverifikasi SHA256-nya, lalu memakai model gratis dari OpenCode. Kuota model gratis bisa habis dan daftar modelnya bisa berubah; ini bukan gratis tanpa batas. Binary OpenCode tidak dibundel di paket Phoinix dan berlisensi MIT.
- Preset custom API tetap tersedia sebagai opsi lanjutan.
- Jendela pertama dan onboarding terbuka maximized memenuhi work area layar, dengan taskbar Windows tetap terlihat.

### Diubah

- Dokumentasi portable diperjelas: WebView2 Runtime, build unsigned dan peringatan SmartScreen, penanda portable, serta folder `Data` yang jangan dihapus bila AI gratis ingin tetap siap pakai.

## 0.2.0

Versi produksi pertama Phoinix.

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
- Paket portable untuk dicoba tanpa instalasi dan installer Windows untuk pemasangan resmi.

### Keamanan dan privasi

- MCP mati secara bawaan dan hanya aktif setelah diatur pengguna.
- Tidak ada akun Phoinix, telemetri produk, atau laporan crash otomatis.
- Paket rilis disertai `SHA256SUMS` untuk pemeriksaan integritas file.
