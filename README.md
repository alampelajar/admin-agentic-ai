# THIS MY WEBSITE — Konsol Admin

Konsol untuk admin aplikasi **membuat website dengan AI**. Admin memantau dan mengelola
pengguna, website, kredit, model AI, dan laporan.

| Repositori | Isi |
| --- | --- |
| `agentic-ai-fe` | Aplikasi pengguna |
| `agentic-ai-be` | API dan pekerja AI; semua data admin datang dari route `/api/admin/...` |
| `admin-agentic-ai` (ini) | Konsol admin |

Rencana produk ada di `WEBSITE-BUILDER.md` di repositori frontend. Aturan tampilan ada di
[`DESIGN.md`](DESIGN.md).

## Halaman

| Menu | Isi |
| --- | --- |
| Dashboard, Analytics, Reports | Ringkasan dan angka website yang dibuat dan terbit |
| Websites | Semua website: terbitkan, ganti nama atau alamat, matikan, hapus, tampilkan di galeri; pembuatan yang sedang berjalan |
| Users | Pengguna: peran, premium, kredit, promo, tangguhkan, pulihkan |
| Top-ups | Permintaan top-up kredit (setujui atau tolak), harga dan rekening, pemakaian per bulan |
| Ticket | Saran dan laporan dari pengguna |
| Agents, Models | Peran AI dan model AI sistem |
| Logs | Website dibuat, terbit, dihapus, dan percobaan website terlarang |
| Settings | Mode pemeliharaan, pengaturan konsol, dan informasi sistem |

## Teknologi

- React 19 dan Vite 8 (JavaScript)
- Tailwind CSS 4 dengan komponen lokal bergaya shadcn/ui (`src/components/ui`)
- React Router, Recharts untuk grafik
- Oxlint untuk pemeriksaan kode

## Susunan folder

```
src/
  main.jsx            Titik awal
  App.jsx             Daftar halaman (route) dan kerangka: sidebar, header
  pages/              Satu file per halaman (Dashboard.jsx, Users.jsx, Websites.jsx, ...)
  components/
    ui/               Komponen dasar (Button, Dialog, Table, ...)
    layout/           Sidebar, header, logo, pencarian, keluar
    page.jsx          Bagian halaman bersama: judul, kartu angka, keadaan kosong/galat/memuat
    dialogs.jsx       Dialog bersama
    active-runs.jsx   Daftar pembuatan website yang sedang berjalan
  lib/
    api.js            apiFetch (dengan token dan perpanjangan sesi), readJson, jsonBody
    auth.js           Token admin dan sesi
    config.js         Alamat backend (VITE_API_URL)
    websites.js       Fungsi bersama untuk angka website (per hari, status, kata)
    datetime.js, theme.js, utils.js
  hooks/              Hook umum
scripts/              Pemeriksa aturan desain (check-design.mjs) dan pengujiannya
```

Panggilan ke backend selalu lewat `lib/api.js`; halaman memakai `readJson` untuk membaca
dan `jsonBody` untuk mengirim data.

## Menjalankan

Butuh Node.js, npm, dan backend `agentic-ai-be` yang berjalan dengan akun admin.

```bash
npm install
cp .env.example .env      # Windows PowerShell: Copy-Item .env.example .env
npm run dev
```

`VITE_API_URL` adalah alamat backend tanpa `/api` (bawaan `http://localhost:8081`).
Backend harus mengizinkan alamat konsol ini lewat pengaturan CORS-nya.

## Perintah

| Perintah | Kegunaan |
| --- | --- |
| `npm run dev` | Server pengembangan |
| `npm run build` | Build produksi ke `dist/` |
| `npm run lint` | Oxlint |
| `npm run design:check` | Cek aturan `DESIGN.md` pada perubahan |
| `npm run design:test` | Uji pemeriksa desain |
