# ChatKu — Versi Gampang Upload (Flat, Tanpa Folder)

Semua file udah dibikin **sejajar/rata** (gak ada folder di dalamnya),
biar upload ke GitHub tinggal sekali klik — **gak perlu ganti nama
file atau bikin folder sama sekali.**

## 🎉 10 Akun Siap Pakai

| Username | Password |
|----------|----------|
| budi, siti, andi, dewi, rian, lina, agus, mira, doni, sari | `chatku123` (sama semua) |

Otomatis kebuat & saling terkoneksi sebagai kontak begitu server
pertama kali nyala.

## Langkah 1: Upload ke GitHub (SEKARANG GAMPANG)

1. Buka repo GitHub kamu yang udah ada isinya (`server.js`,
   `package.json`, `README.md`)
2. Klik **"Add file"** → **"Upload files"**
3. Pilih **SEMUA 6 file** yang ada di folder hasil ekstrak zip ini
   sekaligus:
   - `index.html`
   - `manifest.json`
   - `icon-192.png`
   - `icon-512.png`
   - `server.js` (boleh upload ulang, nimpa yang lama gapapa)
   - `package.json` (boleh upload ulang, nimpa yang lama gapapa)
4. **Gak perlu ganti nama apapun** — biarin apa adanya
5. Scroll bawah, commit message: `upload semua file`
6. Klik **"Commit changes"**

Selesai! Gak ada lagi acara ketik `public/` atau bikin folder.

## Langkah 2: Deploy ke Render (sama seperti sebelumnya)

1. Buka https://render.com, daftar/login (bisa pakai akun GitHub)
2. Klik **New +** → **Web Service**
3. Connect ke repo GitHub kamu
4. Isi:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Free
5. Klik **Create Web Service**, tunggu sampai status **"Live"**
6. Buka link yang dikasih Render (misal `https://chatku-xxxx.onrender.com`)
7. Login pakai salah satu dari 10 akun di atas

## Coba Chat Lintas HP

- HP A: buka link Render, login `budi` / `chatku123`
- HP B: buka link Render yang SAMA, login `siti` / `chatku123`
- Langsung kelihatan di daftar kontak, bisa chat/kirim file/telepon

## Catatan

- Server.js, package.json, dan folder data (isi akun & histori chat)
  udah otomatis gak bisa diakses langsung lewat browser (dilindungi),
  jadi aman dipublikasikan di GitHub Public.
- Render free tier bisa "tidur" kalau gak dipakai 15 menit — nanti
  bangun otomatis saat ada yang buka link (agak lambat di awal,
  normal).
- Video/voice call paling stabil kalau kedua HP di WiFi yang sama.
