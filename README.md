<p align="center">
  <img src="assets/phoinix-logo.png" width="160" alt="Logo Phoinix Phi Sky Wing">
</p>

<h1 align="center">Phoinix</h1>

<p align="center"><strong>Oleh Levv</strong></p>

<p align="center">
  Browser Windows berbahasa Indonesia dengan Ask AI, Work, adblock, dan ekstensi.
</p>

<p align="center">
  <a href="#unduh">Unduh</a> ·
  <a href="#fitur">Fitur</a> ·
  <a href="#ai-dengan-api-sendiri">AI</a> ·
  <a href="#privasi">Privasi</a>
</p>

> **Status: 0.2.0 dalam pengerjaan, belum rilis publik.** Repo ini etalase
> publik Phoinix: README, logo, screenshot, dan changelog saja, tanpa source
> code. Screenshot belum diterbitkan; daftar wajibnya ada di
> [`docs/screenshots/README.md`](docs/screenshots/README.md) dan akan diambil
> dari aplikasi asli sesudah UI final, bukan mockup.

## Unduh

Tautan unduhan belum diterbitkan. Paket resmi yang disiapkan:

- **Phoinix-Portable.zip** untuk dicoba tanpa install, dirilis dan diuji
  lebih dulu. Data portable tersimpan di folder `Data` di dalam folder
  portable itu sendiri, terpisah dari instalasi utama.
- **Phoinix-Setup.exe** installer resmi, menyusul sesudah portable dinilai
  layak.
- **SHA256SUMS** untuk mencocokkan kedua paket sebelum dijalankan.

Build uji belum ditandatangani (unsigned), jadi Windows SmartScreen mungkin
memberi peringatan sebelum jalan pertama. Hanya unduh dari tautan resmi di
repo etalase ini dan cocokkan checksum-nya.

## Fitur

- Tab vertikal, spaces, profil, pinned tab, folder tab, dan split view.
- Tab tidur untuk mengurangi beban tab yang tidak aktif.
- Adblock dan tracker blocker bawaan.
- Ekstensi Chrome Web Store.
- Bookmark, riwayat, download, PDF, mode privat, dan DevTools.
- Import Essentials, Bookmark, dan Riwayat dari beberapa browser sekaligus.
- Ask AI dan Work memakai preset custom API milik pengguna.
- MCP opsional, mati secara default.
- Tasks lengkap dengan Inbox, Hari Ini, Mendatang, Semua Tugas, daftar
  khusus, Selesai, dan Sampah.
- Password vault lokal terenkripsi dengan import dan autofill login.
- Ekspor dan impor profil, serta pemulihan sesi sesudah crash.
- Bahasa antarmuka bawaan Bahasa Indonesia, mesin pencari bawaan Google.

## AI dengan API sendiri

Buat preset AI dengan nama bebas, base URL, API key, dan model pilihanmu.
Phoinix tidak mengunci pengguna ke satu provider atau satu nama gateway,
tidak membawa API key, dan tidak menjalankan layanan AI sendiri.

## Work

Work membantu mengerjakan tugas di browser dan folder yang kamu izinkan.
Akses folder dan MCP tidak aktif diam-diam: MCP mati secara default dan
server MCP yang kamu atur berjalan sebagai pengguna Windows kamu, jadi hanya
tambahkan server yang kamu percaya.

## Privasi

- Tidak ada akun Phoinix.
- Tidak ada telemetri produk dan tidak ada laporan crash otomatis.
- API key disimpan untuk endpoint yang kamu pilih.
- Prompt dan konteks yang kamu kirim ke Ask AI atau Work diteruskan ke
  endpoint pilihanmu di bawah ketentuan provider itu.
- MCP dan akses folder hanya berjalan sesudah kamu mengaktifkannya.

## Kebutuhan sistem

- Windows x64.
- Microsoft Edge WebView2 Runtime. Installer memeriksa runtime ini saat
  pemasangan; portable mengasumsikannya sudah terpasang.

## Changelog

Lihat [`CHANGELOG.md`](CHANGELOG.md).

## Lisensi

Phoinix **Oleh Levv**. Bagian turunan Zephium dan komponen tercakup
MPL-2.0 tetap berlisensi MPL-2.0; source bagian tercakup untuk versi
rilis tersedia melalui tautan lisensi pada rilis yang bersangkutan.
File baru terpisah milik Levv yang tidak tercakup MPL adalah
proprietary. Pemberitahuan lisensi komponen pihak ketiga disertakan
dalam paket rilis. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
