# AI Scalping BEI V1.2 — Free Data Edition

Dashboard HTML/CSS/JavaScript untuk perangkat HP. Tidak melakukan auto-order dan tidak memberikan sinyal beli otomatis.

## Isi
- `index.html` — aplikasi utama.
- `.nojekyll` — menonaktifkan pemrosesan Jekyll pada GitHub Pages.

## Sumber data dan batasan
- Master saham diambil melalui API.co.id IDX Market Data endpoint `GET /idx/v2/instruments?index=IHSG&limit=1000`.
- Gunakan paket **Free** saja. Endpoint List Instruments masuk kategori Free; data `last` dan `change_pct` adalah harga penutupan terakhir (EOD), bukan tick live.
- Aplikasi mengikuti pagination cursor, deduplikasi kode, menyimpan master di `localStorage`, dan memungkinkan ekspor CSV.
- Acuan daftar BEI saat ini sekitar 944 saham. Aplikasi hanya menyatakan cakupan target tercapai jika hasil sinkronisasi sekurangnya 943 kode. Jumlah aktual harus dicek di perangkat setelah sinkronisasi.
- Tidak memakai endpoint berbayar: Movers, Quote, Intraday, Order Book, Running Trade, broker flow.
- API key dimasukkan di browser dan disimpan sementara di `sessionStorage`; jangan pernah commit API key ke GitHub. API key dapat terlihat melalui browser/devtools selama sesi.
- Jika browser memblokir CORS, sinkronisasi browser langsung mungkin gagal. Jangan mengganti ke paket berbayar; gunakan ekspor/import CSV atau minta provider mendukung CORS.
- Data pihak ketiga bukan feed resmi BEI dan tidak dijamin real-time.

## Cara deploy ke GitHub Pages
1. Login ke https://github.com/ dan buat repository baru, misalnya `ai-scalping-bei`.
2. Untuk GitHub Free, pilih **Public** (GitHub Pages untuk Free memerlukan repository public).
3. Pada halaman repository pilih **Add file → Upload files**.
4. Upload `index.html` dan `.nojekyll` dari folder paket ini. Jangan upload API key, file jurnal, atau data akun pribadi.
5. Tekan **Commit changes**.
6. Buka **Settings → Pages**.
7. Pada **Build and deployment**, pilih **Deploy from a branch**.
8. Pilih branch `main`, folder `/(root)`, lalu **Save**.
9. Tunggu proses build. URL biasanya `https://USERNAME.github.io/ai-scalping-bei/`.
10. Buka URL tersebut di Chrome Android. Menu Chrome → **Add to Home screen** untuk membuat shortcut seperti aplikasi.
11. Masuk ke aplikasi → Master saham → masukkan API key Free → **Sinkronkan master saham**. Periksa jumlah kode. Target yang diharapkan sekitar 944; bila kurang dari 943, jangan anggap master lengkap.
12. Ekspor CSV master sebagai cadangan. Jurnal transaksi tersimpan lokal di browser/perangkat, bukan otomatis tersinkron antarperangkat.

## Update aplikasi
1. Edit `index.html` di repository atau upload versi baru dengan nama yang sama.
2. Commit perubahan.
3. GitHub Pages akan deploy ulang otomatis. Refresh browser; bila versi lama masih tampil, bersihkan cache situs.

## Alternatif hosting gratis
- Cloudflare Pages: hubungkan repository GitHub, pilih branch `main`, build command kosong, output directory `/` (root). Layanan ini mendukung static assets; cek limit Free terkini.
- Netlify: Add new site → Import an existing project → pilih GitHub repository. Build command kosong dan publish directory `.`. Perhatikan sistem kuota/credits Free yang dapat berubah.

## Penggunaan
- Sinkronisasi master memakai satu endpoint dengan pagination bila perlu. Hindari refresh berulang tanpa alasan karena akun API memiliki kuota bulanan.
- Tabel master menampilkan maksimal 250 baris per tampilan; ekspor CSV memuat semua kode hasil sinkronisasi.
- Data EOD cocok untuk universe/riset harian, bukan keputusan scalping intraday. Gunakan Stockbit untuk konfirmasi harga, VWAP, EMA, spread, order book, running trade, dan eksekusi.
- Kalkulator risiko, checklist entry manual, dan jurnal merupakan alat bantu; bukan rekomendasi investasi.
