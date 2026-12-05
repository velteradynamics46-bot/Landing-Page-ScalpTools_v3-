# Veltera ScalpTools — Sales Landing Page

Landing page statis (satu file HTML) untuk menjual akses **Veltera ScalpTools**:
indikator zona FDA Base, base DBD & RBR, PAC & Swing Trend M15/H1, dan EA
semi-manual untuk scalping XAUUSD di MetaTrader 5. Form pemesanan langsung
mengarah ke WhatsApp admin.

## Cara membuka

Klik dua kali `index.html`, atau jalankan server lokal:

```bash
# Python
python -m http.server 8080

# lalu buka http://localhost:8080
```

## Data yang sudah terpasang

| Bagian | Isi |
|---|---|
| Brand | Veltera ScalpTools |
| Tagline | Scalping Gold dengan zona entry yang jelas |
| WhatsApp admin | `6285189117408` (085189117408) |
| Paket 1 | FDA Base — Rp 999.000 — sekali bayar, akun tidak terbatas |
| Paket 2 | Base DBD & RBR — Rp 1.399.000 — sekali bayar, akun tidak terbatas |
| Paket 3 | Scalp Tools v3 — Rp 3.000.000 (coret Rp 4.500.000) — 4 akun MT5 |
| Promo | Berakhir 31 Desember 2026 (countdown otomatis) |
| Harga baru 1 Jan 2027 | FDA Base Rp 1.500.000; Base DBD & RBR Rp 2.300.000; Scalp Tools v3 Rp 4.700.000 |
| Pembayaran | BCA 2991062221 (Dede Andi Maulana), DANA 085141611971 (Rina Maryana Arum) |
| Lisensi | Aktivasi per akun MT5, pindah akun tidak terbatas, update gratis tanpa batas |
| Broker | HFM & Exness (broker MT5 lain tetap bisa), akun Cent/USD |
| Performa | Akun real #REAL_$500 — Dede Andi Maulana, 3 Des 2026: 35 posisi XAUUSD, modal $543, net +$46,64 (+8,59%), PF 6,24, WR 80%, DD 0,34% |
| Sumber performa | `PROFIT 2-12-2026.html` (Trade History Report MT5), tanggal 3 Des 2026 21:32 |
| Gambar hero | Screenshot chart XAUUSD M1 (panel Scalp Tools, FDA Base, RBR, PAC) di atas judul; ditanam sebagai data URI agar HTML tetap satu file. Sumber: `assets/hero-banner.png` |
| Email | vipotcontrol@gmail.com |

### Mekanisme harga

Harga promo ditampilkan sampai 31 Desember 2026. Acuannya ada di `index.html`
pada `const promoEnd = new Date("2027-01-01T00:00:00+07:00")`. Setelah waktu itu,
script otomatis:

- mengganti angka harga dari atribut `data-price-after` (termasuk CTA mobile),
- menyembunyikan harga coret, badge diskon, dan baris "Setelah 31 Des 2026",
- mengganti promo bar menjadi "Harga baru berlaku mulai 1 Januari 2027",
- memperbarui JSON-LD agar harga terstruktur ikut berubah.

Untuk mengubah harga baru, edit atribut `data-price-after` di ketiga kartu dan
array `next` di fungsi `applyNewPrices()`.

## Struktur halaman

1. Promo bar + countdown
2. Navbar (dengan menu mobile)
3. Hero + mock panel trading + strip statistik
4. **Hasil akun real** — 4 KPI, kurva balance, 8 metrik rinci, tabel 35 posisi per detik
5. Fitur (6 kartu, berisi detail teknis tiap program)
6. **Alur satu siklus** — 6 langkah + bar stop harian
7. Cara order (3 langkah)
8. **Materi & alur sistem** — 5 tab materi, hanya baca (tanpa unduh)
9. *Testimoni* — disembunyikan, lihat catatan di bawah
10. Harga (3 paket) + deliverables + info pembayaran + lisensi
11. Form pemesanan → WhatsApp
12. FAQ
13. Footer + disclaimer

## Materi (hanya baca, tidak bisa diunduh)

Isi 4 PDF materi sudah dipindahkan menjadi teks di bagian `#materi`, dibagi 5 tab:

| Tab | Sumber |
|---|---|
| FDA Base v1.71 | `Materi Cara Kerja Indikator FDA Base.pdf` |
| Zone DBD-RBR v2.03 | `Materi Cara Kerja Indikator Zone DBD-RBR.pdf` |
| EA Scalp Tools v4.01 | `Panduan parameter Scalp Tools V3.pdf` |
| Parameter & Ketahanan | `Panduan parameter Scalp Tools V3.pdf` + `Materi Penjelasan FDA-Base DBD RBR-Scalp Tools-V3.pdf` |
| 11 Aturan Inti | `Materi Penjelasan FDA-Base DBD RBR-Scalp Tools-V3.pdf` |

