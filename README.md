# Pakuan Network — Telegram Mini App Live CCTV

Telegram Mini App ringan (1 file HTML statis, tanpa server backend) untuk memantau beberapa siaran **Live CCTV** dari channel YouTube **[@PakuanNetwork](https://www.youtube.com/@PakuanNetwork)** langsung di dalam aplikasi Telegram.

## Fitur Utama
- **Multi-Live CCTV Wall**: Pilih tampilan `1 Kolom` (lebar) atau `2×2 Grid` (pantau beberapa kamera bersamaan).
- **Kamera Pakuan Network Siap Pakai**:
  - Live Utama `@PakuanNetwork` (Auto-Live Channel)
  - Agrowisata Gunung Mas — Arah Gadog (Cisarua KM 87)
  - Agrowisata Gunung Mas — Arah Puncak Pass (Cisarua KM 87)
  - Jalur Puncak Cisarua — Depan Polsek Cisarua
  - Lalu Lintas Baranangsiang Bogor (Padjajaran CCTV)
  - Simpang Angkrong Parungkuda
- **Update / Tambah Link Langsung di Aplikasi**: Jika suatu saat stream 24 jam YouTube restart dan URL-nya berganti, klik **Edit** di kartu kamera lalu tempel link YouTube Live baru — tersimpan otomatis di Telegram CloudStorage & browser lokal.
- **Mode Hemat Kuota**: Opsional *tap-to-play* agar video baru dimuat saat diklik.
- **Integrasi Native Telegram**: Mengikuti tema Dark/Light Telegram, tombol Back native Telegram, Haptic Feedback, dan jam WIB real-time.

---

## Cara Pasang ke Telegram (Tanpa Server Bot, ~3 Menit)

Karena Mini App ini hanya 1 file statis (`index.html`), kamu **tidak perlu menjalankan server bot 24 jam**.

### Langkah 1 — Upload `index.html` ke Hosting HTTPS Gratis
Pilih salah satu cara tercepat:
- **Netlify Drop (paling cepat, 30 detik):**
  1. Buka `https://app.netlify.com/drop`
  2. Drag & drop folder `pakuan-cctv-miniapp` (yang berisi `index.html`).
  3. Salin link HTTPS yang diberikan (misalnya `https://pakuan-cctv.netlify.app`).
- **GitHub Pages / Cloudflare Pages / Vercel:**
  Upload `index.html` ke repositori, aktifkan Pages/Deploy, lalu salin link HTTPS-nya.

### Langkah 2 — Buat Bot & Hubungkan Mini App di `@BotFather`
1. Buka Telegram, cari **`@BotFather`**.
2. Kirim perintah `/newbot`:
   - Masukkan nama bot, misalnya: `Pakuan Live CCTV`
   - Masukkan username bot (akhiran `bot`), misalnya: `pakuan_cctv_live_bot`
3. Pasang tombol buka Mini App di menu chat bot:
   - Kirim `/setmenubutton` ke `@BotFather`
   - Pilih bot kamu
   - Tempel **URL HTTPS** dari Langkah 1
   - Masukkan teks tombol, misalnya: `📺 Buka CCTV Live`
4. *(Opsional)* Buat Direct Link Mini App supaya bisa dibuka lewat `t.me/namabot/cctv`:
   - Kirim `/newapp` ke `@BotFather`
   - Pilih bot kamu → masukkan judul, deskripsi, foto ikon, lalu tempel **URL HTTPS** dari Langkah 1 dan short name (misal `cctv`).

Selesai! Buka bot kamu di Telegram dan tekan tombol **📺 Buka CCTV Live** — semua kamera Pakuan Network langsung tampil di dalam Telegram.
