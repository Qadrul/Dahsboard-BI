# Dashboard BI – Penjualan E-Commerce Indonesia (2023–2025)

Dashboard interaktif (satu file HTML) untuk menganalisis 20.848 pesanan e-commerce Indonesia, Des 2023 – Nov 2025.

**Demo:** https://qadrul.github.io/Dahsboard-BI/

## Isi dashboard
1. **Kinerja Penjualan** – tren pembayaran/pesanan/AOV, kategori produk, pesanan per provinsi.
2. **Pesanan & Pembayaran** – cancellation rate (per bulan, metode bayar, provinsi), kelompok alasan batal, siapa yang membatalkan.
3. **Pengiriman & Retur** – ongkos kirim vs subsidi, cancel rate menurut berat, return rate per provinsi.
4. **Eksplorasi** – buat grafik sendiri (batang, bertumpuk, garis, pie) dengan pembanding.

Semua grafik mengikuti filter di atas (periode, status, provinsi, metode bayar, opsi pengiriman) dan bisa diklik untuk menyaring.

## Cara pakai
Buka link demo, atau unduh `index.html` lalu buka di browser (perlu internet untuk memuat Chart.js dan font).

**Unggah data sendiri:** tombol *Unggah CSV*. File harus hasil preprocessing notebook dengan kolom minimal: `order_id`, `Status Pesanan` (memuat Selesai dan Batal), `Provinsi`, `Metode Pembayaran`, `Opsi Pengiriman`, `Total Pembayaran`, `Waktu Pesanan Dibuat` (YYYY-MM-DD) atau `Periode`, `total_qty`. Kolom lain (`total_returned_qty`, `Total Diskon`, `product_categories`, `Alasan Pembatalan`, ongkos kirim, `total_weight_gr`) opsional tetapi diperlukan agar grafik terkait terisi.

## Sumber data dan asumsi
- Data: Indonesia E-Commerce Sales & Shipping Data 2023–2025 (BakiTacos, GitHub), dibersihkan dan diperkaya di notebook Colab.
- Pendapatan = Total Pembayaran pesanan berstatus Selesai. Total Pembayaran pesanan batal bernilai 0.
- Estimasi nilai pesanan batal memakai asumsi nilai = rata-rata AOV pesanan selesai; ini estimasi, bukan kerugian aktual.
- Pengelompokan alasan pembatalan adalah penilaian tim dari teks alasan.
- Target KPI (batal ≤12%, selesai ≥87%, retur ≤0,65%) adalah target sementara tim, bukan standar industri.
- Pola yang tampil menunjukkan keterkaitan, bukan bukti sebab-akibat.
