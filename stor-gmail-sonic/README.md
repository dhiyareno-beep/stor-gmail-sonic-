# STOR GMAIL SONIC v2 — Supabase Edition

Backend SQLite telah diganti dengan Supabase Auth + PostgreSQL. UI portal dan panel admin dipertahankan.

## Instalasi
1. Extract ZIP dan masuk folder `stor-gmail-sonic`.
2. Jalankan `cp .env.example .env`, lalu isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` (publishable key `sb_publishable_...` atau anon JWT lama).
3. Di Supabase SQL Editor, schema awal `supabase/schema.sql` sudah dijalankan. Jalankan file tambahan `supabase/002_transaction_functions.sql` satu kali.
4. Jalankan `npm install`, lalu `npm start`.
5. Buka `http://localhost:3000`.

## Membuat admin
1. Daftarkan akun admin lewat halaman Register.
2. Buka Supabase Dashboard > Authentication > Users, salin UUID akun tersebut.
3. Di SQL Editor jalankan `update public.profiles set role = 'admin' where id = 'UUID-AKUN-ADMIN';`.
4. Logout lalu login lagi. Jangan pernah memberi role admin dari frontend.

## Catatan autentikasi
- Supabase Auth mengelola password dan sesi di browser.
- API mengirim access token sebagai Bearer; backend memvalidasi token dengan Supabase Auth.
- RLS membatasi data per pemilik. Operasi saldo/setoran/penarikan yang sensitif dijalankan melalui PostgreSQL RPC atomik.
- Jika Supabase mengaktifkan email confirmation, pengguna harus mengonfirmasi email sebelum dapat login. Untuk pendaftaran tanpa email confirmation, ubah pengaturan Confirm email di Supabase Auth sesuai kebijakan project.
- Jangan pernah menaruh service_role/secret key di browser. Versi ini hanya memerlukan URL dan publishable/anon key.

## Batasan versi migrasi
- Kode generator hanya menghasilkan kode reservasi internal, bukan akun Gmail.
- Referral ditampilkan sebagai data dasar; sistem reward referral dan pengaturan komunitas belum diimplementasikan.
- Sebelum produksi, lakukan uji signup, login, admin, setoran, penarikan, dan RLS di project staging.

### Update admin panel (12-12-2026)
- Query relasi profil pada setoran dan leaderboard kini memakai FK `deposits_user_id_fkey`; penarikan memakai `withdrawals_user_id_fkey` agar PostgREST tidak ambigu.
- Admin panel dirapikan menjadi navigasi halaman per bagian dan tampilan responsif.
- Logo Sonic berupa SVG lokal di `public/assets/sonic-mark.svg`.
- Tambahan kolom `PW` di Room & Tarif: jalankan `supabase/003_room_pw.sql` setelah `002_transaction_functions.sql` pada Supabase SQL Editor.
