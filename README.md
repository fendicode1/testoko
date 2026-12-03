# Fenxdz Store — Supabase (tahap awal)

## Isi ZIP
- `index.html` — website asli, tampilan dan navigasi dipertahankan.
- `assets/favicon.png` — favicon asli.
- `supabase-setup.sql` — tabel dan aturan keamanan database.

## Setup (cukup sekali)
1. Buka dashboard project Supabase kamu.
2. Pilih **SQL Editor** → **New query**.
3. Buka `supabase-setup.sql`, salin seluruh isinya, tempel ke SQL Editor.
4. Tekan **Run**.
5. Upload `index.html` dan folder `assets` ke hosting seperti biasanya.

Project URL dan Publishable key yang kamu berikan sudah dipasang ke `index.html`.
Publishable key boleh berada di frontend; jangan pernah menaruh Secret key atau `service_role` di website.

## Cara melihat pesanan online
Buka Supabase → **Table Editor** → tabel `orders`.
Pesanan yang dikirim dari website akan muncul di sana dan dapat dilihat dari perangkat lain.

## Batasan penting tahap awal
Versi ini mengirim pesanan ke Supabase, tetapi belum membuat login admin Supabase di dalam website.
Demi melindungi nomor WhatsApp pelanggan, website publik hanya diberi izin INSERT.
Pengunjung tidak diberi izin membaca atau mengubah seluruh pesanan.
Karena itu, tombol status di panel admin website masih mengubah salinan lokal saja.
Untuk mengubah status online dan menampilkannya kembali ke pelanggan, tahap berikutnya perlu login admin yang aman (Supabase Auth) dan aturan akses tambahan.

## Catatan
- Pesanan lama yang hanya tersimpan di `localStorage` tidak otomatis dipindahkan ke Supabase.
- Uji dengan satu pesanan percobaan setelah SQL dijalankan.
- Jangan bagikan password database atau Secret key.
