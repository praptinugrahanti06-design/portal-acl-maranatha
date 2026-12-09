PORTAL ACL MARANATHA - ANDROID LAUNCHER (1-KLIK ACLMTC)
======================================================
Cara membuat file .apk lewat browser (TANPA Android Studio):

1. Buat akun gratis di https://github.com (jika belum punya).
2. Buat repository baru (klik tanda '+' -> New repository), beri nama misal: portal-acl-maranatha.
3. Ekstrak file ZIP ini di PC/HP Anda.
4. Di halaman repository GitHub yang baru dibuat, klik "uploading an existing file"
   (atau upload seluruh isi folder proyek ini, TERMASUK folder `.github/workflows/build-apk.yml`).
   Catatan: Di Windows, pastikan file/folder tersembunyi terlihat agar folder `.github` ikut terunggah.
5. (Opsional) Jika ingin URL Web App /exec langsung tertanam di APK untuk semua teknisi:
   - Buka tab "Actions" di GitHub -> klik workflow "Build APK Portal ACL Maranatha"
   - Klik tombol "Run workflow" -> tempel URL Web App (/exec) Anda di kolom `webapp_url` -> klik "Run workflow".
   - Jika dikosongkan, APK tetap bisa dipakai dan akan meminta URL /exec sekali saja saat pertama dibuka di HP.
6. Tunggu 2-3 menit sampai tanda centang hijau muncul.
7. Klik hasil build terbaru -> gulir ke bagian "Artifacts" -> klik "Portal-ACL-Maranatha-APK" untuk mengunduh file .apk.
8. Ekstrak hasil unduhan tersebut, lalu install `app-debug.apk` di HP Android Anda.

created by SONY WAHYU 2026
