# Panduan memasang Planner job (banyak akun)

Isi website:

- `index.html`: halaman depan untuk umum
- `app/`: planner setelah login
- `p/?nama`: halaman publik setiap pengguna. Alamat pendek `domain/nama` diarahkan ke sana lewat `404.html`.

Firebase untuk akun dan data, GitHub Pages untuk halamannya. Pakai project Firebase baru, jangan digabung dengan tautanku.

## 1. Siapkan Firebase

1. Di console.firebase.google.com, buat project baru.
2. **Authentication > Sign-in method:** aktifkan **Email/Password** dan **Google**.
3. **Authentication > Settings > User actions:** pastikan pendaftaran akun (create/sign-up) menyala dan email enumeration protection menyala.
4. **Authentication > Settings > Password policy:** minimal 8 karakter.
5. **Authentication > Templates:** ubah bahasa email ke Indonesia dan isi nama pengirim.
6. **Firestore Database > Create database:** pilih production mode.
7. **Firestore > Rules:** tempel seluruh isi `firestore.rules`, lalu **Publish**. Tidak ada yang perlu diganti.
8. **Project settings > Your apps > Web:** daftarkan web app, salin config-nya ke `config.js`.

## 2. Unggah ke GitHub Pages dengan domain plannerjob.my.id

1. Buat repo baru, unggah semua file di folder ini, termasuk file `CNAME` (isinya `plannerjob.my.id`).
2. **Settings > Pages:** branch `main`, folder root. Di **Custom domain** isi `plannerjob.my.id`, lalu **Save**. Lakukan ini sebelum mengatur DNS.
3. Di panel tempat beli domain, buka pengaturan DNS, lalu buat record ini. Hapus record A atau parkir bawaan untuk `@` dan `www` kalau ada.

   | Tipe | Nama | Isi |
   | --- | --- | --- |
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | USERNAME-GITHUB.github.io |

4. Tunggu DNS menyebar, bisa sampai 24 jam. Setelah GitHub menyatakan domainnya benar, centang **Enforce HTTPS**.
5. Di Firebase, **Authentication > Settings > Authorized domains:** tambahkan `plannerjob.my.id` dan `www.plannerjob.my.id`.

Alamatnya nanti: `plannerjob.my.id` (halaman depan), `plannerjob.my.id/app/` (planner), `plannerjob.my.id/haaziq` (halaman publik).

## 3. Wajib dicek sebelum dibagikan

Buat dua akun uji, A dan B.

- Akun baru harus diminta verifikasi email dulu.
- Tambah job di A, muat ulang, job harus tetap ada.
- Masuk sebagai B, job milik A tidak boleh terlihat.
- Di **Firestore > Rules > Rules Playground**, simulasikan `get` ke `/databases/(default)/documents/users/UID_A/jobs/x` dengan login UID B. Hasilnya harus ditolak.
- Terbitkan halaman publik dari akun A, lalu buka link-nya di mode penyamaran. Halaman harus tampil tanpa login.
- Dari akun B, coba pakai nama alamat yang sama. Harus ditolak.
- Tarik halaman A, link-nya harus tidak bisa dibuka lagi.
- Coba Masuk dengan Google, Lupa password, dan Hapus akun.

## Catatan

- Sebagai pemilik project, kamu bisa melihat isi database semua pengguna dari Firebase Console. Halaman daftar sudah memberi tahu hal ini.
- Email verifikasi sering masuk folder spam. Beri tahu pengguna untuk mengeceknya.
- Halaman publik bisa dibuat siapa pun yang mendaftar. Isi `EMAIL_PENGELOLA` di `config.js` supaya orang bisa melapor. Untuk menurunkan halaman bermasalah, hapus dokumennya di Firestore, koleksi `pages`.
- Kuota gratis Firebase terbatas. Pantau di menu Usage.
