# SIM Sarpras SRT 1 Sampang

Aplikasi web SIM Sarpras (Vite + Tailwind CSS + Firebase).

## Menjalankan di komputer (opsional)
1. Pasang Node.js versi 20 atau lebih baru.
2. Di folder proyek, jalankan `npm install` lalu `npm run dev`.

## Membangun untuk produksi
`npm run build` menghasilkan folder `dist/`. Vercel melakukannya otomatis.

## Pengaturan Vercel
- Framework Preset: Vite
- Build Command: `npm run build`
- Output Directory: `dist`

## Catatan
- Aturan keamanan Firestore tetap dikelola lewat Firebase Console (`firestore.rules`).
- Pustaka SheetJS (xlsx) masih dimuat dari CDN di index.html.
