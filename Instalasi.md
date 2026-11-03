# Instalasi

## 1. Bikin bot Telegram

1. Chat ke `@BotFather`, kirim `/newbot`, ikuti langkahnya, simpan tokennya.
2. Chat ke `@userinfobot` buat ambil ID Telegram kamu — itu Chat ID owner. Pakai ID chat tempat bot mengirim laporan (private chat paling mudah; pastikan bot memang bisa mengirim ke chat itu).

## 2. Ambil APK

- Buka halaman **Releases** repo, unduh `redeye-vX.Y.Z-release.apk` terbaru (atau `*-debug.apk` buat coba-coba).
- Alternatif: tab **Actions > Build APK > Run workflow**, ambil dari artifacts `apks`. Di sana namanya `redeye-debug.apk` dan `redeye-release.apk`.

## 3. Pasang di HP anak

1. Copy APK ke HP anak, buka dari file manager.
2. Izinkan install dari sumber tak dikenal.
3. Kalau Play Protect protes: Details > Install anyway.
4. Buka aplikasinya (tampilannya kalkulator biasa — memang begitu).

## 4. Setup (sekali saja)

1. Di kalkulator ketik `1234` lalu tekan `=` — halaman Setup kebuka.
2. Isi token bot + Chat ID + interval, tap **Save**. Interval bisa diubah lagi nanti lewat perintah bot (ketik perintahnya saja, mis. `/syncinterval`, lalu bot meminta nilainya). Kalau owner belum tertaut dan kamu ingin user lain bisa masuk dengan PIN, isi juga **PIN akses bot** (6-12 digit).
3. Tap **Test Connection**. Tombol ini hanya mengecek token + Chat ID ke Telegram (`getMe` + `getChat`) dan menyimpan setelan; **tidak mengirim pesan apa pun**. Untuk memastikan pesan benar-benar sampai, tap **Send Status Now**.
4. Tap **Grant all permissions** sampai semua hijau, lalu berikan background location (**Allow all the time**).
5. Nyalakan akses notifikasi kalau mau forward notifikasi. Di Android 13+ muncul panduan **Info aplikasi → menu tiga titik → Izinkan setelan terbatas**.
6. Screenshot (`/screenshot`):
   - Cara cepat: tap **Capture Screen** dan izinkan sekali. Izin ini biasanya hangus tiap reboot.
   - Cara tahan lama: tap **Aktifkan Aksesibilitas**, lalu di daftar layanan Aksesibilitas pilih aplikasi ini dan nyalakan — cukup sekali, tangkap layar tetap jalan walau HP restart. Jalur ini juga dipakai kalau izin Capture Screen belum diberikan.
   - Di Android 13+ aktifkan dulu **Izinkan setelan terbatas** seperti langkah 5. Di Oppo/Realme/OnePlus/ColorOS dan sebagian Xiaomi/HyperOS masih ada pemblokir kedua: **Opsi pengembang → Nonaktifkan pemantauan izin**.
7. Tap **Anti-kill & Autostart**: izinkan autostart merek HP (Xiaomi/Oppo/Vivo/Huawei/Samsung/dll), matikan batasan baterai (unrestricted), dan izinkan **tampil di atas aplikasi lain**. Nyalakan Device Admin kalau perlu proteksi uninstall. Setelah itu tap **Tes anti-mati** untuk membuktikan service bisa hidup lagi sendiri.
8. Kalau mau ringkasan pemakaian layar (`/screentime`), tap **Screen time access** lalu aktifkan untuk app ini.
9. Tap **Cek kesehatan perangkat** untuk ringkasan izin/status; dialognya punya jalan pintas ke perbaikan izin dan anti-mati.
10. Tap **Enable monitoring**, selesai. Cek via **Send Status Now**.
11. Opsional: buat backup setelan lewat tombol di Setup (file `.redeyebak` terenkripsi PIN) supaya pindah HP tidak perlu ketik ulang token. Backup menyertakan owner ID; restore lewat Setup hanya mengisi form (owner diterapkan saat **Save**), tetap tap **Save**. Untuk mengganti token/Chat ID/owner dari jarak jauh, kirim `/restore` dari private chat owner lalu ikuti [[Perintah#Pulihkan setelan lewat bot]].
12. Opsional: tap **Kode restore ketat** dan nyalakan switch kalau `/restore` mau mewajibkan kode 6 digit dari perangkat.

Masking OTP/bank nyala secara default. Ubah lewat `/notify otp on|off|status`.

## 5. Pairing owner (wajib untuk perintah)

Ada dua cara, pilih salah satu:

**A. Login PIN (bila PIN akses diisi).** Dari private chat bot, kirim `/login <PIN>` memakai PIN dari Setup. PIN benar membuat akun itu menjadi owner dan **Chat ID tujuan ikut pindah ke private chat tersebut**. PIN salah dibatasi 5 kali per akun (kunci 15 menit) dan 20 kali total (kunci 1 jam); pesan `/login` dihapus setelah diproses. Selama PIN aktif, link pairing dan `/start <chat ID> <kode>` dimatikan.

Setelah login, `/logout` (atau tombol **🚪 Logout owner** di menu **⚙️ Alat & kontrol**) mencabut sesi owner. Owner ID dihapus dan perintah owner terkunci sampai `/login <PIN>` lagi. Logout hanya mencabut akses perintah; Chat ID dan pengiriman monitoring tetap sampai ada owner baru yang login.

**B. Link pairing (bila PIN akses kosong).**

1. Di status Setup ada kode pairing 6 digit + Chat ID. Kode berlaku 24 jam; buka Setup lagi kalau sudah kedaluwarsa.
2. Tap **Salin link pairing**, lalu buka link `https://t.me/<bot>?start=<chat>_<kode>` dari akun Telegram owner. Alternatif lama: kirim `/start <chat ID> <kode>` dari private chat.
3. Bot balas owner tertaut. Mulai sekarang perintah owner hanya jalan dari kamu.

## 6. Update versi

- Pasang APK baru langsung di atas yang lama (signature sama) — data dan token tetap.
- Kalau muncul **App not installed**, biasanya signature beda: backup setelan dulu, uninstall versi lama, lalu install baru dan restore.
- Cek versi terpasang dengan `/version`.

Catatan: kalkulatornya beneran bisa dipakai. Ketik angka setelah `=` mulai hitungan baru, maksimal 12 digit.
