# AI Scalping BEI V1.2

Aplikasi statis HTML/CSS/JavaScript untuk perangkat mobile.

## Master saham
- Master tertanam berasal dari file daftar saham BEI yang diunggah pengguna.
- Tanggal sumber: 09 Desember 2026.
- Jumlah: 943 baris saham, 943 kode unik, tanpa duplikasi.
- Field sumber: nomor, kode, nama perusahaan, tanggal pencatatan, jumlah saham, papan pencatatan.
- Sektor tidak tersedia di file sumber sehingga tidak diisi.
- Master dapat dicari dan diekspor ke CSV tanpa API key.

## Batas data pasar
- API.co.id Free hanya opsional untuk pengayaan data instrumen/EOD.
- Tidak menggunakan endpoint quote live, intraday, order book, running trade, maupun paket berbayar.
- Data EOD bukan data scalping intraday dan bukan sinyal beli otomatis.
- Tanpa API, master 943 kode tetap tersedia. Harga dan perubahan EOD tetap kosong.

## Deploy ke GitHub Pages
1. Buat repository publik bernama `ai-scalping-bei`.
2. Upload `index.html` dan `.nojekyll` ke root branch `main`.
3. Buka Settings -> Pages.
4. Source: Deploy from a branch.
5. Branch: `main`, folder: `/(root)`, lalu Save.
6. Tunggu publikasi dan buka `https://USERNAME.github.io/ai-scalping-bei/`.

## Privasi
API key, jika digunakan, dimasukkan langsung ke browser dan disimpan sementara di sessionStorage. Jangan commit API key ke repository atau membagikannya.