Pengamanan yang dipasang:

- Tidak ada file PDF di folder ini dan tidak ada tautan unduh ke materi.
- Teks materi memakai `user-select: none`, klik kanan, drag, dan event `copy`
  diblokir di dalam `#materi`.
- Saat halaman dicetak, tab dan panel materi disembunyikan.

Catatan jujur: ini hanya pencegah biasa, bukan DRM. Siapa pun tetap bisa
membaca teks halaman lewat DevTools atau memotret layar. Jangan mengandalkan
ini untuk melindungi materi yang benar-benar rahasia.

## Yang perlu dilengkapi sebelum publikasi

1. **Testimoni** — bagian `<section id="testimoni" hidden>` sudah disiapkan tapi
   sengaja disembunyikan. Isi dengan testimoni asli (nama, kota, kutipan, hasil),
   lalu hapus atribut `hidden`. Jangan mengarang testimoni.
2. **Kebijakan refund** — saat ini refund hanya jika lisensi gagal diaktifkan.
   Sesuaikan dengan kebijakan bisnis sebenarnya (lihat FAQ).
3. **Screenshot di hero** — gambar chart sudah terpasang di atas judul dan
   ditanam sebagai data URI. File aslinya ada di `assets/hero-banner.png` bila
   mau diganti. Kurva balance di `#performa` tetap digambar otomatis dari data trade.
4. **Aset visual** — logo, foto testimoni, dan OG image belum ada. Tambahkan
   `<meta property="og:image">` (contoh sudah dikomentari di `<head>`).
5. **Analitik** — GA4, Meta Pixel, TikTok Pixel belum dipasang. Placeholder GA4
   ada di `<head>`; hapus komentar dan isi ID-nya.
6. **Domain** — belum ditentukan. Ganti `rel="canonical"` dan `og:url` bila perlu.
7. **Link portal** — footer mengarah ke `https://veltera-scalp-pro.vercel.app/index.html`.
8. **Sosial media** — Instagram/TikTok/YouTube masih dikomentari di footer.
9. **Data trade** — 35 posisi tersimpan di array `LIVE_TRADES` dalam `index.html`.
   Kalau ada laporan baru, ganti isi array dan angka KPI di section `#performa`.
10. **Materi Google Slides** — tidak dipublikasikan sebagai file. Isinya sudah
    diringkas menjadi teks di bagian `#materi` (hanya baca).

## Deploy

Folder ini bukan repo git dan Vercel CLI belum terpasang di PC ini. Untuk
memperbarui `https://landing-page-scalptoolsv3.vercel.app/`:

- **Drag & drop**: buka dashboard Vercel → project → *Deployments* → unggah
  ulang folder ini, atau
- **CLI**: `npm i -g vercel`, lalu `vercel --prod` dari folder ini, atau
- **Git**: inisialisasi repo, push, dan hubungkan ke project Vercel.

## Fitur teknis

- Tanpa framework dan tanpa build step
- Data akun real (35 posisi) dirender dari array `LIVE_TRADES`: tabel per detik, kurva balance SVG, dan kurva kecil di hero
- Countdown promo otomatis sampai 31 Desember 2026, lalu harga berganti otomatis per 1 Januari 2027
- Menu mobile (hamburger) + tutup otomatis saat link diklik / Escape / klik luar
- Tab materi dengan dukungan keyboard (panah kiri/kanan)
- Materi hanya-baca: tanpa unduh, tanpa klik kanan, tanpa salin, disembunyikan saat dicetak
- Form validasi → pesan WhatsApp otomatis (nama, nomor, paket, pengalaman, catatan)
- Tombol paket otomatis mengisi form dan scroll ke sana
- FAQ accordion (hanya satu terbuka)
- Sticky CTA di mobile + tombol WhatsApp mengambang
- JSON-LD `Product` + 3 `Offer` untuk SEO
- Favicon inline (tanpa file tambahan)
- Responsif, mendukung `prefers-reduced-motion`

## Catatan

- Halaman memakai Google Fonts (Inter + Space Grotesk). Tanpa internet, font
  memakai fallback sistem.
- Angka performa berasal dari laporan Trade History MT5 akun real #REAL_$500
  tanggal 3 Desember 2026 (35 posisi), bukan backtest. Kinerja masa lalu tidak
  menjamin hasil di masa depan.
- Nomor WhatsApp sudah diisi, jadi peringatan mode demo tidak muncul.
