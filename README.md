# Portal Berita Peradilan — Rilis Resmi (Inovasi PA Sanggau)

[![Rilis Terbaru](https://img.shields.io/github/v/release/riskykasmaja/pasanggaunews-rilis?label=Rilis%20Stabil&color=9f1239)](https://github.com/riskykasmaja/pasanggaunews-rilis/releases/latest)
[![Lisensi: MIT](https://img.shields.io/badge/Lisensi-MIT-0f172a.svg)](LICENSE)
[![PHP 8.3](https://img.shields.io/badge/PHP-8.3%2B%20Pure%20PHP-065f46.svg)](https://www.php.net/)

Repositori distribusi rilis stabil **Portal Berita Peradilan** (contoh implementasi live: `https://news.pa-sanggau.go.id`), dikembangkan oleh **Tim Inovasi Pengadilan Agama Sanggau Kelas II** di lingkungan Direktorat Jenderal Badan Peradilan Agama — Mahkamah Agung Republik Indonesia.

Seluruh konfigurasi satuan kerja bersifat **100% dinamis** (tanpa nama satker *hardcoded* di kode), sehingga **siap direplikasi langsung oleh satuan kerja peradilan lain** di bawah Ditjen Badilag maupun Mahkamah Agung RI.

---

## Keunggulan Arsitektur

- **100% Pure PHP 8.3 + Pure CSS + Vanilla JS** — Nol ketergantungan Composer/npm di server produksi, ringan di *shared hosting* cPanel standar (EasyApache 4 PHP 8.3).
- **Ramah Replikasi Satker Lain** — Identitas satker, kode satker, wilayah hukum, alamat, media sosial, tautan PTSP Online, hingga *system prompt* AI Groq otomatis mengikuti data di **Pengaturan → Identitas Portal**.
- **Otomasi Berita Instagram Berbasis AI + Penjaga Fakta** — Mengubah unggahan resmi Instagram satker (via RSS/Atom/JSON Feed tanpa Meta Graph API token) menjadi berita jurnalistik formal dengan pemangkas kalimat non-faktual (*PenjagaFakta*) serta penyimpanan media lokal WebP tanpa *crop* (4:5 utuh).
- **Estetika Editorial Murni & Aksesibilitas SPBE** — Tipografi lokal (*self-hosted* `Newsreader` & `Plus Jakarta Sans`, nol CDN eksternal), widget aksesibilitas SPBE, pencarian keyboard, dan mode cetak/PDF.
- **Pembaruan Sistem 1-Klik Terverifikasi SHA-256** — Mengunduh rilis stabil langsung dari GitHub Releases dengan ekstraksi terisolasi (anti *zip-slip*, anti-*symlink*) tanpa menimpa `.env`, `data/`, `backups/`, `public/uploads/`, maupun `.htaccess`.

## Standar Keamanan

- **Autentikasi & 2FA TOTP (RFC 6238)**: Sandi `Argon2id`, enkripsi rahasia 2FA `AES-256-GCM + HKDF-SHA512`, anti-*replay*, QR Code 100% offline di PHP, 8 kode pemulihan, *idle timeout* 60 menit & sesi absolut 8 jam, serta *lockout* per IP dan global per akun.
- **Cloudflare & Pengerasan HTTP**: Dukungan bawaan **Cloudflare Turnstile** (*server-side Siteverify*), validasi IP & HTTPS khusus dari CIDR Cloudflare, CSP ketat, HSTS, `Cache-Control: no-store` pada `/admin/*`, dan CSRF `hash_equals()`.
- **Anti-SSRF, Anti-XXE & Re-encode Media**: Unduhan gambar umpan dibatasi ke IP publik dengan *DNS pinning*, XML diurai dengan `LIBXML_NONET`, dan semua unggahan dikonversi ulang piksel demi piksel ke WebP.

## Panduan Replikasi untuk Satker Lain (5 Langkah)

1. **Unduh Rilis Stabil**: Ambil berkas `pasanggaunews-vX.Y.Z.zip` dari halaman **[Releases](https://github.com/riskykasmaja/pasanggaunews-rilis/releases/latest)** dan ekstrak ke cPanel (arahkan *Document Root* ke folder `public/`).
2. **Konfigurasi `.env` & Database**: Salin `.env.example` menjadi `.env`, isi `DB_*`, `APP_KEY` (64 hex acak), `PUBLIC_BASE_URL`, dan `GROQ_API_KEY`, lalu impor `database.sql` via phpMyAdmin.
3. **Isi Identitas Satker**: Masuk ke `/admin/settings.php` → isi Nama Portal, Nama Satker, Kode Satker, Wilayah Hukum, Kontak, Tautan PTSP Online, dan URL umpan Instagram satker Anda.
4. **Ganti 4 Aset Brand (Opsional)**: Timpa berkas templat berikut dengan logo & banner satker Anda sendiri:
   - `public/assets/img/logo-pa-sanggau-hd.webp` (emblem header 2× Retina)
   - `public/assets/img/og-pa-sanggau-news.jpg` (banner bagikan WhatsApp/media sosial `1200×630`)
   - `public/favicon.ico` & `public/assets/img/favicon-32x32.png` / `apple-touch-icon.png` (ikon tab browser)
5. **Aktifkan Cron & Turnstile**: Pasang cron PHP 8.3 sesuai panduan pada `DEPLOY_CPANEL.md` dan isi kunci gratis Cloudflare Turnstile di `.env`.

## Hak Cipta & Lisensi

- **Hak Ekonomi Institusional:** Pengadilan Agama Sanggau Kelas II — Mahkamah Agung Republik Indonesia (Pasal 35 UU No. 28 Tahun 2014 tentang Hak Cipta).
- **Hak Moral Pencipta:** Risky Kasmaja & Tim Inovasi Pengadilan Agama Sanggau (Pasal 5 UU No. 28 Tahun 2014).
- **Lisensi Kode Sumber:** [MIT License](LICENSE) — terbuka untuk digunakan, diaudit, dan direplikasi oleh satuan kerja peradilan dengan tetap mencantumkan atribusi hak cipta.
- **Deklarasi Hukum & FOSS:** Lihat [LEGAL_NOTICE.md](LEGAL_NOTICE.md) dan halaman `/hak-cipta.php`.