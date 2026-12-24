# Latihan OSCE Obgin

Latihan OSCE UKN obstetri dan ginekologi: 29 station dengan rubrik berbobot, data penguji, contoh ucapan, dan pertanyaan viva. Ada simulasi 8 station berwaktu, 19 animasi keterampilan, 3 alat hitung, kartu hafalan, dan peta kasus.

Situs ini statis dan terpisah dari situs CBT. `index.html` juga bisa dibuka langsung dengan klik ganda.

## Deploy ke GitHub Pages

1. Buka https://github.com/new, beri nama repo `latihan-osce-obgin`, lalu klik **Create repository**.
2. Klik **uploading an existing file**. Seret **seluruh isi** folder ini, termasuk folder `.github` dan file `.nojekyll`. Di Mac, tekan Cmd+Shift+. untuk menampilkan file yang tersembunyi.
3. Klik **Commit changes**.
4. Buka **Settings**, lalu **Pages**. Pada **Source**, pilih **GitHub Actions**.
5. Buka tab **Actions**. Bila proses pertama gagal karena Pages belum aktif, buka "Deploy ke GitHub Pages" lalu klik **Run workflow**. Tunggu sampai hijau.
6. Situs aktif di `https://<username>.github.io/latihan-osce-obgin/`.

## Memperbarui

Unggah `index.html` dan `sw.js` yang baru ke repo yang sama. Bila mengubah `index.html` sendiri, naikkan angka `osce-obgin-v3` di `sw.js`, misalnya menjadi `v4`.

## Yang perlu diketahui

- Situs GitHub Pages bisa dibuka siapa saja yang tahu alamatnya.
- Nilai dan catatan tersimpan di browser masing-masing. Riwayat di HP dan laptop terpisah.
- Setelah dibuka sekali dengan internet, situs tetap bisa dipakai tanpa koneksi.
- Label di tiap station menunjukkan apakah data penguji asli, dilengkapi, atau disusun. Butir rubrik bertanda "disusun" bukan dari formulir resmi, atau bobotnya perkiraan.
- Nilai adalah perkiraan. Cocokkan dosis dan jawaban dengan PNPK, pedoman POGI, dan konsulen.
