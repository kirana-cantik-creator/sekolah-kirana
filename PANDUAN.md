# Sekolah Digital Kirana: Panduan

Isi folder: `index.html` (aplikasi), `config.js` (sambungan database), `schema.sql` (database + RLS), `manifest.json`, `sw.js`, ikon.

## 1. Menjalankan aplikasi
**Mode demo (tanpa database):** biarkan `config.js` kosong. Buka `index.html` lewat hosting (lihat langkah 2). Data hanya tersimpan di HP itu sendiri. Akun: admin/admin123, guru1/guru123, siswa1/siswa123.
Pemasangan PWA, kamera, dan pemindaian QR membutuhkan alamat **https**, jadi unggah folder ini ke hosting gratis: Netlify (drag and drop folder di app.netlify.com/drop), Cloudflare Pages, atau GitHub Pages.

## 2. Memasang di HP Android
Buka alamat aplikasi di Chrome, ketuk menu titik tiga, pilih **Instal aplikasi** (atau Tambahkan ke layar utama). Saat pertama memakai Absen/Scanner, izinkan akses kamera.

## 3. Menghubungkan database (Supabase)
1. Daftar di supabase.com, buat project baru.
2. Buka **SQL Editor**, tempel seluruh isi `schema.sql`, tekan Run.
3. Buka **Project Settings > API**, salin *Project URL* dan kunci *anon public*. Tempel ke `config.js`. Jangan pernah memakai kunci `service_role`.
4. Di **Authentication > Providers > Email**, matikan "Confirm email".
5. Unggah ulang folder ke hosting.

## 4. Membuat akun admin pertama
1. **Authentication > Users > Add user**: email `admin@kirana.id`, isi password kuat, centang Auto Confirm.
2. Di SQL Editor jalankan: `select kirana_link('admin','admin','Administrator');`
3. Login di aplikasi dengan username `admin`.

## 5. Menambah akun guru atau siswa
Login memakai username, yang diubah otomatis menjadi email `username@kirana.id`. Untuk tiap akun:
1. Admin menambah data di menu Data Guru atau Data Siswa. Isi nama dan **username**.
2. Di Supabase: Authentication > Add user, email `username@kirana.id`, isi password, Auto Confirm.
3. Di SQL Editor: `select kirana_link('username','guru','Nama Lengkap Persis');` (peran `guru` atau `siswa`; nama harus sama persis dengan data di aplikasi).

Password dikelola Supabase (di-hash), tidak pernah disimpan di aplikasi.

## 6. Mengubah logo dan nama sekolah
Login sebagai admin, buka **Pengaturan**: nama sekolah, logo, alamat, kepala sekolah, tahun ajaran, jam masuk/pulang, kelas, nomor WhatsApp. Tekan Simpan.

## Batasan versi ini
- Akun baru dibuat manual (langkah 5). Pembuatan akun otomatis dari aplikasi butuh Supabase Edge Function.
- Foto disimpan di database sebagai gambar kecil (maks 640 px). Untuk ribuan foto, pindahkan ke Supabase Storage.
- Perubahan pengguna lain terlihat setelah halaman diperbarui.
- Cetak laporan dan rapor belum ada; gunakan fitur cetak browser sementara.
- Pemindaian QR hanya di browser yang mendukung BarcodeDetector (Chrome Android terbaru). Isi QR = username.
