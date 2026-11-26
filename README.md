# DompetKu — Aplikasi Keuangan Pribadi v2

**Demo live:** https://kirax-12.github.io/dompetku/

Aplikasi web statis satu file buat mencatat keuangan pribadi: pemasukan, pengeluaran, grafik mingguan, dan target tabungan. Dibangun dengan gaya neo-brutalism Remike (cream `#FFF8EC`, border 2px hitam, hard shadow, Space Grotesk + Space Mono + Caveat).

## Cara Pakai

Buka `index.html` di browser — langsung jalan, tanpa server, tanpa install. Semua data tersimpan di `localStorage` browser (key `dompetku-v2`), jadi tetap ada setelah tab ditutup dan tidak dikirim ke mana pun.

## Fitur

- **Kartu ringkasan** — Saldo Total, Pemasukan Bulan Ini, Pengeluaran Bulan Ini; otomatis update setiap ada perubahan.
- **Tambah transaksi** — toggle Masuk/Keluar, jumlah, kategori (Makanan, Transport, Belanja, Tagihan, Hiburan, Kesehatan, Gaji, Freelance, Lainnya), tanggal, dan catatan. Jumlah ≤ 0 ditolak dengan pesan error.
- **Grafik pengeluaran** — bar chart canvas (digambar manual, tanpa library) total pengeluaran per hari selama 7 hari terakhir, plus daftar pengeluaran per kategori bulan ini dengan bar persentase.
- **Target tabungan** — buat banyak target, lihat progress bar terkumpul/target, tambah dana kapan saja, hapus target yang sudah tidak perlu.
- **Riwayat transaksi** — terbaru di atas, filter chip Semua/Masuk/Keluar, kotak pencarian catatan/kategori, hapus per item.
- **Ekspor CSV** — unduh semua transaksi sebagai `transaksi.csv`.
- **Data contoh + reset** — pertama kali dibuka, aplikasi terisi 12 transaksi contoh bulan berjalan dan 1 target contoh ("Beli HP Baru"). Tombol Reset Data (dengan konfirmasi) mengembalikan ke data contoh.

## Teknologi

Satu file HTML self-contained: CSS dan JavaScript inline, tanpa framework, tanpa library grafik eksternal. Font dari Google Fonts. Format angka Rupiah memakai `Intl.NumberFormat('id-ID')`. Tampilan responsif untuk mobile.

---

Dibuat oleh Remike Dev
