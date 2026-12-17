# Portal Berita Resmi Pengadilan Agama Sanggau (PA Sanggau News)

[![Rilis Terbaru](https://img.shields.io/github/v/release/riskykasmaja/pasanggaunews-rilis?label=Rilis%20Stabil&color=9f1239)](https://github.com/riskykasmaja/pasanggaunews-rilis/releases/latest)
[![Lisensi: MIT](https://img.shields.io/badge/Lisensi-MIT-0f172a.svg)](LICENSE)
[![PHP 8.3](https://img.shields.io/badge/PHP-8.3%2B%20Pure%20PHP-065f46.svg)](https://www.php.net/)

Repositori distribusi rilis resmi **Portal Berita Pengadilan Agama Sanggau** (`https://news.pa-sanggau.go.id`), dikembangkan oleh **Tim Inovasi Pengadilan Agama Sanggau Kelas II** di lingkungan Direktorat Jenderal Badan Peradilan Agama — Mahkamah Agung Republik Indonesia.

Repositori ini menyediakan paket arsip rilis stabil (`.zip`) yang telah dipindai otomatis (*0 kredensial / 0 kebocoran*) untuk mendukung **pembaruan sistem 1-klik** langsung dari Panel Redaksi serta **replikasi mandiri** oleh satuan kerja peradilan lain.

---

## Keunggulan Arsitektur

- **100% Pure PHP 8.3 + Pure CSS + Vanilla JS** — Nol ketergantungan Composer/npm di server produksi, berjalan ringan pada *shared hosting* cPanel standar (EasyApache 4 PHP 8.3).
- **Otomasi Berita Instagram Berbasis AI + Penjaga Fakta** — Mengubah unggahan resmi Instagram satker (via RSS/Atom/JSON Feed tanpa Meta Graph API token) menjadi artikel jurnalistik terstruktur dengan pemangkas kalimat non-faktual (*PenjagaFakta*) serta penyimpanan gambar lokal WebP tanpa *crop* (4:5 utuh).
- **Estetika Editorial & Aksesibilitas SPBE** — Tata letak surat kabar bersih, tipografi lokal (*self-hosted* `Newsreader` & `Plus Jakarta Sans`, nol CDN eksternal), widget aksesibilitas SPBE (ukuran teks, kontras tinggi, sorot tautan), pencarian cepat keyboard, dan mode cetak/PDF.
- **Performa Core Web Vitals Tinggi** — Preload aset LCP & font WOFF2, *edge-cache* halaman publik ramah Cloudflare, dan pemisahan pelacak kunjungan asinkron (`sendBeacon`).
- **Pembaruan Sistem 1-Klik Terverifikasi SHA-256** — Mengunduh rilis stabil langsung dari GitHub Releases dengan ekstraksi terisolasi (anti *zip-slip*, anti-*symlink*) tanpa menimpa `.env`, `data/`, `backups/`, `public/uploads/`, maupun `.htaccess`.

## Standar Keamanan

- **Autentikasi & 2FA TOTP (RFC 6238)**: Kata sandi `Argon2id`, enkripsi rahasia 2FA `AES-256-GCM + HKDF-SHA512`, anti-*replay* (`last_used_slice`), QR Code dibuat 100% offline di PHP, 8 kode pemulihan darurat, batas *idle* 60 menit & sesi absolut 8 jam, serta *lockout* per IP dan global per akun.
- **Proteksi Cloudflare & Header Keamanan**: Integrasi siap pakai **Cloudflare Turnstile** (*server-side Siteverify*), validasi `CF-Connecting-IP` & `X-Forwarded-Proto` khusus dari CIDR resmi Cloudflare, CSP ketat, HSTS, `Cache-Control: no-store` pada `/admin/*`, dan proteksi CSRF `hash_equals()`.
- **Anti-SSRF, Anti-XXE & Re-encode Media**: Seluruh unduhan media umpan diverifikasi ke IP publik dengan *DNS pinning*, XML diurai dengan `LIBXML_NONET`, dan seluruh gambar dikonversi ulang piksel demi piksel ke WebP (menghapus metadata EXIF/payload tersembunyi).

## Panduan Replikasi Cepat (Untuk Satker Peradilan)

1. Unduh berkas `pasanggaunews-vX.Y.Z.zip` dari halaman **[Releases](https://github.com/riskykasmaja/pasanggaunews-rilis/releases/latest)**.
2. Ekstrak ke direktori proyek cPanel dan arahkan *Document Root* subdomain ke folder `public/`.
3. Salin `.env.example` menjadi `.env`, lalu isi konfigurasi basis data (`DB_*`), `APP_KEY` (64 karakter hex acak), `PUBLIC_BASE_URL`, dan `GROQ_API_KEY`.
4. Impor `database.sql` melalui phpMyAdmin dan ikuti panduan lengkap pada `DEPLOY_CPANEL.md` di dalam arsip.

## Hak Cipta & Lisensi

- **Hak Ekonomi Institusional:** Pengadilan Agama Sanggau Kelas II — Mahkamah Agung Republik Indonesia (Pasal 35 UU No. 28 Tahun 2014 tentang Hak Cipta).
- **Hak Moral Pencipta:** Risky Kasmaja & Tim Inovasi Pengadilan Agama Sanggau (Pasal 5 UU No. 28 Tahun 2014).
- **Lisensi Kode Sumber:** [MIT License](LICENSE) — terbuka untuk digunakan, diaudit, dan direplikasi oleh satuan kerja peradilan dengan tetap mencantumkan atribusi hak cipta.
- **Deklarasi Hukum & FOSS Lengkap:** Lihat [LEGAL_NOTICE.md](LEGAL_NOTICE.md) dan halaman `/hak-cipta.php` pada portal.