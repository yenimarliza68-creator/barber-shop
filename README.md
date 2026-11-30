# Pangkas Klasik

Aplikasi booking pangkas rambut statis dengan HTML, Tailwind CSS CDN, JavaScript module, dan `localStorage` browser. Aplikasi tidak memerlukan Supabase, URL database, atau anon key.

## Data lokal

- Data kapster, layanan, jadwal libur, booking, antrean, dan pembayaran disimpan pada browser melalui `localStorage`.
- Saat pertama kali dibuka, aplikasi membuat contoh kapster Andi, Bima, Raka dan empat layanan/harga bawaan.
- Data berlaku pada browser dan origin yang sama; data tidak dibagikan atau disinkronkan antarperangkat. Menghapus data situs/browser akan menghapus data aplikasi.
- Panel admin berada di `admin.html`. Mode lokal tidak memiliki autentikasi aman; siapa pun yang dapat membuka browser dapat mengakses dan mengubah data lokal.
- Booking online dan walk-in memakai kumpulan slot 10.00–21.00. Slot untuk tanggal dan kapster yang sama akan dinonaktifkan setelah dipesan, kecuali booking dibatalkan.

## Menjalankan lokal dan hosting

Jalankan situs melalui HTTP (jangan membuka file dengan `file://`) karena aplikasi memakai JavaScript module:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000`; atau pakai ekstensi VS Code Live Server.

Untuk deploy sebagai static site, unggah `index.html`, `admin.html`, `app.js`, dan `config.js` ke hosting statis. `config.js` hanya berisi pengaturan nomor WhatsApp dan Google Maps.
