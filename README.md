# guebikinin-review

Alat untuk membuat gambar review pelanggan dari screenshot chat yang sudah disensor. Semua proses berjalan di browser; tidak ada gambar yang diunggah ke server.

## Cara membuka

Buka `index.html` langsung di browser (disarankan Chrome, Edge, atau browser modern lain). Template sudah ditanam di `template-data.js`, jadi alat tetap bisa diekspor ke PNG tanpa server.

Alternatif lewat server lokal (di direktori ini):

```
python -m http.server 8078 --bind 127.0.0.1
```

Lalu buka http://127.0.0.1:8078/.

## Cara pakai

1. **Sensor dulu screenshot-nya** (nama, nomor, link, foto, data pribadi) sebelum dimasukkan. Alat ini tidak menyensor otomatis.
2. Masukkan screenshot lewat salah satu cara: klik **Pilih screenshot**, tempel dengan **Ctrl+V**, atau tarik file ke kartu upload. Format: PNG, JPG, atau WebP, maksimal 20 MB.
3. Isi **Baris pertama** dan **Baris kedua** (opsional). Teks otomatis diletakkan di atas dua garis pada kotak bawah; bila terlalu panjang, huruf dikecilkan otomatis agar muat.
4. Atur jenis huruf, warna, dan ukuran teks bila perlu.
5. Geser screenshot langsung di dalam bingkai, atau fokuskan pratinjau lalu pakai tombol panah (Shift untuk langkah lebih besar). Gunakan slider **Ukuran gambar** untuk zoom dan **Pusatkan ulang** untuk mengembalikan posisi.
6. Klik **Unduh PNG** untuk menyimpan hasil 900 × 1600 px (`review.png`).

## Catatan teknis

- Ukuran kanvas mengikuti template: 900 × 1600 px.
- Bingkai screenshot: `x = 145`, `y = 89`, lebar `610`, tinggi `1146`, sudut membulat radius `50` px. Screenshot selalu menutup penuh bingkai (bagian yang tidak muat terpotong dan bisa digeser).
- Garis teks: `y = 1441` dan `y = 1490`, membentang `x = 187..713`; teks digambar di atas masing-masing garis, rata tengah.
- `template review isi.jpeg` adalah contoh hasil, bukan bagian yang dipakai saat menggambar.
- `template-data.js` berisi salinan base64 dari `template review.jpeg`. Jika gambar template diperbarui, bangun ulang file tersebut atau ganti isinya dengan data URL gambar baru, lalu sesuaikan konstanta `FRAME` dan `TEXT` di `index.html` bila posisinya berubah.
"# guebikinin-autoreview" 
